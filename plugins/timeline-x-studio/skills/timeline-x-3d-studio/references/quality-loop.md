# Look, critique, fix: the 3D Studio quality loop

Read this before showing the first still of a scene that must look finished,
and apply it to every hero object and every shot. A scene the agent has not
looked at from several angles is not done, however correct its data is.

## The loop (at least three rounds)

1. **Render, do not imagine.** Capture the shot with `studio_render` and
   preview true, and look at the returned image.
2. **Turn the hero around it.** Render the main object with turntable
   (angles front, three_quarter, side, back, top). A model that only works
   from the camera's side breaks the first time the camera moves; the back
   and top show missing faces, floating parts and flat fill.
   For an animal or character drawn by a code layer, give turntable the
   layer as object_id and the name the program gave that object (its
   .name) as part, so only that one is framed.
3. **Judge the post separately.** Render the same frame again with nopost
   true. If the plain frame is weak, fix light and material first; bloom and
   grade cannot rescue it. If post hides detail (crushed shadows, everything
   glowing), lower it.
4. **Write the critique as a short list** before editing, worst first:
   silhouette, proportion and scale, light direction and contrast, material
   response, depth layers, motion. Name the object and the change for each
   line ("lamp glass reads as plastic: transmission 1, roughness 0.05").
5. **Fix only that list,** render the same views again and compare with the
   previous round. Stop after three rounds only if nothing on the list is
   left; otherwise keep going.

Show the user a frame only after a round whose list was empty or only cosmetic.

## Tactics that most often lift a frame

- **Camera.** A longer lens (fov 20–35) and a low or high eye line read as
  photographed; fov 50+ at eye height reads as a game viewport. Give every
  shot one subject and something soft in front of it.
- **Light.** One strong motivated key, low ambient (0.1–0.5), a rim or
  backlight separating the subject, and shadows on. Even, shadowless light is
  the most common reason a render looks fake.
- **Material.** Vary roughness on every lit surface; use transmission and
  clearcoat for glass, liquid and lacquer; never pure white (above #f0f0f0) or
  pure black (below #0a0a0a) albedo.
- **Air.** Thin fog in the sky's colour gives distance; volumetric light
  shafts need a shadowed directional or spot light.
- **Water and glow.** Calm water needs an environment to reflect; emissive
  parts need bloom with a high threshold so only they glow.
- **Post order.** Tone mapping (agx or aces), then bloom, then saturation;
  film grain and vignette belong on the Timeline after delivery.
- **Motion.** Nothing in a living scene stands perfectly still: give foliage,
  water, smoke, cloth or a breathing character a small continuous movement,
  and ease every camera move in and out.

## Determinism

Every frame is a pure function of the scene and the frame number: renders,
video jobs and seeks backwards all give the same picture. Randomness comes
only from seeds stored in the scene, so a turntable round and a later video
show the same model.
