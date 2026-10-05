# Look & Chaser Builder

Build **looks** (fixture group × palette colour) and **chasers** (a pattern across a fixture group) straight into the [[Show in Progress]].

The left side has two tabs, **🎨 Looks** and **🔁 Chasers**; what you add from either goes into **To build** on the right, which stays visible. **✓ Add to the show** (bottom right) creates them all.

## Looks

1. Open the show (📂 Open…) → **Look Builder** (side menu → 3 · Create).
2. Tick one or more **fixture groups** (*All fixtures* is always there; groups whose fixtures have no `.qxf` definition next to the show or in the QLC+ library are greyed out).
3. Tick **colours**: palettes *Warm* (Warm White, Amber, Orange, Red, Pink), *Cold* (Cold White, Light Blue, Cyan, Blue, Lavender), *Scenic* (Congo, Magenta, Purple, Green, Teal, Yellow) — *all* ticks a whole palette — or add your own with the colour picker.
4. Set the **level** and check the preview (the colour each fixture will make), then **+ Add looks**.

How a colour is written on a fixture:

| Fixture has | What is set |
|---|---|
| dimmer + RGB (+W) | dimmer = level, RGB = colour (Cold White / Warm White also use the white emitter) |
| RGB without a dimmer | RGB = colour × level |
| dimmer + colour wheel | the nearest wheel slot; dimmer = level |
| dimmer only | dimmer = level × brightness of the colour |

**Every channel is declared**: shutter open, pan/tilt centred, gobo/prism/macros/programs at their "no function" value — so a look never inherits what the previous one left on an LTP channel.

## New in 2.5

- **Positions** (moving heads): looks and chasers take a position — Centre, Left, Right, Back, Front or your own pan/tilt in % — and the scene is named `<colour> @ <position>`.
- **Own palettes**: pick colours, **★ Save palette**; yours are listed next to the built-in ones (★) and can be deleted. They are kept in `~/.qlc_swiss_knife/look_palettes.json`.
- **Beats tempo**: with *BPM* timing, tick **Beats** and the chaser follows QLC+'s tempo (steps in 1/8 beat) instead of milliseconds.
- **Matrix tab — pixel bars**: Chase, Even-Odd, Gradient, Plasma, Waves or Stripes over the bars of the show (one row per bar, one column per pixel head, from the .qxf mode). A bar with a master dimmer gets a Collection: a scene that opens the dimmer plus the matrix (RGB-mode matrices ignore the dimmer). A *Matrices* row goes on the VC.

## Chasers

Pick a **group**, a **pattern** and at least one **colour** (click them in order):

| Pattern | Steps (4 fixtures, left → right) |
|---|---|
| All-hit | all on / all off (with 2+ colours: all on, colour changes each step) |
| Left/right | left half / right half — or odd / even |
| Chase | 1 · 2 · 3 · 4 |
| Ping-pong | 1 · 2 · 3 · 4 · 3 · 2 |
| Build-up | 1 · 1-2 · 1-2-3 · 1-2-3-4 |
| Random | *n* fixtures per step, from a **seed**: the same seed always gives the same chaser |

The group's order is the order of its heads in QLC+'s fixture group grid (row by row, left to right). *Steps* repeats or cuts the pattern to that many steps (empty = the pattern's natural length; random: 8).

- **Colours**: change per step, or one per fixture (a rainbow chase).
- **Background**: the fixtures that are off show a colour at a level (e.g. 30 % blue) instead of going dark.
- **Timing**: ms per step, or **BPM + note length** — a quarter note is one beat: 120 BPM → 1/4 = 500 ms, 1/8 = 250 ms, 1/16 = 125 ms.
- **Fade**: *cut*, or *fade* with a percentage of the step (used for fade-in and fade-out, so steps cross-fade).
- **Type** gives the second letter with the *two-letter prefix* naming profile (dynamic D, pulse P, movement M, FX *).

The **preview** shows the colour of each fixture on each step, decoded from the DMX values that will be written; **▶ Play** runs it at the step time. **+ Add chaser** puts it in the list on the right.

Each distinct step is one scene (identical steps share it), stored with the chaser in the function folder *Look Builder/Chasers/<name>*. The chaser uses *Common* fade/duration, so you can still change its speed in QLC+.

## Song presets

A preset is a chaser recipe — pattern, steps, timing, fade, colours, seed, background, type — without the group, so it works on any show. Pick one in **Song preset** to fill the form; type a name and **💾 Save preset** to keep yours (🗑 deletes one of yours). Built-in presets: *Drive — 8 steps, 280 ms, cut*, *Ping-pong 1/8 at 120 BPM*, *Slow build — 1/2 at 90 BPM, fade*, *Left/right hit — 1/4, cut*, *Random sparkle — 1/16*. Yours are saved in `~/.qlc_swiss_knife/look_presets.json`.

## Build

- **Names**: *Plain names* → `Ceiling · Amber` (no group name for *All fixtures*); *two-letter prefix* → `AS · Amber`, `CD · Drive` (group letter + type letter). A name already used in the show gets ` (2)`.
- **Function folder**: looks go to *<folder>/Looks*, chasers and their steps to *<folder>/Chasers/<name>*.
- **Buttons on a new VC page**: one solo frame of coloured toggle buttons per group of looks, one for the chasers. Without it the new functions are only in the function list (the Doctor then lists them as *D016 not used*).
- An existing **PANIC RESET** script also stops the new looks and chasers.
- **🔍 Check** shows what will be created and what the Workspace Doctor says (only *new* findings). New Doctor errors block the export.
- **✓ Add to the show** puts the looks and chasers in the [[Show in Progress]] (a step you can undo). *Export a copy…* saves `<name>_v<N+1>.qxw` and `<name>_v<N+1>_looks_report.txt` next to it.
