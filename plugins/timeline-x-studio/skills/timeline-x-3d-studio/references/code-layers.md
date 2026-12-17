# Code layers

A code layer is a small Three.js program that lives on a group of a native scene. Use it when keyframes and the native kinds cannot carry the idea: a jellyfish whose bell pulses and tentacles trail, a field of thousands of drifting particles, a procedural plant that grows, a shader for water, glow or a hologram, generative typography in 3D. The program's objects share the scene's camera, lights, shadows, post and render with every native object, so a code layer can sit next to characters, models and terrain.

## Write and check

1. Read the scene with `studio_read` for its sources hash, document revision, fps and duration.
2. Write the program with `studio_code_write`. Give a new object_id to create the group, or name an existing group. Start with dry_run true while the program is still taking shape.
3. Read the reply: a build or update fault comes back with its module, line and console output, and nothing is saved. Fix and write again.
4. Check the diagnostics: triangle count, lights, update time at the sampled frames. Keep update well under the per-frame limit.
5. Look at it with `studio_render` at several frames, then follow the quality loop like any other scene.

`studio_code_read` returns the stored program and runs it fresh, to continue work on an existing layer; its diagnostics list the declared props with their defaults.

A person can also edit the same program in the Studio's Code tab: a version applies only after it builds and updates cleanly, so the scene keeps the last working version. Read the program again before writing when the person has been editing it.

## Program shape

The entry module exports build(ctx) and, when anything moves, update(T, ctx, parts).

- build runs once. Create geometry, materials and lights, and return the root object, or { root, parts } with whatever update needs.
- update receives the scene time T in seconds. It must be a pure function of T: each call starts again from the state build left, so compute every moving value from T (for example rotation equals T times speed), never by adding to last frame's value.
- Changed geometry buffers must be rewritten in full every frame (positions, colors), and their needsUpdate set.
- Do not add or remove objects in update; hide them with visible instead, or set an instanced mesh's count.
- ctx carries THREE, props, seed, random (seeded), fps, duration, duration_frames, frame and time. Math.random is seeded per frame, so randomness is the same every time a frame is shown.
- Declare the values a person should tune as props, for example export const props = { speed: { type: 'number', default: 1, min: 0, max: 5, step: 0.1, label: 'Speed' }, tint: { type: 'color', default: '#5ec8ff' } } (types number, color, boolean, vector, text). Their defaults fill ctx.props; the person sees them as controls in the Studio Code tab and can key number and color props on the timeline. Read every tunable value from ctx.props instead of a literal, and read keyable ones in update so keys move them.
- Keys for props live in the code component as prop_keys, for example { speed: [{ frame: 0, value: 0.5 }, { frame: 90, value: 2, easing: 'smooth' }] } (number or #rrggbb values, easing linear, smooth or hold). Write them with `studio_code_write` when a value should change over the shot.
- Imports are three and the fixed addon list in the tool description, plus relative modules of the program itself. There is no network, file access or dynamic import.

## Look

- Prefer MeshPhysicalMaterial for glass, water and skin-like surfaces (transmission, thickness, ior, sheen), and an emissive color with the scene's bloom for glow.
- InstancedMesh carries thousands of copies cheaply; set per-instance matrices and colors once in build and rewrite them in update only when they move.
- ShaderMaterial draws in the raster render. The code host compiles every shader material before anything is saved; a GLSL error comes back with the material name and the line in your own shader text, so name materials (material.name) to find them. Set material.userData.trace_fallback = { color, emissive, emissiveIntensity, roughness, metalness, opacity } for what the path-traced final render draws in its place; without it the shader draws grey there.
- Code can follow native objects: list their ids in code.native (at most 16) and read one in update with ctx.native('ship'), which returns { position, quaternion, rotation, scale, matrix } at T in the layer's own space (the native object's keys, animation layers, spline motion and parents are evaluated), or null. Example: a glow, exhaust trail or escort that stays with a keyed native ship: const s = ctx.native('ship'); if (s) parts.trail.position.copy(s.position). It is not available in build. A layer cannot read itself or its own parents. Bones of rigged models are not sampled yet.
- The other way: a native object can ride on an object the program builds. Give the code object a name in build (mesh.name = 'cockpit') and set code_anchor { object_id: the layer id, name: 'cockpit' } on the native object (it needs parent_id null and no physics). Its own transform is then relative to that object, so a native camera, light or rigged character moves with a hull the program animates. A riding camera's look-at target is in that object's space too (target [10, 0, 0] looks 10 m ahead along the object's +X). Clear it with code_anchor null.
- The editor's object list shows the objects a layer builds as read-only rows under the layer; clicking one outlines it in the view, which helps to find names for code_anchor.
- studio_code_freeze turns a finished layer into a native model when the person wants to edit it by hand, render it in the path-traced final lane or keep the scene without its program. It samples the program (step frames apart, default every frame) and writes one GLB with a clip "code" that replays node motion, visibility and vertex motion, in step with the scene. The model keeps the group's id, name, parent, transform and children, and the program's lights become native lights riding on their frozen nodes. Name the objects in build: anchors keep working on the frozen model by the same names. Particle trails (points whose positions and vertex colours change) freeze as morph shapes and keep their point size and additive blending in Studio. Check not_frozen in the reply (material, light, uniform and texture changes keep their build values) and run it with dry_run first when the program changes materials over time. Render a frame before and after to compare.
- ctx.textures builds seeded, tileable textures without image files: ctx.textures.noise({ size, scale, octaves, low, high, low_alpha, high_alpha }), ctx.textures.gradient({ size, direction: 'horizontal' | 'vertical' | 'radial', stops: [[0, '#000000'], [1, '#ffffff']] }) and ctx.textures.checker({ size, cells, a, b }). Use them as maps or shader uniforms. They are opaque by default: for a nebula, cloud or glow over dark space give noise low_alpha: 0 (alpha follows the noise value) or a gradient stop a third alpha value, e.g. [1, '#ffffff', 0], and use a transparent material.
- Finishing passes are scene render settings, not code: render.code_post is an ordered list of up to 8 passes, grade { exposure, contrast, saturation, temperature, tint }, vignette { amount, softness }, grain { amount, size } and chromatic_aberration { amount }. They run after bloom, saturation and the film look in renders and videos; compare with a nopost render to judge them, and keep grain and aberration subtle (amount 0.1 to 0.3).
- Keep scale real: one unit is one metre, like the rest of the scene.
