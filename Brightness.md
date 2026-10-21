# Brightness

> **In one minute.** Brightness makes one type of light brighter or dimmer in every scene of the show, and leaves the colours alone. You drag a slider for each fixture model. Example: the pub is small and the six PARs dazzle the front row, so you set the PAR slider to 70% and every scene follows.

Adjust the **relative brightness of any fixture type across a whole show file** without rebuilding anything. Drag a slider per fixture model, preview how many values change, and export a new adjusted QXW. The tool touches only the **Master Dimmer channel**. Colour channel values are never modified, so your looks keep their colour balance.

---

## Before you start

- A show open. Brightness changes only the master dimmer channel of each fixture type.
- Scale from your master file, and not from an output that is already scaled, so the rounding does not add up.

## How it works

The tool groups every fixture in the workspace by **model and mode**. For each group you set a scale factor, which is applied to the dimmer channel value in **every Scene** of the show:

| Scale | Effect |
|---|---|
| 0% | Channel always off |
| 100% | Unchanged |
| 150% | Values × 1.5 (clamped to 255) |
| 200% | Maximum boost (clamped to 255) |

**✓ Apply to the show** scales the scenes of the [[Show in Progress]], and **Export a copy…** saves a separate file. The original workspace is never modified.

---

## Workflow

### 1. Load a workspace
Fixture groups appear automatically, one row per model/mode.

### 2. Check the dimmer channel
The tool finds the Master Dimmer offset by parsing the fixture's **QXF definition** from the standard QLC+ install paths (macOS app bundle, Linux system install, user fixture directories). If it can't find a QXF, you can:

- type the dimmer channel offset by hand,
- upload the `.qxf` file directly, or
- fetch the definition from the **QLC+ GitHub repository**.

Per-fixture QXF overrides are remembered in session files (`.qsk`).

### 3. Read the baseline indicators
Each group shows a coloured **⟂ X%** pill: the actual peak dimmer value now stored in the workspace's scenes (green = full power, red = heavily dimmed). With several groups, a **−X%** offset marks groups that are already dimmed relative to the brightest one. That tells you at a glance whether an earlier scaling session left the rig unbalanced, even though all sliders start at 100%.

### 4. Set the sliders
Drag the per-group sliders (0 to 200%). **Linked-group mode** (the default) moves all fixtures of the same model and mode together. Untick "Link group" to control each fixture separately.

### 5. Preview and export
A live counter shows **how many scenes and channel values will change** before you commit, and the footer next to the button sums it up. **✓ Apply to the show** scales the scenes of the show in progress, and *Export a copy…* writes a separate file through a Save dialog. The *How it works* line under the toolbar opens a short help.

---

## Example use cases

**Venue swap, no re-programming.** Your show was built for a big club, and tonight's bar is tiny and the four PAR washes are blinding. Load the file, drop the PAR group to 60% and export `show_bar_edition.qxw`. Two hundred scenes are adjusted in one export, and the original file stays intact for the next club date.

**Replacing fixtures with brighter ones.** You swapped 100 W LED spots for 200 W ones. Instead of touching every scene, scale that model to 50% and everything sits back at its intended level.

**Fixing an unbalanced rig.** The ⟂ pills show your front wash at ⟂ 100% but the back truss at ⟂ 55% / −45%, leftovers from an earlier session. Boost the back group to about 180% to bring it level.

**Rehearsal file for a small room.** Export a version with everything at 30% for programming rehearsals, and keep the 100% master for the show.

---

## Notes

- Scaling works on values and is clamped to the DMX range (0 to 255). Repeated exports from the *same source file* give the same result.
- Fixtures whose definitions have no dimmer channel (relays, for example) are listed but can't be scaled until you give an offset.
- Always scale from your master file rather than re-scaling an output that is already scaled, so rounding doesn't compound.

## If it does not work

- **A light cannot be scaled.** Its definition has no dimmer channel, a relay for example. It is listed, but it cannot be scaled until you give it an offset.
- **The values stop at 255.** Scaling is clamped to the DMX range, 0 to 255, so a light that is already at full cannot go brighter.
- **I scaled twice and it looks wrong.** Rounding adds up. Go back in the History and scale once from the master file.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: scene, channel, dimmer, fixture definition.
