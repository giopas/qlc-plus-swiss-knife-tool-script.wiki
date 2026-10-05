# Function Porter

Copy looks, chasers and effects — **with their Virtual Console buttons and frames** — from one show file into another, even when the rigs differ (e.g. a 14-fixture festival show into a 6-fixture pub rig).

Since 1.9 the Porter brings them **into the [[Show in Progress]]** (one step you can undo), and it also does what the QXW Merger did: **copy fixtures and fixture groups** from the other show. The source file is never changed; with another file as the target the result is a new file `<target>_v<N+1>.qxw`, with a port report next to it.

---

## The five steps

### 1. Load
Pick the **source** (where the functions are) and the **target**. With a show open, the target is **🎛 The show in progress** (chosen for you); **📂 Another file…** ports into a file instead (export only). *⤵ Opened file* uses the file the show was opened from as the source.

Once loaded, each file's rig is drawn from above (same view as the Fixtures tab, audience at the bottom), from the positions saved in QLC+'s 3D view. A file with no 3D positions shows a note instead.

### 2. Select
Tick what you want in the new show — two lists, which can be combined:

- **From the source Virtual Console**: pages, frames and buttons. Ticking a page or frame ticks everything inside it (a frame shows a dash when only part of it is ticked). Their functions are selected, and those widgets are what step 4 brings into the target. ✓ All / ✗ None apply to this list.
- **Functions**: tick functions by name/type. ✓ All / ✗ None apply to the functions currently shown (after search and type filter). Unticking a function that came from a ticked widget leaves it out.

- **Fixtures and groups to copy into the target** (what the QXW Merger did): ticked source fixtures are **added** to the target with the next free fixture ID — universe and address kept when those channels are free, otherwise the first free block of that universe (the report says so); a name already in the target gets *(2)*. Ported functions that use them play on the copies. A ticked **group** is rebuilt on the copied (or mapped) fixtures — ticking a group ticks its fixtures; an identical group already in the target is reused. You can copy fixtures and groups without any function. Copied fixtures keep their **place on the 3D stage** — the source position and rotation, scaled when the stages differ in size — and show **green** on both plans in step 3 (marked *+* in the target); fine-tune them afterwards in [[Stage and Meshes]]. Copying the same fixtures twice is flagged in step 4. A copied fixture is **pinned** to its copy — always 1:1, whatever the fan-out mode — and step 3 shows it as *✚ its copy* instead of a target list; the copies are also offered as targets for the other source fixtures (marked ✚).

**Step 3 starts with the mapping.** The two stage maps are folded under *🗺 Stage maps*; open them to check the mapping on the stage. The footer of steps 2–5 says what *Apply will do* (functions and widgets to port, fixtures mapped, errors and warnings).

**Choosing targets in step 3:** click the target box of a row — a drop-down opens with a tick box per target fixture, grouped *Exact match*, *Same model, different mode*, *Different model (values translated)*, plus *All exact matches* / *None*. Tick as many as you like; the chosen ones show as chips.

