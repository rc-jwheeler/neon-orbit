# Neon Orbit (v3)

A quiet, neon, space-themed transit builder. Draw glowing conduits between geometric stations; little capsule ships carry each cargo pod to a station of the **same colored shape**: cyan ● circle, magenta ■ square, yellow ▲ triangle, orange ◆ diamond. Lines use a separate, cooler palette (violet, blue, silver, green, bronze…) so they never look like a shape. Let one station get too crowded for too long and the run ends.

**Play:** https://rc-jwheeler.github.io/neon-orbit/  ·  pick a map with `?seed=123` (e.g. https://rc-jwheeler.github.io/neon-orbit/?seed=42)

Single file (`index.html`), Canvas 2D, no build step, no backend.

![Gameplay](preview.png)

## Modes

- **Play 5 levels**: First Light (25 pods, no phase stations) → Shifting Shapes (45) → Busy Orbit (70) → Rush Hour (120) → Neon Rush (180). Each level gets busier (faster pod ramp, more phase stations). Clear a level to move on; lose and you can retry that level as often as you like. After level 5 a **"You finished Neon Orbit"** screen shows your total, and your best 5-level total is saved on the device.
- **Endless mode**: the original open-ended run; your best endless score is saved too.

Both bests show on the title screen. There are no streaks, daily rewards, notifications, timers outside a run, or purchases.

## Controls (touch or mouse)

| Action | How |
|---|---|
| Zoom / pan | **Pinch** to zoom and **drag empty space** (or a line) to pan; on desktop, **mouse wheel** zooms around the cursor and dragging empty space pans. Zoom goes from 1× (whole map fits) to 3×; a run starts at about 1.4×, centered. A second finger cancels a line you are drawing. New stations that appear off-screen get a small colored **new** arrow at the edge. |
| New line | Drag from a station across other stations, release. 5 lines to start, +1 every 40 deliveries (up to 7). |
| Extend a line | Drag the small round **knob** at either end of a line onto more stations. Drag back over a station to un-add it. |
| Delete / redraw | **Double-tap** (or double-click) a line: a popup with a big red **Delete line** button and **Cancel** appears by your finger, and the sim pauses. Tap anywhere else to dismiss it. Long-press a line, or tap its chip at the top, still works too. **↶** brings a deleted line back with its ships. Redraws are free. |
| See where pods will go | **Tap a station** (or hover with a mouse). Everything dims and each waiting pod's route is drawn as an animated dashed path, in the pod's color, to its destination. Tap empty space or a line to clear. |
| Add a ship | Earn a 🚀 token every 20 deliveries (max 5 held). Tap **🚀**, then tap a line. Up to 3 ships per line; deleting a line refunds its extra ships. |
| Boost a conduit | **Tap a line** once (or ⚡ then tap a line). Uses one charge: +50% energy. The boost lands ~¼ s after the tap so a double-tap can't spend two charges. |
| Stabilize a phase station | Tap **❄**, then tap a dashed (phase) station: its shape is frozen for 10 s. |
| Undo last line edit | **↶** button or **Ctrl/Cmd+Z** |
| Pause / speed | **❚❚** (or Space) · speed button cycles **Chill (0.5×) / 1× / 2× / 3×**. Chill is the default; your choice is remembered. |
| Settings | **⚙** (pauses the game): **Screen shake** on/off, **Reduce motion** (stops pulsing/spinning animations and particles; defaults on if your device asks for reduced motion). Saved on the device. |

**Short lines = faster ships and more energy. Delete and redraw freely: double-tap a line.**

Each line's chip shows its energy and round-trip time (e.g. `⚡84% ⟳24s`). While you draw or extend a line, a live label shows the new round trip, energy drain and stop count (`⟳ 31s · −20%/min · 6 stops`). It turns amber past a 30 s round trip or 5 stops, and red past 40 s or 7 stops, with the hint *"Long line: slower ships, faster drain. Try a new line."* When a new station appears and a line slot is free, it pulses **+ start a new line here** for 8 s.

The simulation always pauses while you are drawing or have a line selected (dashed amber frame + "EDITING · PAUSED"). A short first-run hint (4 lines, including the short-lines tip) appears once (key `neonOrbit.hint2`, so players who dismissed the older 3-line hint see it again); "Got it" dismisses it for good (stored in localStorage).

## Rules

