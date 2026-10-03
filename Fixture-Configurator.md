# 🔧 Fixture Configurator

Design a stage rig from scratch: position fixtures on a 2D top-down canvas, auto-assign DMX addresses, and generate a ready-to-use QLC+ workspace from a template — 3D Monitor positions included.

---

## Workflow

### 1. Load fixture definitions (.qxf)
**Add Fixture Type** loads one or more `.qxf` fixture definition files into the library on the left. You can also **import the fixtures of the currently loaded workspace** straight into the rig.

### 2. Build the rig
**Add to Rig** creates instances of a fixture type. Per fixture you set:

- **Name**
- **Height role** — 5 tiers: Floor, Low, Mid, High, Truss (fixtures are colour-coded by role on the canvas)
- **Universe** and **DMX address** — or leave it to Auto-DMX

Reorder with the ▲/▼ buttons — rig order determines Auto-DMX sequence.

### 3. Position fixtures on the canvas
Drag fixtures on the **2D top-down canvas** to set X (left/right) and Z (upstage/downstage). The canvas shows:

- a grid with column letters (A, B, C…) and row numbers — the same cell references used in checklists
- **SR / SL** labels on the sides
- an **AUDIENCE** band at the bottom (downstage)
- optional **front view** and **side view** toggles to check heights

### 4. Configure stage dimensions
Set **Width**, **Depth**, and **Height** in metres; canvas and grid rescale automatically. The grid column/row count is configurable.

### 5. Auto-DMX
Assigns consecutive universe/address values to all fixtures in rig order — no address maths, no overlaps.

### 6. Load a template workspace
**Load Template** loads a `.qxw` whose Engine/Fixture blocks are expanded to match your rig, and whose 3D Monitor positions (`FxItem`) are updated from the canvas layout. Each fixture keeps the **tilt** it has in the template; a new one gets the default from its height and depth, as in [[Quick Start]] (truss down, floor up, toward the stage centre) — before 2.1 every fixture got 65°. You can reuse the workspace already loaded in the app as the template.

### 7. 💾 Save as new file…
A Save dialog opens for the new workspace (the rig only: fixtures, patch, 3D positions) — the template file is untouched. Open it (📂 Open…) to make it the [[Show in Progress]].

### 8. Export a blueprint PDF
The rig can be exported directly as a **scaled blueprint PDF** (paper-size selector) for printing — same renderer as the stage plot of [[Show Paperwork]].

---

## Example use cases

**New venue, same show.** Take your show template, rebuild the physical layout for the new stage (drag the washes wider, move the truss upstage 1 m), Auto-DMX, generate. The functions and VC come from the template; only geometry and patch change.

**Pre-production without the rig.** Design the whole rig at home from `.qxf` files, print the blueprint PDF for the venue tech, and arrive with a workspace whose 3D Monitor already matches reality.

**Patch sheet in minutes.** Even if you don't need the generated workspace, Add-to-Rig + Auto-DMX + Blueprint PDF is the fastest way to produce a clean, scaled patch drawing.

---

## Tips

- The canvas is resizable — drag the handle between canvas and rig table.
- Fixtures keep their height role colour on the blueprint export, so tiers are readable in print.
- Definitions for almost any fixture can be downloaded from the [QLC+ fixture repository](https://github.com/mcallegari/qlcplus/tree/master/resources/fixtures).
