# Character motion and interactions

## A character the person brought

When somebody asks for motion of their own model (Library GLB, FBX, VRM), move that
model. Do not put a person of the human program in its place.
1. Find it with `studio_asset_list` and read `studio_character_inspect`: joints, clips
   and body. body says which bone is which part; null means its bones are not those of
   a person by name, so use its own clips or joint keys.
2. Joints but no fitting clip: call `studio_asset_rig` with skeleton kind existing and
   motions, e.g. ["Idle","Walk","Run"] or ["Squat","PushUp"]. No joints: skeleton kind
   humanoid, which brings Idle, Walk, Run, Wave, Cheer, Point, Sit, Crouch and Jump; name
   exercises in motions. Never map another character's run by hand with retarget: rest
   poses differ and the arms stand out.
3. Place the returned asset_key and play the clip as a looping strip, in place. To cover
   ground give set_character the returned locomotion and walk it there.
4. For a move that is not ready, turn parts in a code layer over ctx.asset:
   userData.asset.pose = { 'body:left_hip': [95, 5, 0], 'body:left_knee': [100, 0, 0] }.
   Numbers are [bend, out, turn] in degrees against the part above, from standing with
   hanging arms; bend always folds the way a body folds. Lower the group yourself and keep
   planted feet with ik. For keys use animate_gesture with the axis body gives.
   For exact form take the motion from a video (Motion from video).
5. legs_cropped means the scan ends above the feet: say so, frame it from the waist up, or
   ask for a full-body model. upper_arm_fused means a raised arm tears: keep arms still. motion_reach names a limb that is too short; look at it.
6. Check with `studio_motion_check` and a render from the side.

## Imported presenter scans

For a static humanoid, try a dry run of `studio_asset_rig` with skeleton kind humanoid.
Request speech in detect for mouth, brow and blink controls. Add fingers for approximate
three-joint digits and upper_body for a cropped torso without walking clips. Check the
estimated elbows and hands, the affected vertices, stress findings and the neutral and
peak render before replacing a placed asset. Bone counts describe dominant influences.
Use weight_edits to correct leakage. Fused hands need small angles. Keep the original
when changing the skeleton. On an already skinned model use existing with mouth and eyes.

Translate the requested motion to observed joints. For a nod use the head pitch, for a
wave the wrist, for a finger curl the three digit joints. Use `studio_character_edit`
with animate_gesture, node, object_id, axis, degrees, cycles, start_frame and end_frame
(inclusive). Check local axes first. Use at least four frames per cycle. Batch the
joints in one edit. The keys return to the underlying pose and protect interior keys.
Check for IK overriding FK and render the extremes.

For `studio_dialogue_sync` on a model or an object mouth, pass phonemes only when a
timed transcription exists. Use disjoint, sorted intervals relative to the audio start
with phone, start_frame and exclusive end_frame. Omit method. Never invent alignment.
Report the method actually used. Check closures and the vowel peak against the recording.

## Pauses, walking and looking (ADR 0165)

When the engine contract reports scene_retiming and acting_commands, stage blocking and
timing with `studio_scene_edit` instead of computing keys yourself:
- set_length {duration_frames} makes the scene longer or shorter (seconds x fps): what
  lies past a shorter end goes, a longer one keeps all it has, and the cameras of code
  layers are made anew. Read the notes of the answer: they name cameras or
  cuts that stayed as they were. It is the way to "make it 30 seconds" and to make room for
  a line that line_clipped names; a model or an object mouth then needs its line sent again.
- insert_time {at_frame, frames} opens a pause: every keyed channel (transforms, layers,
  camera paths, joint, face and IK keys) holds its value at at_frame, later keys, cuts,
  clip strips, visemes, attachments, grasps, dialogue lines and component start/stop
  frames move later, and the scene grows. Use it to make room for a line spoken in the
  middle of a scene of native objects. Everything made by a code layer goes on through the
  pause while its cameras and cuts wait, so there put the pause into the program. Strips
  spanning the pause keep looping, so place pauses while characters stand; spline motions
  and physics replays do not freeze.
