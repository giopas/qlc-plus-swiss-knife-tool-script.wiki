# 🔧 Fixture Configurator

Design a stage rig from scratch, position fixtures on a 2D top-down canvas, auto-assign DMX addresses, and generate a ready-to-use QLC+ workspace from a template.

---

## Workflow

### 1. Load fixture definitions (.qxf)
Click **Add Fixture Type** to load one or more `.qxf` fixture definition files. Loaded types appear in the fixture library on the left.

### 2. Build the rig
Click **Add to Rig** to add instances of a fixture type. For each fixture you can set:
- **Name**
- **Height role** (5 tiers: Floor, Low, Mid, High, Truss)
- **Universe** and **DMX address** (or use Auto-DMX)

### 3. Position fixtures on the canvas
Drag fixtures on the **2D top-down canvas** to set their X (left/right) and Z (upstage/downstage) positions. The canvas shows:
- A grid with column labels (A, B, C…) and row numbers
- SR / SL labels on the sides
- AUDIENCE band at the bottom (downstage)

### 4. Configure stage dimensions
Set **Width**, **Depth**, and **Height** (in metres) using the toolbar fields. The canvas and grid scale automatically.

### 5. Auto-DMX
Click **Auto-DMX** to assign consecutive universe/address values to all fixtures in rig order.

### 6. Load a template workspace
Click **Load Template** to load a `.qxw` template. The Fixture Configurator will expand the template's Engine/Fixture blocks to match your new rig, and update 3D Monitor positions (`FxItem`) from the canvas layout.

### 7. Generate QXW
Click **Generate QXW**. A native Save dialog opens — choose where to save the new workspace. Your template file is untouched.

---

## Tips

- You can reuse the workspace already loaded in the main header as the template.
- The canvas is resizable — drag the handle between the canvas and rig table.
- Fixtures are colour-coded by their height role.
