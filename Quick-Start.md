# Quick Start

> **In one minute.** Quick Start builds a new show from the lights you have. You say which lights and how many, drag them onto a stage plan, and it makes the looks, the effects, the groups, a PANIC RESET button and the Virtual Console. Example: a band of five plays a pub with six PAR lights and has no show file yet. In about five minutes there is a show to open in QLC+ and press buttons on.

Generate a ready-to-run QLC+ 5 workspace (`.qxw`) from your fixtures in a few minutes. You load fixture definitions, place the fixtures on the stage, let the tool work out what they can do, preview the Virtual Console and export.

## Before you start

- The make and model of each light, and the mode it is set to on the light itself.
- A definition file (`.qxf`) for each model. QLC+'s own library has most. Quick Start can also load one from disk, or fetch one from the QLC+ library on GitHub, which is one of the optional uses of the internet.
- Nothing else. Quick Start makes a new file and does not touch a show you have open.

## The five steps

The steps are shown at the top of the screen; **Next: <step> →** in the footer moves on. Inside the guided route *Start a new show* (see [[Show in Progress]]), they appear on the route's second row, under *The rig*, and the last step's button is **Save and go on: 2 Groups ›**: it saves the new file, opens it as the show in progress and ticks the step.

1. **Fixtures**: load `.qxf` definitions (from disk or the QLC+ library on GitHub), pick the **mode** and quantity, and add them to the rig. DMX addresses are assigned automatically, and a new universe starts when one is full.
2. **Placement**: drag fixtures on the 2D stage. Height sets the default tilt: truss 45°, mid-height horizontal, floor 45° uplight, all aimed at the stage centre. **Beam (tilt)** under *Quick Position* changes it for the selected fixtures (or all of them): **↓ Down**, **↔ Across**, **↑ Up**, or **Auto** to go back to the height-based default.
3. **Analysis & groups**: what the rig can do (RGB, dimmer, strobe, pan/tilt, colour wheel) and your **fixture groups** (see below).
4. **VC Preview**: the Virtual Console that will be generated, with two options:
   - **Names** picks the naming profile (see below).
   - **VC style** is *Default*, *Compact (built-in)*, or **From a reference .qxw…** (see below).
5. **Export**: name the project and save. The file is called `<project>_v1.qxw`, and saving again suggests `_v2`, `_v3` and so on. Workspace Doctor checks the file first: errors stop the export and are listed, warnings don't. The **fixture definitions (.qxf) are saved next to the workspace** (see *Fixture definitions* below).

## What gets generated

One Virtual Console page, as wide as the VC style's page (1650 × 884 by default):

- A **MASTER** slider on the left scales the brightness of everything on the page.
- **WHOLE RIG** is one *solo* frame (pressing a button switches the previous one off) with:
  - **LOOKS**: ALL ON, Warm White, Cold White, colours, BLACKOUT;
  - **EFFECTS**: Dimmer Sweep, Color Fade, Strobe Slow/Fast, **Audio React** (if any fixture has a sound-active mode), and, with two or more RGB fixtures, the RGB-matrix effects Chase, Even/Odd, Gradient, Plasma, Waves and Stripes.
- Each fixture group gets **its own solo frame** (for example *GROUP · Front*) with its own dimmer slider, looks (On, Red, Blue, Green, Warm) and effects (Pulse, Color Fade, Chase, Audio React) that light only that group. Inside a group only one button is active at a time, but groups combine: *Front · Red* and *Floor · Blue* can run together. Use either the whole-rig buttons or the group buttons. Mixing them adds up on the fixtures they share.
- **PANIC / BLACKOUT** stops every running function and sends everything to 0. **PANIC RESET** stops every function, then puts every fixture into a safe neutral state: shutter open, no programs, Pan/Tilt centred, dark. Use PANIC RESET when a fixture is stuck in an internal program or a closed shutter.

## Fixture groups

In step 3 each group is a name plus a set of fixtures. By default there is one group per fixture name, so fixtures added as "Spot" end up in a group called *Spot*. You can:

- rename a group (the name appears on the VC frame and in function names);
- tick or untick fixtures (a fixture can be in several groups);
- add a group with **＋ Add group** or delete one with ✕;
- go back to the default with **↺ Automatic groups**.

Each group becomes a solo frame with a **group dimmer** (a submaster that scales that group's buttons), group **looks** and group **effects**. The groups are also saved as QLC+ fixture groups (*QS · Front* and so on), ordered left to right on the stage, which the RGB-matrix effects use.

## Audio React

Many fixtures have a built-in **sound-active / music mode** with a microphone in the fixture. Quick Start looks for a capability named *Sound…*, *Audio…* or *Music…* in the selected mode. If it finds one, it adds **Audio React**: those fixtures go to full with their sound mode on, and fixtures without one stay dark. The music comes from the fixture's own microphone, not from QLC+. PANIC RESET switches the mode off again.

## Fixture definitions

QLC+ needs the definition of every fixture. It uses its own library first (the stock definitions that come with QLC+, plus your user fixtures folder). Only for a fixture it doesn't have does it look for `<Manufacturer>-<Model>.qxf` **next to the workspace**. If it finds nothing, it loads the fixture as a plain dimmer: no colours, and RGB effects stay dark.

On export, Quick Start checks the QLC+ installed on this computer and writes a `.qxf` next to the `.qxw` **only for fixtures QLC+ doesn't know**. The status bar lists them, and stock fixtures get no extra file. If QLC+'s own definition lacks the mode you picked, you get a warning instead, because QLC+ would ignore a file next to the workspace. Pick another mode, or copy your `.qxf` into the user fixtures folder (macOS: `~/Library/Application Support/QLC+/Fixtures`). When you copy the show to another computer, keep the `.qxf` files with it.

### Safe by default

- Every scene sets **every channel of every fixture**, so switching looks never leaves a stale value behind.
- Channel positions follow the fixture's **selected mode**. A 6-channel mode is not the first 6 channels of the definition.
- Channels a look doesn't use get a **neutral value read from the fixture definition**, and not simply 0. On many moving heads 0 on the shutter channel means *closed*, so Quick Start uses *Shutter open* instead. The same goes for *No function*, *Open* or *White* on wheels, and for Pan/Tilt centred. Strobe and internal-program channels stay off.

## Fixtures without a dimmer

A scanner or simple head has no dimmer and no RGB. For these, Quick Start uses the **colour-wheel slots** (when the definition names them: White, Red, Amber, Light Blue…) for ALL ON, Warm White and Cold White, and the **closed shutter** for BLACKOUT. A fixture with neither, for example an *Abstract VR8* whose colour and gobo are macros without named slots, cannot make a look. Step 5 tells you which fixtures are in that position, and their buttons will look the same on it.

## Naming profiles

| Profile | Example | Notes |
|---|---|---|
| **Plain names** (default) | `Red`, `Color Fade` | |
| **Two-letter prefix** | `AS · Red`, `AD · Color Fade`, `AP · Dimmer Sweep`, `A* · Strobe Fast`, `AM · Plasma` | A group letter plus an effect letter. Buttons show the prefix too. |

The two-letter prefix legend. **1st letter, fixture group:** A all, F front four, S singer pair, B band pair, R rear two, D drums floor, L logo, X split/spatial. **2nd letter, effect:** S static colour, D dynamic colour (chaser), P pulse/breathe, M movement, \* special FX (strobe, flash).

Whole-rig looks and effects use **A**. Your groups use the first letter of their name (*Front* becomes **F**, as in `FS · Front Red`) unless the profile maps them in `category_group`. Utility functions (BLACKOUT, PANIC RESET) get no prefix rather than a wrong one.

Profiles are JSON files in `core/quick_start/profiles/nomenclature/`. Copy `prefix.json`, change the letters, and the new profile appears in the list.

## VC style

The style sets **button size, gap, frame header height, fonts and page size**. Colours are not copied: a red button is always a red look.

- **Default**: 130×55 buttons, 5 px gaps, 1650×884 page.
- **Compact (built-in)**: measured from `Pub_6fix`, with 164×42 buttons, 8 px gaps, Roboto fonts and a 1650×884 page.
- **From a reference .qxw…**: pick any workspace. Swiss Knife measures the most common button size, the median gap between buttons, the fonts and the page size, and uses them. The chip next to the menu shows what it measured.

## PANIC RESET: how it works

PANIC RESET is a small QLC+ **script**. It stops every Quick Start function, starts the *Reset: neutral state* scene (shutter open, no programs, Pan/Tilt centred, everything dark), waits 100 ms and ends. A plain scene would not be enough, because brightness and colour in QLC+ follow "highest value wins", so a scene at 0 can't pull down a look that is still running.

After PANIC RESET or BLACKOUT, the Simple Desk / DMX view may still show values like Pan 127 or shutter 4 while everything is dark. That is normal. QLC+ keeps position and shutter channels at their last value, and only brightness and colour go to 0.

**QLC+ 5.2.2** drops a script's start/stop commands if the script ends too quickly. The QLC+ developers fixed this after 5.2.2, and the 100 ms wait works around it. Workspaces made before the fix may need regenerating.

**QLC+ 5.3.0** rewrites script commands in a new form (`Engine.stopFunction(6);` instead of `stopfunction:6`) when it saves a workspace. Swiss Knife reads both forms. New scripts are still written in the old form, which QLC+ 5.2 and 5.3 both open.

## Port from an existing show

After **Save as new file…** has saved the new show, **Open it as the show** makes it the [[Show in Progress]]. Every tool (Look Builder, VC Editor, Stage & Meshes, Setlist Manager…) then works on it, and the app asks first if the open show has unsaved changes. **➜ Port from an existing show** opens the Function Porter with the new file as the target. Load an existing show as the source and bring its looks, effects and VC buttons into the new rig. Different fixture types are translated by capability (see [Function Porter](Function-Porter)). The result is saved as a new `<name>_v2.qxw`.

## Save the rig as a profile

Step 5 has **★ Save the rig as a profile**. It stores the rig, its fixture files, the options and the stage, so that [[Show Profiles]] can start a show from nothing. After saving, the profile's folder is shown, with **Open folder**. The **New show** route on Start walks the whole path, from the rig to the final Doctor check.

## Sessions

A session (`.qsk`) keeps the Quick Start setup, so reopening it brings the rig back as you left it. See [[Sessions and Files]].

## Tips

- Open the result in QLC+ and check the 3D view and the Virtual Console before the show.
- Developers: `tools/qlc_check.py` opens a workspace in a real QLC+, presses every button, checks that it lights something and that PANIC RESET works, on the DMX output (see `docs/qlc-live-check.md`).
- To keep your own naming or style, add a JSON file to the profiles folders (see above).

## Example: a pub with six lights

1. In step 1, load the definition of your PAR, pick its mode, set the quantity to 6 and add it to the rig.
2. In step 2, drag the six lights to where they hang or stand on the plan. Floor lights get the uplight tilt by default.
3. In step 3, check the groups. By default there is one group per fixture name. Rename one *Front* if you like.
4. In step 4, keep *Plain names* and the *Default* VC style.
5. In step 5, name the project *Pub*. You get `Pub_v1.qxw`.
6. Open it in QLC+. Press **ALL ON**, then **Warm White**, then **PANIC RESET**. The lights should go warm, then dark.

## If it does not work

- **The lights are dark or plain white in QLC+.** QLC+ did not find the definition for a light, or its library lacks the mode you picked, so it treats the light as a plain dimmer. Pick another mode, or copy your `.qxf` into QLC+'s user fixtures folder (macOS: `~/Library/Application Support/QLC+/Fixtures`). The export warns about a mode QLC+ lacks and lists the lights it wrote a file for.
- **Every button looks the same on one light.** A light with no dimmer, no colour mixing and no named colour slots cannot make a look. Step 5 names these lights.
- **The export stops with errors.** The Workspace Doctor checks the file first. Errors stop the export and are listed, warnings do not. Fix what it names, then export again.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: DMX, mode, address, patch, fixture group, scene, look, solo frame, Virtual Console, PANIC RESET.