- walk_to {object_id, to [x, z], start_frame, speed m/s, turn_frames} turns the actor in
  place and walks it there in a straight line (avoid true: round obstacles on the navmesh),
  replacing keys inside that window. A
  locomotion character takes its gait from the distance; set its controller face_motion
  false so authored turns hold while it stands.
- face_to {object_id, target {object_id} or {point}, frame, turn_frames} turns in place.
- look_at {object_id, head_node, target, start_frame, end_frame, blend_frames, eye_height}
  turns the head joint (node from `studio_character_inspect`) toward the target and back.
These compile to ordinary keys in the actor, so preview, PNG and video match; walk_to
has no path finding or obstacle avoidance.

## Walking around things (navigation_mesh)

When the engine contract reports navigation_mesh, move characters across a set with
`studio_navigation_compile` instead of straight walk_to legs or hand-placed waypoints.
Give each walker {object_id, to [x, z], start_frame} and speed (m/s, default 1.4) or
end_frame. The scene is baked at the earliest start_frame: floors, terrain, meshes,
primitives and static models are walkable where they face up, and anything taller than
agent step_height blocks, so characters go round tables and walls and climb stairs,
ramps and terrain up to max_slope_degrees. Read sizes first and set agent radius and
height from the character. Code layers are not baked (warning
code_layer_not_in_navmesh): people walk straight through furniture a program built, so
put plain native boxes of the same size inside it, or walk code people in the program. Mark decor that should not count with `studio_scene_edit`
update_object navigation ignore, and a low object that must not be stepped over with
navigation obstacle. Each walker reports compiled or failed with a reason (no_path,
start_off_mesh, goal_off_mesh, insufficient_time, track_exists); explain a failure
instead of falling back to a straight line. Put everyone who moves at the same time in
one call: with two or more walkers they are simulated together and pass each other
(avoidance crowd, the default); a walker that waits or has arrived is steered round too.
Avoidance can delay a walker past its end_frame (requested_end_frame, warning
end_frame_shifted); give it more time or an earlier start. Objects listed in
moving_obstacles are treated as standing still. The result only returns edits: pass them to
`studio_scene_validate`, then `studio_scene_edit`, and check the walk in a render.
For door handles, seats and props keep using `studio_interactions_compile`: its approach
step walks the same navmesh (each approach reports planner navmesh, or grid when the scene
cannot be baked). For a single quick walk, a walk_to with avoid true also goes round things
and up steps; the app works out the corners when it applies the edit, so leave via out, and
an unreachable goal fails the edit. The `studio_scene_inspect` route section plans on the
navmesh too (planner navmesh-recast-v1).

## A living face (face_life)

A character that only moves its mouth reads as a puppet. face_life (a
`studio_scene_edit` acting command) keeps the face alive over a frame range:
- blink_targets (BlinkLeft and BlinkRight from `studio_character_inspect`) blink
  together every 2-5.5 s from the seed, plus one as the gaze shifts and one just
  before the actor starts a line; eye_objects do the same for the eye spheres of a
  primitive character.
- brow_target (BrowUp) lifts on the stressed words of the actor's own lines, so sync
  the dialogue first.
- gaze turns the head: speakers looks at whoever is talking, or give an object or
  point (the camera) to hold.
- eye_nodes (eye joints) take small seeded saccades.

`studio_dialogue_sync` already writes the blinks and brow lifts across the whole scene
for a model speaker with blink morphs (generated humanoids, or `studio_asset_rig` with
detect eyes) and reports face_life true. Add gaze and eye_nodes yourself with a
face_life edit; re-running face_life replaces only what it wrote in its range. Pass
face_life false to the sync only when the face must stay still on purpose.

