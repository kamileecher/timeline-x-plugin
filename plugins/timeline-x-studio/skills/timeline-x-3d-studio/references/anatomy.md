# Agent-managed anatomy

Use local Desktop MCP. Call `studio_read`, then `studio_asset_search` with query
bodyparts3d, lumbar disk, knee, shoulder, a side and tissue or an exact FMA id.
Use next_offset until null for more results. BodyParts3D 4.0 covers both official
classifications. FMA names a concept, BP a representation and FJ an individual
element. Query bodyparts3d elements to browse raw elements. The same structure
can occur in several groups. Pick one representation and avoid loading its children
twice. A group can contain hundreds of elements. Prefer the smallest matching
structure for a local view. Confirm coverage, especially for peripheral nerves.

Use `studio_asset_ensure` with the returned id and workspace identity. For v4 omit
parts, start at segment 0 and repeat with next_segment until null for a complete
group. Place every segment at the same transform. For independent control, search
a returned FJ id and ensure that element. Split layers after 16 placements. The optional look is natural, highlight, xray
(translucent, not radiography) or sagittal (open half mesh at the part's X midpoint).
Use the returned bounds_m to frame it. Parts share metre coordinates, Y up, anterior +Z.
Place adjacent parts together before scaling. Never independently center them.
Check render from two angles. Report missing structures, never invent a binding.

For a static overview search anatomy instead, then pass exact parts to ensure.
Do not mix its coordinate frame with BodyParts3D. Read again after each registration.
Keep the returned attribution, source, adaptations and license visible in credits.
Official v4 models are CC BY 4.0. The older v3 STL adaptations are CC BY-SA 2.1 Japan. Retain that license when sharing
adapted meshes. Other packs have their own licenses.

## Code layer

In `studio_code_write` use modules named main.js and anatomy.js. The whole source
of anatomy.js is library:anatomy. Example main.js below (replace KEY with the
returned disk asset_key and frame it using its bounds).

~~~js
import { anatomy, ramp, herniate } from './anatomy.js'
export function build(ctx) {
  const a = anatomy(ctx)
  const disk = a.part({asset_key:'KEY', name:'Disk', motion:'herniation'})
  return { root:a.root, parts:{disk} }
}
export function update(t,ctx,p) { herniate(p.disk,ramp(t,1,4)) }
~~~

Pass only asset_key, name and returned motion to part. Build once, return handles
in parts, then drive them in update. Use at most 16 placements per layer.

- Motion. a.joint([model],centerXYZ,axisXYZ) binds a part to a supplied pivot.
  flex(handle,degrees) rotates from rest. contract(model,amount) drives a contraction clip.
- Pathology. herniate(model,amount) drives a posterior bulge on disk geometry.
  a.fibers(startXYZ,endXYZ,radius) builds separate illustrative fibers for tear(handle,amount).
- Effects. a.signal(pointsXYZ,radius,color) builds a tube for pulse(handle,phase).
  Import anatomy and highlight, construct a = anatomy(ctx) in build, and call
  a.inflammation(centerXYZ,radius,color) on that instance. Pass the halo in
  parts and use highlight(parts.halo,amount) in update. The module has no
  named export called inflammation.
  a.label(text,pointXYZ,width) creates a local XY label. Orient it toward the camera.
  a.annotate(record,width,text) places a label above bounds_m from ensure, defaulting to the returned name. Colors are numeric RGB.
- Import the named functions used. Amounts are 0–1, phase repeats once per unit.
  Use `studio_render` before, during and after motion. All effects are educational
  approximations. No patient inference, automatic joint limits or physiological measurements.

## Automatic motion and mechanics, anatomy version 6

For a moving assembly search for individual v4 parts. The joint field identifies a
supported pivot or a moving endpoint. Select a motion from the returned motions
array when calling `studio_asset_ensure`. If omitted, the default on supported
muscles is contraction and on lumbar disks is herniation. The same part can be
registered in different variants. Leave the clip at zero for rest.

Use bindAtlas(ctx,records) in build. Pass the returned version, fma, segment,
parts, asset_key, motion and name for each part. Keep atlas coordinates intact.
Return rig.root and keep rig in parts. In update call pose(rig,angles) once before
setting clip amounts. Each models key is the FMA id followed by underscore and
zero-based segment. Unbound records are listed in rig.fixed. Do not assume they
follow a joint. Overlapping groups are rejected. Use the manual joint helper
above for additional pivots only when their placement is known.

- Right and left shoulder, elbow, wrist, hip, knee and ankle use names such as
  right_elbow. Lumbar pivots run from l5_s1 to l1_l2. A scalar is flexion in
  degrees. A three-number array sets local XYZ Euler angles in degrees instead.
  Missing angles reset to rest. Tissue endpoints are estimates from the atlas.
  Inspect joint intersections and muscle wrapping at the widest pose.
- Example right elbow records are FMA23130, FMA23464, FMA23467, FMA37684
  and FMA37686. Use pose(rig,{right_elbow:angle}) and then
  contract(rig.models.FMA37684_0,amount) for the short head.
- deform(model,clip,amount) selects the intensity of the registered clip. Match
  the exact motion returned by ensure. Disk variants include left_herniation,
  right_herniation, bulge and height_loss. Other tissues can support compression,
  strain, swelling, atrophy, thinning, narrowing or dilation. These are visual
  morphs, not progression rates, vessel flow or diagnostic grades.
- For a single planar link, precompute simulateJoint in build with seconds
  (up to 120), mass in kg, arm in m from the pivot to the centre of mass, inertia
  in kg m² about that pivot, gravity in m/s², damping in N m s/rad, stiffness in
  N m/rad, initial, rest and limits in degrees, velocity in deg/s, and torque in
  N m (number or a pure function of seconds). Optional force in N times signed
  momentArm in m adds to torque. Zero is vertical down. In update use
  angleAt(track,t) as a scalar pose value. This is an independent hinge with
  fixed-step integration and hard stops. Do not imply patient-specific forces,
  joint contact, coupled dynamics, soft-tissue collision or clinical validation.

## Anatomy 6 agent workflow

Use hashes_only on studio_read for revision guards once a module is embedded.
Search common Turkish or Latin terms such as sağ üst kol kemiği or discus
intervertebralis L4. Confirm the English concept and side. Use FMA or FJ for
unmatched terms. Inspect binding, gap_m and nearest_bones when available.
Prefer single FJ records for individual estimated connections. Check rig.warnings
and rig.fixed. Gaps above 4 cm are skipped for inferred endpoints. Use
Object.keys(rig.joints) to discover the loaded chain including digit pivots.

- frameAtlas(records,aspect,view,margin) returns a camera rig using bounds_m.
  Default view is [0,0,1]. Pass literal bounds to cameras and check the full
  motion stays in frame. The fit uses the resting pose.
- For a moving open section ensure v4 with look sweep_x, sweep_y or sweep_z.
  Omit motion. Animate the returned section clip with deform(part,'section',k)
  from 0 to 1. Twenty slabs disappear from high to low per segment. For a
  pathology use a separate variant with pathology(part,clip,t,start,end,peak).
- exercise(rig,name,t,period) drives curl, squat, walk, raise, heel or extension
  in place. These are illustrative joint cycles without foot constraints.
  For custom angles safePose(rig,angles) returns the retained fraction. It
  compares four tissue sections with estimated thickness against 12 possible loaded long-bone capsules and
  reduces increased penetration relative to rest. validateRig(rig) reports
  depths in metres, proxy count, fixed parts and warnings. Always inspect
  frames visually. This cannot guarantee mesh clearance or anatomical accuracy.
- For two uniform planar rods use simulateChain({seconds,lengths:[.3,.25],
  masses:[2,1],initial:[10,0],torque:t=>[0,0]}) in build. Sample both tracks
  with angleAt. The second angle is relative. Units match simulateJoint.
  No stops or individual physiology are inferred.
- If a peripheral mesh is absent and a schematic is appropriate, build
  peripheral(kit,name,side) with kit from anatomy(ctx), left or right and
  median, radial, ulnar, femoral, sciatic, tibial or fibular. Call
  radiate(path,phase,intensity) for a traveling pulse and halo. Explicitly
  label these paths schematic. Without a rig they stay at rest and cannot
  follow a moving limb or predict symptoms.

For a moving schematic pass the fourth argument rig to peripheral. Use a
dedicated anatomy(ctx) kit, add kit.root directly under rig.root and call
radiate after pose on every frame. Load the joint chain through the wrist
or ankle as needed. Never describe a schematic as an imported nerve.

For a source mesh use nerveAsset(kit,record) with the registered asset_key,
source credit and points along its signal path in the same metre frame.
The signal follows the supplied points. The mesh is static. Verify registration
in two views, preserve credits and do not invent missing source data.

For documented attachments only, pass attachment on a single-element record
with from and to (joint names or null for the atlas base), start and end
(rest positions in atlas metres) and source. Check rig.warnings for custom
bindings. Source text records provenance and cannot verify it.
Inspect validateRig(rig).pairs for the tissue, bone, section and depth_m.
Compare rest and peak with `studio_scene_review` and rendered views. Scene
review groups some objects together and can miss internal contact. Report
coverage gaps and require independent expert review before clinical use.

## Physiology and local deformation

Use library:anatomy version 6. Keep acquisition and motion selection in the
agent. Search exact ids, check motions, then ensure with one motion per variant.
Use natural for tissue colour and roughness. Build models with kit.part(record)
and retain the returned objects. In update call physiology(models,t,{bpm:72,
breaths:15,depth:1}) for heartbeat, pulsation and breathing clips only. This
returns beat, inhale and cycle. Rates and amplitudes are illustrative.

- Heart FMA7088 spans multiple segments. Check parts for FJ2428 and add it
  separately when missing. For a small wall study use FJ2428, FJ2438 and FJ2439
  with heartbeat. Never duplicate the same element.
- For breathing use FMA7309 and FMA7310 with breathing, all segments in the
  same frame. These atlas groups show internal branches. Inspect coverage
  before describing them as a whole exterior lung.
- Build bloodstream(ctx,points,radius,count,wall) using a supplied vessel path
  or an explicitly schematic inset. Add flow.root to the scene. Use metres,
  2–128 points and 1–160 cells. Call perfuse(flow,rhythm.cycle,blockage) in
  update with blockage from 0 to 1. Wall defaults to true. This is a visual
  representation, with illustrative cell sizes and a central obstruction.
  Do not infer pressure, flow rates or clinical severity.
- For an individual artery use pulsation or occlusion. Bone fracture separates
  two open fragments across the longest axis. Use pathology with the exact
  clip id and a start/end time. On muscle and supported organs mass is a
  surface bulge, edema is diffuse swelling. Neither identifies a diagnosis.
  For indentation call press(model,t,start,release,response,depth). Response
  is positive in seconds, depth is 0–1. The site is on the anterior surface.
- Peripheral paths use selected bilateral trunk points from AnatomicMaps
  human-nerves, Apache 2.0. Preserve the bundled license and source credit.
  Tubes use illustrative thickness. Do not represent them as segmented scans.

## Directing and annotating anatomy

Use library:anatomy version 6 in a code layer at the scene origin. Sample a
single pure shot function at t in both cameras and update. Return stable rig
names and use the name of the active rig as cut. See the camera helper choices
below.

- followAnatomy(target,offset,fov) keeps a moving XYZ target centred. Compute
  target from the same time function used to move the subject.
- zoomAnatomy(records,focus,t,start,end,aspect,view) eases from a resting
  assembly into a subset using bounds_m. Pass the actual canvas aspect.
- vesselCamera(points,progress,lead,fov) looks ahead along an ordered path.
  Use closely and evenly spaced centreline samples in metres, progress from
  zero to one and a lead fraction greater than zero and at most .5. Check
  bends, clipping and clearance at intermediate frames. Label an illustrative
  vessel insert as schematic. Do not imply that a cut follows a continuous
  anatomical route.

In build create callouts(ctx,records,aspect) for up to ten items and add
sheet.root directly to the code root. Supply the search result name and
bounds_m from ensure, or an explicit point. Optional text overrides name,
detail is a short second line, and side can lock left or right. With model
the point is in that model's local coordinates. Otherwise use layer space.
After posing call placeCallouts(sheet,activeRig,visible) on every update.
The labels track transforms and hide behind the camera or outside the image.
They do not follow individual morph vertices. Check that tips remain on
the intended structures and keep names short for portrait video.

medicalLook(model,{opacity,xray,highlight}) sets absolute 0–1 values for
one registered model, with defaults 1, 0, 0. The blue translucent transition
is an illustrative effect. For a local focus ensure the affected element
separately or place a kit.inflammation halo at a documented point. For a
layer reveal, prepare records {model,rest:model.position.toArray()} from
outermost to innermost after binding in build. Call peel(records,amount,
direction) with amount 0–1 and optional local XYZ displacement in metres.
Leave the subject out of the peel list. Reset by sampling amount zero.
Verify both the start and end in studio_render and inspect the rendered video.
