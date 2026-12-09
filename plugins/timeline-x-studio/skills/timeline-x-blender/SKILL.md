---
name: timeline-x-blender
description: Build 3D scenes in the background Blender session with Python and the built-in tx scene library (people with clothes and hair, a pose library with walking, running and gestures, terrain, forests, rocks, scattering, light presets, cameras and cuts), check them with captures, then turn them into a native 3D Studio scene that 3D Studio renders into the Library or Timeline. Use when the user asks for Blender, or for a 3D scene with people, nature or a set when Blender is the preferred engine.
---

# Blender scenes for 3D Studio

Blender is the modelling and animation workshop; 3D Studio is where the scene lives, plays and renders. Build in Blender with `studio_blender_run_python`, look with `studio_blender_capture`, move the result into 3D Studio with `studio_blender_scene_to_studio`, and render it there with `studio_video_start` and `studio_video_deliver` (or `studio_render` for a still). Use `studio_blender_render` only when the user asks for a Blender (EEVEE or Cycles) render.

Call `studio_blender_status` first. When the Blender pack is not installed, say so and build the scene with the 3D Studio skill's tools instead. When the user names no engine and has no Blender preference, a plain 3D Studio scene (its terrain, plants and generated characters) is usually the shorter way; this skill is for Blender work.

## Route the request

| The user asks for | Do |
| --- | --- |
| A place: forest, park, desert, room, street | Terrain or floor, then scattered nature or props, light preset, cameras. [Places, light and camera](references/places-light-camera.md) |
| A street, town or city; houses, shops, offices | tx.road, then tx.building rows along it; tx.vehicle with tx.drive on tx.lane paths. [Buildings and vehicles](references/buildings-and-vehicles.md) |
| Cars, buses, trucks that drive | tx.vehicle and tx.drive; plan the traffic so lanes never collide. [Buildings and vehicles](references/buildings-and-vehicles.md) |
| People who walk, talk, wave, sit, fight | tx.person per role, then tx.animate or tx.walk with poses. [People and motion](references/people-and-motion.md) |
| An object or prop | Model it with bmesh, materials with tx.material; keep it under the mesh limits |
| A model for an existing Studio scene | `studio_blender_to_studio` (a GLB asset), not a whole scene |
| A whole animated scene | Build it here, then `studio_blender_scene_to_studio` |
| A Blender-rendered still or film | `studio_blender_render` |

## The tx library

Agent code gets a tx object with general building blocks. Use them before writing geometry by hand; they already respect the 3D Studio limits and convert cleanly. A detail the library lacks (a lamp post, a bench, a sign) is modelled with bmesh and tx.material next to it. Full reference: [tx library](references/tx-library.md).

- Basics: tx.reset, tx.timeline, tx.collection, tx.material, tx.empty, tx.loft, tx.blob, tx.box
- People: tx.person, tx.animate, tx.walk, the pose names in TX_POSES
- Places: tx.ground with tx.height, tx.tree, tx.bush, tx.rock, tx.scatter
- Towns: tx.building, tx.road, tx.lane, tx.vehicle, tx.drive
- Light and camera: tx.lights, tx.light, tx.world, tx.camera, tx.focus, tx.orbit, tx.follow, tx.dolly, tx.cuts
- Blender assets: tx.assets, tx.asset, tx.node_group, tx.set_inputs, tx.hair (Essentials node groups: procedural hair, scatter, array, smoothing, dynamics)
- Checks: tx.budget, tx.progress

## Work in this order