Fill a pause with life rather than a frozen hold: an insert_time pause for a beat
still needs blinks, a gaze shift or a small head drift, and `studio_motion_check`
reports stillness where none of the body moves.

## A living body (idle_life, follow_through, look chains)

Generated humanoids already breathe, shift their weight and drift their head in
the Idle clip, and their walk rolls the hips and turns the chest against them.
A clip still repeats every cycle, so placing a generated humanoid with add_asset
already writes idle_life over the whole scene (its seed follows the object id, so
two figures never breathe in step); pass idle_life false on add_asset for a figure
that must stand dead still, such as a statue or a frozen-time shot. A scene made
longer afterwards gets no life past its old end: run idle_life over the new frames.
Layer it yourself over imported rigs and other rigs whose own idle is flat:
- idle_life {object_id, start_frame, end_frame, seed, amount, nodes {spine, chest,
  neck, head, arms}} adds seeded joint keys over the clip: a breath every 3-5 s
  whose depth changes, a weight shift every 4-8 s, a head that drifts and settles,
  arms that sway a little. Nothing repeats exactly. It replaces keys of those nodes
  inside its range, so run look_at or a face_life gaze after it when the head
  should turn in the same range, or leave head out.
- follow_through {object_id, start_frame, end_frame, nodes (a chain, parent
  first), stiffness, damping, amount} swings a tail, ears, a hair card or a strap
  behind the body as it starts, stops and turns, the swing travelling down the
  chain and settling. It reads the object's own root motion (track keys,
  walk_to), so author the move first and run it afterwards; it does not see a
  clip that plays in place.
- look_at with neck_node, chest_node and spine_node shares the turn down the body
  like a person looking round: the head leads and takes most, the chest and spine
  follow later and turn a little. Use it whenever a character looks far to the
  side.
- walk_to eases up to speed over the first half second and slows into the stop,
  so it takes that much longer than distance divided by speed.

Joint nodes come from `studio_character_inspect`. All of these compile to ordinary
joint or root keys, so preview, PNG and video match.

## Repeating motion (ADR 0177)

When the engine contract reports track_cycles, author one cycle of a walk, idle, bob,
swing or spin and let the engine repeat it; never write the same keys for every repeat:
- `studio_scene_edit` set_track takes cycle {start_frame, length_frames}. The keys from
  start_frame to start_frame + length_frames repeat every length_frames until the scene
  ends; keys before start_frame play once as a lead-in. The window needs at least two
  keys and no key may lie after it.
- Seam: without a key at start_frame + length_frames the last key eases into the next
  repeat's first key using the last key's curve, so keys 0, 10, 20, 30 with length 40
  loop smoothly. A key exactly at start_frame + length_frames ends each repeat on its
  own value and the next repeat starts from the first key: use it for full spins on an
  Euler track (0 to 360) or for a deliberate snap back.
- Each additive layer in set_track_layers may carry its own cycle, so a 20-frame body
  bob can ride on a 40-frame leg cycle, or on a base track that does not repeat.
- An omitted cycle keeps the stored one when keys are replaced; cycle null stops it.
  `studio_scene_inspect` section tracks reports the cycle of the track and its layers.
- A cycle only repeats, it does not travel: put the limbs on cycles and move the parent
  group with ordinary keys or walk_to. walk_to and face_to refuse a cycled track.
- insert_time before start_frame moves the cycle later with its keys; at or after
  start_frame the cycle keeps running through the pause, like a looping clip strip.

## Automatic hand grasp and physical release

