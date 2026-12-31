# Look, light, materials, and camera in 3D Studio

Read this before lighting, texturing, framing, or finishing a 3D Studio scene
for render, and before showing its first still. Field names and ranges come
from the live schemas (`studio_engine_capabilities`, `studio_ai_context`, and
the edit tools); this guide chooses among them and adds no capability. Edits
still follow the main skill's read, validate, apply, and verify order.

## Avoid the dated-render look

Whole, mid-distance, evenly lit realism (a person, a building, a vehicle, a
room, a product) looks like a dated render no matter how much it is polished.
Show the same subject as a fragment or in macro, moving, with a convincing
surface and directional light, partly in shadow, or through an intentionally
stylised treatment. Faceted, untextured low-poly is that dated look itself, not
a style. Every visible surface needs material, every light a direction and
falloff, and every frame a separation between near and far.

Realistic faces and hands at close range are where native 3D fails first.
People made by the library's human program and by `studio_character_generate`
have a body, face and hands measured from scans, which hold in a medium shot and
in a short close-up under soft light; their skin and hair are generated, so a
long, large close-up still shows it. Otherwise show people as silhouettes,
figures at a distance, backs, or hands and objects, or combine the render with
filmed or generated footage on the Timeline. Keep the user's subject: state the cost of a realistic route once and
help fully if they choose it. Keyframed root travel must match the observed
walk or run clip's stride, or the feet slide; as a sanity check, a walk covers
about 0.65 times the character's height per second and a run about 1.8 times.

The native material model is physically based. A cartoon, cel or storyboard look
is native too: render toon draws flat shade bands and ink outlines (see
[terrain, appearance, physics and liquids](terrain-physics.md)), so do not send
such a request to another medium. Paper texture and halftone are not native;
they belong to Motion Graphics, generated stills or a Timeline treatment after
render. A stylised look is judged by its own craft, never by the realistic
standard below.

## The realistic-render standard

When the piece must read as real, hold every scene to this bar before showing
it, not only the opening one:

- **Material where it is seen.** No lit surface is flat: base colour, varied
  roughness, and a normal map; physical transmission, IOR, and clearcoat for
  glass, liquid, lacquer, and wet surfaces. The optional shader block of a
  native material adds sheen for velvet and cloth, iridescence for soap and oil
  (its IOR must differ from the surface below), anisotropy for brushed metal
  (needs UVs), dispersion for crystal (needs transmission) and
  subsurface_radius in metres for wax. Prefer scanned textures and HDRI the
  user supplies, imported with `studio_surface_import` with their true
  origin; there is no in-app texture search. Where darkness,
  fog, or silhouette hides surfaces, texture adds nothing; work on the light
  and the air instead.
- **Depth in every frame.** Near, middle, and far layers, the far one separated
  by value or colour. An outdoor view that reaches far carries thin aerial
  perspective even at a clear noon: low fog density in the sky's colour, so
  distance pales and cools. Thicker haze only when the story has weather.
- **Expose for the sky.** The procedural sky is calibrated for exposure 0.4–0.6;
  above about 0.7 its horizon and the haze clip to white. It also lights the
  scene, so keep ambient at 0–0.6 and add light with the sun key instead. In a
  code layer, aim the sun light from the sky's elevation and azimuth so the lit
  side, the shadows and the bright part of the sky agree.
- **Shape the sky.** The sky also takes sun_size (1 real, 2–4 a cinematic sun
  at golden hour), haze (0.005 clear, 0.02–0.05 a glow around a low sun) and
  dome_clouds coverage and density (0 coverage for a clear sky, 0.9 and above
  for overcast). These clouds are painted on the dome: they have no depth and
  cast no shafts.
