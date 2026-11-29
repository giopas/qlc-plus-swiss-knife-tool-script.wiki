# Stage & Meshes

> **In one minute.** Stage & Meshes shows the 3D stage from above and from the front. You put the band and the set pieces where they stand, aim lights at them, and make groups of lights. Example: the drum riser goes at the back, the singer at the front, and the front lights aim at the singer. A saved stage layout starts the next show with the band already in place.

Place the **3D meshes** of a show (band members, risers, drum kit, truss) on the QLC+ 3D stage by **what you see**: the centre of the model on the stage and the height of its lowest point above the floor. One click puts a model, or all of them, exactly **on the floor**. Every edit goes into the [[Show in Progress]].

The views are on the left. The right side has five tabs:

| Tab | What is in it |
|---|---|
| **Selection** | The Meshes list (on the floor / floats / sinks), the fixtures, and the editor of the selected item. Its label shows how many items are selected |
| **Place** | Push to an edge, centre, floor or ceiling; line up; space evenly; nudge. It works on whatever is selected |
| **Add** | Add a mesh from your mesh folders |
| **Stage** | The stage type and size |
| **Groups** | The show's fixture groups: make one from the selected fixtures, rename, change, delete (see *Fixture groups* below) |

## Before you start

- A show open. Every edit goes straight into the show in progress.
- You add and patch lights in Quick Start and the Fixture Configurator. Here you move and aim them.

## Use it

1. Open the show (Open…) and go to **Stage & Meshes** (side menu, 3 · Create).
2. The **plan** (seen from above, back at the top and audience at the bottom) and the **front** view (seen from the audience) show the stage, the fixtures (yellow dots) and the meshes.
3. The **Meshes** list (tab *Selection*) says for each model whether it stands *on the floor*, *floats* or *sinks*, and by how many mm. **⤓ Put all on the floor** fixes them all.
4. Click a mesh, in a view or in the list, to edit it:
   - **Centre X** (from the left edge, as seen from the audience), **Centre Z** (from the back edge) and **Bottom** (above the floor, 0 = standing on it), then **Move**, or **⤓ On the floor**.
   - **Rotation** (°) and **Scale** (%, the same on X/Y/Z unless you untick it), then **Apply**. With *keep it on its spot and height* the model stays where it was and on the floor.
   - **Delete** removes it from the stage. Under *Model file, duplicate, QLC+ values* you can relink the `.obj` file, ⧉ duplicate (0.5 m to the right) and see the raw QLC+ values.
   - Several meshes selected: **Delete N mesh(es)** removes them in one step. The **Delete** key does the same. Fixtures are never removed here; Undo brings the meshes back.
5. **Drag** a mesh in the plan (moves X/Z) or in the front view (moves X and height) in 10 mm steps. With several meshes selected, dragging one moves them all.
6. **Place** one or several meshes with one click (tab *Place*, see below).
7. **Add a mesh** (tab *Add*): list your folders of `.obj` models once (for example `~/Documents/QLC+/Meshes`), search, and press **＋ Add**. The mesh goes to the centre of the stage, standing on the floor. You can also paste the full path of an `.obj` file.
8. **Stage** (tab *Stage*): choose the type (Simple ground, Simple box, Rock stage, Theatre stage) and the size, then say what the meshes and fixtures do when the size changes (see *Resize the stage* below).
9. Every edit goes straight into the [[Show in Progress]] (as one step while you keep editing the stage). ↶ Undo and ↺ Discard changes work here. **Export a copy…** saves a separate file with `<name>_v<N+1>_stage_report.txt`.

## Resize the stage

Type the new width, height and depth in the *Stage* tab, pick what the meshes and fixtures do, and press **Apply**. The choice is remembered.

| Choice | What happens |
|---|---|
| squeeze or stretch with it | Each mesh and fixture keeps its share of the room on every side. One touching the left wall still touches it, one in the middle stays in the middle, a light hung under the ceiling stays under the new ceiling. Nothing changes size, so on a much smaller stage things can end up close together. |
| keep their distance from the centre | The rig stays around the middle of the stage and moves as a whole. A smaller stage can leave things outside on every side. |
| keep their distance from the left and back edges | Nothing moves on the floor (how it worked before 3.24.0). A smaller stage can leave things outside on the right and the front. |

Example: a 6 × 3 × 4 m box made 4 × 2.7 × 3 m with *squeeze or stretch*. The riser in the middle is still in the middle, the cube against the right wall is still against it, and the spots hung at 3 m now hang at 2.7 m.

## What no longer fits

A mesh or fixture that reaches past the stage is drawn in red, beside the stage: the two views grow to show it. The card **Off the stage** lists each one and the side it is past (left, right, back, front or too high). From there:

- **Select them** selects them all, to move them with the *Place* tab or by dragging.
- **Bring all inside** moves each one back inside by the shortest way. One larger than the stage is centred on it; one that is too high is lowered, never below the floor. With some of them selected, only those move.
- **Delete these N mesh(es)** removes the meshes that are off the stage. The fixtures stay.