When the engine contract reports automatic_hand_grasp, a character can hold a
prop without authored attachments. Inspect the rig first; fingers must be real
joints below the hand. With `studio_character_edit`: upsert_hand binds an arm IK
chain (no object_target) whose end joint is the hand, a hand-local palm
direction and fingers {joints proximal to distal, joint-local curl axis,
max_curl, tip in the last joint}. Then upsert_grasp {hand_id, object_id,
start_frame, end_frame, reach_frames, release}. The prop must be an unlocked
root object not attached during that interval; give radius when it is not a
box, sphere or cylinder. The engine reaches during reach_frames, turns the palm
to the prop, curls each finger until its tip touches, carries the prop with the
pose at the end of the reach, and releases at end_frame.
release "authored" returns the prop to its authored transform. release
"physics" needs physics mode dynamic on the prop: it stays where authored until
grabbed, and at end_frame flies with the hand's velocity in the live rigid-body
replay, so animate the arm through the release for a throw and keep it still
for a drop. A physics release must be the prop's only grasp.
Verify with viewport metrics: grasp_contacts[actor] gives phase, reach error and
per-finger curl and contact. A large reach error means the prop is out of the
arm's reach; contact false on every finger means the curl axis or tip is wrong
for this rig. Wrong palm or curl directions look like a hand bending backwards:
flip the axis rather than raising max_curl. Do not describe this as a physical
grip simulation: contact is geometric fingertip contact only.

## Interaction sequences

When the engine contract reports typed_interaction_sequences, prefer
`studio_interactions_compile` for approach, open, sit, pick up, drink and put
down. First author explicit affordances with `studio_scene_edit` update_object
affordances: handle {grip, stand, open.rotation} on the hinge object, seat
{seat, stand, facing}, pickup {grip} on the root prop, rest {position, rotation}
on the surface. Vectors are object-local and include the object's scale; an
empty list clears them. Never guess them: read the scene and place them from
observed sizes. Hand steps need one existing direct two-bone IK chain without
object_target and observed shoulder, carry and reach from
`studio_character_inspect`.
The compiler is read-only. Read steps[]: only "compiled" steps produced edits.
"failed" carries a fixed reason (out_of_reach: move the stand point or raise
reach only if the rig really reaches; no_path / stand_blocked: move the stand
point or the obstacle; insufficient_time: give the walk more frames;
track_exists: pass replace_tracks only when replacing is intended). With
on_failure "stop" later steps are "skipped". interrupt_frame cancels
unfinished steps, stops a walk where it is and leaves a held prop in the hand.
Apply the returned edits unchanged through `studio_scene_validate` then
`studio_scene_edit`, reread, and inspect arrival, contact, carry and release
frames; check hand_contacts and attached_props in viewport metrics.
dialogue_cues are text with audio "none". Never describe them as spoken or
audible; voice them with speech tools and `studio_dialogue_sync`. The planner follows the authored
root track and static primitives only, so verify a locomotion character against
its live capsule. Sitting needs a keyed (non-locomotion) actor.

## Squash, stretch and lean

Joints, joint keys and pose joints take scale [x,y,z] and shear [xy,xz,yz].
Object transforms take shear next to scale, in keys as well.

- Squash and stretch keeps the volume: with Y at 0.7, set X and Z near 1.2.
- A cartoon object that starts fast leans back first. Key shear xy from 0 to
  -0.3 in 4 frames, then to 0.15 and back to 0.
- To scale a joint above IK, use the same value on all three axes. An uneven
  squash needs a figure without IK, planted feet or rig constraints below it.
- Shear is refused on cameras, lights, physics and walking characters. Put it on a
  separate visible object.

## Rig constraints

`studio_character_edit` solves these on every frame, so prefer them to a key on
each joint. Read joint indices with `studio_character_inspect` first.

- A foot or hand that must keep its direction: add rotation [0,0,0] to its IK chain.
- An arm that must reach a little farther: stretch 1.1 to 1.3. An elbow that
  snaps as the arm straightens: soft 0.05 to 0.15.
- A spine, tail, neck, rope or tentacle: upsert_constraint with kind chain,
  root, end and a keyed target. Set joint limits first, or it can fold.
- A character that watches something that moves: kind aim on the head with
  joints 2 or 3, max_angle 70 to 90 and object_target.
