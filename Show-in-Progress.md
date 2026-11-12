# The show in progress

> **In one minute.** Swiss Knife works on one show at a time, the show in progress. You open it once, change it with any tool in any order, and save once at the end, with an undo for every step. Example: for a pub gig you shrink the rig, build looks, fix what the Doctor found, and save one new file. The file you opened is never touched.

*New in 1.9 (WORKPLAN 2.6).* Adapting a show to a new venue takes many changes in many tools, back and forth. So the app works on **one show at a time**: the **show in progress**.

## Before you start

- A QLC+ 5 workspace (`.qxw`). Without one, the tools that need a show tell you to open one.
- Nothing is written to disk until you click **Save as new file…**. The show in progress lives in the app's memory.

## How it works

1. **Open a show** with Open…, the Start screen, or by dropping a `.qxw`. It becomes the show in progress, a working copy in memory. **The file you opened is never written.**
2. **Use any tool, in any order, as often as you need.** Each tool changes the same show:
   - Tools that build a result have **✓ Apply to the show**: Workspace Doctor (*Fix selected in the show*), Rig Reducer, Look Builder, Brightness, Setlist Manager and VC Editor.
   - Tools you edit in directly put every edit straight into the show: Trigger Manager, Stage & Meshes, and the VC Editor pages, new widgets and wiring.

   The next tool starts from the result. You can reduce the rig, build looks for the fixtures you kept, then place them on the stage, with no saving and re-opening in between.
3. **The header** always shows the state of the show as small labelled cards: the file name, **fixtures**, **functions**, **VC widgets**, **unsaved changes** (amber; click for the History) and the **Doctor** on the show as it is now (*errors · warnings*, in red, amber or green; click to open the Doctor). Next to them are **Go to… ⌘K**, **↶ Undo**, **History**, **Save as new file…** and **Open…**. In a narrow window, Undo and History keep only their icons and Save reads **Save…**, so Save and Open always stay on screen.
4. **History** sits on the left, under the menu. It lists the last steps, each with a **↶** to undo it (see *History* below).
5. **Orange dots** in the side menu mark the tools that changed the show since it was opened or last saved. Hover for the number of changes. The dots go away when those changes are undone or saved.
6. **Save as new file…** writes the show to a new `.qxw` (default `<name>_v<N+1>.qxw`). Next to it you get **one report**, `<name>_v<N+1>_report.txt`, with every step and each tool's own report, and a `<name>_v<N+1>.recipe.json` that the command line can replay to the same file ([[Recipe]]). Tools that edit the show in place (Stage groups and stage edits, VC Editor, Setlist Manager, Trigger Manager) add a short list of what they changed: fixtures, moved on the stage, groups, functions, VC pages and widgets, whether added, removed, renamed or changed. You can keep working after saving, and the next save suggests the next version.

## History

**History** lists every step: which tool, what it did, the Doctor result after it, and the time.

- **Open tool** goes back to that tool.
- **↶ Undo from here** puts the show back as it was before that step. That step and every later one are undone.
- **↶ Undo** in the header undoes the last step.
- **↷ Redo** puts back what the last undo took away, until the show changes again. A new step or a save ends it.

**On the left**, the **History** card under the menu lists the last steps of the show at all times. Click a line to open that tool. The **↶** on a line undoes that step and the ones after it, and the app asks first when that is more than the last one. **↷ Redo** appears after an undo, and **All ›** opens the full History with Save.

**↻ Do it again** (at the bottom of the History) lets you save the [[Recipe]] without saving the show, save the changes as a **profile**, or apply a profile to this show. See [[Show Profiles]].

Consecutive edits in the same tool count as one step ("Trigger Manager: key / MIDI bindings, 5 edits") until another tool changes the show. Undo inside a tool (VC Editor ⌘Z, Stage ↶) still takes back its last edit as before. The History keeps the last 60 steps.

## Export a copy

Each tool keeps its old button as **Export a copy…**. It saves the tool's result as a separate file, with the tool's own report, and leaves the show in progress as it is. Use it to try something without keeping it.

## Good to know