Undo brings back anything changed here.

## Place one or several meshes

Select meshes by clicking one (in the list or in a view). **Shift/⌘-click** adds or removes one, and **Select all** / **None** under the list select or clear everything. The **Place** tab then offers:

| Group | Buttons | What happens |
|---|---|---|
| To the stage | ⇤ Left · ↔ Centre · Right ⇥ · ⤒ Back · ↕ Middle · Front ⤓ · ⊕ Centre of the stage | The selection moves **as a group** (the meshes keep their spacing) until it touches that edge, or sits in the middle. *Gap to the edge* keeps it that many mm inside. |
| | ▁ On the floor · ▔ To the ceiling | **Each** mesh stands on the floor, or hangs with its top at the stage height (minus the gap). |
| Line up (2+) | left edges · centres ↔ · right edges · backs · centres ↕ · fronts · bottoms · tops | Lines up on the outermost mesh of the selection. Centres use the selection's centre, bottoms the lowest mesh, tops the highest. |
| Space evenly | ⇹ between the outer two, left to right · ⇳ back to front (3+) | Equal gaps between the meshes. The two outer ones stay where they are. |
| | ⟷ across the stage width · across the depth | Equal gaps across the whole stage (edges included, inside the gap to the edge), for example a band line-up. |
| Nudge | ← → ↑ back ↓ front ▲ up ▼ down, *step* | Moves by the step (default 100 mm). **Arrow keys** do the same (← → left/right, ↑ ↓ back/front, PgUp/PgDn up/down). With **Shift** the move is a tenth of the step. |

### What the two views show

The bar above the plan changes only the drawing, never the show:

- **Meshes** and **Fixtures** show or hide each kind in both views.
- **On top** says which kind is drawn over the other. Choose *Fixtures* to click a fixture that sits inside a truss or behind a riser, *Meshes* to grab the mesh instead.
- **Where they point** draws a rough beam from every fixture, or only from the selected ones, or none. The beam follows the fixture's tilt, pan and roll, turned the way QLC+ turns them in its 3D view, and the lens of its definition (25° when the definition gives none). On the plan you also see the spot where it lands on the floor; a beam that does not reach the floor is drawn 4 m long. The dashed line is the middle of the beam. It is a guide for aiming, not a light simulation: QLC+'s 3D view is the place to check the real look.

The fixture list shows the rotation of each fixture (↻ tilt/pan/roll) when it is not zero. Your choices are remembered on this computer.

### Meshes and fixtures together