- A forearm that follows the roll of the wrist: kind copy, mode twist, weight 0.5.

Rules run in list order. Put the spine chain before the head aim. Fade a rule in
and out with weight keys, not with a sudden start.

## Timed prop attachment and hand reach

Read the current engine contract and observed scene/rig metadata. Use
`studio_scene_edit` update_object attachments for an unlocked root prop: explicit
id, target_id, optional observed target_node, start_frame, exclusive end_frame and
target-local offset position/XYZ rotation. Empty attachments clears bindings.
Preserve unmentioned fields; validate with `studio_scene_validate` before apply.
The prop keeps authored scale; outside the interval normal authored tracks resume.
It cannot also be a physics collider/body, terrain/scatter or a character model.
Bone targets require a registered skinned asset and actual loaded bone indices.

For imported direct two-bone hand chains, `studio_character_edit` set_character
accepts optional IK object_target {object_id,start_frame,end_frame}. Target/key
vectors become object-local grip points; pole stays character-local. Preserve all
other character channels. Arm reach respects weights, lengths and joint limits;
it does not infer wrist orientation, fingers or a grasp. Read hand_contacts.error
in viewport metrics when checking reach. Object-target IK is inactive outside its
interval. A root-carried prop can drive the arm; a prop following that same arm
would create a dependency cycle and is rejected. Choose one direction explicitly.

Verify entry, pickup, mid-action and release frames in forward/backward seek,
undo/redo, save/reopen, PNG and video. Detachment resumes authored motion; it does
not release a dynamic body or generate an impulse. Do not present these bindings
as autonomous approach/pickup/drink/place activity planning.

## Jumps, shoves, knockback and crushing

When the engine contract reports character_jump and character_reactions, extend
the same locomotion value through `studio_character_edit` set_character. jumps is
a list of {frame,height} with increasing frames; a jump launches only a grounded
character and authored X/Z travel continues in the air, so place the jump a few
frames before the obstacle and check the apex against its height. jump_clip is an
observed one-shot clip. reactions {push,knockback,recovery,crush} is opt-in:
without it moving platforms do not clear the capsule and dynamic bodies never
displace it. Bodies must already be in controller.collider_ids. crush "flatten"
permanently stops and flattens the character; "event" only reports.

shoves is a list of {frame,from,how} with increasing frames, for a character that
is pushed, hit or bumped. from is its own side the shove comes from (front,
front-left, left, back-left, behind, back-right, right, front-right); how is how it
ends: sway (keeps standing), step (one or two catching steps; three for some who
walk and most who run), stagger (several, arms out) or fall (goes down limp, the way
it was pushed, and stays there). On open ground the word always comes true.
Afterwards the character stands or walks on from where it came to, so give its path
about a metre and two seconds of room; after a fall its path no longer moves it.
reactions.stagger makes the knock of a dynamic body do the same, as hard as the body
hits, instead of sliding the character; a very hard one (60 kg at 12 m/s, 300 kg at
8 m/s) brings it down. Real steps need the two foot chains in feet; without an idle
clip the feet stay where they stood. For two characters, time the shove to the frame the one's hand
arrives and turn from by which side of the other it comes from. Do not add ragdoll
to such a character: a fall goes limp by itself.
Read viewport metrics after seeking: locomotion_events lists jump, jump_missed,
fall, land, pushed, crushed, knockback, stagger, recovered and knocked_down up to
the displayed frame, and
character_poses carries state, air_time and air_weight. A jump_missed event means
the character was not grounded at that frame; move the jump rather than raising
its height. Events are derived by replay and are not stored in the scene. Nobody
gets up again after a fall; there is no vertical knockback or automatic platform
avoidance. A staggering character passes its speed on only to one with shoves or
reactions.stagger of its own; any other just stops it.

## Live character gait and planted feet

