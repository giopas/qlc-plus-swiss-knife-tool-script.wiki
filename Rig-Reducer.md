# Rig Reducer

Build a show for a **smaller rig** from the big one: keep the fixtures you'll have, remove the others — and everything that used them is cleaned up. Optionally re-patch the kept fixtures. The result goes into the [[Show in Progress]]; the file you opened is never changed.

## Use it

1. Open the big show (📂 Open…) → **Rig Reducer** (side menu → 2 · Adapt a show).
2. Untick the fixtures you won't have (✓ Keep all / ✗ Keep none to start from either end).
3. Optionally edit **name**, **universe** and **address** of the kept fixtures (as QLC+ shows them, 1-based) — e.g. re-patch the pub rig to FLS/FRS/FLB/FRB/DR/LG from address 1. The chips above the table count **renamed** and **re-patched** fixtures apart.
4. **What Apply will do** appears on the right **as you tick** (no Preview click; *↻ Refresh* recomputes it). It is grouped and each group folds: fixtures removed, renamed / re-patched, fixture groups, functions, VC widgets, and the Workspace Doctor on the result (only *new* findings — renaming a fixture doesn't count as new). The footer sums it up next to the button: *Apply will −6 fixtures · −3 groups · −11 functions · ✓ no new Doctor errors*.
5. **✓ Apply to the show** — the reduced rig becomes a step of the [[Show in Progress]]; the next tools work on it. *Export a copy…* saves only a copy: choose where to save (default `<name>_v<N+1>.qxw`); the report `<name>_v<N+1>_reduce_report.txt` is saved next to it.

## What is cleaned up

| Where | What happens |
|---|---|
| Fixtures | removed from the patch |
| Fixture groups | heads of removed fixtures removed; a group left empty is removed |
| Scenes, Sequences | values of removed fixtures removed; a scene/sequence that had fixtures and has none left is removed; a sequence whose bound scene is removed goes too |
| EFX, RGB matrices | EFX entries removed (EFX left empty → removed); a matrix whose group is gone → removed |
| Chasers, collections | steps of removed functions removed; a chaser/collection that **lost** all its steps is removed (one that was already empty is left alone) |
| Scripts, shows | commands / items of removed functions removed |
| Virtual Console | buttons running a removed function and CueLists whose chaser is gone are removed; Level sliders lose the channels of removed fixtures (removed when none is left); frames stay where they are |
| 3D monitor | removed fixtures' items; meshes stay |

If the Doctor finds **new errors** in the result, nothing is exported. New warnings (e.g. *D009 address overlap* after a re-patch) are shown so you can fix them first.

## Example: festival → pub

*Festival_14fix* (6 ceiling spots + 8 floor PARs) → keep the 8 PARs: 6 fixtures, 3 groups, 11 functions (the ceiling-only scenes, chasers and a matrix), 6 VC widgets (the manual ceiling faders) and 672 scene value sets removed; the Doctor finds nothing new.
