# Stage & Meshes

Place the **3D meshes** of a show — band members, risers, drum kit, truss — on the QLC+ 3D stage by **what you see**: the centre of the model on the stage and the height of its lowest point above the floor. One click puts a model (or all of them) exactly **on the floor**. Every edit goes into the [[Show in Progress]].

The views are on the left; the right side has four tabs:

| Tab | What is in it |
|---|---|
| **Selection** | the Meshes list (on the floor / floats / sinks), the fixtures, and the editor of the selected item; its label shows how many are selected |
| **Place** | push to an edge, centre, floor or ceiling; line up; space evenly; nudge — for what is selected |
| **Add** | add a mesh from your mesh folders |
| **Stage** | the stage type and size |
| **Groups** | the show's fixture groups: make one from the selected fixtures, rename, change, delete (see *Fixture groups* below) |

## Use it

1. Open the show (📂 Open…) → **Stage & Meshes** (side menu → 3 · Create).
2. The **plan** (seen from above: back at the top, audience at the bottom) and the **front** view (seen from the audience) show the stage, the fixtures (yellow dots) and the meshes.
3. The **Meshes** list (tab *Selection*) says, for each model, whether it stands *on the floor*, *floats* or *sinks* (and by how many mm). **⤓ Put all on the floor** fixes them all.
4. Click a mesh (in a view or in the list) to edit it:
   - **Centre X** (from the left edge, as seen from the audience), **Centre Z** (from the back edge), **Bottom** (above the floor, 0 = standing on it) → **Move**, or **⤓ On the floor**;
   - **Rotation** (°) and **Scale** (%, the same on X/Y/Z unless you untick it) → **Apply** — with *keep it on its spot and height* the model stays where it was and on the floor;
   - under *Model file, duplicate, remove*: relink the `.obj` file, ⧉ duplicate (0.5 m to the right), 🗑 remove, and the raw QLC+ values.
5. **Drag** a mesh in the plan (moves X/Z) or in the front view (moves X and height) — 10 mm steps. With several meshes selected, dragging one moves them all.
6. **Place** one or several meshes with one click (tab *Place*, see below).
7. **Add a mesh** (tab *Add*): list your folders of `.obj` models once (e.g. `~/Documents/QLC+/Meshes`), search, **＋ Add** — it goes to the centre of the stage, standing on the floor. Or paste the full path of an `.obj` file.
8. **Stage** (tab *Stage*): type (Simple ground, Simple box, Rock stage, Theatre stage) and size — the meshes keep their place.
9. Every edit goes straight into the [[Show in Progress]] (one step while you keep editing the stage). ↶ Undo / ↺ Discard changes work here; **Export a copy…** saves a separate file with `<name>_v<N+1>_stage_report.txt`.

## Place one or several meshes

Select meshes: click one (in the list or in a view); **Shift/⌘-click** adds or removes; **Select all** / **None** under the list. The **Place** tab then offers:

