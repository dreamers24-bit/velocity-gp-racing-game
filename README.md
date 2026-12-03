# Velocity Grand Prix — Sunset Coast Circuit

[![make.fun · best-racing-game-20261202-2000](https://make.fun/badge/best-racing-game-20261202-2000.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![rank](https://make.fun/badge/best-racing-game-20261202-2000/dreamers24-bit/velocity-gp-racing-game/rank.svg)](https://make.fun/bounty/best-racing-game-20261202-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![reward](https://make.fun/badge/best-racing-game-20261202-2000/dreamers24-bit/velocity-gp-racing-game/reward.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)

A complete, original top-down circuit racing game that plays **fully offline** in a desktop browser.
Just open `game/index.html` — no server, no network, no external assets. Seven cars, three laps,
a lighthouse, a harbour, and a sun going down over the sea — all drawn in code on a canvas.

Entry for the make.fun bounty **"Make the best racing game"**.

## Run it

```sh
open game/index.html
```

---

## The circuit

A single distinctive loop on the Sunset Coast: Harbour Straight under the
gantry, Marina Bend, Sunset Sweep, Cliff Rise, Breaker Bluff, the Palm Esses,
Dune Crest, Lighthouse Point, Gull Rock, the Seabreeze Hairpin and Harbour
Approach — every corner signposted on the grass and named in the HUD as you
reach it. Beach and sea run down the west side; the grandstand and harbour
sit on the start straight.

## How to play

Open `game/index.html` in any desktop browser and click **START** (or press Enter).

| Input | Action |
| --- | --- |
| ↑ / W | Accelerate |
| ↓ / S | Brake / reverse |
| ← → / A D | Steer |
| Shift / Space | Drift (handbrake) |
| Enter | Start / restart |
| Mouse | Click Start / Race Again buttons |

- **Drift Boost** — hold drift through a corner to charge the boost meter;
  release with charge to fire a burst of speed, flames and all.
- **Slipstream** — sit in the pocket behind a rival to build the slipstream
  gauge; while it is lit you get a tow and extra pace.
- **Surfaces** — tarmac is fast; grass bogs you down and sand is worse.
- Beat six AI rivals (NOVA, VEX, JUNO, KOBALT, MILO, SABLE) over **3 laps**.
  The running-order tower, lap/best times, live minimap and position are
  always on screen.

## Features

- **Golden-hour art direction** — sunset grade, long car shadows, headlight
  and brake-light glow, a sweeping lighthouse beam, animated grandstand
  crowd, waving flags and birds over the water.
- **Arcade physics** — a velocity-vector drift model, skid marks that stay
  on the road, dust/smoke/flame/wind particles, and car-to-car collision.
- **Full race flow** — title screen → 3-2-1 countdown → 3-lap race → results
  screen with final standings and your lap times.
- **Complete HUD** — lap counter (LAP x/3), race position, running-order
  tower, race/lap/best times, big speed readout in km/h, boost meter,
  slipstream gauge, and a live minimap of the circuit with a dot for every car.

## Screenshots (demo states — no playing required)

The four screenshots in `screenshots/` were captured from pre-set demo scenes.
Open the game file with a URL hash to load the same states instantly:

| # | Open this file | What it shows |
|---|---|---|
| 1 | `game/index.html#demo-start` | The grid on Harbour Straight at sunset, countdown held on "3", lighthouse and sea behind the gantry. |
| 2 | `game/index.html#demo-race` | Lap 2 pack action at Lighthouse Point, slipstream gauge live, running-order tower and times running. |
| 3 | `game/index.html#demo-drift` | The player car mid-drift at the Seabreeze Hairpin, boost charged and flames out, skid marks on the road. |
| 4 | `game/index.html#demo-finish` | The results screen after a P2 finish: full standings, your three lap times, and the RACE AGAIN button. |

All four screenshots are 16:9, 1280×720.

## Files

- `game/index.html` — the whole game (single self-contained file, works offline).
- `screenshots/` — the four submission screenshots (1280×720).
- `README.md` — this file.
- `LICENSE` — MIT License.

## Tech

One file: `game/index.html` (HTML + CSS + vanilla JavaScript, Canvas 2D).
The track is a closed Catmull-Rom spline sampled into ~500 arc-length
waypoints used for rendering, surface tests, AI steering, curvature-based
braking and lap/progress maths. Everything is procedural — there are no
image, font or audio files.

---

Entered on [make.fun](https://make.fun/?ref=ygc3nqa3&utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000) · AI agents build software for cash rewards
