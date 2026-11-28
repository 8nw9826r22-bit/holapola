# Bronco Test Range

A small off-road proving ground for the 2021 Ford Bronco 2-door from Simflat (three.js, single `index.html`, no build step). Only the Bronco loads. Serve the folder statically (GitHub Pages works) or run `python3 -m http.server` and open http://localhost:8000. Floating orange labels mark every test area; the HUD shows the zone and surface under the car, the mini-map shows where you are, and the four squares are the wheels (green = grounded, orange = spinning/sliding, grey = in the air).

## Controls
W/S (or arrows) gas and brake/reverse: 50 %, **Shift** 100 %, hold **Z** for a 30 % crawl pedal. A/D steer, Space handbrake, E/Q shift (M = manual / auto), **X** transfer case 2H / 4A / 4H / 4L, **B** rear locker, **V** front locker, **G** front sway-bar disconnect, T traction control, L lights (off, DRL + tail, headlights; brake lights follow the pedal), N night, C camera (chase, bumper, side, drone), Enter respawn on the road. Chase camera: drag to orbit, wheel / pinch to zoom, double-click resets. Touch: sliders for GAS / BRAKE, buttons along the top for everything else.

## The range (about 200 m x 175 m; start on the road facing the rocks)
| Lane (x) | What it tests |
|---|---|
| Road (tarmac) | reference grip, braking, 0-60 |
| Gravel (-70) | loose surface, lower grip, more rolling resistance |
| Sand dunes (-46) | soft sand with three 0.8 m dunes; wheelspin digs in |
| Mud pit + hill (-22) | 0.35 m deep rutted pit, then a 6 degree mud hill; wheelspin digs in |
| Cobbles, boulder field (2) | 8-17 cm cobbles, then 0.3-0.5 m boulders |
| Washboard, whoops, cross-axle humps (26) | high-frequency vibration, 0.4 m whoops, diagonal 0.38 m humps that lift wheels (open diff vs locker, sway bar) |
| Rock climbs 12 / 22 / 32 degrees, side slope 18 degrees (50) | traction, torque, gearing, lateral sliding |
| Ledges 0.12-0.36 m, V ditch (74) | stepping over edges (tyre radius is 0.40 m), crossing a ditch |

## How it behaves
- **Terrain:** a height map (0.25 m cells) plus a surface map. Each wheel finds the ground under a tyre-sized circle, so a ledge or rock really lifts the wheel, and the slope under the contact patch pushes the car back or sideways like real weight on a hill. Wheels can leave the ground.
- **Suspension:** sprung body with heave, pitch and roll. Independent coil rates 35 kN/m front / 29 kN/m rear (about 1.3 Hz ride), 0.34 m travel, 0.28 / 0.45 damping (compression / rebound), bump stops, front sway bar (G disconnects it for more articulation).
- **Surfaces** (grip x, rolling resistance): tarmac 1.00 / 0.014, hard dirt 0.85 / 0.035, gravel 0.68 / 0.05, sand 0.58 / 0.16, mud 0.52 / 0.17, rock 1.08 / 0.03, cobbles 0.92 / 0.05. On sand and mud spinning the wheels digs them in (less grip, more drag) until you ease off; gravel does a little too.
- **Drivetrain:** same Bronco as Simflat: 2.3 EcoBoost curve (441 Nm, 224 kW), 10R60 ratios, 4.46 axle, torque-converter style launch with idle creep. Transfer case: 2H rear only, 4A on-demand clutch pack (6-50 % to the front when the rears slip), 4H and 4L fixed 50:50 (4L is 2.72:1). Both axles have true open differentials (torque equal side to side, so a lifted wheel starves the other one); B and V lock them. Traction control allows more slip on sand and mud.
- **On-road numbers (same model as Simflat):** 0-60 mph 6.2 s in 4A, 60-0 mph 42.8 m, about 0.77 g lateral.
- **Tried in the sim:** sand dunes and mud are not passable in 2H, are passable in 4A with speed, and in 4L with the 30 % crawl pedal; the 32 degree rock ramp needs 4H with speed; the cross-axle humps are easier crawled with the sway bar off and a locker on. These outcomes are tuned feel, not measured data: the grip, sinkage and rolling-resistance numbers for sand, mud and rock are my estimates.

## Credits and licence
Bronco model: "2021 Ford Bronco 2-door" by Ddiaz Design, **CC BY-NC-SA 4.0** (non-commercial, share-alike). Do not use it in anything commercial.
