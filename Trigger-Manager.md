# 🎛 Trigger Manager

Audit and edit all Virtual Console **keyboard and MIDI bindings** in a spreadsheet-style table. Find conflicts, fix missing assignments, bulk-move MIDI addresses, and write changes back to the workspace.

> 🟠 This is the **only tool that can overwrite the loaded file** — its footer is orange as a reminder. A "Save as new file…" option is available if you prefer not to.

---

## Workflow

### 1. Load your workspace
All VC buttons and their bindings are parsed automatically. Nested VC frames are fully resolved — a button inside a sub-frame inside a main frame shows its complete ancestry (e.g. `Main Frame > Song Frame > Verse`).

### 2. Review bindings
Each row shows:

| Column | Contents |
|---|---|
| Widget ID / Caption | The VC button |
| Frame path | Full nested frame ancestry |
| Key | Keyboard binding (if any) |
| MIDI | Channel, note/CC, value (if any) |
| Function | Linked function name |

### 3. Filter and sort
- **Frame dropdown** — filter to one VC frame, at any nesting depth
- **Search bar** — filter by caption or key name
- Click any column header to sort

### 4. Edit
Click any keyboard or MIDI cell to edit inline, or select a row to edit in the side panel.

### 5. Save
- **Save** — writes bindings back to the loaded `.qxw`. ⚠️ Requires **path mode**: the workspace must have been loaded by pasting its file path (Start screen → "Advanced: paste a file path…"), not via Browse/upload.
- **Save as new file…** — writes to a new `.qxw` via a Save dialog, original untouched. Works in any load mode.

---

## Audit tools

### 🔍 Duplicates
Highlights every row that shares a key binding with another row — red left border, tooltip on hover. The conflict state clears automatically after a MIDI Shift or reload.

### ⇄ MIDI Shift
Bulk re-assignment: enter a **source** universe + channel and a **target** universe + channel, and every trigger bound to the source address moves to the target in one operation. The table reloads and reports how many triggers were updated.

### ⊞ Matrix
Toggles an assignment grid: every assigned widget (rows) against every unique key name (columns). Duplicate keys are flagged red with a ⚠ marker in the header. Click a ✓ cell or a row to select that trigger for editing.

---

## Example use cases

**Pre-gig conflict check.** Before every show, load the file, hit 🔍 Duplicates. Two buttons on `F5`? Fix one inline, Save, done — no surprise double-triggers mid-song.

**New MIDI controller.** Your old controller sent on channel 1; the replacement is fixed on channel 7. One ⇄ MIDI Shift (universe 0 ch 1 → universe 0 ch 7) rebinds the entire show in seconds instead of editing 60 buttons in QLC+.

**Keyboard map documentation.** Open ⊞ Matrix to see the whole key layout at a glance — which keys are taken, which are free, and where the conflicts are — before adding bindings for a new song.

**Auditing an inherited file.** Someone else built the workspace? The Frame filter plus full ancestry paths let you audit one VC section at a time and spot buttons with no binding or no linked function.
