# Quick Start *(Alpha)*

Generate a ready-to-run QLC+ 5 workspace (`.qxw`) from your fixtures in a few minutes: load fixture definitions, place fixtures on the stage, let the tool analyse what they can do, preview the Virtual Console, export.

## The five steps

1. **Fixtures** — load `.qxf` definitions (from disk or the QLC+ library on GitHub), pick the **mode** and quantity, add them to the rig. DMX addresses are assigned automatically; a new universe starts when one is full.
2. **Placement** — drag fixtures on the 2D stage. Height decides the default tilt (truss 45°, mid-height horizontal, floor 45° uplight, all aimed at the stage centre).
3. **Analysis** — what the rig can do: RGB, dimmer, strobe, pan/tilt, colour wheel; fixtures grouped by type.
4. **VC Preview** — the Virtual Console that will be generated, with two options:
   - **Names** — the naming profile (see below).
   - **VC style** — *Default*, *BarShow (built-in)*, or **From a reference .qxw…** (see below).
5. **Export** — name the project and save. Workspace Doctor checks the file first: errors stop the export and are listed; warnings don't.

## What gets generated

- **STATIC LOOKS** (solo frame): ALL ON, Warm White, Cold White, colours, BLACKOUT.
- **DYNAMIC / EFFECTS** (solo frame): Dimmer Sweep, Color Fade, Strobe Slow/Fast, RGB Matrix effects.
- **FIXTURE GROUPS**: one button per fixture type.
- **DIMMER**, **RED**, **GREEN**, **BLUE** sliders — manual intensity and colour on top of the looks. They start at 0; anything you raise stays up until you lower it again (QLC+ takes the highest value), so bring them back to 0 before BLACKOUT or PANIC RESET.
- **PANIC / BLACKOUT** (stops every running function; everything goes to 0) and **PANIC RESET** (stops every function, then puts every fixture into a safe neutral state: shutter open, no programs, Pan/Tilt centred, dark). Use PANIC RESET when a fixture is stuck in an internal program or a closed shutter.

### Safe by default

- Every scene sets **every channel of every fixture**, so switching looks never leaves a stale value behind.
- Channel positions follow the fixture's **selected mode** (a 6-channel mode is not the first 6 channels of the definition).
- Channels a look doesn't use get a **neutral value read from the fixture definition** — not blindly 0. On many moving heads 0 on the shutter channel means *closed*; Quick Start uses *Shutter open* instead. Likewise *No function*, *Open*/*White* on wheels, and Pan/Tilt centred. Strobe and internal-program channels stay off.

## Naming profiles

| Profile | Example | Notes |
|---|---|---|
| **Plain names** (default) | `Red`, `Color Fade` | |
| **TheBand** | `AS · Red`, `AD · Color Fade`, `AP · Dimmer Sweep`, `A* · Strobe Fast`, `AM · Plasma` | Two-letter prefix used in the TheBand / BarShow shows. Buttons show the prefix too. |

TheBand legend — **1st letter, fixture group:** A all · F front four · S singer pair · B band pair · R rear two · D drums floor · L logo · X split/spatial. **2nd letter, effect:** S static colour · D dynamic colour (chaser) · P pulse/breathe · M movement · \* special FX (strobe, flash).

Quick Start only knows "all fixtures", so its looks use **A**. Functions without a matching letter (BLACKOUT, PANIC RESET, the per-type group scenes) get no prefix rather than a wrong one.

Profiles are JSON files in `core/quick_start/profiles/nomenclature/` — copy `prefix.json`, change the letters, and it appears in the list.

## VC style

The style sets **button size, gap, frame header height, fonts and page size**. Colours are not copied: a red button is always a red look.

- **Default** — 130×55 buttons, 5 px gaps, page sized to the content.
- **BarShow (built-in)** — measured from `BarShow_v14`: 164×42 buttons, 8 px gaps, Roboto fonts, 1650×884 page.
- **From a reference .qxw…** — pick any workspace; Swiss Knife measures the most common button size, the median gap between buttons, the fonts and the page size, and uses them. The chip next to the menu shows what was measured.

## PANIC RESET — how it works

PANIC RESET is a small QLC+ **script**: it stops every Quick Start function, starts the *Reset: neutral state* scene (shutter open, no programs, Pan/Tilt centred, everything dark), waits 100 ms and ends. A plain scene is not enough: brightness and colour are "highest value wins" in QLC+, so a scene at 0 can't pull down a look that is still running.

After PANIC RESET or BLACKOUT, the Simple Desk / DMX view may still show values like Pan 127 or shutter 4 while everything is dark. That is normal: QLC+ keeps position/shutter channels at their last value; only brightness and colour go to 0.

**QLC+ 5.2.2:** this release drops a script's start/stop commands if the script ends too quickly (fixed by the QLC+ developers after 5.2.2). Workspaces made before this fix may need regenerating; the 100 ms wait works around it.

## Tips

- Open the result in QLC+ and check the 3D view and the Virtual Console before the show.
- Developers: `tools/qlc_check.py` opens a workspace in a real QLC+, presses every button and checks PANIC RESET on the DMX output (see `docs/qlc-live-check.md`).
- To keep your own naming or style, add a JSON file to the profiles folders (see above).