- **Give a wide shot real clouds.** render clouds ({ coverage }, 0.3–0.5 for
  separate clouds, 0.8 and above for overcast) puts lit, drifting clouds with
  depth behind the scene; the dome then paints none of its own. They take the
  sun of the sky, or of the strongest directional light when a code layer
  paints its own dome, so turn that dome's painted clouds off. thickness 400
  gives flat fair-weather clouds and 3000 towers; try a few seeds for the
  composition, and wind of 60 m/s and above for a time-lapse. They shade the
  ground: shadows (0.7 by default, 0 for none) is how much of the strongest
  directional light a cloud takes, so aim that light like the sky's sun. When
  the subject falls in the shade, try another seed; to light it and darken the
  hills behind it is a strong composition. Water marked userData.water mirrors
  them, glass does not. Render output only, and not with an HDRI background.
- **Colour the fill.** ambient_colors tints the hemisphere fill: sky from
  above, ground from below. Physical materials also reflect it, so a cool sky
  fill against a warm key or a coloured night fill reaches the highlights.
- **Bake the bounce.** light_probes ({ spacing, bounces, intensity }) bakes the
  light that bounces off still surfaces into a probe grid: walls tint what
  stands beside them, corners and undersides darken, and interiors stop
  looking flat. It shows in the editor and in every raster output. Use spacing
  1–2 m for rooms and 3–6 m for large sets, bounces 1, intensity 1. Only
  objects that never move or change bounce light; characters and animated
  props receive it. The bounce comes from the scene's own lights, so a set lit
  only by the sky or an HDRI gains little. The soft_window rig turns it on.
  It reads still native objects only: a room built in a code layer gets no
  bounce from it (`studio_render` says probes_empty), so tint the fill with
  ambient_colors or put a weak warm light in the layer; render_mode
  final_raster_gi also brings bounce, but refuses toon, depth_of_field and a
  camera with a t_stop.
- **Light with a cause.** One motivated key, sky or HDRI fill, soft shadows,
  ambient occlusion for contact, and warm bounce or coloured fill where the
  ground or walls would give it.
- **Film finish.** Keep tone mapping on: agx or aces for highlights that roll
  off, neutral when exact colours matter (brand, product, flat looks), none only
  for pixel-exact work. Bloom with a high threshold so only real light sources
  glow. Grain and vignette go on the Timeline after delivery, or in
  render code_post at a low amount, not in both, following the [finishing guide](../../timeline-x-effects-color/references/finishing-guide.md).
- **One material language** across the piece, with each scene built for itself.

Material and light are cheap. Render time grows with motion blur and film samples,
ambient occlusion, extra shadow-casting lights (keep one or two), and larger
shadow maps. Render the heaviest scene first; if a full video would be
impractical, name the costly setting and lower that one rather than the look.

## Light: from the word to the scene

Choose the light from the story, as you choose the camera; do not leave every
scene in the same soft studio light. A set_light_rig edit of `studio_scene_edit`
is the quick start (key, fill, sky, exposure and ground in one step); look at a
render and adjust from there.

| The scene feels | rig | then |
| --- | --- | --- |
| Open, friendly, everyday, a sunny place | soft_daylight | leave it bright |
| Warm, tender, an ending, a memory | golden_hour | keep the sun behind or beside the person |
| Morning, waking up, a first step | golden_hour | the sun low and warm from the side; indoors through the window, with its patch on the floor |
| Tired, sober, honest, bad news | overcast | low contrast, muted colours |
| At home, at the doctor's, quiet work | soft_window | the window on the side the person looks to |
| A portrait, an interview, a face that carries the shot | portrait | come close: a long lens (about 85 mm) 1.5 m from the face, the background dark and plain; set it after the camera moves are made, for its lights get keys that go along when the camera goes round |
| Inside without a window: a lift, a corridor, a kitchen in the evening | room_lamp | let the corners stay dim |
| Lonely, waiting, late | night | one warm lamp near the person |
| A secret, guilt, danger | noir | let half of the face stay dark |
| Party, city, future, unrest | neon | two colours, no third |
| A riddle, parting, one figure against the sky | silhouette | read the outline first |