Use the existing `studio_character_edit` set_character operation with optional
locomotion after inspecting the actual registered skinned asset and clip names.
Preserve other channels. Required root_node is the observed skeleton root;
walk owns an imported clip and metres per full cycle. Optional idle/run select
observed clips; run adds stride and speed threshold: it walks below 0.8 of it, runs
above 1.2, and in between plays both in step. Walk and run must each be one full
cycle that starts as the left foot lands in front. Do not invent a rig or gait
clip for a primitive character. Clear legacy model.clip/strips and retarget first;
locomotion is exclusive with them. The model must be an upright, unit-scale scene
root. Root X/Z track deltas request travel; after frame zero gravity controls Y.
Start the capsule clear of obstacles. Its height/radius/offset, step height/width,
maximum slope, snap distance and gravity are explicit metre/second settings.
controller.collider_ids accepts fixed or constant-scale keyed root primitives,
explicit dynamic primitives, and fixed unrotated unit-scale terrain. Imported
mesh colliders and active vegetation proxies are unavailable here. collide_characters enables conservative
capsule contacts with other enabled characters; face_motion turns +Z forward.

Optional feet maps observed left/right root/mid/end direct bone chains (plus
feet.extra for further legs, each with the stride phase 0-1 at which it plants) and
model-local bend poles, plus world-metre sole_height/max_correction and weight.
They must lie below root_node and may not overlap manual IK. Grounded stance
anchors, limited pelvis lowering and swing-foot clearance use the same collision
surfaces; unreachable targets retain rig/limit constraints. Verify both feet and
stair/slope transitions, actual bone motion, stop/turn and backward seeks.
The disposable shared renderer solves at fixed 60 Hz, reads bounded immutable
pose replay on backward seek and samples gait by collision-adjusted travel.
Limits are 32 characters, 15 distinct collider-selection/character-collision
profiles (shared across characters), 32 dynamic bodies, 64 collision body IDs, 18,000 steps
and a combined 64 MiB pose cache. These ceilings are not a frame-rate guarantee.
Use `studio_scene_edit` update_object physics to select fixed, kinematic or
dynamic body mode; physics:null clears the explicit configuration. A primitive
selected in collider_ids still participates as a fixed/keyed controller proxy. Kinematic bodies use constant-scale
transform keys and carry standing characters, including platform-relative foot
anchors. Dynamic solid primitives use mass, friction, restitution, gravity,
damping and initial linear/angular velocities; they cannot also have transform
tracks. Add a body to the character collision list to enable pushing. Physics
also runs without characters. Check platform ascent/rotation, prop contacts and
arbitrary backward seeks. Cloth pinned to bones, sewn garments, soft bodies, mesh colliders and
crushing/knockback character responses are not implemented. Require engine contract agreement, persisted actor reread and real
PNG/video frame comparisons; tool visibility alone does not prove installation.

## Motion from video (ADR 0300)

To make rigged characters perform what people do in a Library video (up to four
people per capture, each from one continuous shot):

1. Call `studio_motion_capture_media`. It lists the capturable videos and the
   model pack state. If the pack is not installed, stop and ask the user to
   press Download in Settings → Models (it installs the runtime, the weights
   and the SMPL-X body model in one step); capture runs only on Apple Silicon.
2. Call `studio_motion_capture_start` with the media_id and a range of at most
   60 s (source_in_s/source_out_s). Keep camera static unless the shot pans or
   is hand-held. When several people are visible, first start a job with
   find_people true on the same media and range; once completed it lists people
   (largest first) with a frame and a pixel box each. Pass the chosen ones as
   people [{frame, box}] (at most four) to the capture job; the tracking is
   reused. A single pick can also go in person. A capture with a film cut inside
   its range is not valid. For a film scene with cuts (up to 300 s), start a job
   with find_shots true on the media and range: it needs no model pack and lists
   shots [{index, source_in_s, source_out_s, capturable}] split at the cuts
   (shots under 0.8 s are not capturable, takes over 60 s come in parts). Then
   start again with shots [{source_in_s, source_out_s}] of the chosen shots (or
   split_shots true with the range, to detect and capture in one call) and
   max_people per shot. That queues one capture job per shot (at most 24),
   returned as {batch_id, jobs, skipped}; each job has batch {id, index, count,
   shot_index} and its own people, assets (named ... shot N) and camera. A shot
   with nobody in it fails on its own; the rest go on.
   foot_lock is on by default: it removes the slow floating or sinking of the
   whole body and pins planted feet, and the job's correction field reports the
   stances found and the ankle slide before and after. The asset keeps the
   uncorrected motion as clip capture_raw.