- Opening another file, ↻ Reload or Quit with unsaved changes asks first.
- The show in progress lives in the app's memory. A session file (`.qsk`) remembers which file you opened but not the unsaved changes, so save before closing the app.
- The [[Function Porter]] ports into the show in progress, which is its target. The other show is its source. Quick Start and Fixtures create a new show, and Quick Start's **Open it as the show** makes it the show in progress.

## Guided routes

Some jobs take several tools in a row. On the Start screen, under *Guided routes*, each card lists its steps, and **▶ Start the route** puts them in a strip above the tools:

| Route | Steps |
|---|---|
| **Adapt a show to a new venue** | Keep the rig (Rig Reducer) → Clean up (Doctor) → Bring functions (Function Porter, skip if not needed) → Groups (Stage & Meshes › Groups) → Looks (Look Builder) → Console (VC Editor) → Stage (Stage & Meshes) → Setlist Manager → Final check (Doctor) |
| **Get ready for the gig** | Setlist Manager → Keys & MIDI (Trigger Manager) → Check (Doctor) → Paperwork (Show Paperwork) |
| **New show** | The rig → Groups → Looks → VC Editor → Stage → Setlist Manager → Show Book → Doctor |
| **Upgrade a show to QLC+ 5.3** | Check (Doctor) → Upgrade ([[Upgrade Older Shows|Upgrade to QLC+ 5.3]]) → Console (VC Editor) → Final check (Doctor) |
| **Finish a QLC+ wizard show** | Check (Doctor) → Repair ([[Wizard Repair]]) → Console (VC Editor) → Setlist Manager → Paperwork (Show Paperwork) → Final check (Doctor) |

Since 3.4.0 the top of the screen shows where you are, and the footer moves you on.

- **The strip** says *step 3 of 8* and marks each step done ✓, current, skipped (dashed) or still to do. Click a step to open its tool; click its number to tick or untick it by hand. In a narrow window the steps stay on one line and slide so the current one is in view; scroll the strip sideways to see the others.
- **The current step opens into a second row**, like a tab, in the same colour: the steps of the tool you are in (*The rig, in Quick Start: Fixtures, Placement, Analysis, Console, Save*), or the panel you have open (*Looks, in Look Builder › Rainbow*). Inside a route the tools don't show a stepper of their own, so each level appears once.
- A step is **ticked** when its tool changes the show.
- **The footer is the one way forward.** Inside a tool's steps, its button says where it goes (*Next: Placement →*). Once the step is done, or at the tool's last step, the footer's main button is the route's: *Go on: 4 Console ›*, and *Finish the route* at the end. The tool's own main button stays next to it as a secondary one.
- **Skip this step** leaves the step unticked and opens the next one; on a step you may well not need, such as *Bring functions*, it is a button: *Not needed? Skip it*. **✕** leaves the route and the show alone. Neither of them finishes a step.
- A worked example with screenshots, step by step: [[Tutorial Big Venue to Pub]].
- You can take any step in any order. The route only guides, and every tool keeps working on the show in progress. The browser remembers the route until you close it.

## Example: festival to pub in one sitting

1. Open *Festival_14fix*. The top bar shows its name and the Doctor's verdict.
2. In **Rig Reducer**, keep the pub's lights and click **Apply to the show**. The History shows one step.
3. In **Look Builder**, add looks for the lights you kept. The History shows a second step.
4. In the **Workspace Doctor**, tick the recommended fixes and apply them. That is a third step.
5. The looks are not what you wanted? Click the undo arrow on that step. The steps after it go too.
6. Click **Save as new file…**. You get the next version of the file, a report of every step and a recipe.

## If it does not work

- **My changes are gone.** Unsaved changes live in memory. A session file (`.qsk`) remembers which file you opened but not the changes. Opening another file, reloading or quitting with unsaved changes asks first, so read that question before you answer.
- **A tool will not apply my change.** The result would add an error the Doctor does not accept. Open the Doctor in the top bar to see which one. Nothing was changed.
- **I undid too much.** Click **Redo** right away. It brings back what the last undo took away, until you change the show again. The History keeps the last 60 steps.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: show in progress, History, recipe, Show Profile, Workspace Doctor, guided route.
