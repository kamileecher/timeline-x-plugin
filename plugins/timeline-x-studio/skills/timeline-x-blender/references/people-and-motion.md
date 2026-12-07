# People and motion

## Casting

- Give every role a look that reads from a distance: a clear colour for the top, a different one for the bottom, a hair shape and colour that differ between people. Two people in similar colours become one shape in a wide shot.
- Height and build tell character: a child 1.2 to 1.4 m, adults 1.6 to 1.9 m; heavy, athletic and slim bodies move the same joints but look different.
- Dress for the place and the story: boots and jackets in a forest, shirts in an office, trunks and gloves in a ring, a dress at a wedding. Never add rings, watches or bracelets.

## Blocking

- Write the action as beats with frame numbers before keying: who moves where, when they arrive, what they do there. At 30 fps a step is about 15 frames, a gesture 10 to 20, a held look 20 to 40.
- Put the action in a flat, open area (tx.ground flat=) and keep scenery out of it (tx.scatter avoid=).
- People who talk stand 0.9 to 1.5 m apart and face each other; set face explicitly at arrival when the approach direction is not the speaking direction.
- Walking speed is about 1.3 m/s, running 3 to 5 m/s: frames between points = distance / speed × fps. Too few frames looks like skating, too many like a crawl.

## Animation principles

- Anticipation: load before the action (hook_load before hook, a crouch before a jump, a breath before speaking).
- Follow-through and overlap: the action does not stop dead; add a pose after it (hook_follow) and let the head and arms settle a few frames after the body.
- Timing: fast actions take 4 to 8 frames, reactions follow 2 to 4 frames after the cause, holds of 10 to 30 frames let the viewer read a pose.
- Arcs and weight: lean the spine into a movement, sink the knees when landing, shift weight before a step.
- Secondary action: idle life (live='calm') keeps standing people from freezing; vary talk_a and talk_b while someone speaks; look_left and look_right show listening.
- Contact: drop=None keeps feet or knees on the ground; for chairs give drop the seat height.

## Interaction

- Hand a prop over by parenting it to one hand joint, then at the handover frame re-parent it with the world matrix kept and key it from there.
- For contact (a punch landing, a handshake) place the people so the hand reaches the target at that frame, capture that frame, then nudge x or y rather than the pose.
- Crowds: build three or four people, animate them, and repeat them with different colours; keep the 512-object limit in mind (about 50 objects per person).
