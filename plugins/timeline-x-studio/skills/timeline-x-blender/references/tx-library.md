# tx library reference

Agent code running in `studio_blender_run_python` gets tx. Colours are '#rrggbb' (as a person picks them) or linear (r, g, b). Angles are degrees. Blender axes: Z up, a person faces +X at face=0. Everything it makes is plain objects with keyframes, which `studio_blender_scene_to_studio` converts unchanged; armatures with skinned meshes, emitter particles, cloth, instances, image textures and shape keys convert too.

## Basics

- tx.reset(): removes every object, mesh, material, light, camera and collection. Start a new scene with it.
- tx.timeline(frames=300, fps=30): sets frames 1..frames. 3D Studio takes at most 512 frames.
- tx.collection(name), tx.empty(name, at, parent, col)
- tx.material(name, color, rough=0.5, metal=0.0, emit=None, strength=0.0): reused by name.
- tx.loft(name, rings, mat, parent, at, axis='z', segs=18): a smooth closed solid through elliptical rings (t, ra, rb, ca[, cb]); the way to sculpt limbs, bottles, vases, tree trunks.
- tx.blob(name, size, at, mat, parent): a scaled sphere (becomes a Studio sphere primitive). tx.box(name, size, at, mat, parent): a box of full size (x, y, z) (becomes a Studio box primitive).

## People

tx.person(name, at=(x, y), face=0, height=1.8, body, sex, skin, top, top_color, bottom, bottom_color, shoes, shoe_color, hair, hair_color, beard, gloves, accent) returns a person with .root and .joints.

- body: slim, average, athletic, heavy. sex: male, female.
- top: bare, tshirt, tank, shirt, jacket, dress. bottom: trousers, shorts, trunks, skirt. shoes: shoes, boots, barefoot.
- hair: short, flat, long, bun, ponytail, bald. beard: None, goatee, full. gloves: a colour gives boxing gloves.
- Joint keys: root, pelvis, spine, neck, head, shoulderL/R, elbowL/R, handL/R, hipL/R, kneeL/R, ankleL/R. Objects are named <name><Part> (AnaSkull, AnaHandL), so other code can attach props: parent a cup to person.joints['handR'].

tx.animate(person, events, live='calm') keys the person from events (frame, pose, x, y, face, drop) or dicts with those keys:

- pose: a name from TX_POSES or a dict of joint overrides on the standing pose, e.g. {'shoulderR': (-150, 0, 0)}.
- x, y: where the root stands (None keeps the last). face: degrees, or None to face the way the person moves.
- drop: root height; None puts the lowest foot or knee on the ground (kneeling, crouching, sitting on the floor all land correctly). Lying poses (lie_back) lay the body down.
- Between two walk or two run events the legs and arms cycle with the distance covered, so feet do not slide whatever the speed.
- live: calm (breathing, weight shift, small head turns), boxer (bounce and head movement) or None.

tx.walk(person, [(frame, x, y), ...], pose='walk', end_pose='stand') walks through the points and stops. Use pose='run' to run. Call tx.animate afterwards for what happens after arrival, starting at the arrival frame.

Pose names: stand, stand_relaxed, walk, run, talk_a, talk_b, think, point, wave_a, wave_b, cheer, phone, carry, reach_up, look_left, look_right, look_up, look_down, bow, crouch, sit, kneel, jump, lie_back, fall_back, stagger, kneel_down, and for combat guard, block, jab, cross, hook_load, hook, hook_follow, hook_body, uppercut_load, uppercut, kick, slip, hit_head, hit_up, hit_body. Add your own as dicts; joint angles are (X, Y, Z) in the parent frame: shoulder or hip Y below 0 swings the limb forward, elbow Y below 0 bends the forearm up, knee Y above 0 bends the shin back, spine Y above 0 leans forward, shoulder X lifts an arm sideways.

## Places

- tx.ground(name='Ground', size=60, res=110, hills=0.8, scale=14, seed=1, flat=[(x, y, radius)], color, color2): rolling ground with grass and dirt patches; flat keeps areas level for the action. tx.height(x, y) gives its height, use it to stand props and people on hills.
- tx.tree(name, kind='oak'|'pine'|'birch'|'dead', height=6, seed, at, bark, leaves): one mesh per tree.
- tx.bush(name, size, seed, at, color), tx.rock(name, size, seed, at, color)
- tx.scatter(prototypes, count, area=(x0, x1, y0, y1), seed, scale=(0.8, 1.25), gap, avoid=[(x, y, r)], on_ground=True, name): random copies of the prototypes placed on the ground, kept gap apart and out of avoid, merged into as few meshes as the 3D Studio limits allow. The prototypes are removed (keep_prototypes=True keeps them). Works for any set dressing: trees, rocks, chairs in a hall, cars in a car park.

