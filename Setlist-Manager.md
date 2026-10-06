# 🎵 Setlist Manager

Build a complete show cue list from a plain-text setlist and map each song to a QLC+ function — without touching any XML by hand. The **multi-slot architecture** gives every QLC+ CueList in your workspace its own tab, so an entire multi-set show is managed in one session.

---

## Layout

Three-column, FileBot-style view:

| Column | Contents |
|---|---|
| **Slots** | One tab per CueList/Chaser pair detected in the workspace, plus `+ Add Slot` / `× Remove Slot` |
| **Songs** | Your setlist — editable rows with per-song timing |
| **Function pool** | Every function parsed from the workspace, with usage counts and descriptions |

---

## Workflow

### 1. Load your workspace
Open a `.qxw` (📂 Open… in the header, the Start screen, or drag & drop). Every CueList found gets its own slot tab, auto-linked by position, with the VC CueList caption shown for orientation.

### 2. Build your setlist
- Type song names directly into the song table, or
- **Paste a plain-text setlist** — one song per line, or
- **Load Slot File** to restore a previously saved per-slot `.txt` (see *Per-slot files* below).

Reorder with the ▲/▼ buttons; add or remove rows as needed.

### 3. Assign functions
For each song, pick the matching QLC+ function from the pool:

- **Auto-match** — the four-stage fuzzy matcher (exact → substring → token → fuzzy) maps all unassigned songs in one click. It always prefers base functions over existing clones when both are present.
- **Manual** — select a song, click a pool function (or press ◀ Assign).
- **Bulk assignment** — `Ctrl+click` (⌘+click on macOS) toggles songs in a multi-selection; `Shift+click` range-selects. Clicking a pool function assigns it to **all selected songs at once**; ✕ Clear Song clears them all.

Each assigned song shows a dedicated **origin line** with the function ID, its **VC button caption** (blue monospace), and its dictionary description (italic grey), so you always know exactly what will fire. Songs assigned to a generated clone additionally show `↑ [ID] Parent Name` — the base function the clone came from.

