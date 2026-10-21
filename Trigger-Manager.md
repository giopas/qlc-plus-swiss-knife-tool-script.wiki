# Trigger Manager

> **In one minute.** The Trigger Manager lists every key and MIDI control of your Virtual Console in one table, so you can find clashes and gaps. Example: before the gig you press **Duplicates**, find two buttons on the same key, change one, and save. Or the singer's new controller sends on another channel, and one **MIDI Shift** rebinds the whole show.

Audit and edit all Virtual Console **keyboard and MIDI bindings** in a spreadsheet-style table. You can find conflicts, fix missing assignments, move MIDI addresses in bulk and write the changes back to the workspace.

> Since v1.3.2 the Trigger Manager **never overwrites** the loaded file. It saves a new version next to it (`Show_v41.qxw` becomes `Show_v42.qxw`).

---

## Before you start

- A show open.
- Edits go into the show in progress. The Trigger Manager never overwrites the file you opened.

## Workflow

### 1. Load your workspace
All VC buttons and their bindings are parsed automatically. Nested VC frames are fully resolved, so a button inside a sub-frame inside a main frame shows its complete ancestry (e.g. `Main Frame > Song Frame > Verse`).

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
- **Frame dropdown**: shows one VC frame, at any nesting depth.
- **Search bar**: filters by caption or key name.
- Click any column header to sort.

### 4. Edit
Click a keyboard or MIDI cell to edit it inline, or select a row to edit it in the side panel.

### 5. Save
- Every edit goes straight into the [[Show in Progress]]. **Save as new file…** in the header keeps it.
- **Export a copy…** saves the show with these bindings as a separate file.

---

> **Status: tested on shows, not yet tested live with a controller.** Inputs & MIDI (patch, UID, line mode, Learn, simulator) is verified against real show files and automated tests, but not yet with a MIDI controller plugged in. Check universe 2 in QLC+ before a gig, and do not save the show in QLC+ while the controller is unplugged.

## Inputs & MIDI *(new in 2.6)*

The toolbar button opens a panel about the **controller side** of the show.

- **Universes**: each one lists its input device (plugin, name, line), input profile, feedback and how many VC bindings listen to it. A universe that has bindings but **no device** is flagged ⚠. In QLC+ those buttons stay silent. This is the "MIDI input saved as None" case: QLC+ saves `Plugin="None"` when the controller was not plugged in at that moment.
- **Patch…** a device: give the plugin, the device name exactly as QLC+ lists it (Inputs/Outputs tab), the line, an input profile (the installed ones are offered in a list) and *feedback to the same device*. **Clear** takes the device off.
- **UID and line mode.** QLC+ 5.2.2 saves the controller as a name **and a numeric UID** that it gets from the system (`Name="SINCO" UID="528145425"`). For MIDI it also saves the line mode (`<PluginParameters mode="Program Change"/>`). QLC+ 5.2.1 saved only `UID="SINCO"`, and an input that was missing when the show was saved becomes `Name="None" UID="None"`. The UID cannot be invented, so **Learn my controllers from another show…** reads it from a show where the controller works, and Patch writes it back with the mode. Without one, the name is used as the UID (the 5.2.1 form).
- **★ Remember it…** keeps a controller on this computer (`~/.qlc_swiss_knife/controllers.json`). Under *My controllers*, **Patch** puts it on any universe of any show in one click.
- **Re-patch the bindings**: *Move* sends every button of one universe to another, optionally shifting the channels by N. Nothing is moved if a channel would land on one that is already bound. *Swap* exchanges two universes.
- **MIDI simulator**: enter a universe, a message type (control change, note, program change…), a number and a MIDI channel (only for OMNI inputs). It shows **what would fire**, which function it plays, and *near misses*, meaning the same number bound on another MIDI channel. When nothing fires, it says why: no device patched, or nothing listens.
- QLC+ numbers messages as control change 1-128, note 129-256, note aftertouch 257-384, program change 385-512, channel aftertouch 513 and pitch wheel 514 (the file stores them one lower). In OMNI mode the MIDI channel adds 4096 × (channel - 1). *Every binding in the Virtual Console* lists them decoded.

Every edit goes into the [[Show in Progress]] as one History step.

## Audit tools

### Duplicates
Highlights every row that shares a key binding with another row, with a red left border and a tooltip on hover. The conflict state clears automatically after a MIDI Shift or a reload.

### ⇄ MIDI Shift
Bulk re-assignment. Enter a **source** universe and channel and a **target** universe and channel, and every trigger bound to the source address moves to the target in one operation. The table reloads and reports how many triggers were updated.

### ⊞ Matrix
Toggles an assignment grid with every assigned widget as a row and every unique key name as a column. Duplicate keys are flagged red, with a ⚠ marker in the header. Click a ✓ cell or a row to select that trigger for editing.

---

## Example use cases

**Pre-gig conflict check.** Before every show, load the file and hit Duplicates. Two buttons on `F5`? Fix one inline and save a new version. No double trigger in the middle of a song.

**New MIDI controller.** Your old controller sent on channel 1 and the replacement is fixed on channel 7. One ⇄ MIDI Shift (universe 0 ch 1 to universe 0 ch 7) rebinds the whole show in seconds, where QLC+ would make you edit 60 buttons.

**Keyboard map documentation.** Open ⊞ Matrix to see the whole key layout at a glance: which keys are taken, which are free and where the conflicts are. Do this before adding bindings for a new song.

**Auditing an inherited file.** If someone else built the workspace, the Frame filter and the full ancestry paths let you audit one VC section at a time and spot buttons with no binding or no linked function.

## If it does not work

- **Two buttons use the same key.** Press **Duplicates**. Every shared key gets a red mark on its row. Change one inline.
- **The new controller does nothing.** Check the input device of each universe under *Inputs & MIDI*. If the controller sends on another channel, **MIDI Shift** moves every control from one channel to another in one go.
- **A button has no key or no function.** Use the **Frame** filter to go through one part of the console at a time.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: MIDI, binding, Virtual Console, widget, frame, universe.