Let the light change with the story: worry can go from soft_window to noir and
relief back to soft_daylight. A clean explainer or a product keeps the neutral
studio light of a new scene. For a scene lit in a code layer build the same idea
there; a rig turns the lights of the layer off.

Lights are light objects (directional, point, spot, or area) with colour,
intensity, target, and shadows; render settings hold exposure, ambient, sky,
environment, fog, shadows, and finishing. Use one light idea per scene with a
believable source. The words are in [look and light](../../timeline-x-image-generation/references/look-and-light.md).

| Light idea | Build |
| --- | --- |
| Sun key | a directional light matched to the sky's sun elevation and azimuth, shadows on |
| Backlight | the key behind the subject, low ambient, a little fog for a halo |
| Rim | a second light behind the subject, roughly opposite the key |
| Silhouette | ambient near zero, a bright sky or emissive background, nothing lighting the camera side |
| Split | the key at 90 degrees to the camera |
| 45-degree portrait key | the key 45 degrees to the side and 35–45 degrees up, low fill; the rig portrait builds it with soft boxes |
| Soft shadow | an area light with cast_shadow, large and close: the larger it looks from the subject, the softer; a film render (render.film) and the final render blend its shadow evenly |
| Butterfly | a soft key from the camera side, 55–65 degrees up |
| High-key | high ambient or the built-in studio light, a bright ground, low contrast |
| Low-key | ambient near zero and one narrow spot holding the subject's key features |
| Golden hour | the sky's sun 5–15 degrees up, a warm orange key, cool ambient, long shadows |
| Blue hour | no direct sun, blue ambient, small warm point or area lights at windows and lamps |
| Practicals | point or area lights at the fixture, with the fixture's material emissive |
| Soft studio | the built-in studio light or an HDRI environment, with soft variance shadows |

A shadow needs both halves: render.shadows on for the scene and cast_shadow on
in the light's settings. A reflection needs something to reflect: an HDRI, the
sky, or render.studio_light, which also works at 0.3–0.6 as quiet fill beside a
key light. A scene created without render settings starts with all of this; a
scene that sets its own render settings gets exactly what it says. The
`studio_render` reply names a missing half as shadows_off, no_shadow_light or
no_reflections.

Light that changes over time is keyed, not faked with transforms. A
set_property_track edit in `studio_scene_edit` keys light.intensity and
light.color on a light, and emission.intensity, emission.color,
material.color and material.opacity on a primitive with its own material.
The authored value is the rest value. Hold curves give an on/off flicker or a
lightning flash, and a cycle repeats it. A lamp that ignites keys its light's
intensity and its globe's emission.intensity together. Keep a flash brief,
one to three frames, and modest, because a whole-frame white-out reads as a
broken render. Emission intensity needs an authored material.emission, and
opacity needs alpha mode blend.

A picture slides, turns or grows on its surface through the same edit:
texture.offset_u and texture.offset_v in tiles, texture.rotation in degrees,
texture.repeat_u and texture.repeat_v. Use them for a conveyor belt, running
water, a scrolling screen or a turning dial instead of moving the object. A whole
number of tiles over a cycle repeats without a jump. Maps placed in
material.map_uv stay still, so a reflection or dirt map can rest while the colour
runs.

Fog is one even density; keep it low, because a thick even haze reads as CG. For
depth in a landscape add render mist instead of more fog: it lies on the ground
or on water, hides the foot of far things and leaves their tops clear. Give it
the colour of the sky near the horizon, base at the water or ground level,
density 0.005–0.02 per metre over a lake or valley (0.05–0.2 inside a small
set) and height 3–10 m; patchiness makes drifting banks. Light shafts are
render volumetric, and a local puff of smoke is a volume on a box or sphere (see
the terrain and physics reference). All of them show in rendered output, not in
the editor view.

## Devices: where each helps and hurts

Each scene takes the devices that serve its light, subject, and distance; name
them per scene with the reason, and the ones left off.