1. Break the request down before writing code: place, set and props, cast (who, how they look), action beats with frame numbers, light and time of day, shots and cuts, length (at most 512 frames). Say the plan in a line or two in the user's language.
2. Build in small labelled steps, one meaningful change per `studio_blender_run_python` call: ground and nature, then each person, then motion, then light, then cameras. A failed step can be undone with `studio_blender_undo`.
3. Look after each visible step: `studio_blender_capture` at the frames that matter (first frame, each beat, the last frame) from the scene camera. Check the scale of people against trees and doors, feet on the ground, faces toward each other when they talk, cameras outside walls and vehicles, vehicles that never drive through each other, nothing cut by the frame, and that the light reads. A world volume (fog) makes the quick EEVEE capture much darker than 3D Studio shows it: keep the fog and judge it in 3D Studio after the conversion instead of removing it.
4. End the build with print(tx.budget()). fits must be true: at most 512 objects, no mesh over 20000 vertices or faces, at most 512 frames. Still strand hair on an unrigged emitter converts to a hair curve component, every strand Blender draws (children included, up to 500000 per system and 1000000 per scene), drawn in 3D Studio as camera-facing ribbons. Hair curves (tx.hair, Blender's procedural hair assets) convert the same way as they stand at the current frame. Hair with dynamics or on a skinned mesh converts to thin tubes, each mesh of at most 19000 vertices; only the 512-object limit and hair dynamics (about 4000 strands, baked frame by frame into morph shapes) thin them. Strands come in the display amounts, so set the children's display Amount and the system's Viewport Display percentage to the density you want. Read baked_simulations: soft body, dynamic paint, ocean, explode and animated deformers (wave, displace, hooks, lattice, Geometry Nodes) are baked frame by frame into morph shapes when the vertex count stays the same; a mesh whose vertex count changes (a fluid domain with a cache baked in desktop Blender, Geometry Nodes that grow geometry) plays as a flipbook of one mesh per sampled frame. Fluid simulations cannot be baked in this Blender module. Keep such meshes small (a few thousand vertices) so the bake stays fine-grained. Read blocked_cameras: each lists a camera whose view of its target is covered (a tree, a wall) and the frames; move or re-aim it before converting.
5. `studio_read` for the project and workspace binding, then `studio_blender_scene_to_studio`. Replace the scene document you made before (document_id) instead of adding a second one for the same scene. Read skipped: every skipped object is a fix to make in Blender, not something to leave.
6. Check the 3D Studio scene before the video: `studio_render` the first frame and the frame after each cut, and compare them with your Blender captures. An object in another place, a missing texture or a different light is a fix to make in Blender and convert again (same document_id); a hand edit in 3D Studio is lost at the next conversion.
7. Render in 3D Studio with `studio_video_start`, wait with `studio_video_get`, deliver with `studio_video_deliver`, and look at frames of the actual video before saying it is done. For the delivered video pass render_mode final_path_traced (samples about 32 to 64): the default raster lane has no bounce light, so shadows come out paler and greyer than in Blender, while the path-traced lane draws them as Blender does and still renders fog, bloom, particles, depth of field and motion blur. It costs seconds per frame, so check the scene with raster stills first and use the path-traced lane for the final video; when the user asks for a fast draft, stay in raster and say the shadows will be lighter.

## Rules that keep scenes convertible

- Set dressing: scatter with tx.scatter, which merges copies into a few meshes. Collection and Geometry Nodes instances also convert (merged into meshes at the first frame), but they do not move.
- Characters: tx.person (an FK hierarchy of empties and meshes) or an armature with a mesh bound through vertex groups (automatic weights); a skin uses at most 63 deforming bones and becomes a 3D Studio skinned mesh with its pose keyed every frame.
- Emitter particle systems become 3D Studio particle emitters (at most 5000 live particles in a scene); cloth becomes 3D Studio cloth, colliding with COLLISION objects that are plain cubes, spheres or cylinders, a skinned body, or a flat floor. Cloth or other moving modifiers on a skinned mesh (a cape weighted to the body), and cloth that other modifiers also move, are baked from Blender as shapes on top of the skin instead.
- Every object counts against 512. A tx.person is about 50 objects, so a scene holds about eight people next to its set. Merge static set dressing (tx.scatter with one prototype) when the count grows.
- Keep meshes small: a tree is about 600 to 1500 vertices, the ground at most 135 x 135 cells.
- Materials: Principled BSDF colour, roughness, metallic, emission and alpha, and Image Texture nodes wired into Base Color, Roughness, Metallic, Emission Color or a Normal Map (directly or through Separate Color, with a Mapping node for tiling) become 3D Studio maps. Procedural textures, ramps, Bump and Mix nodes, and a procedural Alpha, are baked to images on the object's UV map during the conversion; a mesh without a UV map is unwrapped for the bake automatically, but your own UV map gives cleaner seams. Instanced copies are baked on the object they copy; a particle takes the mean colour of its procedural texture.
- Shape keys become morph targets with their values keyed; keep modifiers that add vertices (subdivision, mirror, array) off a mesh with shape keys, or apply them first.
- Light power converts in physical units: a SUN's W/m² is lux (3 to 5 is daylight), point and spot watts become W/4π candela, area watts W/(π·area). Aim spots and suns with a Track To constraint on the object they light; it follows that object in 3D Studio.
- To make an object appear or vanish, key hide_render (or hide_viewport); it becomes a visibility key, not a scale trick.
- Cameras need a look-at target (tx.camera look_at); cuts are timeline markers bound to cameras (tx.cuts).
