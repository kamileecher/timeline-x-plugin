# Buildings, roads and vehicles

## Buildings

tx.building(name, at=(x, y), size=(width, depth), floors, floor_height=3.0, style, face, wall, trim, glass, roof_color, accent, roof, seed) builds one building as one mesh (one 3D Studio object, so a whole street stays far under the object limit).

- style: house (two floors, gable roof, chimney), apartment (floor ledges, sills, flat roof with parapet), office (glass bands, more floors), shop (shop window, awning and sign on the ground floor), warehouse (few high windows, a large door).
- face: the direction the front door looks, in degrees (0 = +X). Buildings on the north side of a street along X face -90, on the south side 90.
- roof: flat or gable; the default follows the style.
- The building sits on the lowest ground under its corners, so it never floats on a hill.
- Real sizes: a floor is 2.8 to 3.5 m, a house 8 to 12 m wide, an apartment block 12 to 30 m, a shop front 6 to 12 m. A door is 2.2 m high; people are 1.6 to 1.9 m.
- Vary a street: alternate styles, widths and floor counts with a seeded random choice, leave 1.5 to 4 m gaps, and pick wall colours from one palette of four to eight close colours.

Set the building line back from the road: road half width + sidewalk + about 1.5 m + half the building depth.

## Roads

tx.road(name, points, width=7, sidewalk=2.2, markings=True) lays a road along a smooth curve through the points, with kerbs, raised sidewalks and dashed centre lines, following the terrain. Keep curves gentle: a curve radius below the road's half width plus the sidewalk folds the inner edge.

tx.lane(road, offset, start, end, reverse=False, begin=0, finish=None) returns a drive path along that road at constant speed: offset -width/4 is the right-hand lane in the road's direction, reverse=True drives the other way (still on the right of its own direction), begin and finish cut a stretch in metres. Speed = metres / (end - start) × fps: 8 to 14 m/s in town, 20 to 30 m/s on a highway.

## Vehicles

tx.vehicle(name, kind, color, at, face) makes a vehicle from a root empty, a body mesh and four wheel objects (six objects). kind: car, hatchback, suv, pickup, van, bus, truck. They have real sizes (a car 4.4 m, a bus 11 m) with headlights and tail lights.

tx.drive(vehicle, path, ease=True, bank=0) drives it: path is [(frame, x, y), ...] (from tx.lane or written by hand). The heading follows the curve, the wheels turn with the distance, the height follows the ground, ease slows into the first and last point. A stop is two points at the same place: [(1, -60, -2), (90, -15, -2), (170, -15, -2), (300, 25, -2)] drives, waits from frame 90 to 170, then goes on.

## Traffic without collisions

- Two vehicles in the same lane must never be at the same place at the same frame. Before keying, work out where each one is at the frames where their paths meet; a stopped bus blocks its lane, so traffic behind it waits or the faster vehicle starts ahead of it.
- Oncoming traffic uses reverse=True on the same road; it never meets the other direction.
- Parked vehicles stand at the kerb (offset about ±(width/2 - 1.1)) and out of moving lanes and camera paths.
- People cross only where no vehicle passes during the crossing frames.

## Cameras in a street

- Cameras stand in open space: on the road, the sidewalk or above the roofs, never inside a building line (check the camera position against the building rows) and never where a vehicle will pass.
- A street establishing shot: low and long down the road (24 to 28 mm, 4 to 8 m high). A follow shot: tx.follow behind and to the side of the vehicle with lag 0.2 to 0.4. A pedestrian's view: eye height on the sidewalk.
- Capture the frames where vehicles pass the camera or each other before converting.