## Towns and traffic

- tx.building(name, at, size=(width, depth), floors, floor_height=3.0, style='house'|'apartment'|'office'|'shop'|'warehouse', face, wall, trim, glass, roof_color, accent, roof='flat'|'gable', seed): one mesh per building, front door toward face.
- tx.road(name, points, width=7, sidewalk=2.2, markings=True): a smooth road with kerbs, sidewalks and centre lines on the terrain.
- tx.lane(road, offset, start, end, reverse=False, begin=0, finish=None): a constant-speed drive path along a road.
- tx.vehicle(name, kind='car'|'hatchback'|'suv'|'pickup'|'van'|'bus'|'truck', color, at, face): root empty, body and four wheels named <name>Wheel<F|R><L|R>.
- tx.drive(vehicle, path, ease=True, bank=0): drives through [(frame, x, y), ...]; heading, wheel spin and ground height follow.

See [buildings and vehicles](buildings-and-vehicles.md) for sizes, street layout and traffic planning.

## Light and camera

- tx.lights(preset, target): day, sunset, night, overcast, studio, interior; each also sets the sky colour.
- tx.light(name, kind='SUN'|'POINT'|'SPOT'|'AREA', energy, color, at, aim=point or object (followed), size, spot), tx.world(color, strength). The world (flat colour, Sky Texture or HDRI) converts as the 3D Studio environment that lights and reflects the scene; a world volume converts as fog, the scene camera's depth of field and render motion blur carry over too.
- tx.camera(name, lens=35, at, look_at=object or point, dof=f-stop): a camera that keeps looking at its target; a tx.person root is framed at the neck.
- tx.focus(name, objects, frames, z): an empty that follows the middle of several objects, a target for two-shots.
- tx.orbit(cam, center, radius, height, start, sweep, frames, shake), tx.follow(cam, target, offset, frames, lag), tx.dolly(cam, [(frame, (x, y, z))])
- tx.cuts([(frame, camera), ...]): edit points; they become 3D Studio camera cuts.

## Blender assets

Blender's Essentials library ships with the module (node groups only, no ready models); libraries in the session's preferences are read too. Search before building a node setup by hand.

- tx.assets(query='', kind=None, library=None, limit=50): every word of query must appear in the name, catalog, description or tags. kind is node_group, material, object, collection or world, or a node group type: geometry, shader, compositing. Each result has name, kind, library, catalog, description, tags, and for node groups type and input names.
- tx.asset(name, kind='node_group', library=None, link=False, col=None): adds an asset by its exact name and returns it, once per session; a wrong name lists close ones. Objects and collections are placed in col.
- tx.node_group(obj, name, inputs=None): a Geometry Nodes asset as a modifier at the end of the stack (Smooth by Angle, Scatter on Surface, Array, Curve to Tube, Randomize Transforms, the hair deformers, Hair Dynamics...). tx.set_inputs(modifier, {name: value}) sets inputs by name: numbers, vectors, booleans, objects, materials, and menu choices by name (a wrong choice lists the valid ones).
- tx.hair(surface, name=None, length=0.12, density=5000, points=12, radius=0.0015, color, seed=0, steps=(), material=None): hair curves grown on a mesh, density in strands per square metre. steps are (asset name, inputs) applied in order, e.g. ('Frizz Hair Curves', {'Factor': 0.3}), ('Clump Hair Curves', {...}), ('Hair Curves Noise', {'Factor': 0.2}). The result converts to 3D Studio hair as it stands at the current frame; on a mesh deformed by bones it follows the object, not the bones.

## Checks

- tx.budget(): what the conversion will do: objects against 512, meshes over 20000 vertices or faces, frames, objects that will not convert, skinned meshes, particle emitters, cloth, instancers whose copies are merged, simulations baked frame by frame into morph shapes (baked_simulations), what is lost (hair drawn other than as paths or objects), cameras, lights, cuts, cameras whose view is covered while they are on screen (blocked_cameras: the line to their target passes through another object, such as a camera standing inside a tree; move the camera or clear the set dressing around it), and fits.
- tx.progress(label, done, total): progress of a long step.
