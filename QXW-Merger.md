# 🔀 QXW Merger *(Alpha)*

Load two `.qxw` workspace files side by side and copy **fixtures, fixture groups, and functions** from the source into the destination — with automatic ID remapping. Merge show files, or import a whole rig from one project into another.

Both files are loaded **independently of the main workspace** — you can merge two unrelated files while a third is open in the app.

---

## Workflow

### 1. Load source and destination
Each panel has a **Browse…** button and a path field; click **Load** to parse.

- **Source** — the file you copy elements *from*
- **Destination** — the file you copy elements *into*

### 2. Choose a category
Switch between **Functions / Fixtures / Groups** tab buttons.

### 3. Search and filter
- **Search** filters source items by name.
- The **All types** dropdown (Functions view) filters by function type (Scene, Chaser, …).

### 4. Select items
Tick checkboxes; **All / None** for bulk selection. Items sharing a name with something already in the destination are flagged ⚠ — they are still copied if you proceed; you decide.

### 5. Copy →
Selected items are inserted into the destination **in memory**, with new IDs assigned above the destination's current highest ID — no conflicts possible.

### 6. ↓ Export
Saves the merged destination as a **new** `.qxw` via a Save dialog. The original destination file on disk is not modified.

---

## How ID remapping works

- Every copied element gets a fresh ID above the destination's highest existing ID.
- **All internal cross-references are rewritten**: a Chaser copied together with its Scene steps has each step retargeted to the newly assigned Scene IDs; scene fixture values point at the remapped fixture IDs.
- Fixtures referenced by copied Scenes that were **not** themselves copied trigger a warning — copy the fixtures too (and re-copy the scenes) for a fully valid result.
- Groups keep their member fixture references; the member fixtures must also be copied for the group to be fully valid in the destination.

---

## Example use cases

**Importing a rig.** Your new show file has great functions but the venue rig lives in last year's file. Source = last year, destination = new show: copy all Fixtures + Groups, export, then patch functions to the imported fixtures in QLC+.

**Merging two operators' work.** You built the music cues, a colleague built the ambient/FOH looks in a separate file. Copy their Collections (with member Scenes) into your master and export a combined workspace.

**Function library.** Keep a `library.qxw` full of generic chasers and effects. For each new project, merge just the ones you need instead of rebuilding them.

---

## Alpha notes

- Copy order matters for validity: fixtures → groups → functions is the safe sequence.
- Always inspect the exported file in QLC+ before show night; the [[ID Browser]] on the merged file is a quick way to verify counts and spot orphans.
