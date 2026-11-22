# Rig Reducer

> **In one minute.** Rig Reducer makes a show for fewer lights. You tick the lights you will have, and everything that used the others is removed, so the looks and buttons that are left still work. Example: the festival show has 14 lights, 6 on the ceiling and 8 on the floor. The pub has only the 8 floor lights, so you keep those and the 6 ceiling lights go, with the scenes that only they used.

Build a show for a **smaller rig** from the big one. You keep the fixtures you'll have and remove the others, and everything that used them is cleaned up. You can also re-patch the kept fixtures. The result goes into the [[Show in Progress]], and the file you opened is never changed.

## Why not delete the lights in QLC+?

You can, and for one or two lights it is quick. QLC+ removes the light from the patch, but what used it stays: scenes with nothing left in them, chasers whose steps play empty scenes, buttons that do nothing, sliders with no channels. You then find and remove them by hand. QLC+'s Fixture Remap does not help here, because it needs somewhere to send every light. Rig Reducer removes the lights **and** everything that depended on them (the table below), then the Doctor checks the result. See also [[Swiss Knife and QLC]].

## Before you start

- Open the big show first.
- Know which lights you will have, and the new DMX addresses if you will set them again.
- The file you opened is not changed. The reduced rig becomes a step of the show in progress.

## Use it

1. Open the big show (Open…) and go to **Rig Reducer** (side menu, 2 · Adapt a show).
2. Untick the fixtures you won't have. ✓ Keep all and ✗ Keep none let you start from either end.
3. If you like, edit the **name**, **universe** and **address** of the kept fixtures (as QLC+ shows them, 1-based). For example, re-patch the pub rig to FLS/FRS/FLB/FRB/DR/LG from address 1. The chips above the table count **renamed** and **re-patched** fixtures separately.
4. **What Apply will do** appears on the right **as you tick**, with no Preview click (*↻ Refresh* recomputes it). It is grouped, and each group folds: fixtures removed, renamed / re-patched, fixture groups, functions, VC widgets, and the Workspace Doctor on the result (only *new* findings, so renaming a fixture doesn't count). The footer sums it up next to the button: *Apply will −6 fixtures · −3 groups · −11 functions · ✓ no new Doctor errors*.
5. **✓ Apply to the show** makes the reduced rig a step of the [[Show in Progress]], and the next tools work on it. *Export a copy…* saves only a copy. You choose where (default `<name>_v<N+1>.qxw`), and the report `<name>_v<N+1>_reduce_report.txt` is saved next to it.

## What is cleaned up

| Where | What happens |
|---|---|
| Fixtures | Removed from the patch |
| Fixture groups | Heads of removed fixtures are removed, and a group left empty is removed |
| Scenes, Sequences | Values of removed fixtures are removed. A scene or sequence that had fixtures and has none left is removed, and so is a sequence whose bound scene is removed |
| EFX, RGB matrices | EFX entries are removed (an EFX left empty goes too). A matrix whose group is gone is removed |
| Chasers, collections | Steps of removed functions are removed. A chaser or collection that **lost** all its steps is removed (one that was already empty is left alone) |
| Scripts, shows | Commands and items of removed functions are removed |
| Virtual Console | Buttons running a removed function and CueLists whose chaser is gone are removed. Level sliders lose the channels of removed fixtures (and are removed when none is left). Frames stay where they are |
| 3D monitor | Items of removed fixtures are removed; meshes stay |

If the Doctor finds **new errors** in the result, nothing is exported. New warnings (for example *D009 address overlap* after a re-patch) are shown so you can fix them first.

## Example: festival to pub

*Festival_14fix* has 6 ceiling spots and 8 floor PARs. Keeping the 8 PARs removes 6 fixtures, 3 groups, 11 functions (the ceiling-only scenes, chasers and a matrix), 6 VC widgets (the manual ceiling faders) and 672 scene value sets. The Doctor finds nothing new.

## Asking Claude

When Claude is connected (see [[Connect Claude to Swiss Knife]]), you can ask it to shrink a rig in plain language. It lists the fixtures, shows a preview of what would be removed, and can rename fixtures as part of the same step. The result is saved as a new file.

## If it does not work

- **Nothing is exported.** The Doctor found a new error in the result. The list on the right names it. Fix that first, or keep the light it needs.
- **A warning about overlapping addresses (D009) after I re-patched.** Two lights now sit on the same channels. Change one address in the table and the warning goes.
- **A look or button I wanted has gone.** A function whose lights are all removed is removed too. Keep at least one light it uses, or undo the step in the History.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: fixture, patch, address, universe, scene, chaser, fixture group, Virtual Console, Workspace Doctor.