3. Poll `studio_motion_capture_get` (or `studio_motion_capture_list`) until the
   job is completed and has asset_keys (one motion asset per person, in pick
   order); a failed job reports its error. Use
   `studio_motion_capture_cancel` to stop a wrong range.
4. Read the sources again with `studio_read`, then call `studio_motion_apply`
   with the document, the rigged character object and the asset_key, and an
   optional start_frame. It adds a hidden source object that plays the capture
   and retargets it onto the character by humanoid bone names; the character's
   own clip is replaced. Remove locomotion clips first, they are refused. Read
   mapped_bones and unmapped in the result: a rig with fewer than ten matched
   bones is refused. For several people, apply each asset to its own character
   and keep those characters at one shared transform: root travel then puts
   each where its person stood. Pass camera_id (a scene camera without
   transform keys) on one of the applies to replay the filmed camera; spacing
   and depth between people are approximate.
   People made in code perform it too: give their layer as object_id, and
   person with the name they have for lines when several people are in it (see
   code layers). Nothing is added to the scene; the motion is kept with the
   layer. They stand until start_frame, perform it with their own build and
   stand again where it ended; another capture later goes on from there, one
   at the same time takes its place. People captured together keep their
   places when they are in one layer or in layers at one transform (place
   captured, the default for them); place here starts one of them where they
   stand. remove true takes the motions of a person off again. A
   motion_not_performed warning means nobody in the program performs it: the
   layer holds an older human program (place the current one) or the program
   does not hand its people ctx.
5. Check the take with `studio_motion_check` and inspect `studio_render` frames
   at the start, middle and end; for people made in code use
   `studio_scene_review` and frames. Fingers are captured only when the pack's
   finger model is installed and move only on rigs with finger bones; the face
   is captured by itself (Face from video), and feet can still slide a little on a character whose
   proportions differ from the captured person.
6. If feet still slide, pin at the wrong moment or float, read the motion with
   `studio_motion_inspect` (contacts are the stance intervals per foot in
   inclusive clip frames; characters lists who it drives). Read the sources
   again, then call `studio_motion_correct` with the edited contacts (or none
   for automatic stances) and update_characters true. It writes a new
   "(corrected)" motion asset from the raw clip, keeps the original, and
   re-applies it at the same start frame; compare slide_before and slide_after,
   then verify again as in step 5.

## Face from video (ADR 0565)

People made in code (the human program and people of kit.js) wear what a face
does in a video: expression, each lid, lips, tongue, gaze and the turn of the
head. Models with a skeleton file cannot.

1. Call `studio_motion_capture_start` with face true, the media_id and a range
   of at most 60 s in one shot. It needs no model pack and works on macOS and
   Windows. It takes the largest face; to pick another, pass person with frame
   0 and the box of that face in the first frame of the range. Use only videos
   of people who agreed to it.
2. Poll `studio_motion_capture_get` until the job (kind face) is completed.
   face_seen is the share of frames the face was seen in. A range without a
   face, or with the face hidden or turned away for most of it, is refused:
   choose another range.
3. Read the sources again and call `studio_motion_apply` with the layer as
   object_id, the asset_key, start_frame, and person as for motions. To move
   body and face together, capture both from the same range and apply both at
   the same start_frame; the head then follows the body. remove true with the
   asset_key takes only the face off.
