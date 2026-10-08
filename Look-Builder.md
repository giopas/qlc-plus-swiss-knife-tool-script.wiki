# Look & Chaser Builder

Build **looks** (a fixture group in a palette colour) and **chasers** (a pattern across a fixture group) straight into the [[Show in Progress]].

The left side has two tabs, **🎨 Looks** and **🔁 Chasers**. Whatever you add from either lands in **To build** on the right, which stays visible. **✓ Add to the show** (bottom right) creates everything in that list.

## Looks

1. Open the show (📂 Open…) and go to **Look Builder** (side menu, 3 · Create).
2. Tick one or more **fixture groups**. *All fixtures* is always there. Groups whose fixtures have no `.qxf` definition next to the show or in the QLC+ library are greyed out.
3. Tick **colours**. The palettes are *Warm* (Warm White, Amber, Orange, Red, Pink), *Cold* (Cold White, Light Blue, Cyan, Blue, Lavender) and *Scenic* (Congo, Magenta, Purple, Green, Teal, Yellow). *All* ticks a whole palette, and the colour picker adds your own.
4. Set the **level**, check the preview (the colour each fixture will make), then press **+ Add looks**.

A colour is written on a fixture like this:

| Fixture has | What is set |
|---|---|
| dimmer + RGB (+W) | dimmer = level, RGB = colour (Cold White and Warm White also use the white emitter) |
| RGB without a dimmer | RGB = colour × level |
| dimmer + colour wheel | the nearest wheel slot; dimmer = level |
| dimmer only | dimmer = level × brightness of the colour |

**Every channel is declared.** The shutter is open, pan and tilt are centred, and gobo, prism, macros and programs sit at their "no function" value. A look therefore never inherits what the previous one left on an LTP channel.

## Positions, own palettes, beats and pixel bars

- **Positions** (moving heads): looks and chasers take a position. Choose Centre, Left, Right, Back or Front, or enter your own pan/tilt in %. The scene is named `<colour> @ <position>`.
- **Own palettes:** pick colours and press **★ Save palette**. Your palettes are listed next to the built-in ones (★) and you can delete them. They are kept in `~/.qlc_swiss_knife/look_palettes.json`. You can also share them through the [[Community Library]].
- **Beats tempo:** with *BPM* timing, tick **Beats** and the chaser follows QLC+'s tempo (steps in 1/8 beat) instead of milliseconds.
- **Matrix tab, pixel bars:** choose Chase, Even-Odd, Gradient, Plasma, Waves or Stripes over the bars of the show. The grid has one row per bar and one column per pixel head, read from the .qxf mode. A bar with a master dimmer gets a Collection: a scene that opens the dimmer, plus the matrix. RGB-mode matrices ignore the dimmer. A *Matrices* row goes on the VC.

## Chasers

Pick a **group**, a **pattern** and at least one **colour** (click them in order):

| Pattern | Steps (4 fixtures, left to right) |
|---|---|
| All-hit | all on / all off (with 2+ colours: all on, and the colour changes each step) |
| Left/right | left half / right half, or odd / even |
| Chase | 1 · 2 · 3 · 4 |
| Ping-pong | 1 · 2 · 3 · 4 · 3 · 2 |
| Build-up | 1 · 1-2 · 1-2-3 · 1-2-3-4 |
| Random | *n* fixtures per step, from a **seed**: the same seed always gives the same chaser |

The group's order is the order of its heads in QLC+'s fixture group grid (row by row, left to right). *Steps* repeats or cuts the pattern to that many steps. Leave it empty for the pattern's natural length (random: 8).

- **Colours** change per step, or run one per fixture (a rainbow chase).
- **Background:** the fixtures that are off show a colour at a level (for example 30 % blue) instead of going dark.
- **Timing** is either ms per step, or **BPM + note length**. A quarter note is one beat, so at 120 BPM 1/4 = 500 ms, 1/8 = 250 ms and 1/16 = 125 ms.
- **Fade** is *cut*, or *fade* with a percentage of the step (used for fade-in and fade-out, so steps cross-fade).
- **Type** gives the second letter with the *two-letter prefix* naming profile (dynamic D, pulse P, movement M, FX *).

The **preview** shows the colour of each fixture on each step, decoded from the DMX values that will be written, and **▶ Play** runs it at the step time. **+ Add chaser** puts it in the list on the right.

Each distinct step is one scene (identical steps share it), stored with the chaser in the function folder *Look Builder/Chasers/<name>*. The chaser uses *Common* fade/duration, so you can still change its speed in QLC+.

## Song presets

A preset is a chaser recipe (pattern, steps, timing, fade, colours, seed, background, type) without the group, so it works on any show. Pick one in **Song preset** to fill the form. To keep your own, type a name and press **💾 Save preset**; 🗑 deletes one of yours. The built-in presets are *Drive (8 steps, 280 ms, cut)*, *Ping-pong 1/8 at 120 BPM*, *Slow build (1/2 at 90 BPM, fade)*, *Left/right hit (1/4, cut)* and *Random sparkle (1/16)*. Yours are saved in `~/.qlc_swiss_knife/look_presets.json`, and the [[Community Library]] can share them.

## Build

- **Names:** *Plain names* give `Ceiling · Amber` (no group name for *All fixtures*). The *two-letter prefix* profile gives `AS · Amber` and `CD · Drive` (group letter + type letter). A name already used in the show gets ` (2)`.
- **Function folder:** looks go to *<folder>/Looks*, and chasers with their steps go to *<folder>/Chasers/<name>*.
- **Buttons on a new VC page:** one solo frame of coloured toggle buttons per group of looks, and one for the chasers. Without it the new functions appear only in the function list, and the Doctor then lists them as *D016 not used*.
- An existing **PANIC RESET** script also stops the new looks and chasers.
- **🔍 Check** shows what will be created and what the Workspace Doctor says (only *new* findings). New Doctor errors block the export.
- **✓ Add to the show** puts the looks and chasers in the [[Show in Progress]] as one step you can undo. *Export a copy…* saves `<name>_v<N+1>.qxw` and `<name>_v<N+1>_looks_report.txt` next to it.

## Asking Claude

When Claude is connected (see [[Connect Claude to Swiss Knife]]), you can describe looks and chasers in plain language. Claude can check first and then build them, with their buttons on a VC page and the naming profile you choose, and saves the result as a new file.
