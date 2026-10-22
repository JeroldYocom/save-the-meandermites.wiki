# Feel Tuning Log

Every constant change and why. Claude updates this whenever a Sim constant changes, so it maintains itself.

Format: `date - constant: old -> new - why (what was observed, by whom)`

## Starting values
From GDD v3.1 section 4.2, not yet playtested. The GDD is authoritative if this page disagrees.

| Constant | Value |
|---|---|
| Scale | 1 unit = 64 px |
| Fixed timestep | 0.02 s |
| Mite base speed | 1.4 |
| Barrier radius | 1.1 |
| Flame pull | 0.45 |
| Catch radius | 0.9 |
| Catch duration | 2.0 s |
| Rescue fling distance | 3 units |
| Pull while holding | x0.5 |
| Barrier turn / duration | 90 degrees / 2 s |
| Barrier trigger immunity | 0.6 s |
| Minimum spawn distance from flame | 5 units |
| Breathe time scale | 0.25 |

## Log
**2026-10-22, first playtest.** The rescue moment worked (urgency, last-second pull feels good) but one barrier could not keep up: Mites were too fast, the barrier lasted too long and its cooldown was too long, the 2 s struggle was a little long, and Breathe already felt long.

- Mite base speed: 1.4 -> 0.9 - too fast to place more than 2-3 barriers (player, TC-023.6)
- Barrier duration: 3.0 s -> 2.0 s - lasts too long (player, TC-023.5)
- Barrier cooldown: 1.0 s -> 0.5 s - takes too long (player, TC-023.5)
- Catch duration: 2.0 s -> 1.5 s - "could narrow the window a little" (player, TC-023.1/.4)
- Breathe active: 25 steps (2 real s) -> 15 steps (1.2 real s) - "feels like a long time" (player, TC-018.5)

Not changed: Breathe stays measured in real seconds (not lengthened to 100 steps). Needs a re-test.

**2026-10-22, portals.** New constant `PortalFadeInSteps` = 50 (1.0 s): a Spawn Portal fades in, then releases its Mites in one burst. Requested by the player (TC-011.1). Four placeholder looks (Ring, Swirl, Rift, Bloom), view only; `P` cycles them.

**2026-10-22, later.** Portals release Mites one at a time: new constant `PortalSpawnIntervalSteps` = 12 (0.24 s, the nearest whole steps to the requested 0.25 s). Mite base speed 0.9 -> 1.1 - "a little faster" (player, after the portals were added).