4. While the face is worn, expression, blinking and talking rest, and it goes
   over into their own face at both ends. The person keeps their own look. A
   motion_not_performed warning means the layer holds an older human program.
   Check close frames where the video winks, smiles and presses the lips.

## Measuring a take (ADR 0270)

Before a video render or a paid generation from a Studio take, run
`studio_motion_check` on the characters over the moving range (step 2 for long
shots). It poses frames like a capture and returns foot_slide, floating,
ground_sink, off_balance, airborne (info) and penetration findings with frame
ranges, peak values and fix hints. Fix the worst error, reread the source hash
and check again until the take passes or the remaining findings are intended (a
jump, a hand meant to sink into a cushion). Name a code layer to check its
people one by one (at most four in a call; left_out names the others) or one of
them as `<layer>_body_0`; the stage and walls of the same layer count as ground
and obstacles. A character whose bones carry
no foot, ankle or toe names is reported as not checked; confirm it in rendered
frames instead.

When the skeleton has a head and hands, the same check also reads how alive
the take is: stillness (warning: head, hands, hips and feet all under 2 cm/s
for 1.5 s or more, a frozen figure), exact_repeat (info: a gesture or walk
cycle that comes back to the same pose within 4 mm) and jolt (warning: a part
that pops out and straight back within one sample, judged at step 1-2). These
never fail the take; summary.liveliness gives the mean body speed and the
share of still samples. Treat them as part of the repair round, not as
faults: a held pause or a long idle that reports stillness gets idle_life (and
face_life) over it rather than a longer hold; exact_repeat on a looped gesture
or idle gets idle_life over the range so no two cycles match; a jolt is a key
that jumps, so smooth or remove that key. Check again and keep a stillness only
when the shot is about it.

At step 1-2 the check also reads flow (ADR 0478): hitch (warning: hips, head or
a hand changes velocity abruptly within one sample without reversing, usually a
clip switch or key that does not carry the speed through), linear_path (info: a
hand stroke of 20 cm or more drawn in a straight line relative to the hips,
usually a lerped IK target) and arm_only (info: a fast hand stroke while the
hips and head stay put, so the body does not lead the action). Blend or ease at
a hitch, add a middle key that lifts the hand off the line, and start the hips
and chest a few frames before a strike. These never fail the take either.

On a human skeleton with the usual bone names (people from the library, Mixamo,
Unreal, VRM, generated and captured bodies) the check also reads what a body
cannot do (ADR 0607). These are warnings, so a take can pass with them: read the
list, not only whether it passed, and look at a frame of each range.

- joint_limit: a knee that bends backwards or a foot that points the wrong way,
  a hand bent past the wrist, a head turned past the neck, a knee or elbow folded
  into itself. In a pose set by hand this is nearly always a wrong sign or axis:
  put it right before anything else.
- forearm_twist: with the elbow bent, the thumb side of the hand points away from
  the upper arm. Turn the hand back, or turn the arm at the shoulder. It needs
  finger bones and says nothing about a nearly straight arm.
- joint_snap (step 1-2): a knee or elbow that snaps straight and stops dead, or
  opens faster than any kick or throw. Mostly an IK target out of reach.
- wrong_fall: a jump of 0.25 s or more whose centre of mass does not fall at about
  9.8 m/s2. Meant in slow motion, in water, on a wire, or when somebody or
  something carries the body; otherwise space the hip heights as a parabola.
- loop_jump (step 1-2): the body leaps back into the pose its cycle began with.
  Sample more than one cycle to see it.

Pass framing true to read the shot through the camera a capture of each frame
uses, at the output size (default the Project canvas): head_out_of_frame
(warning: hips in frame but the head past the top or a side edge or behind the
lens), off_screen and small_in_frame (info, under 6% of the frame height);
summary.framing gives in_frame_share and mean_height_share. Check framing before
a video render, especially after changing a camera path or a walk route.
