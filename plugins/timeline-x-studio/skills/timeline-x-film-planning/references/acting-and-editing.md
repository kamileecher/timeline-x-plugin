# Acting, coverage plans and the editor's pass

## Direct the performance, not only the action

- A line has three beats: the thought before it (about half a second of a
  look, a breath or a small move), the line, and what it leaves on the face.
  Write the before and after into the action beat, or the model starts and
  stops the face exactly on the words.
- The listener is acting too. Give them a reaction beat: a blink, a held look,
  a swallow, a glance away. Never leave a listener frozen while the other
  speaks.
- In a group reaction, stagger the people by 0.3 to 0.5 s; everybody turning at
  once looks mechanical.
- Name who does what with which hand, and keep the hand on the object through
  the shot: pick up, hold, put down. Say how many people are in frame.
- Keep one emotion change per shot. A change that needs two steps (surprise,
  then anger) needs two shots or a cut-in.
- Describe visible behaviour, not inner states: "her jaw tightens, she looks
  at the floor" rather than "she feels betrayed".

## Coverage plans

Pick one plan per scene before writing shots, then make the shots fit it:

- **Dialogue, two people:** establishing or two-shot, over-the-shoulder on
  each, singles closer as the scene heats up, a reaction before the answer.
- **Dialogue, three or more:** a master that shows the geometry, then pairs;
  never more than two talking faces in one shot.
- **Entrance:** wide of the place before the person, the person entering,
  their point of view, a reaction from who is already there.
- **Walk and talk:** a leading or following two-shot; cut to singles only at a
  turn or a stop.
- **Phone call:** one scene per place with the same span, alternating singles,
  cut on the listener as often as on the speaker.
- **Discovery:** the character looks, point-of-view or insert of what they
  see, back to the face for the reaction.
- **Chase or travel:** wide for geography, close tracking for effort, inserts
  of feet, wheels or hands, keep screen direction constant.
- **Parallel action:** alternate two places with a shared rhythm; shorten the
  shots as the two lines converge.
- **Reveal:** start close on a detail and widen, or start wide and push in.
- **Montage:** one action per shot, a clear visual link between shots (shape,
  movement, colour), no dialogue.
- **Orbit or hero moment:** one move around the subject, at most once per
  scene.
- **Quiet beat:** a single held shot with one small action and room tone.

## Why a cut happens

Name the motivation in edit.cuts: a look (cut to what is seen), a line (cut to
who answers or who it hurts), an action (cut on the movement, a match cut), a
sound (cut on the door or the shot), a reveal (cut to show what was hidden), a
time jump (dissolve or fade), or rhythm (a montage beat). A cut with no reason
is the first one to remove.

## The editor's pass

After the takes are delivered and the rough cut is on the Timeline with
`assemble_film_rough_cut`:

1. Trim each take to its clean range: drop warm-up frames, frozen tails and
   any frames that contradict the plan.
2. No shot shorter than 1.5 s unless it is an insert in a fast montage.
3. Snap cuts to the music beat only backwards and by at most 0.35 s; never
   stretch a performance to reach a beat.
4. Fit the music to bars at the start and the end of the scene, and duck it
   under dialogue.
5. Keep room tone under the whole scene so cuts in the sound are not heard.
6. Look at the whole cut once, fix what reads wrong, look again. Stop after two
   rounds and tell the user what is left.