Fixtures are drawn at their body size (from their `.qxf` dimensions, or 300 mm when the file doesn't say). You can select them in the views or in the *Fixtures* list under the meshes, then drag, nudge and place them with every tool above. Click one fixture to move it by its centre and height. Its tilt and pan stay as they are.

When **meshes and fixtures are in the same selection**, *Move* chooses who moves: **only the meshes**, **only the fixtures** or **everything**. The items that don't move are the **reference**, and lining up and spacing are measured on them.

| You want | Select | Move | Click |
|---|---|---|---|
| A mesh exactly between two fixtures | the mesh + the two fixtures | only the meshes | centres ↔ (and *backs* to put it on their line) |
| A mesh at equal gaps between two fixtures | the same | only the meshes | ⇹ between the outer two |
| A fixture right above a musician | the fixture + the mesh | only the fixtures | centres ↔, centres ↕ |
| A row of floor PARs lined up with the risers | the PARs + the risers | only the fixtures | fronts |

All of this works on what you see: the model's box as placed, after rotation and scale. Meshes whose model file isn't found are skipped and listed. The status bar warns when a mesh now reaches past the stage edge. Every step can be undone.

**Example, a band line-up:** select the four musicians, press ▁ On the floor, then backs (same distance from the back), then ⟷ across the stage width with a 500 mm gap to the edge. Finally nudge the drummer ↑ back by 1 m.

## Stage layouts

The **Layouts** tab lists saved layouts of the stage and the band: three built in (Full band, Acoustic, Festival) and your own. **Use** puts a layout on the stage, in place of the meshes now there or next to them, and can take its stage type and size. The position of each item is kept relative to the centre line and the back edge, so a layout fits another stage width; items that reach past the edge are reported. A model your computer does not have is drawn as a block of the same size.

**Save as layout** keeps the visible meshes of the show in progress. Layouts are shared through the Library (kind *Stage layout*). Quick Start can start a show from a layout, the Look Builder aims its places at the members by name, and Cabling takes its band floor from the meshes and can add the walkways of a layout to the plan.

The idea comes from mjcmatrix (Matt C), [QLC+ wiki](https://github.com/mjcmatrix/qlcplus/wiki).

## Fixture groups

The **Groups** tab makes and edits the show's **fixture groups**. RGB matrices run on a group, the [[Look Builder]] makes looks per group, and the VC can select groups.

- The list shows each group with its fixtures and how many RGB matrices use it. **Show** selects its fixtures in the views, and **Edit** opens it in the form below.
- To make a **new group**:
  1. Select fixtures in the plan or front view (click, Shift/⌘-click for more), then press **⬚ From the selection**, or tick them in the list.
  2. Give it a name.
  3. Press **＋ Create group**.
  The heads go in one row, **left to right as seen from the audience** (or *as listed*). The new group is highlighted in the list.
- To **edit** a group, rename it or change its fixtures, then press **✓ Save group**. It keeps its ID, so matrices and VC widgets that use it keep working.
- **Delete** is refused while an RGB matrix runs on the group, and the matrices are named.
- Names must be unique (case does not matter). Spaces, quotes and a trailing `:` `;` `,` `.` are trimmed.
- Every change goes into the [[Show in Progress]] at once (History: *Stage & Meshes, fixture groups*; ↶ Undo works), and the stage report lists the groups added, changed or removed.

## How QLC+ 5 stores and places a mesh

This comes from adding OBJ models in QLC+ 5.2.2, saving, and reading the QLC+ source (`qmlui/mainview3d.cpp`, `engine/src/monitorproperties.cpp`):

```xml
<Monitor DisplayMode="0" ShowLabels="0">
  <Grid Width="5" Height="3" Depth="5" Units="0" POV="1"/>   <!-- stage size, m (Units="1": feet) -->
  <StageItem>0</StageItem>                                    <!-- 0 simple ground · 1 simple box · 2 rock · 3 theatre -->
  <FxItem ID="0" XPos="750" YPos="2900" ZPos="90" XRot="31"/> <!-- fixtures -->
  <MeshItem ID="0" XPos="325" YPos="-755" ZPos="2500"
            Res="/Users/me/Documents/QLC+/Meshes/Bassist.obj"/>
  <MeshItem ID="1" XPos="2450" YPos="155" ZPos="-60" YRot="43" XScale="0.87"
            Res="generic/cube.obj"/>
</Monitor>
```

- **Position** (`XPos/YPos/ZPos`, mm) is always written. **Rotation** (`XRot/YRot/ZRot`, degrees) is written only when it isn't 0, and **scale** (`XScale/YScale/ZScale`, factor) only when it isn't 1. `Name` is optional, and `Hidden="True"` hides the mesh.
- **Res** is an absolute path, a path inside QLC+'s own mesh folder (`generic/cube.obj`), or a path relative to the workspace.
- QLC+ does **not** centre the model. It moves the model's own origin to
  `x = XPos/1000 − stage width/2 + model width/2`, `y = YPos/1000 + model height/2`, `z = ZPos/1000 − stage depth/2 + model depth/2` (model size before scaling), then scales and rotates the model (X · Y · Z) around its own origin.
- So **XPos/YPos/ZPos are not the position of anything you can see**. A character model drawn with its feet at y = 0 (1.8 m tall) needs `YPos = −900` to stand on a floor at 0. That is why a hand-placed bassist ends up at an odd value like −755 (45 mm in the air on a Simple ground).
- **The floor:** the ground slab of the *Simple box*, *Rock* and *Theatre* stages has its top at y = 0. The *Simple ground* slab (0.2 m) is centred on 0, so its top is at **y = 0.1 m**.
- **Z** grows towards the audience (ZPos 0 = back edge). **X** counts from the left edge as seen from the front.

Swiss Knife reads every vertex of the `.obj` to find the model's size and lowest point (after rotation and scale), shows you the placement you see, and writes back `XPos/YPos/ZPos` in QLC+'s own terms and attribute order.

## Aim, hide and thumbnails

- **Aim** (select one or more fixtures): pick a mesh and aim at its centre, its top or the floor under it, or pick *a point* (Z from the back edge, height above the floor), then press **Aim**. Only the **tilt** (XRot) changes. The pan (YRot) and roll stay as they are. 0° is straight down and positive values tilt toward the front. Undo brings the old tilt back.
- **Hide / Show** (select meshes) sets QLC+'s `Hidden` flag. The mesh stays in the show but isn't drawn in the 3D view. Here it is dashed and marked in the list.
- **Thumbnails** in *Add* are small front-view drawings of each model in your mesh folders.
- You can copy meshes to another show in the [[Function Porter]] (step 2).

## Notes

- A model whose file isn't found on this computer is listed (⚠) but can't be placed until you relink it. QLC+'s built-in `generic/cube.obj` is known even when QLC+'s mesh folder isn't found.
- You add and patch fixtures with the [[Fixture Configurator]] and [[Quick Start]]. Here you move and aim them.

## If it does not work

- **A model is listed with a warning and cannot be placed.** Its file is not found on this computer. Relink it first. QLC+'s built-in `generic/cube.obj` is always known.
- **A mesh floats above or sinks into the floor.** Use the one-click **on the floor** action, which sets the lowest point of the model on the floor.
- **A layout does not fit my stage.** Positions are kept relative to the centre line and the back edge, so a layout fits another stage width. **Use** can also take the layout's stage type and size.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: mesh, stage layout, fixture group, truss, moving head.
