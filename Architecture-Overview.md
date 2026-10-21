# Architecture Overview

The game is two layers, and the boundary between them is the most important rule in the project.

| Layer | Where | Rules |
|---|---|---|
| **Sim** (`Meandermites.Sim`) | `Assets/Sim/` | Plain C#. **No `UnityEngine`.** Fixed 0.02 s step. Seeded RNG only. No wall clock. Owns all gameplay state. |
| **View** (Unity) | everything else under `Assets/` | Feeds input into the Sim, renders what the Sim reports. Owns sprites, audio, particles, UI. |

## Why
1. **Determinism.** Daily Challenge (date-derived seed, no server) and Replay need identical inputs to give identical outcomes. A pure Sim gets that structurally.
2. **Verifiability.** The Sim is tested with `dotnet test`, no Editor and no Unity licence.
3. **Cheap CI.** A test run takes about a minute.
4. **Data-driven content.** New Mite types are data, not classes, which the chapter model needs.

## How it is enforced
- The same files in `Assets/Sim/` compile twice: Unity (via `Meandermites.Sim.asmdef` with `noEngineReferences`, so an accidental `UnityEngine` reference is a compile error) and `dotnet` (`Sim/Meandermites.Sim.csproj`).
- A boundary linter (`check-boundary.sh`) greps for `UnityEngine`, `Time.deltaTime`, unseeded `Random`, wall-clock reads, and warns on `Dictionary`/`HashSet` declarations whose iteration order could leak into the Sim.
- Determinism tests compare a state hash after N steps. Every new piece of Sim state must be folded into `StateHash()`.

## Breathe
Breathe state (active flag, remaining steps, cooldown in sim time) lives **in the Sim** and is a recorded input. Unity only reads it to decide how fast to pump fixed steps, and owns `Time.timeScale` for presentation effects only. This corrects GDD v3.1 section 15.1; see the open-gaps addendum in the repo.

## Scene-light
Claude cannot open the Editor, so build from code: a bootstrap scene that instantiates things beats a hand-wired hierarchy.

## Decisions
See `docs/adr/` in the repo. ADR 0001 covers the Sim/View split.
