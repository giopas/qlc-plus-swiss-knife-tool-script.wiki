# Quick Start

Generate a ready-to-run QLC+ 5 workspace (`.qxw`) from your fixtures in a few minutes: load fixture definitions, place fixtures on the stage, let the tool analyse what they can do, preview the Virtual Console, export.

## The five steps

1. **Fixtures** — load `.qxf` definitions (from disk or the QLC+ library on GitHub), pick the **mode** and quantity, add them to the rig. DMX addresses are assigned automatically; a new universe starts when one is full.
2. **Placement** — drag fixtures on the 2D stage. Height decides the default tilt (truss 45°, mid-height horizontal, floor 45° uplight, all aimed at the stage centre). **Beam (tilt)** under *Quick Position* sets it for the selected fixtures (or all): **↓ Down**, **↔ Across**, **↑ Up**, or **Auto** (from the height again).
3. **Analysis & groups** — what the rig can do (RGB, dimmer, strobe, pan/tilt, colour wheel) and your **fixture groups** (see below).
4. **VC Preview** — the Virtual Console that will be generated, with two options:
   - **Names** — the naming profile (see below).
   - **VC style** — *Default*, *Compact (built-in)*, or **From a reference .qxw…** (see below).
5. **Export** — name the project and save (`<project>_v1.qxw`; saving again suggests `_v2`, `_v3`…). Workspace Doctor checks the file first: errors stop the export and are listed; warnings don't. The **fixture definitions (.qxf) are saved next to the workspace** (see *Fixture definitions* below).

## What gets generated

One Virtual Console page, as wide as the VC style's page (1650 × 884 by default):

- **MASTER** slider (left) — scales the brightness of everything on the page.
- **WHOLE RIG** — one *solo* frame (pressing a button switches the previous one off) with:
  - **LOOKS**: ALL ON, Warm White, Cold White, colours, BLACKOUT;
  - **EFFECTS**: Dimmer Sweep, Color Fade, Strobe Slow/Fast, **Audio React** (if any fixture has a sound-active mode), and with two or more RGB fixtures the RGB-matrix effects Chase, Even/Odd, Gradient, Plasma, Waves, Stripes.
- **One solo frame per fixture group** (e.g. *GROUP · Front*): its own dimmer slider, looks (On, Red, Blue, Green, Warm) and effects (Pulse, Color Fade, Chase, Audio React) that light only that group. One button at a time **inside** a group, but **groups combine**: *Front · Red* + *Floor · Blue* together. Use either the whole-rig buttons or the group buttons — mixing them adds up on the shared fixtures.
- **PANIC / BLACKOUT** (stops every running function; everything goes to 0) and **PANIC RESET** (stops every function, then puts every fixture into a safe neutral state: shutter open, no programs, Pan/Tilt centred, dark). Use PANIC RESET when a fixture is stuck in an internal program or a closed shutter.

## Fixture groups

In step 3 each group is a name plus a set of fixtures. By default there is one group per fixture name (fixtures added as "Spot" → group *Spot*). You can:

- rename a group (the name appears on the VC frame and in function names);
- tick / untick fixtures (a fixture can be in several groups);
- **＋ Add group** / ✕ delete a group;
- **↺ Automatic groups** to go back to the default.

