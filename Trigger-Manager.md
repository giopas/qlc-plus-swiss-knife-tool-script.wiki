# 🎛 Trigger Manager

Audit and edit all Virtual Console keyboard and MIDI bindings in a spreadsheet-style table. Find conflicts, fix missing assignments, and write changes back to the workspace.

---

## Workflow

### 1. Load your workspace
Use the header bar to load your `.qxw` file. All VC buttons and their bindings are parsed automatically.

### 2. Review bindings
The table shows every VC button with:
- **Widget ID** and **Caption**
- **Frame path** (full nested ancestry, e.g. `Main Frame > Song Frame > Verse`)
- **Keyboard key** binding (if any)
- **MIDI channel**, **note/CC**, and **value** (if any)
- **Linked function** name

### 3. Filter and sort
- Use the **Frame** dropdown to filter by a specific VC frame.
- Click any column header to sort.
- Use the search bar to filter by caption or key name.

### 4. Edit bindings
Click any cell in the keyboard or MIDI columns to edit it inline.

### 5. Save
Click **Save** to write the changes back to the `.qxw` file.

> ⚠️ **Save requires path mode.** The Save button only works when the workspace was loaded by pasting a file path (not via Browse/upload). If you used Browse, reload the file by pasting its full path into the header bar first.

---

## Tips

- Nested VC frames are fully resolved — a button inside a sub-frame inside a main frame shows the complete ancestry path.
- Duplicate key bindings appear highlighted so you can spot conflicts at a glance.
