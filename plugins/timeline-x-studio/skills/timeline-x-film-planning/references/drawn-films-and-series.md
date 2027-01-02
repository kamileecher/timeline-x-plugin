# Drawn films and series

Read this for anime, cartoons and other drawn films, for a series with a fixed
cast, and for fights. It adds to the manifest rules; it replaces none of them.

## One look for the whole series

Write visual_bible.style from what can be drawn: medium, line weight and
colour, how many shading tones and whether their edges are hard, how
backgrounds are painted, grain. Leave out words nobody can draw, such as epic
or cinematic. Name every colour of the palette and which light makes it. Put
what must never appear into global_rules: other shading, other seasons, blur.
Set output_style to animation. When the user shows frames they like, describe
what those share; do not copy a show's cast or a studio's designs.

Do not change style, palette or global_rules inside a series. Another time of
day is a location variant, not another look. When saving is requested, save the story with its bible and
character pictures through `save_film_script` and
`add_film_script_reference`, so each episode starts from the same people.

## People who stay themselves

Give every main character one mark that reads in outline: a mask, a scarf, a
streak of white hair, arrows in the back. Write descriptor_text in drawing
order: size, hair, face, clothes from top to bottom, feet, the mark. Write the
mark into continuity_rules as well, with the word every: "the white streak
shows in every picture of her head". The take review lists those rules as
must_show, and models do drop such marks between shots. When something changes
for good, a wound or a lost sleeve, add a look and name what is gone, or it
comes back.

Make one character sheet each and keep it. Another sheet is another person.

## Rhythm

- Fights: shots of about one to one and a half seconds, several in one video
  with cuts inside. Every blow aims at a body and lands or is stopped.
- Feeling: one held shot of three to five seconds.
- Jump between far and near; two shots of one size in a row look like a fault.
- Hold a quiet moment right before the hardest hit.
- Speed is speed lines, flying snow or dust and held poses, not motion blur.
- For a quick exchange, hold the speaking pose through the stressed word,
  then let the listener react. For sustained speech, follow the timed breakdown
  in [screenplay development](screenplay.md). Cut on a change of thought or
  pose and keep the listener’s mouth still.
- What breaks stays broken in every later shot: carry it in prop_states and
  character looks.
- End a video on a readable picture when the next one starts from it.

## Order of work

1. Beats, then the shot list with times, sizes and cuts.
2. One short test video with one character and one place. Judge the drawing,
   the mark and the number of cuts before anything else is made.
3. All videos of the film as cheap takes, each reviewed against must_show.
4. Repairs of single shots, then the finished versions of approved takes.
5. Rough cut, sound, music on the hits, silence before the turning line.
