# 📖 Dictionary Manager

Maintain an `ID → description` annotation file that gives human-readable labels to your QLC+ functions and Virtual Console widgets. The session shares the dictionary live across all tabs, so a description you type here appears in the Setlist function pool, the Trigger Manager table and the ID Browser.

---

## What is a dictionary?

A plain `.txt` file, pipe-delimited, one entry per line:

```
ID|Name|Type|Description
42|Front Wash|Scene|Warm front wash, verses
43|Back Blinders|Scene|Audience blinders, choruses only
101|Opening|Chaser|House-open loop before the show
```

The dictionary is **never written into the `.qxw`**. It lives in its own `.txt`, so your workspace stays untouched. You can keep one dictionary per show and load the right one per session.

---

## Workflow

### Load a dictionary
**Browse TXT** opens an existing dictionary file. The session remembers the path and stores it in `.qsk` session files. Imported descriptions are synced to the server immediately, so every other tab sees them at once.

### Edit descriptions
Click a row to edit its description inline. Changes stay in memory until you save.

### Save
- **Save TXT** writes all descriptions back to the loaded dictionary path.
- **Download** exports the full dictionary (every function, annotated or not) as a pipe-delimited `.txt` through a Save dialog.

### Browse functions and VC widgets
The **Functions** and **VC Widgets** sub-tabs list every ID in the workspace. Click a row to pre-fill the description field, then add or update its annotation.

---

## Filters

| Filter | What it narrows to |
|---|---|
| Search box | Any text: name, description or VC frame name |
| Function type | Scene, Chaser, Collection, EFX, … |
| VC buttons only | Functions that are linked to a Virtual Console button |
| VC button name | Text search **within the button caption column** only |
| Frame dropdown | Functions whose buttons live inside a chosen VC frame. The list fills itself from every frame in the workspace, nested ancestry included |

---

## Let Claude draft the descriptions

With Swiss Knife connected (see [[Connect Claude to Swiss Knife]]), you can ask Claude to write or propose the descriptions for the functions that have none. It uses the names, types, VC buttons and what is inside each chaser or scene. You review them as a table, Claude saves them as a new dictionary `.txt`, and you load it here with **Browse TXT**.

## Example use cases

**Annotating a 200-function pool before setlist season.** Cryptic names like `S14 blue v2` mean nothing in six months. Spend one evening in the Functions sub-tab writing plain descriptions. From then on the Setlist pool shows them inline, and auto-matching mistakes become easy to spot.

**Documenting one VC section at a time.** Pick `Chorus FX` in the Frame dropdown and only the functions wired to buttons in that frame remain. Annotate them as a batch, then move to the next frame.

**Finding what a mystery button does.** Type the button caption in the VC button name filter and read the linked function and its description. This is faster than clicking through QLC+'s VC edit mode.

**Per-show dictionaries.** `club_show.txt` and `theatre_show.txt` can annotate the same workspace differently. Save each with its own session (`.qsk`) and the right one loads automatically.