| Device | Helps | Hurts |
| --- | --- | --- |
| One motivated key | shape, mood, and a sense of place | never skip it; a scene lit only by ambient looks like a maquette |
| Sky or HDRI fill | fill that agrees with the sky; believable reflections | interiors that could not see that sky |
| Soft shadows | objects sit on the ground; size reads | never skip them; crisp default shadows look synthetic |
| Ambient occlusion | weight in corners and beneath objects | wide aerial views and soft overcast, which turn grey |
| Rim or back light | shapes lift off the background | scenes meant to stay mysterious in darkness |
| Practicals | warmth and life inside the world | daylight, where they cannot read as lit |
| Fog for distance | far layers pale into air | small spaces and close objects |
| Particles (dust, snow, spray), where the schema offers them | visible air, life in a still shot | clean product or graphic shots |
| Varied roughness, normal detail | worn, real surfaces up close | normal detail far away, where it shimmers |
| Transmission, clearcoat | glass, liquid, lacquer, wet surfaces | opaque things |
| Wear and colour variation | worlds that feel used | toy-like, clay, or showroom-clean looks chosen on purpose |
| Seeded variation in instances | no two trees or rocks alike | nothing |
| Secondary motion (idle_life, follow_through) | keeps held shots alive | moments that need stillness |
| Subtle handheld | a sense of being there | locked product or graphic shots |

## Finishing settings

- **Depth of field** applies to PNG and video output only, with one focus
  distance per scene, unless camera keys carry their own focus distance. Focus on
  the subject; use a low f-stop for a close single subject and a high one for wides
  and anything with text. A rack focus is the `studio_camera_edit` motion
  rack_focus: amount is the new focus distance in metres, pulled by hand with a
  small overshoot that settles.
- **Motion blur** averages subframes across a fraction of the frame (0.5 is a
  180-degree shutter), in PNG and video only. It covers the whole scene and
  multiplies render time by about the sample count, so it stays off by default
  and is the user's choice. When chosen, test the fastest range first; about six
  samples give a soft smear, eight suit whips and impacts. Inspect consecutive
  frames of the result: the smear should be continuous, without stutter or
  ghosted copies.
- **Film render** (render setting film: samples 1-64, shutter 0-1) is the
  quality route for landscape, flight and other film shots in the raster lane.
  Each sample has its own subframe time and subpixel offset; the samples are
  averaged in linear light before tone mapping, so the frame gets motion blur
  and anti-aliasing at once, and video frames are staged at 16 bits (no
  banding in skies and fog). It replaces motion blur when both are set and is
  ignored by the path-traced lane. Shutter 0 keeps the frame sharp and only
  smooths edges. Use 8-16 samples for slow or overhead shots and 24-36 for fast
  flights; render time grows with the sample count, so check one still at the
  fastest moment before the video.
  For a master, pick prores_4444_mov (10-bit 4:4:4) or lossless_mov
  (16-bit). One film frame may take up to 600 s; past that the job fails with
  time_budget_exceeded and the frame number, so lower the samples or the
  size. A long render that failed or was interrupted resumes from its last
  60-frame segment with `studio_video_retry` when the scene, the arguments and
  the app version are unchanged (resumed_from_frame; restart_reason says
  why it started over). duty 0.25-1 leaves the computer usable during a long
  job; seconds_per_frame and eta_seconds report its speed.
- **Bloom** threshold is display luminance; near 0.97 keeps glow on the sun and
  lamps only.
- **Saturation** applies after tone mapping; shape the palette rather than
  raising saturation globally.

## Camera

`studio_camera_edit` motion names follow the meanings and reasons in
[camera language](../../timeline-x-video-generation/references/camera-and-lens-language.md):

- Dolly moves the camera and zoom changes the field of view; choose by whether
  parallax should show.
- Whip pan and crash zoom move in the middle fifth of their interval and hold on
  either side; spend them where the story jumps.
- A move starts and stops gently unless it is told otherwise: easing takes smooth,
  ease_in, ease_out or linear. Use linear for a move that cuts into another one.
