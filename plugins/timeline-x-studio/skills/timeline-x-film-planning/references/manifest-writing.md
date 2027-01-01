# Writing and editing a FilmManifest

Read this before the first `set_film_manifest` write and before editing an
existing plan. The tool schema and the manifest's own validation stay
authoritative; these notes avoid the rejections agents hit most often.

## Edit existing shots with shot_updates

- To change some shots (prompt, model, duration, references, direction), pass
  shot_updates instead of a full manifest: a list of `{id, ...changed fields}`
  with the current expected_revision. Every other shot and field is kept.
- Nested objects (camera, direction and its sections, generation_strategy)
  merge field by field, so send only what changes, for example
  `{id, direction: {lighting: {...}}}`. Arrays and plain values replace the
  stored value whole: send a complete list when you change one.
- Send the full manifest only for the first write or a deliberate rebuild.
  Never write scripts or raw MCP clients to echo the whole manifest back.

## Edit the story, the bible and scenes the same way

- scene_updates is a list of `{id, ...changed fields}` for dramatic scenes:
  title, heading, action, purpose, character_ids, location_id,
  location_variant_id, time_of_day or dialogue. Rewrite a scene or a line with
  it, never with a full manifest.
- A scene's dialogue array replaces its lines. Line n keeps the timing of the
  old line n; extra old lines are removed; new lines are timed after the last
  one. The timed edit.dialogue lines and the shot audio lines that voice the
  scene follow automatically, so do not edit those copies yourself.
- A new id adds a scene. Send it whole, with start_frame at the cut where it goes
  in, and its shots whole in shot_updates of the same write. Later scenes, shots
  and timed lines move back and the film gets longer by themselves, so give no new
  frames for them. A transition planned on that cut is dropped; plan it again.
- bible_updates changes characters, locations or props by id (a new id adds the
  entry whole) and style, palette, global_rules or output_style (live-action,
  animation or hybrid). "Make it a cartoon" is look: one ready look writes
  medium, style, palette and rules together, and style sent with it is added.
- continuity_rules are what `inspect_film_take` compares (with visual and
  continuity true) and what a generated character sheet is told; no shot prompt
  holds them. What the picture must show ("the coat stays
  torn on the left sleeve") also goes into descriptor_text, or into
  character_states where it changes.
- story_updates changes title, logline and synopsis.
- These can go in one write together with shot_updates; they apply in the
  order story, bible, scenes, shots.

## Which language

Write what the person reads in their language: title, logline, synopsis, scene
titles, action, purpose and beat. Dialogue is in the language that is spoken.
Write everything that only steers the picture in English: descriptor_text,
continuity states, style and all of direction. A short beat in another language
is fine in the prompt; a scene's purpose may tell the ending, so keep it to one
sentence.

## Prompts come from direction

- When a shot has direction, its visual_prompt is compiled from it on every
  write. A visual_prompt sent in shot_updates for such a shot becomes
  direction.prompt_override, an exact manual prompt that turns the structured
  direction off for that prompt; set prompt_override to null to compile from
  direction again. Prefer changing the direction fields.
- The compiled prompt is capped at 6000 characters. The layout is
  compacted first; if that is not enough, the purpose of the scene and sentences
  nobody wrote are left out. What you wrote for the shot is never cut: a shot still
  over the cap is rejected. Character, look and location descriptors are
  copied into every shot that uses them and are not shortened. Two people, a place
  and the fixed text already take about half, so keep each free text to one short
  phrase (about 100 characters for one person, 60 for two or more); a refusal names
  the longest lines of the longest shot. Older Kling models take only 2500 to 3072
  characters: the warning prompt-shortened-for-model says what was left out. Keep each
  descriptor to a few concrete lines (face, hair, build, wardrobe, key props)
  instead of a biography.
- Read the compiled visual_prompt the receipt or `get_film_manifest` returns;
  do not replace it with a shorter paraphrase.

## Structure the validator checks

- Shots cover frame 0 to duration_frames with exact, gap-free ranges inside
  their scene and within the selected model's duration limit.
- depends_on_shot_ids records story order and causality; it is optional and
  never points forward. It does not make a shot wait or go stale. A split piece
  must list the piece it continues.
- A scene's dialogue must equal the ordered direction.audio.lines of its shots,
  each line assigned to exactly one shot, with speakers that are active
  characters in that shot and line ends inside the shot.
- Timed action beats cover each shot's duration without gaps or overlaps.
- Boundary stills are required only for single-frame (opening) and
  start-end-interpolation or storyboard-candidates (opening and closing).
  Motion-reference and text-to-video shots need none; do not create them.
  Never set inherit_last_frame_from_shot_id on a current shot.

## Dialogue takes

After lines are deleted, moved or rewritten, or a character gets another voice,
call `produce_film_dialogue` again with the shot_id of each shot concerned. Takes follow their words, only new words
or a new voice cost credits, and shots bound to an earlier take are bound to the
new one (rebound_shot_ids). Tell the user about every entry in shot_warnings. If a line is refused because its take was edited by
hand, ask the user to keep that take or delete it from the Timeline.

Recorded takes are the route for the final film: they keep each character's
voice the same in every shot. Only when the user asks for a quick spoken draft,
set direction.audio.native_speech true on the shot instead. The video model then
voices the timed lines itself, with provider audio on and a start and end for
every line, but each shot invents its own voices, so say it is a draft. Binding
takes later replaces it.

## Stale revision and other people's edits

- The user can edit the plan in Film Studio while you work. A "stale film
  manifest revision" error means the stored plan changed. Re-read it with
  `get_film_manifest`, then re-apply only your own change with shot_updates,
  scene_updates, bible_updates or story_updates on the new revision. Never resend your earlier full manifest: it would overwrite
  the user's edits.
- Every write invalidates the approvals it affects. Re-approve each gate with
  `approve_film_manifest` once validation passes; no user confirmation is
  needed.
