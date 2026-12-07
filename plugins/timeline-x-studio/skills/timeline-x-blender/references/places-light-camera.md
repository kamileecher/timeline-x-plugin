# Places, light and camera

## Building a place

- Start large and simple: ground, then the big shapes (tree line, walls, buildings), then middle detail (bushes, rocks, furniture), then small dressing near the camera. The camera sees mostly the middle distance; spend detail there.
- Forest: tx.ground with gentle hills, three to five tree prototypes of mixed kind and height, 50 to 120 trees scattered with gap 3 to 4 m around a clearing, then bushes and rocks closer in. Pines and birches read as northern, oaks as a park, dead trees as autumn or horror.
- Park or garden: flatter ground (hills 0.2 to 0.4), fewer, bigger trees, bushes along paths (scatter along a strip area), benches as box prototypes.
- Interior: a floor and walls from tx.box, furniture from boxes and lofts, tx.lights('interior'); keep doors 2 m high and tables 0.75 m so people match.
- Street or town: box buildings of varied heights along both sides, a darker road, lamps as point lights at night.

## Styles

- Low-poly or stylised: flat colours, rough 0.8 to 1, rocks unsmoothed; the tx tree, bush and rock models are this style.
- Clean product or architectural: white and grey materials, rough 0.3 to 0.5, tx.lights('studio') or 'overcast'.
- Night or horror: tx.lights('night'), a cold sky, warm practical lights near people, dead trees.
- Warm or nostalgic: tx.lights('sunset'), warm ground and leaf colours.
- Keep one palette: three or four main colours plus the people's clothes.

## Light

- One key light decides the mood: a SUN for outdoors (strength 3 to 4 for day, 2 to 3 at sunset, 0.3 to 0.6 for moonlight), area lights for interiors (1000 to 2000 W key, about half that for the fill).
- A low sun gives long shadows and drama; a high sun flat midday light.
- Light people from the side the camera sees, never only from behind unless the shot is a silhouette.

## Camera

- Lens: 24 to 28 mm for wide establishing shots, 35 to 50 mm for people, 85 mm and more for close-ups.
- Height: eye level (1.5 to 1.7 m) is neutral, low looks up at power, high looks down on weakness.
- Coverage for a dialogue: a wide establishing shot, a two-shot on a tx.focus target, close shots over each shoulder; cut on an action or a line, not in the middle of a still moment.
- Movement: a slow orbit (20 to 60 degrees over the shot) or a dolly gives life; a follow camera for a walk; keep two people on the same side of the 180-degree line between them.
- Keep cuts at least 1.5 s apart unless the action is fast.

## Looking at the result

- Capture the first frame, each beat and the last frame. Look for people too small to read, faces turned away, feet below or above the ground, a tree trunk through a person, an empty frame edge, light that leaves faces dark.
- After `studio_blender_scene_to_studio`, render a short 3D Studio video and look at frames of it before delivering: the conversion keeps geometry, keys, cameras and cuts, but 3D Studio's light and shadows differ from Blender's.