- Handheld at a low amount gives presence: the camera sways and bobs at human
  rates and drifts between framings, without frame-to-frame jitter. A stronger
  amount is for running or an impact. Operation handheld adds a lighter float
  of the same kind on top of any other move.
- dolly_zoom travels the camera while the lens widens, so the subject keeps its
  size and the background stretches. It needs a long enough starting focal
  length; check in rendered frames that the subject's size holds.
- A push to an off-centre detail is a path whose last key targets the detail.
- A cut blend moves the camera between cut cameras; it is not an image
  dissolve. Dissolves and speed ramps happen on the Timeline after delivery.
- Keep the horizon level unless roll is intended.

Frame by words and check by words: the `studio_camera_edit` frame_shot edit
places a camera from a size, view, side and level around one subject, and
`studio_scene_inspect` section shot reads any frame back in the same terms
with a prompt sentence. Reuse that sentence in video or image prompts so the
generated shot keeps the Studio blocking; confirm unusual poses in a render,
because the reading uses a standing proxy for imported models. People and
things a code layer builds are measured as they stand in that frame; subject_id
takes the layer's id. A shot without the head of its person reads as a detail
of the legs or the torso. Give each person's group a name: it is the name the
shot prompt uses.
Cameras take the same ids. Framing, aiming, tracking and focus on a code layer
mean the person in it, and tracking and focus then go with their steps; where a
layer has several people, use the `<layer>_body_N` ids of the shot reading.
Send the camera edit after the call that made or changed the layer, not in it.