**Notes in the cue list.** When the setlist is built, each cue gets a note naming the **original** function — not the copy the cue plays — and its button, e.g. `↪ [2328] Song 22 — buttons: CS · Soft Yellow, FD · Candle Loop`. QLC+ keeps step notes in the show and shows them in the cue list, so they survive a relaunch. A note you typed yourself in QLC+ is kept (Swiss Knife's notes start with `↪`). When QLC+ re-saves a show it forgets Swiss Knife's own copy marker; the Setlist reads the reference back from the note.

**Older shows get the notes too** (*new in 2.2*). When you open a show whose setlist cues have no note — made before 2.0.1, or by hand in QLC+ — Swiss Knife adds the reference to each of them, and says so in the status bar. It is one step of the [[Show in Progress|History]]: ↶ undoes it, 💾 *Save as new file…* keeps it. A note already there (yours or Swiss Knife's) is never touched. The original is found through Swiss Knife's copy marker, from the name of an old-style copy (*Song (Setlist)*), or — for a copy whose marker QLC+ dropped — as the one function with the same content that a button plays; otherwise the note names the function the cue plays. To do it again by hand: *Actions › Workspace › ↪ Add references to the cue notes*.

> Typing a note in QLC+ 5: double-click the Note cell, type, and press **Enter** — clicking elsewhere or switching view drops the text. QLC+ doesn't mark the show as changed for a note, so **save it yourself** (⌘S / Ctrl+S).

No cue list in the show yet (e.g. a Quick Start show)? The slot list says so and offers **▶ ＋ Add a setlist CueList**: a CueList on the first Virtual Console page, playing a new, empty chaser *Setlist* — its slot appears at once. To choose the page or the place, use the [[VC Visual Editor]] (*＋ Add & wire* › **▶ Setlist cue list**, at the top).

A song with **no function assigned** can't become a cue: on Apply the Setlist says which songs it left out, and the show report lists them.

A song whose function **lights nothing** — an empty scene, or a chaser / collection with no steps — gets an **orange dot** and a warning: the stage would go dark on that song. Assign another function, or give it a look in the [[Look Builder]]. The [[Workspace Doctor]] reports the same as **D018** on the cue list.

### Import and tablet *(new in 2.6)*
- **📋 Import / paste…** (Setlist TXT group): paste, **From the clipboard**, or choose a .txt / .csv / .tsv. Numbering (*1.*, *2)*, *03 -*, bullets) is dropped; `--- Set 2 ---`, *Encore*, *Set 2* on a line of its own start a new set — a song such as *Set Fire to the Rain* stays a song; a CSV with a header row may have the columns *Song / Title, Set, Fade in, Hold, Fade out* (seconds or m:ss). You see the songs (and the sets found) first, then import into this slot, replacing or after its songs.
- **📱 Tablet page…**: one `.html` file with every setlist — big type, tap a song to tick it off (remembered on the tablet), set tabs, A− / A+, light / dark, optionally with the QLC+ function names. No app, no network: send it by AirDrop, mail or a cloud drive and open it in the tablet's browser.

### 4. Set timing (optional)
Per-song **Fade In**, **Hold**, and **Fade Out** times, written into the generated Chaser steps. `Hold = 0` is treated as QLC+'s "infinite / defer to Common speed" sentinel, so cues wait for your Go. When multiple songs are selected, the timing panel shows "— N songs selected —" and disables.

### 5. Save Songs
💾 **Save Songs** stores assignments and timing on the server — required before generating. Switching slots **auto-saves silently**, so nothing is lost when you navigate.

### 6. ✓ Apply to the show
**✓ Apply to the show** (was *Generate QXW*) builds the chasers in the [[Show in Progress]]; *Export a copy…* saves a separate file. It processes **every slot that has at least one assignment** and builds the cloned Chaser sequences — one click for the whole show. Slots with songs but no assignments are skipped, never wiped. **💾 Save as new file…** in the header then writes the show; your original file is untouched.

Clones are tagged internally with a `SwissKnifeClone` XML attribute instead of a name suffix, so QLC+'s Show Manager displays **clean song names**. QLC+ ignores the attribute — playback is unaffected. Clone-of-clone chains are prevented: regenerating always traces back to the ultimate original.

### 7. Export
- **Export PDF** — a formatted per-slot setlist document (song names, functions, timing) with paper/font-size selector. Print it and tape it to the desk. Cue names show the **original function name**, not the cloned ID — so your PDFs read "Warm Wash" instead of "Warm Wash (Setlist)".
- **Multi PDF** — tick the checkboxes next to each slot in the slot list, then click **📄 Multi PDF** to combine multiple setlists into a single PDF document. Useful for printing an entire multi-set show in one go.
- **Export XML text summary** — the raw chaser block as text, for pasting or inspection.

Export filenames are derived from the workspace name and setlist/cuelist name (e.g. `Festival_14fix_v39_Set1.pdf`). The show name and event date (set in Show Paperwork) appear in the PDF header (see [[Sessions and Files]]).

---

## The function pool

| Marker | Meaning |
|---|---|
| ★N | Function is assigned to N songs |
| ✦ (orange) | Function is a Swiss Knife-generated clone |
| Used / Unused filter | Show only assigned or only free functions |
| ↺ refresh | Re-fetch functions with the latest descriptions from the [[Dictionary Manager]] |

Descriptions entered in the Dictionary appear inline in the pool — the main place they help, since they identify which of five similarly named scenes is the right one.

---

## Cleaning up clones

Two buttons deal with generated clones — they differ in **scope** and in **what they touch**:

| | 🧹 Purge Clones | 🗑 Delete Clones from WS |
|---|---|---|
| Scope | Active slot only | Whole workspace, all slots |
| Touches | Song **assignments** only | Clone **function definitions** in the XML |
| Clone functions | Stay in the workspace | Deleted (incl. legacy unmarked leftovers from pre-v1.1.2 versions) |
| Affected songs | Unassigned — Re-Match or assign manually | Re-pointed to the surviving original function; unassigned only if none exists |
| Typical use | "My matches in this slot are wrong, start over" | "Strip all clone bloat from previous generations" |

- 🧹 **Purge Clones** — unassigns the songs in the active slot that are linked to a generated clone, clearing the slate for fresh matching. Nothing is deleted from the workspace.
- 🗑 **Delete Clones from WS** — removes every generated clone function from the in-memory workspace: clones marked with the `SwissKnifeClone` attribute, legacy `(Setlist)`-suffixed ones, and unmarked structural duplicates left by older versions. Songs assigned to a removed clone are automatically re-pointed to their original function, so assignments (and their VC button display) survive the cleanup.

**To get a clean showfile:** click 🗑 **Delete Clones from WS**, then **✓ Apply to the show** and **💾 Save as new file…**. Applying additionally runs an integrity pass that strips empty or dangling chaser steps and empty leftover `(Auto)` chasers, so the saved file contains no residue from previous iterations.

- ✎ **Rename to CueList** — renames the underlying Chaser in the XML to match its CueList caption, keeping the show file tidy.
- **Unassign All** — clears every assignment in the active slot (with confirmation).

---

## Per-slot files

Each slot tracks its own `.txt` file path. **Save Slot File** writes the full state, one song per line:

```
Song title|qxw_id|qxw_name|fade_in|hold|fade_out
```

**Load Slot File** restores it — assignments, re-match data, and timing all survive a server restart. Session files (`.qsk`) remember the per-slot paths and reload everything automatically (see [[Sessions and Files]]).

---

## Example use cases

**Weekly cover-band gig.** Your master workspace has one polished function per song. Each week: paste the new setlist, hit Auto-match (most titles match instantly), fix the two or three odd ones by hand, ✓ Apply to the show, 💾 Save as new file…, and load the output file on the gig laptop. Ten minutes, no XML.

**Three-set wedding show.** The workspace has three CueLists (Set 1 / Set 2 / Dance). Each gets its own slot tab. Paste each set's songs into its slot, assign, then a single ✓ Apply to the show writes all three cue lists into the show.

**Re-matching an updated setlist.** The band swaps two songs the day before. Load your saved `.qsk` session, edit the two rows, re-run Auto-match (it finds the existing clones and shows their `↑ parent` origin), regenerate. Because the generator traces clones to their originals, repeated regeneration never stacks clones.

**Generic filler cues.** Assign the same "Warm wash" function to all five in-between talking moments at once: Ctrl+click the five rows, click the function — done.


## The function list drawer *(new in 2.3)*

The QLC+ functions list sits in a drawer on the right: docked beside the slots on wide windows (1500 px and up), an overlay on narrower ones. The pool button (and ✕ in its header) opens and closes it; the choice is remembered.
