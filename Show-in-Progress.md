# The show in progress

*New in 1.9 (WORKPLAN 2.6).* Adapting a show to a new venue takes many changes in many tools, back and forth. So the app works on **one show at a time**: the **show in progress**.

## How it works

1. **Open a show** (📂 Open…, the Start screen, or drop a `.qxw`). It becomes the show in progress: a working copy in memory. **The file you opened is never written.**
2. **Use any tool, in any order, as often as you need.** Each tool changes the same show:
   - tools that build a result have **✓ Apply to the show** (Workspace Doctor *Fix selected in the show*, Rig Reducer, Look Builder *Add to the show*, Brightness, Setlist, VC Editor);
   - tools you edit in directly put every edit straight into the show (Trigger Manager, Stage & Meshes, VC Editor pages / new widgets / wiring).
   The next tool starts from the result: reduce the rig, then build looks for the fixtures you kept, then place them on the stage — no saving and re-opening in between.
3. **The header** shows it all the time, as small labelled cards: the file name, **fixtures**, **functions**, **VC widgets**, **unsaved changes** (amber; click for the History) and the **Doctor** on the show as it is now (*errors · warnings* — red, amber or green; click to open the Doctor). Then **Go to… ⌘K**, **↶ Undo**, **🕘 History**, **💾 Save as new file…**.
4. **History** on the left, under the menu: the last steps, each with **↶** to undo it (see *History* below).
5. **Orange dots** in the side menu mark the tools that changed the show since it was opened or last saved (hover for how many changes). They go when those changes are undone or saved.
6. **💾 Save as new file…** writes the show to a new `.qxw` (default `<name>_v<N+1>.qxw`) and **one report** next to it, `<name>_v<N+1>_report.txt`, with every step and each tool's own report, and a `<name>_v<N+1>.recipe.json` that the command line can replay to the same file ([[Recipe]]). Tools that edit the show in place (Stage groups and stage edits, VC Editor, Setlist, Trigger Manager) get a short list of what they changed: fixtures, moved on the stage, groups, functions, VC pages and widgets — added, removed, renamed or changed. You can keep working after saving; the next save suggests the next version.

## History

**🕘 History** lists every step: which tool, what it did, the Doctor after it, the time.

- **Open tool** goes back to that tool.
- **↶ Undo from here** puts the show back as it was before that step. That step and every later one are undone.
- **↶ Undo** in the header undoes the last step.
- **↷ Redo** puts back what the last undo took away — until the show changes again (a new step or a save ends it).

**On the left**, under the menu, the **History** card lists the last steps of the show all the time: click a line to open that tool, **↶** on a line undoes that step (and the ones after it — the app asks first when it is more than the last one), **↷ Redo** appears after an undo, **All ›** opens the full History with Save.

**↻ Do it again** (at the bottom of the History): save the [[Recipe]] without saving the show, save the changes as a **profile**, or apply a profile to this show — see [[Show Profiles]].

Edits in the same tool, one after the other, are one step ("Trigger Manager — key / MIDI bindings, 5 edits") until another tool changes the show. Undo inside a tool (VC Editor ⌘Z, Stage ↶) takes back its last edit as before. The History keeps the last 60 steps.

## Export a copy

Each tool keeps its old button as **Export a copy…**: it saves the tool's result as a separate file (with the tool's own report) and leaves the show in progress as it is. Handy to try something without keeping it.

## Good to know

- Opening another file, ↻ Reload or Quit with unsaved changes asks first.
- The show in progress lives in the app's memory. A session file (`.qsk`) remembers which file you opened, not the unsaved changes, so save before closing the app.
- The [[Function Porter]] ports into the show in progress (its target); the other show is its source. Quick Start and Fixtures create a new show — Quick Start's **🎛 Open it as the show** makes it the show in progress.

## Guided routes

Some jobs take several tools in a row. On the Start screen, *▶ Guided route* (cards 2 and 4) puts a strip of numbered steps above the tools:

| Route | Steps |
|---|---|
| **Adapt a show to a new venue** | Keep the rig (Rig Reducer) → Clean up (Doctor) → Bring functions (Function Porter, skip if not needed) → Groups (Stage & Meshes › Groups) → Looks (Look Builder) → Console (VC Editor) → Stage (Stage & Meshes) → Setlist → Final check (Doctor) |
| **Get ready for the gig** | Setlist → Keys & MIDI (Trigger Manager) → Check (Doctor) → Paperwork (Show Paperwork) |

- Click a step to open its tool; the step on screen is highlighted.
- A step is **ticked** when its tool changes the show; click its number to tick or untick it by hand (e.g. a step you skip).
- **Done, next ›** ticks the step on screen and opens the next one not done; **✕** closes the route (the show is not affected).
- A worked example, step by step with screenshots: [[Tutorial Big Venue to Pub]].
- Any step, any order — the route only guides; every tool keeps working on the show in progress. The route is remembered in this browser until you close it.