Choose the camera from the story, all of it: body, lens set, focal length,
stop, focus, height, move and what carries it. Most users know no camera by
name, so do not wait for one and do not ask which they want. Afterwards say in
a plain sentence what you chose by what it does to the picture ("close and
soft behind her, so we stay with her pain"), not by model. When the user does
name a camera or lens ("Alexa 35 with Cooke primes", "16mm documentary",
"anamorphic"), use exactly that, and keep what the user chose in the editor.

First the film. Give every camera you make a real body and lens set with the
`studio_camera_edit` set_optics edit (body, lens, optional t_stop and
focal_mm). A camera without them is drawn as a camera of no make, so a film
where nobody chose looks as if there were only one:

| The scene | body | lens |
| --- | --- | --- |
| Precise and clean: a product, an interface, a medical explainer | venice_2 | master_prime |
| Inside something small or technical, fast movement, hard detail | raptor_vv | master_prime |
| People, warmth, a face that carries the shot | alexa_mini_lf, or alexa_65 for a grand portrait | cooke_s4 |
| Night, tension, lamps in the picture | alexa_35 | panavision_c or cooke_anamorphic |
| Dream, memory, one figure against leaves or lights | alexa_35 | helios_44 (58 mm only) |
| Real life, a witness with a camera | film_s16 | super_speed |
| The past, a period film | film_35 | k35, or kowa_prominar for neon and amber flares |
| Vast land, sea, sky, space | imax_70 | master_prime |
| Everyday, a phone or a vlog | full_frame | cooke_s4 |
| Any shot whose angle changes while it runs | the body of the scene | optimo_24_290 |

Read the row for the mood, not for the topic: a medical film about fear at
night is the night row. Two films with different moods should not share a
camera out of habit. Inside one scene keep one body for the shots that cut
together and vary the focal length; a camera with another job may have another
body, such as a flashback on film_35 or a drone on full_frame. The film bodies
leave grain, halation and a slight weave on the picture, so do not use them
where labels must stay clean.

Then each shot, from what it has to do in the story. Focal lengths are in
full-frame terms, with the fov a camera of a code layer needs for them:

| What the shot has to do | focal length (fov) | t_stop | carried by |
| --- | --- | --- | --- |
| Say where we are, how large, how alone | 18-28 mm (67-46) | 8 | crane or drone, slowly; a tripod for calm |
| Go along with somebody, show what they do | 35-50 mm (38-27) | 4 | dolly beside them, or a tripod |
| Two people and what is between them | 50-65 mm (27-21) | 5.6 | tripod |
| A feeling, a pain, a decision | 75-100 mm (18-14) | 2-2.8 | dolly in slowly, or a tripod |
| The small thing that matters | 85-100 mm (16-14) | 5.6-8 | tripod, or a dolly closing in |
| Unease, danger | 24-28 mm close to the face (53-46) | 2.8 | by hand, at a low amount |
| Explain a part or a step | 50-85 mm (27-16) | 8-11 | tripod, or a slow dolly around it |

- Read the whole story before the first shot and let the camera follow it: as
  tension grows go closer, longer and wider open; as it eases go back, wider
  and stopped down. A change of lens or stop without a change in the story
  reads as a mistake, and so do ten shots with the same one.
- Height speaks as well: at the eyes we are equal, from below somebody is
  strong or a thing is huge, from above they are small or we see the plan.
- Focus on what the shot is about with set_focus, or with focus in the rig of a
  code layer. Move it with rack_focus when the attention goes to something else.
- Leave t_stop out, which keeps everything sharp, where labels stand at several
  depths or the user wants no blur. On imax_70 close the lens about two stops
  more than the table says; film_s16 may be two stops more open.
- Then read the shot back: near and far limits have to hold what must be sharp.
  At 85 mm and T2 that is about ten centimetres: a face, not a body.

Choose before you polish the framing: the sensor is cropped to the output
frame (a 16:9 shot shows a little less above and below on most bodies) and
primes snap to their set, so look at the frame afterwards. Zoom moves, and a
camera of a code layer whose fov changes during a shot, need the Optimo zoom;
primes would jump from one focal length to the next. The shot reading names the
real lens and body and adds a lens character sentence for prompts.

The stop is optics.t_stop of set_optics: it gives that camera its own depth of
field and the rendering of its lens, in pictures and video, and overrides
render.depth_of_field. The shot reading then reports the measured near and far
focus limits and says how soft the background is. A rack focus between two subjects is the rack_focus move
(amount = the new focus distance in metres), the vertigo effect is dolly_zoom
(amount = metres of travel; the angle widens so the subject keeps its size; it
needs a zoom set when optics are present), and operation handheld adds an
operator's float to any move. To stand a camera at a common height (floor, seated,
eye or high) or aim it at a character's eye, use the set_stand edit; on a
camera with a path it keys the pose at that frame. For a one-click combination use set_optics with
look (for example anamorphic_night or seventies_grit): it sets body, lens set
and stop, and the scene's render.film_look period grade.

Show what carries each camera with the set_support edit (tripod, dolly, crane,
drone, null): what the user names, else what the move suggests: a tripod for a
shot that stands, pans or tilts, a dolly for a push, pull or track, a crane for
a rise or a fall, a drone for a flight over the set; none for a handheld or an
impossible move, such as one through a wall or inside a body. It is drawn under the camera in the editor
view only: it follows the way the camera already has, changes no move and never
appears in a render or a camera report. Author the move itself as before.

