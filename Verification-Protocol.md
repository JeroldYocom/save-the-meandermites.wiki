# Verification Protocol

Claude cannot see the screen, so after each chunk of work you confirm the things below in the Editor. Report failures in feel terms ("barriers feel sticky") and Claude translates that into constants and code.

Automated checks come first. If any of these fail, do not bother opening Unity:
- [ ] `cd Sim && dotnet test Meandermites.Sim.Tests --nologo -v minimal` exits 0
- [ ] `bash .claude/skills/sim-view-boundary/scripts/check-boundary.sh Assets/Sim` exits 0
- [ ] CI is green on the pushed commit

## Project opens
- [ ] Opens in 6000.6.7f1 with no red console errors
- [ ] Package Manager shows no tutorial packages
- [ ] `git status` is clean after opening (Unity should not have rewritten anything)

## Barriers (update after each barrier change)
- [ ] Placement is instant on touch-down
- [ ] A single barrier does not double-trigger on the same Mite (0.6 s trigger immunity)
- [ ] Hold upgrades a barrier in place without re-placing it
- [ ] A Mite turns 90 degrees and holds that heading for 2 s

## Flame and pull
- [ ] Pull strengthens as a Mite approaches
- [ ] Pull drops to half while a Mite is being held (The Catch)

## The Catch
- [ ] A Mite is caught at the catch radius
- [ ] It dies at 2.0 s if not rescued
- [ ] A barrier rescues it and flings it clear
- [ ] It arrives at 100% panic after rescue

## Breathe
- [ ] Slows play to 0.25 speed and the cooldown counts in sim time
- [ ] A replay of the same inputs gives the same outcome with Breathe used

## Determinism
- [ ] Same seed and inputs give the same debug-overlay state hash on two runs
- [ ] A different seed gives a different hash

Add a section for each new system as it is built. A section is only done when it has checks.
