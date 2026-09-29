# Stage & Meshes

Place the **3D meshes** of a show — band members, risers, drum kit, truss — on the QLC+ 3D stage by **what you see**: the centre of the model on the stage and the height of its lowest point above the floor. One click puts a model (or all of them) exactly **on the floor**. The result is a **new file**; the open workspace is never changed.

## Use it

1. Open the show (📂 Open…) → **Stage & Meshes** (sidebar → Build the rig).
2. The **plan** (seen from above: back at the top, audience at the bottom) and the **front** view (seen from the audience) show the stage, the fixtures (yellow dots) and the meshes.
3. The **Meshes** list says, for each model, whether it stands *on the floor*, *floats* or *sinks* (and by how many mm). **⤓ Put all on the floor** fixes them all.
4. Click a mesh (in a view or in the list) to edit it:
   - **Centre X** (from the left edge, as seen from the audience), **Centre Z** (from the back edge), **Bottom** (above the floor, 0 = standing on it) → **Move**, or **⤓ On the floor**;
   - **Rotation** (°) and **Scale** (%, the same on X/Y/Z unless you untick it) → **Apply** — with *keep it on its spot and height* the model stays where it was and on the floor;
   - under *Model file, duplicate, remove*: relink the `.obj` file, ⧉ duplicate (0.5 m to the right), 🗑 remove, and the raw QLC+ values.
5. **Drag** a mesh in the plan (moves X/Z) or in the front view (moves X and height) — 10 mm steps.
6. **Add a mesh**: list your folders of `.obj` models once (e.g. `~/Documents/QLC+/Meshes`), search, **＋ Add** — it goes to the centre of the stage, standing on the floor. Or paste the full path of an `.obj` file.
7. **Stage**: type (Simple ground, Simple box, Rock stage, Theatre stage) and size — the meshes keep their place.
8. ↶ Undo / ↺ Discard changes, then **💾 Save → new file…** (`<name>_v<N+1>.qxw` + `<name>_v<N+1>_stage_report.txt`).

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

## Notes

- A model whose file isn't found on this computer is listed (⚠) but can't be placed until you relink it; QLC+'s built-in `generic/cube.obj` is known even when QLC+'s mesh folder isn't found.
- Fixtures are shown for reference; they are placed with the [[Fixture Configurator]] and [[Quick Start]].