The prompt card in the camera inspector shows each shot's prompt exactly as
plan_film_from_studio sends it: action, frame, cast, light, camera body, glass,
era, dialogue and the reference note. Write what happens in a shot with the
set_shot_action edit (one note per shot, kept at the shot's first frame); it
opens that shot's prompt. Changing it changes the prompt of a re-planned shot.

For a dialogue scene, the cover edit of studio_camera_edit sets up the
coverage in one step: a master, over-the-shoulder shots for the two people who
speak most and a single on each character, all on the side of the line the
scene camera already looks from. With cut true it rewrites the cut list to
follow the speaker (master at the open and close, a reaction shot inside long
lines, no shot under a second) and notes each new shot's action. Style tension
adds close-ups and ends on them; documentary makes the new cameras handheld.
Cameras are placed at the first frame, so a character who walks away is not
followed; read the notes of the receipt, which say whom the cameras lose, and
check the frames before planning the film. People made in code are covered as
well: name the layer, or one of them by the `<layer>_body_N` id of the shot
reading.

For a quick lighting setup, the set_light_rig edit of `studio_scene_edit`
places a named rig (soft_daylight, golden_hour, overcast, soft_window, room_lamp, night,
noir, neon, silhouette) around the subject as seen from the program camera at
the given frame, and sets exposure, ambient and its fill colours, sky (with sun
size, haze and dome clouds), fog and background to match. subject_id names a
model, a code layer or one of its people (`<layer>_body_0`); without it the rig
lights the middle of everybody.
A new rig replaces the previous one; the scene's own unlocked lights are hidden
and the lights of code layers go out (code.lights_off) unless keep_lights is
true; code sent with lights_off false turns them on again. Each rig is a starting point: render a frame and
adjust the rig_ lights like any other light.

For an AI video reference pack (ADR 0271), render the motion clip with
`studio_video_start` look greybox; it is Video 1, the primary reference, next to
the character identity images. Do not render opening/closing frames for it:
boundary stills serve only frame-driven film modes, and `plan_film_from_studio`
leaves them off by default. Read the move with `studio_scene_inspect` section
shot and end_frame for the prompt. Greybox keeps geometry, motion, lights and camera and
drops textures and photographic finishing, so the model follows the staging and
takes the look from the prompt and character images.

For a reference-video model (ADR 0272), render the motion clip with look
blur_reference instead: every fourth frame from each cut is a light mosaic and
the rest are blurred, so the model keeps camera, cuts and timing without copying
grey figures. Take the matching prompt from `studio_scene_inspect` section
reference_prompt; keep reference clips at 30 s or less for Seedance 2.5.

A vertical picture (9:16) is another composition, not a cropped wide one. Check
the Project canvas before the first camera; a rig of a code layer reads
ctx.aspect (width over height). The fov is vertical, so at the same fov the
width is about a third of a 16:9 picture: stand back or widen until the person
fits, stack things in depth and height instead of side by side, bring two
people close together or one behind the other, and give each shot one person or
thing. Keep faces and the action in the middle 80 percent of the width and out
of the lowest fifth, where captions and the buttons of the apps lie.

One continuous shot is one scene and one camera path whose three or four keys
are the beats, eased so the camera never stops on a key. Track a moving subject,
and place foreground objects to pass the lens at the closest moment. Over about
a minute, hide joins inside the move: a whip, a pass behind a foreground object,
or a push into darkness.

## Words in the picture

- What belongs to the thing goes into the scene: the name of a part that turns
  or moves with it, a sign, a number on a door. Make such a label face the
  camera, keep it from passing through things, and keep it sharp: no stop at
  all on that camera, because a label drawn over the picture takes the blur of what
  lies behind it.
- What speaks to the viewer goes on the Timeline after delivery: titles,
  captions, explanations, a logo, a call to action. There it can be corrected
  without a new render and moves with the voice.
- Either way: capital letters at least 3 percent of the picture's height; in a
  vertical one, which is watched on a phone, about 6, so a line holds some 12
  letters: use few words and two lines. 5 percent free at every edge, at most two
  labels at a time, and
  long enough to read twice, about one second plus a third of a second per word.

## A still before the video

Before `studio_video_start`, inspect the key moment in the latest
`studio_scene_review` shot tile. Reuse a current passing review.

- Surface test: describe in words the texture covering the biggest surface; if
  the honest answer is nothing, plain colour, or bare low-poly, add material
  before anything else.
- The scene has a light key, tone mapping, and the devices named for it; never
  show a scene that still looks like a maquette under flat ambient light.
- The one-second read, the squint test, the generic-image list, and the
  "another piece" test from [visual development](../../timeline-x-film-planning/references/visual-development.md).

Once it passes (or the user signs it off when they asked to review it), this
still is the standard later scenes must match.
