# 💡 Brightness

Adjust the **relative brightness of any fixture type across an entire show file** without rebuilding anything. Drag a slider per fixture model, preview how many values change, and export a new adjusted QXW. Only the **Master Dimmer channel** is touched — colour channel values are never modified, so your looks keep their colour balance.

---

## How it works

Every fixture in the workspace is grouped by **model and mode**. For each group you set a scale factor applied to the dimmer channel value in **every Scene** of the show:

| Scale | Effect |
|---|---|
| 0% | Channel always off |
| 100% | Unchanged |
| 150% | Values × 1.5 (clamped to 255) |
| 200% | Maximum boost (clamped to 255) |

**✓ Apply to the show** scales the scenes of the [[Show in Progress]]; **Export a copy…** saves a separate file. The original workspace is never modified.

---

## Workflow

### 1. Load a workspace
Fixture groups appear automatically, one row per model/mode.

### 2. Check the dimmer channel
The Master Dimmer offset is detected automatically by parsing the fixture's **QXF definition** from standard QLC+ install paths (macOS app bundle, Linux system install, user fixture directories). If a QXF can't be found you can:

- type the dimmer channel offset manually,
- upload the `.qxf` file directly, or
- fetch the definition from the **QLC+ GitHub repository**.

Per-fixture QXF overrides are remembered in session files (`.qsk`).

### 3. Read the baseline indicators
Each group shows a coloured **⟂ X%** pill: the actual peak dimmer value currently stored in the workspace's scenes (green = full power, red = heavily dimmed). With several groups, a **−X%** offset marks groups that are already dimmed relative to the brightest one — so you can see at a glance whether a previous scaling session left the rig unbalanced, even though all sliders start at 100%.

### 4. Set the sliders
Drag per-group sliders (0–200%). **Linked-group mode** (default) moves all fixtures of the same model/mode together; untick "Link group" for per-fixture control.

### 5. Preview and export
A live counter shows **how many scenes and channel values will change** before you commit. **✓ Apply to the show** scales the scenes of the show in progress; *Export a copy…* writes a separate file via a Save dialog. The *How it works* line under the toolbar opens the short help.

---

## Example use cases

**Venue swap, no re-programming.** Your show was built for a big club; tonight's bar is tiny and the four PAR washes are blinding. Load the file, drop the PAR group to 60%, export `show_bar_edition.qxw`. Two hundred scenes adjusted in one export; original file intact for the next club date.

**Replacing fixtures with brighter ones.** You swapped 100 W LED spots for 200 W ones. Instead of touching every scene, scale that model to 50% and everything sits back at its intended level.

**Fixing an unbalanced rig.** The ⟂ pills show your front wash at ⟂ 100% but the back truss at ⟂ 55% / −45% — leftovers from an earlier session. Boost the back group to ~180% to bring it back level.

**House-light-safe rehearsal file.** Export a 30%-everything version for programming rehearsals in a small room, keeping the 100% master for the show.

---

## Notes

- Scaling is value-based, clamped to the DMX range (0–255); repeated exports from the *same source file* are deterministic.
- Fixtures whose definitions have no dimmer channel (e.g. relays) are listed but can't be scaled until an offset is provided.
- Always scale from your master file rather than re-scaling an already scaled output, to avoid compounding rounding.