| Group | Buttons | What happens |
|---|---|---|
| To the stage | ⇤ Left · ↔ Centre · Right ⇥ · ⤒ Back · ↕ Middle · Front ⤓ · ⊕ Centre of the stage | The selection moves **as a group** (the meshes keep their spacing) until it touches that edge — or sits in the middle. *Gap to the edge* keeps it that many mm inside. |
| | ▁ On the floor · ▔ To the ceiling | **Each** mesh stands on the floor / hangs with its top at the stage height (minus the gap). |
| Line up (2+) | left edges · centres ↔ · right edges · backs · centres ↕ · fronts · bottoms · tops | Lined up on the outermost one of the selection (centres: on the selection's centre; bottoms: the lowest; tops: the highest). |
| Space evenly | ⇹ between the outer two, left–right · ⇳ back–front (3+) | Equal gaps between the meshes; the two outer ones stay where they are. |
| | ⟷ across the stage width · across the depth | Equal gaps across the whole stage (edges included, inside the gap to the edge) — e.g. a band line-up. |
| Nudge | ← → ↑ back ↓ front ▲ up ▼ down, *step* | Move by the step (default 100 mm). **Arrow keys** do the same (← → left/right, ↑ ↓ back/front, PgUp/PgDn up/down; with **Shift**: a tenth of the step). |

### Meshes and fixtures together

Fixtures are drawn with their body size (from their `.qxf` dimensions; 300 mm when the file doesn't say) and can be selected — in the views or in the *Fixtures* list under the meshes — dragged, nudged and placed with every tool above. Click one fixture to move it by its centre and height (tilt and pan stay as they are).

With **meshes and fixtures in the same selection**, *Move* chooses who moves: **only the meshes**, **only the fixtures** or **everything**. The ones that don't move are the **reference**: lining up and spacing are measured on them.

| You want | Select | Move | Click |
|---|---|---|---|
| A mesh exactly between two fixtures | the mesh + the two fixtures | only the meshes | centres ↔ (and *backs* to put it on their line) |
| A mesh at equal gaps between two fixtures | the same | only the meshes | ⇹ between the outer two |
| A fixture right above a musician | the fixture + the mesh | only the fixtures | centres ↔, centres ↕ |
| A row of floor PARs lined up with the risers | the PARs + the risers | only the fixtures | fronts |

Everything uses what you see (the model's box as placed, after rotation and scale). Meshes whose model file isn't found are skipped and listed; the status bar warns when a mesh now reaches past the stage edge. Every step can be undone.

**Example — a band line-up**: select the four musicians → ▁ On the floor → backs (same distance from the back) → ⟷ across the stage width with a 500 mm gap to the edge → nudge the drummer ↑ back 1 m.

## Fixture groups *(2.0)*

The tab **Groups** makes and edits the show's **fixture groups**: RGB matrices run on a group, the Look Builder makes looks per group, and the VC can select groups.

- The list shows each group with its fixtures and how many RGB matrices use it. **Show** selects its fixtures in the views; **Edit** opens it in the form below.
- **New group**:
  1. Select fixtures in the plan or front view (click, Shift/⌘-click for more), then **⬚ From the selection** — or tick them in the list.
  2. Give it a name.
  3. **＋ Create group**.
  The heads go in one row, **left → right as seen from the audience** (or *as listed*). The new group is highlighted in the list.
- **Edit**: rename it or change its fixtures, then **✓ Save group**. It keeps its ID, so matrices and VC widgets that use it keep working.
- **🗑 Delete** is refused while an RGB matrix runs on the group; the matrices are named.
- Names must be unique (case does not matter); spaces, quotes and a trailing `:` `;` `,` `.` are trimmed.
- Every change goes into the [[Show in Progress]] at once (History: *Stage & Meshes — fixture groups*; ↶ Undo works), and the stage report lists the groups added, changed or removed.

## How QLC+ 5 stores and places a mesh

Found by adding OBJ models in QLC+ 5.2.2, saving, and reading the QLC+ source (`qmlui/mainview3d.cpp`, `engine/src/monitorproperties.cpp`):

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

- **Position** (`XPos/YPos/ZPos`, mm) is always written; **rotation** (`XRot/YRot/ZRot`, degrees) only when not 0; **scale** (`XScale/YScale/ZScale`, factor) only when not 1; `Name` is optional; `Hidden="True"` hides it.
- **Res**: an absolute path, a path inside QLC+'s own mesh folder (`generic/cube.obj`), or relative to the workspace.
- QLC+ does **not** centre the model. It moves the model's own origin to
  `x = XPos/1000 − stage width/2 + model width/2`, `y = YPos/1000 + model height/2`, `z = ZPos/1000 − stage depth/2 + model depth/2` (model size before scaling), then scales and rotates the model (X · Y · Z) around its own origin.
- So **XPos/YPos/ZPos are not the position of anything you can see**. A character model drawn with its feet at y = 0 (1.8 m tall) needs `YPos = −900` to stand on a floor at 0 — that's why a hand-placed bassist ends up at an odd value like −755 (45 mm in the air on a Simple ground).
- **The floor**: the ground slab of *Simple box*, *Rock* and *Theatre* stages has its top at y = 0; the *Simple ground* slab (0.2 m) is centred on 0, so its top is at **y = 0.1 m**.
- **Z** grows towards the audience (ZPos 0 = back edge); **X** from the left edge as seen from the front.

Swiss Knife reads every vertex of the `.obj` to find the model's size and lowest point (after rotation and scale), shows the placement you see, and writes back `XPos/YPos/ZPos` in QLC+'s own terms and attribute order.

## Aim, hide and thumbnails *(new in 2.5)*

- **🎯 Aim** (select one or more fixtures): pick a mesh — aim at its centre, its top or the floor under it — or *a point* (Z from the back edge, height above the floor), then **Aim**. Only the **tilt** (XRot) changes; the pan (YRot) and roll stay as they are. 0° = straight down, positive = toward the front; Undo brings the old tilt back.
- **🙈 Hide / 👁 Show** (select meshes): QLC+'s `Hidden` flag — the mesh stays in the show but is not drawn in the 3D view; here it is dashed and marked 🙈 in the list.
- **Thumbnails** in *Add*: a small front-view drawing of each model of your mesh folders.
- Meshes can be copied to another show in the [[Function Porter]] (step 2).

## Notes

- A model whose file isn't found on this computer is listed (⚠) but can't be placed until you relink it; QLC+'s built-in `generic/cube.obj` is known even when QLC+'s mesh folder isn't found.
- Fixtures are shown for reference; they are placed with the [[Fixture Configurator]] and [[Quick Start]].
