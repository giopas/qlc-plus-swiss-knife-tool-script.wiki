# 📋 Setup Checklist

Parse your workspace's fixture patch, 3D stage positions, groups, and universe assignments into a printable checklist and a scaled blueprint — ideal for pre-show setup or handing off to crew.

---

## Workflow

### 1. Load your workspace
The Checklist page populates automatically from the loaded `.qxw`.

### 2. Review the checklist
Every fixture with its:

| Field | Source |
|---|---|
| Name and model | Fixture definition in the workspace |
| Universe / DMX address | Patch |
| 3D position (X, Y, Z in mm) | QLC+ 3D Monitor, if set |
| Colour dot | The fixture's gel/colour assignment in QLC+ |
| Groups | Fixture group memberships |

### 3. Checklist PDF
A table PDF listing every fixture with all fields from the checklist. The show name and event date from the Start screen appear in the header (see [[Sessions and Files]]). The filename is derived from the workspace name (e.g. `Festival_14fix_v39_Checklist.pdf`).

### 4. Blueprint PDF
A two-view technical drawing, scaled to the chosen paper size:

- **Top view** — width vs. depth. Upstage at the top, downstage/**AUDIENCE** at the bottom (matching the QLC+ 3D monitor convention).
- **Front view** — width vs. height.

Fixtures are plotted as coloured dots with name and patch labels. Paper/font-size selector before export.

### 5. Export TXT
A plain-text checklist, one fixture per line — trivially printable, or pasteable straight into the crew WhatsApp group.

---

## Example use cases

**Load-in delegation.** Print the blueprint + TXT and hand them to a local stagehand: what goes where, at which height, on which DMX address — without them ever opening QLC+.

**Patch verification after rigging.** Walk the rig with the TXT list, physically checking each fixture's address switch/menu against the sheet before soundcheck.

**Advance pack for the venue.** Send the blueprint PDF with your tech rider so the house electrician knows the layout before you arrive.

---

## Tips

- Fixtures without 3D positions appear in the table but are omitted from the blueprint views — set positions in QLC+'s 3D Monitor (or generate the workspace via the [[Fixture Configurator]], which writes them for you).
- The colour dots match the colours set in QLC+'s fixture properties, so colour-coding your rig there pays off in print.
