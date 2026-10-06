# 🎛 Trigger Manager

Audit and edit all Virtual Console **keyboard and MIDI bindings** in a spreadsheet-style table. Find conflicts, fix missing assignments, bulk-move MIDI addresses, and write changes back to the workspace.

> Since v1.3.2 the Trigger Manager **never overwrites** the loaded file: it saves a new version next to it (`Show_v41.qxw` → `Show_v42.qxw`).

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
- Every edit goes straight into the [[Show in Progress]] — **💾 Save as new file…** in the header keeps it.
- **Export a copy…** — save the show with these bindings as a separate file.

---

> **Status: tested on shows, not yet tested live with a controller.** Inputs & MIDI (patch, UID, line mode, Learn, simulator) is verified against real show files and automated tests, but not yet with a MIDI controller plugged in. Check universe 2 in QLC+ before a gig, and do not save the show in QLC+ while the controller is unplugged.

## 🎚 Inputs & MIDI *(new in 2.6)*

The toolbar button opens a panel about the **controller side** of the show.

- **Universes**: each with its input device (plugin · name · line), input profile, feedback and how many VC bindings listen to it. A universe with bindings but **no device** is flagged ⚠ — in QLC+ those buttons stay silent (it is what "MIDI input saved as None" looks like: QLC+ saves `Plugin="None"` when the controller was not plugged in at that moment).
- **Patch…** a device: plugin, the device name exactly as QLC+ lists it (Inputs/Outputs tab), line, an input profile (a list of the ones installed is offered) and *feedback to the same device*. **Clear** takes it off.
- **UID and line mode.** QLC+ 5.2.2 saves the controller as a name **and a numeric UID** it gets from the system (`Name="SINCO" UID="528145425"`) plus, for MIDI, the line mode (`<PluginParameters mode="Program Change"/>`); QLC+ 5.2.1 saved only `UID="SINCO"`; an input that was missing when the show was saved becomes `Name="None" UID="None"`. The UID cannot be invented, so **📂 Learn my controllers from another show…** reads it from a show where the controller works, and Patch writes it back (with the mode). Without one, the name is used as the UID (the 5.2.1 form).
- **★ Remember it…** keeps a controller on this computer (`~/.qlc_swiss_knife/controllers.json`). Under *My controllers*, **Patch** puts it on any universe of any show in one click.
- **Re-patch the bindings**: *Move* every button of one universe to another (optionally shifting the channels by N) — nothing is moved if a channel would land on one already bound; *Swap* exchanges two universes.
- **MIDI simulator**: universe + message type (control change, note, program change…) + number + MIDI channel (only for OMNI inputs) → **what would fire**, which function it plays, and *near misses* — the same number bound on another MIDI channel. It says why nothing fires: no device patched, or nothing listens.
- QLC+ numbers messages as control change 1–128, note 129–256, note aftertouch 257–384, program change 385–512, channel aftertouch 513, pitch wheel 514 (the file stores them one lower); in OMNI mode the MIDI channel adds 4096 × (channel − 1). *Every binding in the Virtual Console* lists them decoded.

Every edit goes into the [[Show in Progress]] as one History step.

## Audit tools

### 🔍 Duplicates
Highlights every row that shares a key binding with another row — red left border, tooltip on hover. The conflict state clears automatically after a MIDI Shift or reload.

### ⇄ MIDI Shift
Bulk re-assignment: enter a **source** universe + channel and a **target** universe + channel, and every trigger bound to the source address moves to the target in one operation. The table reloads and reports how many triggers were updated.

### ⊞ Matrix
Toggles an assignment grid: every assigned widget (rows) against every unique key name (columns). Duplicate keys are flagged red with a ⚠ marker in the header. Click a ✓ cell or a row to select that trigger for editing.

---

## Example use cases

**Pre-gig conflict check.** Before every show, load the file, hit 🔍 Duplicates. Two buttons on `F5`? Fix one inline, save a new version, done — no surprise double-triggers mid-song.

**New MIDI controller.** Your old controller sent on channel 1; the replacement is fixed on channel 7. One ⇄ MIDI Shift (universe 0 ch 1 → universe 0 ch 7) rebinds the entire show in seconds instead of editing 60 buttons in QLC+.

**Keyboard map documentation.** Open ⊞ Matrix to see the whole key layout at a glance — which keys are taken, which are free, and where the conflicts are — before adding bindings for a new song.

**Auditing an inherited file.** Someone else built the workspace? The Frame filter plus full ancestry paths let you audit one VC section at a time and spot buttons with no binding or no linked function.
