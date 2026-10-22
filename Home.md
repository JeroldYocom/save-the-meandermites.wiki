# Save the Meandermites

A one-finger Android game about steering tiny, doomed, adorable creatures away from a flame. Permadeath Colony. Design principle: **slow the hands, keep the stakes.**

## Where we are
**Phase 0: first playtest done, pacing retuned, portals added (2026-10-22); waiting on a replay.** The deterministic simulation core (barrier, flame pull, The Catch, Spawn Portals, Breathe, win and loss) and a playable placeholder prototype are built and verified by machine: 43 simulation tests, 11 Unity tests, clean CI, and a fresh clone that imports and passes. The first playtest said the rescue moment works but one barrier could not keep up, so speed, barrier timings and the Catch were retuned (see the Feel Tuning Log) and Spawn Portals now fade in and release Mites one at a time. The new timings have not been judged yet. The question this phase exists to answer is whether pulling a Mite free at the last second feels good; nothing further gets built until that is answered.

**Not built yet:** enemies, panic, Super Barrier, Flame Pulse, terrain, abilities, scoring, Android builds.

Full status, repo map and resume steps: `docs/HANDOFF.md` in the repo.

## Map
| I want to... | Go to |
|---|---|
| Set up a machine | [[Environment Setup]] |
| Understand how the code is organised | [[Architecture Overview]] |
| Check a change by hand in the Editor | [[Verification Protocol]] |
| See why a constant is what it is | [[Feel Tuning Log]] |
| Record a playtest | [[Playtest Notes]] |
| Artist brief | [[Art Commission Brief]] |
| Composer brief | [[Audio Commission Brief]] |
| Merchandise | [[Merch Production Spec]] |
| Ship it | [[Release Checklist]] |

## Elsewhere
- Code and docs: https://github.com/JeroldYocom/save-the-meandermites
- Design documents: `docs/design/` in the repo (open-gaps addendum) and the GDD v3.1 linked from there.
- Architecture decisions: `docs/adr/` in the repo.

*Rule for this wiki: each fact lives in one place. Anything that must match the code at a given commit lives in the repo; this wiki holds the living, always-current reference and links back to the repo rather than copying it.*
