# Function Porter

> **In one minute.** Function Porter copies looks, chasers and effects, together with their buttons, from one show into another. The two shows may have different lights. Example: the festival show has the looks the band loves, and the pub has a smaller rig. The Porter maps each festival light to a pub light and carries the looks and buttons across.

Copy looks, chasers and effects from one show file into another, **together with their Virtual Console buttons and frames**. The rigs may differ, for example a 14-fixture festival show going into a 6-fixture pub rig.

The Porter brings the functions **into the [[Show in Progress]]**, as one step you can undo. It also copies **fixtures and fixture groups** from the other show, which is what the old QXW Merger did. The source file is never changed. With another file as the target, the result is a new file `<target>_v<N+1>.qxw`, with a port report next to it.

---

## Function Porter or QLC+ Fixture Remap?

QLC+ has its own **Fixture Remap** (back in QLC+ 5.2.2). It is the right tool when you stay in the same show and the new lights are the same kind as the old ones. The Porter is for the cases Remap does not cover.

| | QLC+ Fixture Remap | Function Porter |
|---|---|---|
| Where | Inside one show | Between two show files, or from another file into the show in progress |
| What comes along | The whole show | What you tick: console pages, frames or single buttons, functions, fixtures, groups, 3D meshes, with everything they need |
| Fewer lights than before | One light can go to several, not several to one | Several lights can feed one (*fan-in*), so 14 lights fit into 6 |
| Lights of another kind | Channels are matched by kind, so an RGB colour has nothing to match on a colour wheel | Looks are translated by what each light can do: colour mixing to the nearest wheel slot, brightness into RGB when there is no dimmer, pan and tilt by angle |
| Pairing the lights | By hand | Auto-Map by model, by fixture ID or by place on the stage, then by hand |
| Buttons and controllers | Remapped with the show | Placed on a page of your choice without overlap; key and MIDI clashes solved; the controller's input patch copied |
| After | A new project file | The Doctor's check, one step in the History you can undo, a report, and a mapping you can save for the next show |

