# Upgrade to QLC+ 5.3

> **In one minute.** Upgrade to QLC+ 5.3 gives a show made with QLC+ 5.0 to 5.2 what a new show made in 5.3 has: folders in the function list, palettes, positions for moving heads, and a console page per group. Nothing is converted, and nothing is removed. Example: your old pub show opens in 5.3 as it always did. After the upgrade it also has folders and a page for each group of lights.

Give a show made with **QLC+ 5.0 to 5.2** what QLC+ 5.3 offers. An older show opens in QLC+ 5.3 as it is, so nothing has to be converted. What it lacks is what the 5.3 Show Wizard gives a new show: folders in the function list, palettes, positions on the stage, a page per group with XY pads. This tool adds them, step by step, in the [[Show in Progress]].

It only adds. Nothing is removed, your looks keep every channel, and the whole upgrade is one step in the History you can undo. The one exception is *Dimmer from palettes*, which is never ticked for you: it changes how some looks get their dimmer, and only when they play exactly as before.

The palettes of the *Palettes* step **do not drive the looks you already have**. Those looks keep their own values, so changing a palette in QLC+ does not change them. The palettes are there for new looks and for playing live from the console. To make some looks follow a Dimmer palette, tick *Dimmer from palettes* (below). See [[Swiss Knife and QLC#palettes-in-short]].

## Before you start

- An older show open in Swiss Knife.
- The upgrade only adds, apart from *Dimmer from palettes* if you tick it. The whole upgrade is one History step.

## Use it

The [[VC Visual Editor]] sends you here by itself when you add a knob, XY pad, speed dial or clock to a show saved before QLC+ 5.3: it shows a note with **Review the upgrade**. That only opens this screen; nothing is written until you tick steps and press Apply.

1. Open the show (Open…) and go to **Upgrade to QLC+ 5.3** (side menu, 5 · Check & fix). The guided route *Upgrade a show to QLC+ 5.3* on the Start screen takes you there after the Doctor.
2. Pick the QLC+ the show will run on, **For: QLC+ 5.3.1 (latest)** or **QLC+ 5.2.2**. With 5.2.2 the steps only 5.3 understands are greyed out. A show saved by QLC+ 5.3.0 counts as 5.3: the steps are the same.
3. Each card is one step, with what it would add. A card with *nothing to do* is greyed out.
4. Tick what you want. The footer says what Apply will do.
5. **✓ Apply to the show**. Then look at the new *Groups* page in the [[VC Visual Editor]], and save with Save as new file….

Palettes and positions need the fixture definitions (`.qxf`), because a palette is added only when at least one of your lights can follow it. When a definition is missing, the card says how many lights have one.

A show made by the QLC+ 5.3 Show Wizard already has all of this. The tool says so, points to [[Wizard Repair]] and offers only hiding and locking.

## The steps

| Step | What it adds | Ticked by default | QLC+ |
|---|---|---|---|
| Folders for the functions | Every function with no folder gets one, by what it does: *Looks/<group>*, *Chasers* (each chaser with the steps only it plays, in a folder of its own), *Effects/<group>* for RGB matrices and EFX, *Collections*, *Setlist* for the CueList chasers and their songs, *Safety* for the PANIC RESET and its scene, *Scripts*. QLC+ 5 shows the function list as a tree of these folders. Functions that already have a folder keep it. | yes | 5.2.2 and 5.3 |
| Palettes | *Dimmer Full*, *Half* and *Off*; the Shutter palettes your fixtures can take (*Shutter Open*, *Shutter Closed*, *Strobe Slow*, *Strobe Fast*); and a Color palette for each colour your looks use. Names and values are the Show Wizard's (Red is `#ff0000`, Amber `#ffbf00`), plus *Warm White*, *Cool White*, *Teal*, *Violet* and *Purple*, which the wizard doesn't have. A palette none of your lights can follow is left out, and so is one the show already has. Your scenes keep their own values: the palettes are there for you to use in QLC+. | yes | 5.2.2 and 5.3 |
| An All Fixtures group | A group with every light, laid out from the stage, when no group holds the whole rig. | yes | 5.2.2 and 5.3 |
| Group grids that follow the stage | A group's grid is what RGB matrices run across. The new grid has one row per line of fixtures, front first; a side column becomes its own row, as in [[Wizard Repair]]. It changes how your matrices run, so it is not ticked by default. | no | 5.2.2 and 5.3 |
| Positions on the stage | For moving heads: Position3D palettes for the stage centre, the audience and each musician model you placed in [[Stage and Meshes]] (a plain cube counts only when its name says it is a person, such as *Singer*). QLC+ 5.3 works out pan and tilt for every fixture from the stage. | yes | 5.3 only |
| A page per group | A new Virtual Console page, *Groups*, with one frame and a page for each group. You pick the page in the frame's header, so no Loopback universe is needed. Each page has an intensity slider, the group's looks in a solo frame (one at a time), its effects, PANIC RESET when the show has one, and an XY pad when the group holds moving heads. A scene a chaser plays never gets a button, so the Doctor's D007 has nothing to report. When a page is full the report says what did not fit. | no | 5.2.2 and 5.3 |
| Hide the page-switch fixtures | The 1-channel dimmers that switch frame pages are hidden in the 2D and 3D views. | yes | 5.2.2 and 5.3 |
| Lock the fixtures in 2D and 3D | Placed fixtures can't be dragged by mistake. | no | 5.3 only (5.2.2 ignores the flag) |
| Dimmer from palettes, where it fits | A look whose lit lights all have the same dimmer level takes that level from a Dimmer palette instead: *Dimmer Full* for 100%, *Dimmer 80%* and so on, made when the show has none at that level. Change the palette in QLC+ and those looks follow. Dark lights keep their 0, and the rest of the look stays as it is. See [Dimmer from palettes](#dimmer-from-palettes) below. | no | 5.3 only |
| Cross-universe fixtures for QLC+ 5.3.1 | A fixture that runs on into the next universe, such as a long pixel bar, keeps the addresses it has today. QLC+ 5.3.1 reads the old setting as *whole heads only* and would move some channels. The step writes *Fill*, the setting that keeps them. Only fixtures whose addresses would change are listed (the Doctor's D027). | yes | every QLC+ 5 |

**The XY pads** list their moving heads one by one. In QLC+ 5.3 they aim at a point on the stage floor, starting at the stage centre. In QLC+ 5.2.2 they work as plain pan and tilt pads, so the page still does something useful there. On a page whose group mixes moving heads with other lights, such as an *All Fixtures* group, the pad holds only the moving heads.

## QLC+ 5.3.1

Swiss Knife follows QLC+ up to version **5.3.1**. Two things changed in the files of that version, and Swiss Knife handles both:

- **Pages have no number in the file.** Swiss Knife gives each page one when it opens the show, so every tool finds its pages as before. Nothing to tick.
- **Fixtures that cross universes have a setting with two choices**, *Pixel* (whole heads only) and *Fill* (straight on). The step above writes *Fill* where the old setting would now give other addresses.

When nothing in the show reads differently in QLC+ 5.3.1, the screen says **Ready for QLC+ 5.3.1** at the top. A fixture that runs past channel 512 is listed under the cross-universe step and fixed in the [[Workspace Doctor]] (D026), because that choice changes the next universe.

The file keeps its page numbers and its version line. QLC+ 5.3.1 ignores the page numbers, QLC+ 5.2.2 and 5.3.0 need them, and QLC+ writes its own version the first time you save the show there.

When a show was saved by a QLC+ newer than 5.3.1, the screen says so at the top. The steps still work; check the result in QLC+.

## What it doesn't do

- It never makes scenes that set only colour or only position. Swiss Knife's own scenes keep declaring every channel of their fixtures, so they never leave a channel set by a scene you played earlier. After *Dimmer from palettes*, a moved look still sets its dimmer: the palette sets it. Positions come as palettes and XY pads.
- No BPM speed dial. In QLC+ 5.3 it only drives functions set to follow the beat, and Swiss Knife's chasers run on time.
- Folder names are in English, like the Show Wizard's.

## QLC+ 5.2.2 and 5.3 on the same show

When the same show also has to run on a computer with QLC+ 5.2.2, the [[Workspace Doctor]] lists what 5.2.2 would ignore (**I008**): Position3D palettes and the scenes that use them, locked fixtures, XY pads in floor mode or with only a fixture group, speed dials that set the BPM, and EFX with dimmer control. The rest of the show works in 5.2.2.

## Asking Claude

When Claude is connected (see [[Connect Claude to Swiss Knife]]), ask it to upgrade a show to QLC+ 5.3. The `upgrade_show` tool without steps lists what each step would add; with steps it applies them. See [[Claude Tools]].

## Dimmer from palettes

This step moves the dimmer of some looks into Dimmer palettes, so you can change their level in QLC+ in one place. A palette holds one level for every light it reaches, so it only fits a look whose lit lights all sit at the same level.

- **Which looks move.** Every lit light of the look sets its dimmer to the same level, for example all PARs at 100%. A chase step with one light at 100% and the others at 0 moves too: the dark lights keep their 0, which wins over the palette.
- **Which looks stay.** Looks with lit lights at different levels (front at 100%, back at 60%), looks with a light Swiss Knife has no definition for, the PANIC RESET, looks that belong to a sequence, layer looks and looks that already use palettes. The card lists how many stay, and why.
- **Checked one by one.** Before a look moves, Swiss Knife works out what it sends to every channel before and after. If anything would differ, the look stays as it was.
- **How many to expect.** On a band show whose looks mix levels, few looks move: between 1 in 6 and 1 in 8 on the test shows. On a show built with flat looks, most move.

After the step, [[Brightness]] can scale these looks through their palettes (*Also scale the Dimmer palettes*), the Doctor counts the palette's channels as declared, and the [[Function Porter]] writes the palette's level back into a look it brings to another show, so the look plays the same there.

## If it does not work

- **I use QLC+ 5.2.2 on stage.** The rest of the show works there. The Doctor lists what 5.2.2 would ignore (I008), such as Position3D palettes, locked fixtures and speed dials that set the BPM.
- **My folder names are in English.** The upgrade writes English folder names, like the Show Wizard does.
- **There is no BPM speed dial.** In QLC+ 5.3 the speed dial only drives functions set to follow the beat, and Swiss Knife's chasers run on time.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: palette, moving head, fixture group, Virtual Console, BPM, chaser.
