# 📖 Dictionary Manager

Maintain an `ID → description` annotation file that gives human-readable labels to your QLC+ functions and Virtual Console widgets. The dictionary is shared across all tabs in the session.

---

## What is a dictionary?

A dictionary is a plain `.txt` file with one entry per line:

```
42 Front wash scene
43 Back wash scene
101 Opening cue
```

When loaded, these descriptions appear alongside function IDs throughout the tool — in the Setlist Manager pool, Trigger Manager table, and ID Browser.

---

## Workflow

### Load a dictionary
Click **Browse TXT** to open an existing dictionary file, or paste a path directly.

### Edit descriptions
Click any row in the table to edit its description inline. Changes are held in memory until you save.

### Save
Click **Save TXT** to write the updated dictionary back to the file.

### Browse functions and VC widgets
Use the **Functions** and **VC Widgets** sub-tabs to browse all IDs in the workspace. Click any row to pre-fill the description field and add or update its annotation.

### Filter by VC button
Toggle the **VC buttons only** filter to narrow the list to Virtual Console button widgets — useful when annotating a large VC layout.

---

## Tips

- You can maintain separate dictionary files for different shows and load the right one per session.
- The dictionary is not written into the `.qxw` file — it stays in its own `.txt` file so your workspace is unchanged.