Same show, same kind of light: use Remap. To swap a light for one of another kind, see [[Swiss Knife and QLC#swap-one-light-model-for-another]].

## Before you start

- Open the show you are bringing things **into**. It is the target, and it is chosen for you.
- Have the other show ready as a `.qxw` file. It is the source and is never changed.
- If the lights are different models, the Porter needs both fixture definitions to translate between them.

## The five steps

The steps are shown at the top of the screen; the footer's button says where it goes (*Next: Map →*). Inside the guided route *Adapt a show to a new venue* they appear on the route's second row, under *Bring functions*, and when you don't need to bring anything, *Not needed? Skip it* moves on to the next step of the route.

### 1. Load
Pick the **source** (where the functions are) and the **target**. With a show open, the target is **The show in progress**, which is chosen for you. **Another file…** ports into a file instead (export only). *⤵ Opened file* uses the file the show was opened from as the source.

Once loaded, each file's rig is drawn from above, like the Fixtures tab with the audience at the bottom, using the positions saved in QLC+'s 3D view. A file with no 3D positions shows a note instead.

### 2. Select
Tick what you want in the new show. There are lists for widgets, functions, fixtures and meshes, and you can combine them.

- **From the source Virtual Console**: pages, frames and buttons. Ticking a page or frame ticks everything inside it (a frame shows a dash when only part of it is ticked). Their functions are selected, and those widgets are what step 4 brings into the target. ✓ All / ✗ None apply to this list.
- **Functions**: tick functions by name or type. ✓ All / ✗ None apply to the functions currently shown, after search and type filter. If you untick a function that came from a ticked widget, it stays out.
- **Fixtures and groups to copy into the target**: this is what the QXW Merger did. Ticked source fixtures are **added** to the target with the next free fixture ID. They keep their universe and address when those channels are free, and otherwise take the first free block of that universe (the report says so). A name already in the target gets *(2)*. Ported functions that use these fixtures play on the copies. A ticked **group** is rebuilt on the copied (or mapped) fixtures, so ticking a group ticks its fixtures, and an identical group already in the target is reused. You can copy fixtures and groups without any function.

  Copied fixtures keep their **place on the 3D stage**: the source position and rotation, scaled when the stages differ in size. They show **green** on both plans in step 3 (marked *+* in the target), and you can fine-tune them afterwards in [[Stage and Meshes]]. Step 4 flags it if you copy the same fixtures twice. A copied fixture is **pinned** to its copy, always 1:1 whatever the fan-out mode, and step 3 shows it as *✚ its copy* instead of a target list. The copies are also offered as targets for the other source fixtures (marked ✚).
- **Meshes**: the third column of the same card lists the source show's 3D meshes. A ticked mesh is added to the target's stage with a new ID, a full path to its model file (when the file was found next to the source) and the same **visible place and floor height**, scaled when the stages differ. A hidden mesh stays hidden. If a mesh's model file isn't found, the mesh is copied as it is and the report says so. You can copy meshes without any function.

Everything the selection needs is **added automatically**: chaser steps, collection members, the targets of scripts, bound scenes, and the fixture group of an RGB matrix. The box under the lists shows the total. **Next** goes straight to the mapping.

The footer of steps 2 to 5 says what *Apply will do*: functions and widgets to port, fixtures mapped, errors and warnings.

### 3. Map fixtures
Step 3 starts with the mapping. The two stage maps are folded under *Stage maps*, and you can open them to check the mapping on the stage.

Each source fixture is sent to one or more target fixtures. The two stage plans at the top are coloured by the mapping. Every target fixture has its own colour, and the source fixtures sent to it share that colour (grey means no target), so you can see at once whether left goes to left.

**Choosing targets.** Click the target box of a row. A drop-down opens with a tick box per target fixture, grouped as *Exact match*, *Same model, different mode* and *Different model (values translated)*, plus *All exact matches* and *None*. Tick as many as you like, and the chosen ones show as chips.

**Save mapping… / Load mapping…** keep the choices of this step in a small file (`<source>_to_<target>.portermap.json`): the targets of each light, the lights not ported, Mirror Pan and the options below. Load it in the next port between the same two rigs. Lights are found by name and ID, so a show that numbers its lights differently still works; lights the file does not know are auto-mapped, and the status line says how many. QLC+'s Fixture Remap cannot reopen a mapping once it is made.

**Auto-Map** has three strategies:

| Strategy | Use it when | What it does |
|---|---|---|
| Every exact match (fan-out) | the target has *more* fixtures of the same type | every source fixture goes to every target of the same model and mode; then you pick a fan-out mode (tile, clone, block) |
| Same fixture ID | the target is a **reduced copy** of the source (same fixtures, some removed) | fixture 7 goes to fixture 7 when model and mode match; the rest have no target |
| Fan-in by stage position | the target has **fewer** fixtures (14 → 6), or **other fixture types** | per fixture type, sources and targets are sorted left to right on the 3D stage and split into equal neighbouring blocks (6 spots → 2: three each). A source type with no target of the same type is paired with a target type that no source uses, same family first (moving head, colour, dimmer), and bigger groups choose first |

When the target has none of the source's fixture types (a new Quick Start rig, for example), step 3 starts with *Fan-in by stage position*.

**Fan-in** (fan-out mode *Fan-in*) lets several sources feed one target. For each scene, the target takes the values of the **first source in its block that is lit** in that scene, and otherwise the first one the scene uses. A chase across 8 PARs therefore still lights one of the 4 targets on every step, and colours are never mixed.

Each row has **Port this fixture**. Untick it when you see on the plans that a fixture isn't needed. It gets no target and its values are left out. Functions and VC widgets that light only skipped fixtures are unticked in step 2: go back and you will see them unticked, and tick the fixture again to bring them back. Hover over a row to ring that fixture on the source plan and its target(s) on the target plan, and click to keep the highlight.

Options:
- **Leave out source fixtures with no target**, for instance the ceiling spots when you port into a floor-only rig. Scenes, matrices and EFX left with no fixture are removed from the port, together with the chaser steps and buttons that used them (the report lists them). Without this option, an unmapped fixture is an error.
- **Declare every channel** (on by default). Ported scenes set every channel of each target fixture, and channels the source didn't set get their neutral value (shutter open, no program, Pan/Tilt centred). This prevents LTP bleed between looks.
- **Mirror Pan** per source fixture (16-bit aware).
- **Make PANIC RESET a script** (on by default). See the last section of this page.

**Different fixture types.** A badge under each row says how the values get there:
- `↔ Different type — values translated by capability`: both fixture definitions are known, so the look is translated and not copied by channel number. Intensity goes to the dimmer, or is baked into RGB when the target has no dimmer. Colour moves between RGB/W/A/UV mixing and the colour wheel (nearest slot). Pan/tilt keeps the same angle from centre, using the fixtures' pan/tilt ranges. Shutter keeps open, closed or strobe at the same relative speed, and gobo keeps the same slot number. Everything else gets the target's neutral value.
- `⚠ Different type, definition missing — values copied channel by channel`: put the fixture's `.qxf` next to the workspace or install it in QLC+.

Sequence steps are remapped and translated like scenes. An EFX keeps only the targets that can run it, so a movement EFX leaves out PARs (step 4 and the report list them).

#### The copies in the show's own looks
A fixture copied in step 2 plays the functions ported with it. The looks the show **already has** (its scenes, chasers, cue lists and buttons) don't know about it, so the copy stays dark when you press them. The card **The copies in the show's own looks** fixes that. For each copy, pick the existing fixture it **plays like**:

- Every scene and sequence step of the show that sets that fixture now sets the copy too, in the same colour and level. When the types differ (an RGB PAR → an RGBW spot, say), the values are translated by capability (dimmer, colour mixing, colour wheel, strobe) and every channel is declared.
- EFX that use that fixture get the copy too.
- Chasers, collections, cue lists, shows and VC buttons play those scenes, so they follow without any change.
- The functions ported in the same step keep their own values.
- **Suggested** is the nearest existing fixture **at the same level** (hanging above 1.5 m, or on the floor) and on the **same side** of the stage, so ceiling lights follow ceiling lights. Each choice shows how many looks it joins. *None* leaves every copy dark in the show's looks, and *Suggested* goes back to the suggestions.

Some things are **not wired**. Step 4 and the report list them, with what to do:

- **RGB matrices** stay on their fixture group, because their pattern would change with more heads. To include the copies, add them to the group in QLC+ (or to a copy of the group).
- **Scripts** that set channels directly.
- **Sliders in *Channels* mode**.
- A **missing fixture definition** (`.qxf`): values can't be translated without it. Put the `.qxf` next to the show or in QLC+'s own fixtures folder.

**How-to: add ceiling lights to a floor show.**
1. Open the floor show.
2. In the Function Porter, choose the show that has the ceiling lights as the source.
3. Step 2: tick its *Ceiling* group under *Fixtures and groups to copy* (functions are optional).
4. Step 3: check the *plays like* choices (for example Ceiling 1 to 3 → the left ceiling PAR, 4 to 6 → the right one).
5. Step 4: read the summary.
6. Press **✓ Apply to the show**, then **Save as new file…**.

In QLC+, press a few looks. The new lights follow in the same colour.

### 4. Validate
Step 4 shows errors (they block the export), warnings and a summary. In fan-in mode the summary says which sources feed each target. For different fixture types it says what the translation will do (for example *target has no pan; position dropped (4×)* or *strobe dropped*) and which EFX targets are left out. **Next: Apply** is enabled when the plan is valid.

**Virtual Console options:**
- **Bring the Virtual Console widgets of the ported functions** (on by default). With a selection from step 2, those widgets come along. Without one, every page item that uses a ported function comes.
- **Place on**: a new page (the default, named *Ported from <source>*) or an existing target page. Widgets keep their size and inner layout and go to the first free spot, top-left first, never overlapping what is there. A continuation page is added when the page is full.
- **Key / MIDI bindings**: *keep unless already used in the target* (the default), *source wins* (the ported widget takes the binding and the target widget that had it loses it), keep all, or drop all. The report names every binding dropped or moved and the widget that had it.
- **Key / MIDI input** (the panel under the options): MIDI bindings only respond if the universe they listen on has the controller patched. For each source universe with bindings, the panel shows the device (for example *SINCO*, with its input profile) and lets you choose the **target universe**. The status says what will happen: *same device already patched*, *will be patched* (the source's device, line and input profile are copied to the target universe, under the option *Copy the input patch*), *target has another device* (the bindings are kept and will listen to it) or *won't respond*.
- **Also copy bindings onto matching existing target widgets**: use this for a Virtual Console you rebuilt. Each source widget's key/MIDI bindings go onto the target widget with the same function (after porting) or the same type and caption (letters and digits only, so *PANIC RESET* matches *PANIC RESET*). CueList *Next / Previous / Stop* bindings go to the same slot.
- **Remove existing items from the target's Virtual Console** (optional, collapsed): tick pages, frames or widgets of the target that you no longer want. They are left out of the new file (the target file itself is never changed) and their space is reused. Their functions stay, and Doctor lists any that are no longer used (D016 warnings).

Rules: every ported widget gets a new ID. A button whose function isn't ported is left out. Label-only buttons stay inside kept frames. Level sliders keep only the channels of ported fixtures and start at 0, because a Level slider left up would hold its channels through every blackout.

### 5. Apply
Step 5 shows what will happen: how many functions, fixtures and groups, where the widgets go, and what is removed.

**✓ Apply to the show** adds it all to the show in progress as one step. Nothing is written yet. You can undo it from the History or the Changes list on the left. **Save as new file…** (on the finish screen, and top right in the header) then writes the show, and the port report becomes part of the show's report. The target is read again from the show first, so a change made meanwhile in another tool is kept.

**Export a copy…** asks where to save `<target>_v<N+1>.qxw` and writes the **port report** (`<name>_port_report.txt`) next to it. The finish screen shows both file names and the folder. You can also use **Copy Report**.

**Doctor** checks the result first. If the port adds an error the target didn't already have, nothing is written and the errors are listed.

---

## Example: festival show → pub rig

| | Festival_14fix | Pub rig |
|---|---|---|
| Fixtures | 6 ceiling spots + 8 floor PARs | 6 of the same PARs (same IDs) |

1. Source *Festival_14fix*, target the pub rig.
2. Tick the *COMBINED FX* frame and press **Select their functions** (48 functions, 156 with dependencies).
3. Auto-Map **Same fixture ID**, and tick *Leave out source fixtures with no target*.
4. Place on the pub's page. Validate.
5. Export: 147 functions ported, 9 left out (ceiling-only), 53 widgets placed, Doctor 0 errors.

For a different 6-fixture rig (2 spots + 4 PARs), use **Fan-in by stage position** instead.

## Example: festival show → a rig of other fixtures

Start in **Quick Start**. Build the new rig (for example 2 × Chauvet Intimidator Spot 110 + 4 × SlimPAR 56), press **Save as new file…**, then **➜ Port from an existing show**. The Porter opens with the new rig as the target. Load *Festival_14fix* as the source and tick *FLOOR* and *CEILING* in step 2. Step 3 maps the 6 ceiling spots to the 2 moving heads and the 8 floor PARs to the 4 SlimPARs, all *translated by capability* (*Dark Red* on the spots becomes the red colour-wheel slot plus a low dimmer, for instance). Export: Doctor 0 errors and 0 warnings, and the Quick Start PANIC RESET also stops the ported looks.

## PANIC RESET as a script

Step 3 has **Make PANIC RESET a script**, on by default. Say the target's PANIC RESET is a plain scene. It cannot darken a look that is still running (dimmer and colour are HTP), so the Porter turns it into a script that stops every function first and then starts the scene. This is the same fix as Doctor D017, and the ported functions are stopped too. Buttons that ran the scene now run the script.

If the target has a Quick Start **PANIC RESET** script already, the Porter extends it to stop the ported functions too. It reads script commands in both forms QLC+ writes (`stopfunction:6` and the `Engine.stopFunction(6);` form that QLC+ 5.3.0 saves) and edits the script in its own style.

## Limits

- Different fixture types need both fixture definitions for the translation. Without one, values are copied channel by channel and you get a warning.
- Translation covers intensity, colour, pan/tilt, shutter and gobo. Prism, zoom, macros and programs go to neutral.
- Shows (timeline) are copied but not re-timed.

If you have connected Claude to Swiss Knife, Claude can read a source show and run a port through the same connection. See [[Connect Claude to Swiss Knife]].

## If it does not work

- **Step 4 shows errors and the next button is grey.** A source light with no target is an error. Map it, or tick *Leave out source fixtures with no target*.
- **A ported look has no pan, zoom or prism.** The translation covers intensity, colour, pan and tilt, shutter and gobo. Prism, zoom, macros and programs go to neutral. Without the two definitions, values are copied channel by channel and you get a warning.
- **My MIDI buttons do nothing in the new show.** A MIDI binding only works when the controller is patched on the universe it listens on. The panel under the Virtual Console options lets you choose the target universe.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: scene, chaser, fixture, fixture group, mesh, Virtual Console, binding, MIDI, PANIC RESET, highest value wins.