Each group becomes a solo frame with a **group dimmer** (a submaster: it scales that group's buttons), group **looks** and group **effects**. The groups are also saved as QLC+ fixture groups (*QS · Front* …), ordered left → right on the stage, which the RGB-matrix effects use.

## Audio React

Many fixtures have a built-in **sound-active / music mode** (a microphone in the fixture). Quick Start looks for a capability named *Sound…*, *Audio…* or *Music…* in the selected mode and, if found, adds **Audio React**: those fixtures go to full with their sound mode on; fixtures without one stay dark. The music comes from the fixture's own microphone, not from QLC+. PANIC RESET switches the mode off again.

## Fixture definitions

QLC+ needs the definition of every fixture. It first uses its own library (the stock definitions that come with QLC+, plus your user fixtures folder); only for a fixture it doesn't have does it look for `<Manufacturer>-<Model>.qxf` **next to the workspace** — otherwise it loads the fixture as a plain dimmer: no colours, and RGB effects stay dark.

On export Quick Start checks the QLC+ installed on this computer and writes a `.qxf` next to the `.qxw` **only for fixtures QLC+ doesn't know** (the status bar lists them). Stock fixtures get no extra file. If QLC+'s own definition lacks the mode you picked, you get a warning instead (QLC+ would ignore a file next to the workspace): pick another mode or copy your `.qxf` into the user fixtures folder (macOS: `~/Library/Application Support/QLC+/Fixtures`). Keep the `.qxf` files with the show when you copy it to another computer.

### Safe by default

- Every scene sets **every channel of every fixture**, so switching looks never leaves a stale value behind.
- Channel positions follow the fixture's **selected mode** (a 6-channel mode is not the first 6 channels of the definition).
- Channels a look doesn't use get a **neutral value read from the fixture definition** — not blindly 0. On many moving heads 0 on the shutter channel means *closed*; Quick Start uses *Shutter open* instead. Likewise *No function*, *Open*/*White* on wheels, and Pan/Tilt centred. Strobe and internal-program channels stay off.

## Naming profiles

| Profile | Example | Notes |
|---|---|---|
| **Plain names** (default) | `Red`, `Color Fade` | |
| **Two-letter prefix** | `AS · Red`, `AD · Color Fade`, `AP · Dimmer Sweep`, `A* · Strobe Fast`, `AM · Plasma` | Group letter + effect letter. Buttons show the prefix too. |

Two-letter prefix legend — **1st letter, fixture group:** A all · F front four · S singer pair · B band pair · R rear two · D drums floor · L logo · X split/spatial. **2nd letter, effect:** S static colour · D dynamic colour (chaser) · P pulse/breathe · M movement · \* special FX (strobe, flash).

Whole-rig looks and effects use **A**. Your groups use the first letter of their name (*Front* → **F**: `FS · Front Red`) unless the profile maps them in `category_group`. Utility functions (BLACKOUT, PANIC RESET) get no prefix rather than a wrong one.

Profiles are JSON files in `core/quick_start/profiles/nomenclature/` — copy `prefix.json`, change the letters, and it appears in the list.

## VC style

The style sets **button size, gap, frame header height, fonts and page size**. Colours are not copied: a red button is always a red look.

- **Default** — 130×55 buttons, 5 px gaps, 1650×884 page.
- **Compact (built-in)** — measured from `Pub_6fix`: 164×42 buttons, 8 px gaps, Roboto fonts, 1650×884 page.
- **From a reference .qxw…** — pick any workspace; Swiss Knife measures the most common button size, the median gap between buttons, the fonts and the page size, and uses them. The chip next to the menu shows what was measured.

## PANIC RESET — how it works

PANIC RESET is a small QLC+ **script**: it stops every Quick Start function, starts the *Reset: neutral state* scene (shutter open, no programs, Pan/Tilt centred, everything dark), waits 100 ms and ends. A plain scene is not enough: brightness and colour are "highest value wins" in QLC+, so a scene at 0 can't pull down a look that is still running.

After PANIC RESET or BLACKOUT, the Simple Desk / DMX view may still show values like Pan 127 or shutter 4 while everything is dark. That is normal: QLC+ keeps position/shutter channels at their last value; only brightness and colour go to 0.

**QLC+ 5.2.2:** this release drops a script's start/stop commands if the script ends too quickly (fixed by the QLC+ developers after 5.2.2). Workspaces made before this fix may need regenerating; the 100 ms wait works around it.

## Port from an existing show

After **💾 Save as new file…** has saved the new show, **🎛 Open it as the show** makes it the [[Show in Progress]] — every tool (Look Builder, VC Editor, Stage & Meshes, Setlist…) then works on it (the app asks first if the open show has unsaved changes). **➜ Port from an existing show** opens the Function Porter with the new file as the target: load an existing show as the source and bring its looks, effects and VC buttons into the new rig. Different fixture types are translated by capability (see [Function Porter](Function-Porter)). The result is saved as a new `<name>_v2.qxw`.

## Tips

- Open the result in QLC+ and check the 3D view and the Virtual Console before the show.
- Developers: `tools/qlc_check.py` opens a workspace in a real QLC+, presses every button, checks that it lights something and that PANIC RESET works, on the DMX output (see `docs/qlc-live-check.md`).
- To keep your own naming or style, add a JSON file to the profiles folders (see above).


## Save the rig as a profile *(new in 2.3)*

Step 5 has **★ Save the rig as a profile**: the rig, its fixture files, options and stage, so [[Show Profiles]] can start a show from nothing. Fixtures can also be opened as the show (**🎛 Open it as the show**) after *Save as new file…*, and the **New show** route on Start walks the whole path.


## Fixtures without a dimmer *(new in 2.4)*

A scanner or simple head has no dimmer and no RGB. Quick Start uses its **colour-wheel slots** (when the definition names them: White, Red, Amber, Light Blue…) for ALL ON, Warm White and Cold White, and its **closed shutter** for BLACKOUT. A fixture that has neither (for example an *Abstract VR8*, whose colour and gobo are macros without named slots) cannot make a look: step 5 says so and those buttons will look the same on it.

The saved profile's folder is shown after **★ Save the rig as a profile**, with **📂 Open folder**. A session (`.qsk`) now keeps the Quick Start setup too.
