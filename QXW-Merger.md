# 🔀 QXW Merger

Load two `.qxw` workspace files side by side and copy fixtures, fixture groups, and functions from the source into the destination — with automatic ID remapping. Useful for merging show files or importing a rig from one project into another.

---

## Workflow

### 1. Load source and destination
Each panel has a **Browse…** button and a path field. Click Browse or paste a path, then click **Load**.

- **Source** — the file you want to copy elements *from*
- **Destination** — the file you want to copy elements *into*

Both are loaded independently of the main workspace in the header.

### 2. Choose a category
Use the **Functions / Fixtures / Groups** tab buttons to switch what you're browsing.

### 3. Search and filter
- Use the **Search** bar to filter source items by name.
- Use the **All types** dropdown (Functions view) to filter by function type (Scene, Chaser, etc.).

### 4. Select items
Tick the checkboxes next to the items you want to copy. Use **All** / **None** buttons for bulk selection.

Items that share a name with something already in the destination are flagged with ⚠.

### 5. Copy
Click **Copy →**. Selected items are inserted into the destination with new IDs assigned above the destination's current highest ID, so there are no conflicts.

### 6. Export
Click **↓ Export** to save the merged destination as a new `.qxw` file via a native Save dialog. The original destination file is not modified.

---

## Notes on ID remapping

- All internal cross-references are updated: a Chaser copied with its Scene steps will have the step IDs remapped to the newly assigned Scene IDs.
- Fixtures referenced by Scene functions that were *not* copied will trigger a warning in the status bar.
- Groups are copied with their member fixture references intact (fixtures must also be copied for groups to be fully valid).