Everything the selection needs (chaser steps, collection members, scripts' targets, bound scenes, the fixture group of an RGB matrix) is **added automatically**; the box under the lists shows the total. **Next** goes straight to the mapping.

- **Meshes** *(2.5)*: the third column of the same card lists the source show's 3D meshes. A ticked mesh is added to the target's stage with a new ID, a full path to its model file (when it was found next to the source) and the same **visible place and floor height** (scaled when the stages differ); hidden stays hidden. Meshes whose model file isn't found here are copied as they are and said so in the report. You can copy meshes without any function.

### 3. Map fixtures
Each source fixture is sent to one or more target fixtures. The two stage plans at the top are coloured by the mapping: every target fixture has its own colour and the source fixtures sent to it share that colour (grey = no target), so you see at once whether left goes to left. **Auto-Map** has three strategies:

| Strategy | Use it when | What it does |
|---|---|---|
| Every exact match (fan-out) | the target has *more* fixtures of the same type | every source fixture → every target of the same model + mode; then pick a fan-out mode (tile, clone, block) |
| Same fixture ID | the target is a **reduced copy** of the source (same fixtures, some removed) | fixture 7 → fixture 7 when model and mode match; the rest has no target |
| Fan-in by stage position | the target has **fewer** fixtures (14 → 6), or **other fixture types** | per fixture type, sources and targets are sorted left → right on the 3D stage and split into equal neighbouring blocks (6 spots → 2: three each). A source type with no target of the same type is paired with a target type no source uses — same family first (moving head / colour / dimmer), bigger groups choose first |

When the target has none of the source's fixture types (e.g. a new Quick Start rig), step 3 starts with *Fan-in by stage position*.

**Fan-in** (fan-out mode *Fan-in*): several sources feed one target. For each scene the target takes the values of the **first source in its block that is lit** in that scene (else the first one the scene uses). So a chase across 8 PARs still lights one of the 4 targets on every step, and colours are never mixed.

Each row has **Port this fixture**: untick it when you realise, looking at the plans, that a fixture isn't needed. It gets no target, its values are left out, and functions (and VC widgets) that only light skipped fixtures are unticked in step 2 — go back and you'll see them unticked; tick the fixture again to bring them back. Hover a row to ring that fixture on the source plan and its target(s) on the target plan; click to keep the highlight.

Options:
- **Leave out source fixtures with no target** — e.g. the ceiling spots when porting into a floor-only rig. Scenes, matrices and EFX left with no fixture are removed from the port, with the chaser steps and buttons that used them (listed in the report). Without this option an unmapped fixture is an error.
- **Declare every channel** (on by default) — ported scenes set every channel of each target fixture; channels the source didn't set get their neutral value (shutter open, no program, Pan/Tilt centred). This prevents LTP bleed between looks.
- **Mirror Pan** per source fixture (16-bit aware).

**Different fixture types.** A badge under each row says how the values get there:
- *↔ Different type — values translated by capability*: both fixture definitions are known, so the look is translated instead of copied by channel number — intensity (dimmer, or baked into RGB when the target has no dimmer), colour (RGB/W/A/UV mixing ↔ colour wheel, nearest slot), pan/tilt (same angle from centre, using the fixtures' pan/tilt ranges), shutter (open / closed / strobe at the same relative speed) and gobo (same slot number). Everything else gets the target's neutral value.
- *⚠ Different type, definition missing — values copied channel by channel*: put the fixture's `.qxf` next to the workspace or install it in QLC+.

Sequence steps are remapped and translated like scenes. An EFX keeps only the targets that can run it: a movement EFX leaves out PARs (listed in step 4 and in the report).

#### The copies in the show's own looks *(1.10)*
A fixture copied in step 2 plays the functions ported with it. The looks the show **already has** (its scenes, chasers, cue lists, buttons) don't know it: without more, it stays dark when you press them. The card **The copies in the show's own looks** fixes that. For each copy, pick the existing fixture it **plays like**:

- Every scene and sequence step of the show that sets that fixture now sets the copy too, in the same colour and level. When the types differ (e.g. an RGB PAR → an RGBW spot), the values are translated by capability (dimmer, colour mixing, colour wheel, strobe), and every channel is declared.
- EFX that use that fixture get the copy too.
- Chasers, collections, cue lists, shows and VC buttons play those scenes, so they follow without any change.
- The functions ported in the same step keep their own values.
- **Suggested**: the nearest existing fixture **at the same level** (hanging above 1.5 m, or on the floor), on the **same side** of the stage. So ceiling lights follow ceiling lights. Each choice shows how many looks it joins. *None* leaves every copy dark in the show's looks; *Suggested* goes back to the suggestions.

**Not wired** — listed in step 4 and in the report, with what to do:

- **RGB matrices** stay on their fixture group, because their pattern would change with more heads. To include the copies, add them to the group in QLC+ (or to a copy of the group).
- **Scripts** that set channels directly.
- **Sliders in *Channels* mode**.
- A **missing fixture definition** (`.qxf`): values can't be translated without it. Put the `.qxf` next to the show or in QLC+'s own fixtures folder.

**How-to — add ceiling lights to a floor show**:
1. Open the floor show.
2. Function Porter: the source is the show that has the ceiling lights.
3. Step 2: tick its *Ceiling* group under *Fixtures and groups to copy* (functions are optional).
4. Step 3: check the *plays like* choices (e.g. Ceiling 1–3 → the left ceiling PAR, 4–6 → the right one).
5. Step 4: read the summary.
6. **✓ Apply to the show**, then **💾 Save as new file…**.

In QLC+, press a few looks: the new lights follow in the same colour.

### 4. Validate
Shows errors (they block the export), warnings and a summary — including, in fan-in mode, which sources feed each target, and for different fixture types what the translation will do (e.g. *target has no pan; position dropped (4×)*, *strobe dropped*) and which EFX targets are left out. **Next: Apply** is enabled when the plan is valid.

**Virtual Console options:**
- **Bring the Virtual Console widgets of the ported functions** (on by default). With a selection from step 2 those widgets come; otherwise every page item that uses a ported function.
- **Place on**: a new page (default, named *Ported from <source>*) or an existing target page. Widgets keep their size and inner layout and go to the first free spot, top-left first, never overlapping what is there; a continuation page is added when the page is full.
- **Key / MIDI bindings**: *keep unless already used in the target* (default), *source wins* (the ported widget takes the binding and the target widget that had it loses it), keep all, or drop all. The report names every binding dropped or moved and the widget that had it.
- **Key / MIDI input** (panel under the options): MIDI bindings only respond if the universe they listen on has the controller patched. For each source universe with bindings it shows the device (e.g. *SINCO*, input profile) and lets you choose the **target universe**; the status says what will happen — *same device already patched*, *will be patched* (the source's device, line and input profile are copied to the target universe, option *Copy the input patch*), *target has another device* (bindings kept, they will listen to it) or *won't respond*.
- **Also copy bindings onto matching existing target widgets**: for a Virtual Console you rebuilt — each source widget's key/MIDI bindings go onto the target widget with the same function (after porting) or the same type and caption (letters and digits only, so *🚨 PANIC RESET* matches *PANIC RESET*). CueList *Next / Previous / Stop* bindings go to the same slot.

- **Remove existing items from the target's Virtual Console** (optional, collapsed): tick pages, frames or widgets of the target you no longer want — they are left out of the new file (the target file itself is never changed) and their space is reused. Their functions stay; Doctor lists any that are no longer used (D016 warnings).

Rules: every ported widget gets a new ID; a button whose function isn't ported is left out; label-only buttons stay inside kept frames; Level sliders keep only channels of ported fixtures and start at 0 (a Level slider left up would hold its channels through every blackout).

### 5. Apply
Shows what will happen (how many functions, fixtures and groups, where the widgets go, what is removed). **✓ Apply to the show** adds it all to the show in progress as one step — nothing is written yet; **💾 Save as new file…** (on the finish screen, and top right in the header) writes the show with one report (undo it from the History or the Changes list on the left); the port report becomes part of the show's report when you save. The target is read again from the show first, so a change made meanwhile in another tool is kept. **Export a copy…** asks where to save `<target>_v<N+1>.qxw` and writes the **port report** (`<name>_port_report.txt`) next to it; the finish screen shows both file names and the folder.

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

## Example: festival show → a rig of other fixtures

Start in **Quick Start**: build the new rig (e.g. 2 × Chauvet Intimidator Spot 110 + 4 × SlimPAR 56), **💾 Save as new file…**, then **➜ Port from an existing show**. The Porter opens with the new rig as the target. Load *Festival_14fix* as the source, tick *FLOOR* and *CEILING* in step 2; step 3 maps the 6 ceiling spots to the 2 moving heads and the 8 floor PARs to the 4 SlimPARs, all *translated by capability* (e.g. *Dark Red* on the spots = red colour-wheel slot + low dimmer). Export: Doctor 0 errors / 0 warnings; the Quick Start PANIC RESET also stops the ported looks.

## Limits

- Different fixture types need both fixture definitions for the translation; without one, values are copied channel by channel (warned).
- Translation covers intensity, colour, pan/tilt, shutter and gobo; prism, zoom, macros and programs go to neutral.
- Shows (timeline) are copied but not re-timed.


## PANIC RESET as a script *(new in 2.4)*

Step 3 has **Make PANIC RESET a script** (on by default). If the target's PANIC RESET is a plain scene it cannot darken a look that is still running (dimmer and colour are HTP), so it becomes a script that stops every function first, then starts the scene — the same fix as Doctor D017 — and the ported functions are stopped too. Buttons that ran the scene now run the script.