- **Map:** 600 units on the short side (was 420). The first stations sit in the middle 70% of the map at the same spacing as before, and later stations spread outward until the whole map is in play by about the 16th station.
- **Names:** every station gets a name (e.g. *Kepler Quay*, *Lyra Dock*), made fresh for each run. Names are cosmetic and don't affect the seeded map. They appear over each station, in the tap-a-station route hint and on the game-over screen.
- **Health bar** (footer): 100% minus the progress of the most overcrowded station's countdown; green → amber (≤ 60%) → red (≤ 30%). At 0 the run ends.
- **Stations** appear on a seeded map (circle, triangle, square; diamond later): every 30 s at first, ramping gently (1 s faster per minute) to every 18 s, up to 22 stations. Each is drawn in its shape's color.
- **Crowding:** a segmented ring around every station fills with its waiting pods against capacity 8, green → amber (over 60%) → red (over capacity). Over capacity, a pulsing red countdown ring empties over 25 s and a red arrow with the seconds left points at it from the edge of the play area; when it runs out the run ends (it recovers when the crowd clears).
- **Pods** are drawn as their destination shape, filled in that shape's color. They route over the whole network (Dijkstra over stations × lines; ride 1 per stop, board 0.5, alight 1.5, so a transfer costs 2). A pod **boards any ship whose remaining stops include a station strictly closer (by that cost) to a matching shape**, rides to the best of those stops and gets off there. Because every alight point is strictly closer than where the pod boarded, pods can't ping-pong. Routes are recomputed instantly on any edit, phase change or new station. Pods with no route turn gray and pulse, and their station gets a gray **?** badge.
- **Round-trip time** shown to the player = 2 × line length ÷ ship speed + about 0.5 s per stop, at full energy. Below 50% energy it's slower.
- **Ships** space themselves out: a ship won't leave a stop in the same direction until a sibling on the same line has had a head start (half the even spacing, max 6 s hold).
- **Energy conduits:** every line shows its energy as glow brightness, a bright core that fills the line in proportion to energy, and a % on its start knob and HUD chip. Energy drains while its ship moves (more on longer lines) and a little per pod moved, and slowly recharges (+0.3%/s) whenever the ship carries 2 pods or fewer. Below 50% the ship slows (down to 30% speed) and the line shows red dashes. Boost charges: start with 4, +1 every 4 deliveries and every 30 s (max 8).
- **Phase stations** have a **dashed outline**, a white ring timer, and a small filled icon of the shape (and color) they'll become next. They flip between the two shapes when the timer runs out. Pods heading there flash red in the last 3 s; on the flip, pods re-path immediately (and pods already waiting there that now match are delivered). Stabilizers: start with 2, +1 every 12 deliveries (max 4).
- Score = pods delivered. Each delivery also issues a ticket in **Orbital Credits (`₵`)**: base fare + hop/transfer bonus + distance bonus + on-time (smooth-service) bonus when pods clear before stations overcrowd. Live run revenue shows in the header; level-clear / finish / game-over screens show total `₵`, average fare, and whether you beat your best revenue (saved per mode in `localStorage`, backward-compatible with older saves).

## Notes

- **Deterministic:** seeded PRNG (mulberry32) and a fixed 60 Hz timestep with an accumulator. The same seed + same edits at the same sim tick give the same run. Station layout is generated in unit space, so topology and timing match across screens; absolute positions stretch to the screen's aspect.
- `window.__dbg` exposes a small test hook (`ff(seconds)`, `setZoom(z)`, `startLevel(n)`, `step(n)`, `addLine([ids])`, `addShip(lineId)`, `route(stationId, shape)`, `platCost(stationId, shape)`, screen coordinates of stations/knobs).
- Balance is still a guess, tuned once from the first playtest (v1.1 pacing pass):

  | | v1 | v1.1 |
  |---|---|---|
  | Station spawn | every 15 s | 30 s → 18 s (−1 s/min) |
  | Pod spawn per station | 6–12 s × max(.45, 1 − t/400) | 10–18 s × max(.55, 1 − t/900) |
  | Energy drain (moving) | .003 + .006·len/500 per s | .0015 + .003·len/500 per s |
  | Drain per pod moved | .004 | .002 |
  | Passive regen | none | +.003/s when ship carries ≤ 2 pods |
  | Boosts | start 3, +1 / 6 deliveries, +1 / 45 s, max 6 | start 4, +1 / 4 deliveries, +1 / 30 s, max 8 |
  | Station capacity / overcrowd timer | 6 / 14 s | 8 / 25 s |
  | Ship speed | 78 | 72 |
  | Lines | 5 | 5, +1 per 40 deliveries, max 7 |
  | Default speed | 1× | Chill (0.5×) |

  v2 (clarity pass) changes: pod spawns no longer plateau (10–18 s per station × 1/(1 + t/300)), max stations 18 → 22, 🚀 ship token every 20 deliveries. This is to offset the smarter boarding and extra ships.

  A scripted test player (greedy extend-nearest network, boosts lines under 35%) on 10 seeds lasted a median of ~137 s of sim time in v1, ~311 s in v1.1 and ~470 s (about 7.8 min; range 335–1091 s) in v2, where it also spends ship tokens on the busiest line. At Chill speed, 470 s of sim time takes about 15.7 min of real time.
- v3: 5 levels + finish screen + saved bests, settings (shake / reduce motion), larger map with zoom/pan, cleaner header (score, level progress, round controls, line chips on their own scrolling row), footer health bar, station names. The same test bot lasts about the same in endless mode (seeds 42/7/123/2024/999: median 522 s) and clears all 5 levels on 5 seeds (L5 at ~245 s of sim time).
- Still out of scope on purpose: orbits, wormholes, carriages, loop lines, dollar paywalls on editing.
