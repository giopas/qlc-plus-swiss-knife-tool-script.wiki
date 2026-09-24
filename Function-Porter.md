# Function Porter *(Alpha)*

Copy looks, chasers and effects — **with their Virtual Console buttons and frames** — from one show file into another, even when the rigs differ (e.g. a 14-fixture festival show into a 6-fixture pub rig).

The source and target files are never changed: the result is a new file `<target>_v<N+1>.qxw`, with an port report next to it.

---

## The five steps

### 1. Load
Pick the **source** (where the functions are) and the **target** (the rig you want them in). *⤵ Open workspace* uses the file open in the header.

Once loaded, each file's rig is drawn from above (same view as the Fixtures tab, audience at the bottom), from the positions saved in QLC+'s 3D view. A file with no 3D positions shows a note instead.

### 2. Select
Tick what you want in the new show — two lists, which can be combined:

- **From the source Virtual Console**: pages, frames and buttons. Ticking a page or frame ticks everything inside it (a frame shows a dash when only part of it is ticked). Their functions are selected, and those widgets are what step 4 brings into the target. ✓ All / ✗ None apply to this list.
- **Functions**: tick functions by name/type. ✓ All / ✗ None apply to the functions currently shown (after search and type filter). Unticking a function that came from a ticked widget leaves it out.

Everything the selection needs (chaser steps, collection members, scripts' targets, bound scenes, the fixture group of an RGB matrix) is **added automatically**; the box under the lists shows the total. **Next** goes straight to the mapping.

### 3. Map fixtures
Each source fixture is sent to one or more target fixtures. The two stage plans at the top are coloured by the mapping: every target fixture has its own colour and the source fixtures sent to it share that colour (grey = no target), so you see at once whether left goes to left. **Auto-Map** has three strategies:

| Strategy | Use it when | What it does |
|---|---|---|
| Every exact match (fan-out) | the target has *more* fixtures of the same type | every source fixture → every target of the same model + mode; then pick a fan-out mode (tile, clone, block) |
| Same fixture ID | the target is a **reduced copy** of the source (same fixtures, some removed) | fixture 7 → fixture 7 when model and mode match; the rest has no target |
| Fan-in by stage position | the target has **fewer** fixtures (14 → 6) | per fixture type, sources and targets are sorted left → right on the 3D stage and split into equal neighbouring blocks (6 spots → 2: three each) |

**Fan-in** (fan-out mode *Fan-in*): several sources feed one target. For each scene the target takes the values of the **first source in its block that is lit** in that scene (else the first one the scene uses). So a chase across 8 PARs still lights one of the 4 targets on every step, and colours are never mixed.

Each row has **Port this fixture**: untick it when you realise, looking at the plans, that a fixture isn't needed. It gets no target, its values are left out, and functions (and VC widgets) that only light skipped fixtures are unticked in step 2 — go back and you'll see them unticked; tick the fixture again to bring them back. Hover a row to ring that fixture on the source plan and its target(s) on the target plan; click to keep the highlight.

Options:
- **Leave out source fixtures with no target** — e.g. the ceiling spots when porting into a floor-only rig. Scenes, matrices and EFX left with no fixture are removed from the port, with the chaser steps and buttons that used them (listed in the report). Without this option an unmapped fixture is an error.
- **Declare every channel** (on by default) — ported scenes set every channel of each target fixture; channels the source didn't set get their neutral value (shutter open, no program, Pan/Tilt centred). This prevents LTP bleed between looks.
- **Mirror Pan** per source fixture (16-bit aware).

### 4. Validate
Shows errors (they block the export), warnings and a summary — including, in fan-in mode, which sources feed each target. **Next: Export** is enabled when the plan is valid.

**Virtual Console options:**
- **Bring the Virtual Console widgets of the ported functions** (on by default). With a selection from step 2 those widgets come; otherwise every page item that uses a ported function.
- **Place on**: a new page (default, named *Ported from <source>*) or an existing target page. Widgets keep their size and inner layout and go to the first free spot, top-left first, never overlapping what is there; a continuation page is added when the page is full.
- **Key / MIDI bindings**: *keep unless already used in the target* (default), keep all, or drop all.

- **Remove existing items from the target's Virtual Console** (optional, collapsed): tick pages, frames or widgets of the target you no longer want — they are left out of the new file (the target file itself is never changed) and their space is reused. Their functions stay; Doctor lists any that are no longer used (D016 warnings).

Rules: every ported widget gets a new ID; a button whose function isn't ported is left out; label-only buttons stay inside kept frames; Level sliders keep only channels of ported fixtures and start at 0 (a Level slider left up would hold its channels through every blackout).

### 5. Export
Shows what will be written (how many functions, where the widgets go, what is removed). **💾 Export new QXW…** asks where to save `<target>_v<N+1>.qxw` and writes the **port report** (`<name>_port_report.txt`) next to it; the finish screen shows both file names and the folder.

**Doctor** checks the result first. If the port adds an error the target didn't already have, nothing is written and the errors are listed. Then you choose where to save; the report `<name>_port_report.txt` is written next to the file (or use **📋 Copy Report**).

If the target has a Quick Start **PANIC RESET** script, it is extended to stop the ported functions too.

---

## Example: festival show → pub rig

| | Festival_14fix | Pub rig |
|---|---|---|
| Fixtures | 6 ceiling spots + 8 floor PARs | 6 of the same PARs (same IDs) |

1. Source *Festival_14fix*, target the pub rig.
2. Tick the *COMBINED FX* frame → **Select their functions** (48 functions, 156 with dependencies).
3. Auto-Map **Same fixture ID**, tick *Leave out source fixtures with no target*.
4. Place on the pub's page. Validate.
5. Export: 147 functions ported, 9 left out (ceiling-only), 53 widgets placed, Doctor 0 errors.

For a different 6-fixture rig (2 spots + 4 PARs) use **Fan-in by stage position** instead.

## Limits

- Values are copied channel by channel: mapping to a *different* fixture type is allowed but warned about.
- Sequences keep their step values as they are.
- Shows (timeline) are copied but not re-timed.
