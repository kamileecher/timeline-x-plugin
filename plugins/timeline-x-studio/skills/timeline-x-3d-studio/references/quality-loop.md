# Look, critique, fix: the 3D Studio quality loop

Read this before showing the first still of a scene that must look finished,
and apply it to each shot. Start with the key pose using `studio_scene_review`
with views ["shot"] and closeups 0. Include the pinned Library reference if provided.
Inspect the actual image and creative_review when returned. A profile gives a maximum,
never a quota. Stop at the first clean review per shot. Check motion separately.
Never create Library images for diagnostics. Review the returned images yourself. Never invoke a second model or ask for a download.
If the image is unavailable or the budget expires, report what remains unverified. Never repeat paid generation.

## Measured shot trials

Read composition_review on the actual shot. The nine contrast_grid entries
run left to right, top to bottom. detail_cell is a zero-based detail maximum,
not a subject label. Compare sharpness only at the same size and framing.
Noise and text can raise it. Inspect the image before changing focus.
For explicit exposure correction, use studio_qa_apply with project_id,
expected_workspace_binding, document_id, expected_source_hash and
exposure_search: {frames:[0,12],values:[0.8,1.2],target_p95:0.7,apply:false}.
Optionally add object_id at the top level to meter visible samples from the
posed object. Inspect composition_review.subject for edge_hits and share at
the first, middle and last frames and around camera cuts. The 40 × 40 grid
can miss thin details. Lighting requires at least 16 visible samples. Full-frame
clipping checks remain active. Check captions and transparency in the image.
Choose the target for the shot. Supply 1–3 increasing frames and 1–3 absolute
exposures. The sheet shows the selected trial at the first frame. Check the
other samples and the lighting intent. With apply:true the same search writes
only an improving exposure through scene history. Use a fresh source hash.
This changes the scene-wide exposure. Do not mix this mode with reference QA.

## The loop

1. **Inspect the shot.** Read the returned warnings and exposure. The median is the
   brightness as displayed (0–1). A lit daytime or studio frame usually has a
   median of 0.25–0.6, a p95 above 0.6 and almost nothing clipped; a night
   frame is darker but still needs a p95 above 0.3 for its subject. Compare
   the numbers between rounds instead of guessing whether it got brighter.
2. **Check contact.** Use additional views only to diagnose a problem. Read the findings first: each names a thing that hangs above, sits
   inside or passes through something, how far, how many pixels that is in the
   shot, and the fix. Put every fault right, worst first; set holds the position
   to type in. A look may be meant: a balloon, a post set in the ground, a porch
   built into its house. Its fix says when it is right. Decide it from the close
   look, and pass its id in accept when it is, so it stays quiet. A scattered set has one cause: the rule that gives each its
   height. Put the lowest point of each, after its own size and turn, on the
   surface that is drawn under it, and change that rule, not one rock. When
   a table stands at the wrong height, its fix says what on it is right
   then: move only what a finding names. Then call it again until no fault
   is left. checked says what was left alone, sampled or not judged; when it
   counts crossings between lone meshes, give each object its own named
   Group. Then look at the sheet: the shot, the other sides, a view at ankle
   height and close looks at the findings, for missing faces, wrong scale,
   flat fill and parts that only work from the camera's side. What stands in
   front of a side view is left out as a whole, a wall, a tree or a chair;
   sheet names it, and it is not a mistake.
3. **Turn the hero around.** Give `studio_scene_review` the main object as
   object_id (and as part the name the program gave it, its .name, for an
   animal or a character drawn by a code layer), and every view turns around
   that one thing. Inspect a single side with the views option when needed.
4. **Hold it against the reference** when the scene follows a picture or a
   video. Pass its media id as reference: a whole frame gives the difference in
   brightness, colour and warmth, the main colours of both and the zones that
   differ most; a single object also gives its outline (missing, extra, width
   to height) from the angle that fits best, which a front and a back can
   share. An outline needs a cut-out or a plain backdrop, so cut a photo out
   first with `remove_image_background`. Take the numbers as directions for
   the next round, look at the comparison picture yourself, and never call the
   result a match because a number is small.
5. **Check finishing effects.** If the frame is weak, fix light and material first; bloom and
   grade cannot rescue it. If post hides detail (crushed shadows, everything
   glowing), lower it.
6. **Write the critique as a short list** before editing, worst first:
   silhouette, proportion and scale, light direction and contrast, material
   response, depth layers, motion. Name the object and the change for each
   line ("lamp glass reads as plastic: transmission 1, roughness 0.05").
7. **Fix only that list,** review the corrected shot and compare with the
   previous sheet. Recheck each shot on the final source.

Show the user a frame only after a round whose list was empty or only cosmetic.

## Tactics that most often lift a frame

- **Camera.** A longer lens (fov 20–35) and a low or high eye line read as
  photographed; fov 50+ at eye height reads as a game viewport. Give every
  shot one subject and something soft in front of it, and every camera a body,
  lens and stop that suit the story.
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
