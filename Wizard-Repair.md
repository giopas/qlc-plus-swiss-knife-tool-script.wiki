# Wizard Repair

> **In one minute.** Wizard Repair finishes a show made by the Show Wizard of QLC+ 5.3. The wizard builds a whole show in a few steps but leaves some things undone, such as effects that never become chasers and a PANIC RESET that is missing. Example: you let the wizard make a show for your six lights. Wizard Repair lists what is missing, you tick the ones you want, and the show is ready for the gig.

Finish a show made by the **Show Wizard of QLC+ 5.3**. The wizard builds a whole show in a few steps, but it leaves some things undone. Wizard Repair finds them and fixes the ones you tick, in the [[Show in Progress]]. It only adds functions, buttons and flags, and re-lays group grids: nothing is removed, and every repair is one step in the History you can undo.

## Before you start

- A show made by the QLC+ 5.3 Show Wizard, open in Swiss Knife.
- Wizard Repair only adds functions, buttons and flags, and re-lays group grids. Nothing is removed, and the whole repair is one History step.

## Use it

1. Open the show the wizard made (Open…) and go to **Wizard Repair** (side menu, 5 · Check & fix). The guided route *Finish a QLC+ wizard show* on the Start screen takes you there after the Doctor.
2. Each card is one repair, with what it found. A card with *nothing to do* is greyed out.
3. Tick what you want. The footer says what Apply will do.
4. **✓ Apply to the show**. Then look at the Virtual Console in the [[VC Visual Editor]] and move or rename what you like.

A show that was not made by the wizard has nothing to repair; the [[Workspace Doctor]] checks it.

## The repairs

| Repair | What it does | Ticked by default |
|---|---|---|
| Effects the wizard lost | QLC+ 5.3.0 builds the step scenes of *Color Rainbow*, *Split Color* and *Strobe Chase* but never adds the chaser, so these effects exist only as loose scenes. The chaser is built from them with the timing the wizard meant: 500 ms fade and 1 s hold for the rainbow, 200 ms and 500 ms for the split, 80 ms steps for the strobe. | yes |
| Palettes that do nothing on some fixtures | A Shutter palette asks for one exact capability preset (*Strobe slow to fast*). A fixture whose strobe is described another way, such as a Clay Paky Sharpy (*Strobe frequency range*) or a GLP JDC1, gets nothing, so *Strobe Slow* and *Strobe Fast* do nothing on it. A Color palette sets colour mixing only, so a colour-wheel fixture stays as it is. These fixtures get the values that do the same: their own strobe range at the same speed, the nearest slot of their colour wheel. | yes |
| PANIC RESET on every page | The wizard gives only *Blackout*, which leaves effects running. A PANIC RESET script stops every function and puts every fixture at rest (the Doctor's D008 recipe), with a red button next to *Blackout* on each page of the wizard's frame. | yes |
| Buttons for what is off the console | RGB matrices, the musician key positions, *Audience Sweep*, *Dimmer Full* and *Half*, *Blinder Hit* and the rebuilt effects get buttons on their group's page, one row per kind (effects, matrix, positions, looks), in the free space below the page buttons. When a page is full the report says what did not fit. | yes |
| Group grids that follow the stage | A group's grid is what RGB matrices run across. The wizard builds it from depth alone, so fixtures on the side columns end up in an order that makes a chase jump from one side to the other. The new grid has one row per line of fixtures, front first; a row runs left to right as seen from the audience, and a side column becomes its own row running front to back, so a chase runs the same way on both sides. *All Groups* is built from the groups' lines. | yes |
| Hide the page-switch fixtures | The 1-channel dimmers on the Loopback universe that switch the frame's pages are hidden in the 2D and 3D views (the wizard usually hides them already). | yes |
| Lock the fixtures in 2D and 3D | Placed fixtures can't be dragged by mistake. QLC+ 5.3 only; 5.2.2 ignores the flag. | no |
| Captions on the gobo buttons | The gobo picture buttons get the gobo's name (from the fixture definition), useful in lists and the web interface. QLC+ draws the name over the picture. | no |

## What the Doctor says about a wizard show

Swiss Knife reads the wizard's *palette scenes* (a fixture group and a palette, no channel values) and works out what they set, the way QLC+ does. The [[Workspace Doctor]] reports:

- **I004** layer scenes: colour, gobo or shutter buttons that set one family of channels on purpose, to be combined. They are not LTP bleed and are never filled in.
- **I005** wizard functions on no button, folder by folder: what *Buttons for what is off the console* places.
- **I006** the page-switch fixtures. They are not lights: they stay out of the rig lists, Compare's patch and the [[Show Paperwork]], and the [[Rig Reducer]] always keeps them.
- **I007** an effect the wizard never created: what *Effects the wizard lost* builds.
- **D020** a palette that sets nothing on its fixtures, with a pointer here when Wizard Repair can add the values.

## Other tools on a wizard show

- [[Rig Reducer]]: when a whole group goes, its page is removed from the wizard's frame with its page button and page-switch scene, and the other pages move up. XY pads and palette scenes are cleaned.
- [[Function Porter]]: a palette scene brings its group (built from the ported fixtures) and its palettes; an equal palette in your show is reused.
- [[Compare]] and the [[Dictionary Manager]] drafts read what a palette scene does.

## Asking Claude

When Claude is connected (see [[Connect Claude to Swiss Knife]]), ask it to finish a wizard show. The `wizard_repair` tool without steps lists what each repair would do; with steps it applies them. See [[Claude Tools]].

## If it does not work

- **A repair is not ticked.** Two are off by default: locking the fixtures in 2D and 3D, and captions on the gobo buttons. Tick them if you want them.
- **The locked fixtures can still be dragged in QLC+ 5.2.2.** The lock is a QLC+ 5.3 flag. QLC+ 5.2.2 ignores it.
- **I want it undone.** Open the History and undo the step.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: scene, chaser, PANIC RESET, Virtual Console, palette, gobo, fixture group.
