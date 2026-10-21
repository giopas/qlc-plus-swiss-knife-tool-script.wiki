# Fixture Configurator

> **In one minute.** The Fixture Configurator lays out a stage rig from scratch. You drag lights onto a flat plan of the stage, it gives them DMX addresses, and it saves a QLC+ workspace with the lights in place in the 3D view. Example: you plan the pub's six lights at home, print the blueprint and take it to the venue.

Design a stage rig from scratch. You position fixtures on a 2D top-down canvas, let the tool assign DMX addresses, and generate a ready-to-use QLC+ workspace from a template, 3D Monitor positions included.

---

## Before you start

- A definition file (`.qxf`) for each type of light. QLC+'s fixture repository has most of them.
- A template workspace to build on, which can be the show you already have open. The template file is not changed.

## Workflow

### 1. Load fixture definitions (.qxf)
**Add Fixture Type** loads one or more `.qxf` fixture definition files into the library on the left. You can also **import the fixtures of the currently loaded workspace** straight into the rig.

### 2. Build the rig
**Add to Rig** creates instances of a fixture type. For each fixture you set:

- **Name**
- **Height role**, one of 5 tiers: Floor, Low, Mid, High, Truss (the canvas colour-codes fixtures by role)
- **Universe** and **DMX address**, or leave both to Auto-DMX

Reorder with the ▲/▼ buttons. Rig order determines the Auto-DMX sequence.

### 3. Position fixtures on the canvas
Drag fixtures on the **2D top-down canvas** to set X (left/right) and Z (upstage/downstage). The canvas shows:

- a grid with column letters (A, B, C…) and row numbers, the same cell references used in checklists
- **SR / SL** labels on the sides
- an **AUDIENCE** band at the bottom (downstage)
- optional **front view** and **side view** toggles to check heights

### 4. Configure stage dimensions
Set **Width**, **Depth** and **Height** in metres, and the canvas and grid rescale. The number of grid columns and rows is configurable.

### 5. Auto-DMX
Assigns consecutive universe/address values to all fixtures in rig order, so there is no address arithmetic and no overlap.

### 6. Load a template workspace
**Load Template** loads a `.qxw` whose Engine/Fixture blocks are expanded to match your rig, and whose 3D Monitor positions (`FxItem`) are updated from the canvas layout. You can reuse the workspace already loaded in the app as the template.

Each fixture keeps the **tilt** it has in the template. A new fixture gets a default from its height and depth, as in [[Quick Start]]: truss fixtures point down, floor fixtures point up, and all aim toward the stage centre. Before 2.1 every fixture got 65°.

### 7. Save as new file…
A Save dialog opens for the new workspace (the rig only: fixtures, patch, 3D positions). The template file is untouched. Afterwards, **Open it as the show** makes the saved file the [[Show in Progress]] (as in Quick Start), so the other tools work on it. You can also open it yourself with Open….

The guided route **New show** (a card on Start) goes from this rig through groups, looks, VC Editor, stage, setlist and Show Book to the Doctor.

### 8. Export a blueprint PDF
The rig can be exported directly as a **scaled blueprint PDF** (with a paper-size selector) for printing. It uses the same renderer as the stage plot of [[Show Paperwork]].

---

## Example use cases

**New venue, same show.** Take your show template and rebuild the physical layout for the new stage (drag the washes wider, move the truss 1 m upstage). Run Auto-DMX and generate. The functions and VC come from the template, and only geometry and patch change.

**Pre-production without the rig.** Design the whole rig at home from `.qxf` files, print the blueprint PDF for the venue tech, and arrive with a workspace whose 3D Monitor already matches reality.

**Patch sheet in minutes.** Even if you don't need the generated workspace, Add to Rig, Auto-DMX and the blueprint PDF are the fastest way to a clean, scaled patch drawing.

---

## Tips

- The canvas is resizable. Drag the handle between the canvas and the rig table.
- Fixtures keep their height-role colour on the blueprint export, so the tiers stay readable in print.
- You can download definitions for almost any fixture from the [QLC+ fixture repository](https://github.com/mcallegari/qlcplus/tree/master/resources/fixtures).

## If it does not work

- **Two lights share an address.** Use **Auto-DMX**. It gives consecutive addresses in rig order, so there is no overlap.
- **The lights point the wrong way in 3D.** A new light gets a tilt from its height role: truss lights point down and floor lights point up, all toward the stage centre. Change the height role, or the tilt in Stage & Meshes.
- **A type of light is missing from the list.** Add its `.qxf` with **Add Fixture Type**, or import the fixtures of the show that is open straight into the rig.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: DMX, universe, address, patch, fixture definition, truss.
