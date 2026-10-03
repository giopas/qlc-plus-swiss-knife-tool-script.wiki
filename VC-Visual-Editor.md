# 🖥 VC Visual Editor

See your **Virtual Console as a canvas** — every widget rendered at its true position, size, and colour — **build** it — add and wire widgets, pages, label panels, screen sizes, templates — and clean up the layout visually: drag, align, distribute, resize, and sort widgets without dragging pixels inside QLC+.

> Pages, new widgets and wiring go straight into the [[Show in Progress]]; moves / resizes / colours go in with **✓ Apply to the show** (or when you switch tool). **💾 Save as new file…** in the header writes it; *Export a copy…* saves a separate file. The source file is never overwritten.

---

## Selection and zoom

- **Click** — select one widget
- **Shift+click** or **⌘+click** — add/remove from the selection
- **Drag** from anywhere — box-select (hold Shift/⌘ to add to the selection). A short click on a frame still selects the frame.
- **Drag a selected widget** — moves the selection; positions snap to the grid set under *Snap to grid* (untick *while dragging* for 1 px moves)
- **Delete** / **Backspace** — delete the selection · **⌘D** — duplicate it
- **⌘A** — select every widget on the page · **Esc** — clear
- **Pinch** or **⌘/Ctrl + scroll** — zoom around the mouse pointer · plain scroll — move around the page
- **⌘+ / ⌘− / ⌘0** — zoom in / out / fit (also the − + fit buttons)

## Properties panel

Editable **X / Y / W / H**, font size, **bold**, background colour, and font colour for the selected widget(s).

## Layout tools (✥ Selection tab)

| Tool | What it does |
|---|---|
| Line up: ⇤ left / ↔ centre / ⇥ right / ⤒ top / ↕ middle / ⤓ bottom | Align the selection (2 or more widgets) |
| ⇹ / ⇳ space evenly | Equal spacing between the selected widgets |
| same width / same height | Match the first selected widget |
| fit to text | Resize each widget to fit its caption |
| ▦ Arrange in grid | Columns, X/Y gaps and order (position, A–Z, natural `#`, colour hue, widget ID) |
| ↕ Sort | Swap places among siblings, keeping the slots (A–Z, natural, colour, ID) |
| ⊞ Snap selection | Snap to a pixel grid; *while dragging* snaps moves too |

## The right panel: three tabs

| Tab | What you do there |
|---|---|
| **✥ Selection** | Change what you clicked on the canvas: its **function**, duplicate / delete, position and size, look (font, colours), copy / move to another page; with several widgets: line up, same size, grid, snap. With nothing selected it shows the mouse and keyboard shortcuts. |
| **＋ Add & wire** | **▶ Setlist cue list** (at the top), ① add a new widget, ② wire widgets to functions (function list, drag onto the canvas), ③ ready-made blocks: label panel. |
| **▤ Pages** | This page (rename, move, make first, delete), new or copied page, screen size, templates. |

## Build (VC Builder)

In the **＋ Add & wire** and **▤ Pages** tabs.

**Build** — pick a widget type (Button, Frame, SoloFrame, Slider, Label, CueList), type a caption, **＋ Add**. It goes into the selected frame, or onto the page, at the first free spot (if the frame is full: its top-left corner — move it).

**Functions** — every function of the show, searchable, filtered by type and — with a naming profile such as *two-letter prefix* — by **group letter** and **effect letter** (`AS · Red` is group A, effect S). To wire:
- select a button / CueList / slider and pick its function under **Function** in the properties (✕ unwires), or double-click a function in the list;
- or **drag a function onto the canvas**: onto a button, CueList or slider → it's wired; onto a frame or an empty part of the page → a new button for it appears there (hold ⌥ Alt to get a CueList for a chaser).

A CueList only runs chasers; a slider wired to a function becomes a *playback* slider (unwired: a submaster).

**▶ Setlist cue list** — the highlighted box at the top of *＋ Add & wire*. It says how many CueLists the show has (*This show has no CueList yet* on a Quick Start show). Pick what it **plays** — **＋ a new, empty setlist chaser** (the default) or an existing chaser — and press the button: with a CueList selected it reads **Wire “…”** and re-wires that one; otherwise **＋ Add a CueList on this page** adds one where it doesn't cover other widgets (720 × 420, smaller if the page is full). The [[Setlist Manager]] then shows its slot so you can fill it with tonight's songs. A selected CueList also has **▶ Use for a new setlist** under *Function* in ✥ Selection. Until the songs are in, the [[Workspace Doctor]] warns that the chaser is empty (D004, D014).

**Duplicate / Delete** — in the ✥ Selection tab (or ⌘D / Delete). Duplicates go next to the originals (+20 px), without key/MIDI bindings. **⇶ Arrange by name group** (on a selected frame) puts the frame's buttons in one row per naming group (the name prefix), in the profile's group and effect order; buttons without a prefix go last, by function type.

**Page** (▤ Pages tab) — rename the current page, move it ◀ ▶, **★ First** (QLC+ opens on the first page), 🗑 delete.

The label panel is under *③ Ready-made blocks* in ＋ Add & wire; screen size and templates in ▤ Pages:

| Tool | What it does |
|---|---|
| Label panel | A frame of labels in columns — the naming profile's legend (`A — all fixtures`, `·S — static colour` …) or your own lines |
| Screen | Page size for MacBook 1650 × 884, Full HD 1920 × 1080, tablet 1280 × 800 or iPad 1024 × 768 — this page or all. **scale** moves and resizes every widget in proportion; without it, the status bar tells you how many widgets now sit outside the page |
| Templates | **💾 Save page** stores the page's layout, colours and the *names* of its functions (no key/MIDI) in `~/.qlc_swiss_knife/vc_templates/`. **＋ Page** adds a template to the open show as a new page: each button finds its function by name and type; the ones this show doesn't have are listed and left unwired |

Every build step is undoable (↶ Undo / ⌘Z) and, like everything here, part of the [[Show in Progress]] — saved with **💾 Save as new file…**.

## Undo

**↶ Undo** in the toolbar, or **⌘Z / Ctrl+Z**, steps back one edit at a time — up to 100 steps: property and colour changes, align / distribute / arrange / sort / snap, copies, moves, new or duplicated pages, and *Fix duplicate IDs*. Undo also works after *Apply & Save QXW…* (the saved file stays as it is; save again to write the undone state). Opening another workspace or ↺ Reload clears the history. Your unsaved edits are kept when you switch to another tool and come back.

## Copy and move across pages

Select one or more buttons, sliders or **frames** (a frame brings everything inside it), then use **Copy / move to** in the properties panel:

1. Pick the **target**: a page, any frame on any page, or **➕ New page…** (type a name).
2. Click **⧉ Copy** or **➜ Move**.

| | Copy | Move |
|---|---|---|
| Widget IDs | new (`highest + 1`, in order) | unchanged |
| Key / MIDI bindings | **dropped** by default, so the copy doesn't fire together with the original — tick *keep key/MIDI on copies* to keep them | unchanged |
| Position | same X/Y as the original (offset +20 px when copying into the same frame) | same X/Y |
| Function links, colours, fonts | copied | unchanged |

The editor then jumps to the target page with the new widgets selected, ready to arrange.

## Pages

In the **▤ Pages** tab:

- **＋ Empty page** — adds an empty page with the same size and settings as your first page.
- **⧉ Copy of this page** — copies the current page with all its frames and widgets (new IDs; key/MIDI bindings dropped unless you tick the box).

Type a name in the box first, or leave it empty for "New page" / "<page> (copy)".

> Everything (copies, moves, new pages, position edits) is part of the [[Show in Progress]] until **💾 Save as new file…** writes it. Use ↺ Reload to discard, or reload the workspace from the Start screen.
>
> A widget ID that is used twice in the workspace can't be copied or moved safely. A yellow warning at the **top of the right panel** then lists the duplicates with a **🩹 Fix duplicate IDs** button: the first widget (in file order) keeps its ID, the others get new ones. Widget IDs are not referenced anywhere else in the file, so this is safe.

## Alignment mask mode

Toggle **Mask** and every widget is colour-coded by how far it deviates from its row/column neighbours (configurable minor/major thresholds). Misaligned buttons light up instantly — switch back to **Normal** once the layout is clean.

---

## Example use cases

**Taming a grown-organically VC.** Two years of "just add a button" left the console a jumble. Rubber-band a frame's buttons, ▦ Arrange into 4 columns with 8 px gaps sorted A–Z, fit-text the captions, Apply & Save. Minutes instead of an evening of pixel-dragging.

**Same-size song buttons.** Select all song buttons, click the intended reference first, = W and = H — a uniform bank for touch operation.

**Pre-show OCD pass.** Flip on Mask mode: anything orange/red is off-grid. Nudge, snap, re-check, save.

**Pub version of a festival show.** Duplicate the MASTER SHOW page, rename it, delete what the small rig doesn't need in QLC+, and move the looks you use most into one frame.

**Sharing a bank of looks.** Select the *STATIC LOOKS* frame, copy it onto every band page — each band gets the same looks, with no key clashes.

**Touchscreen conversion.** Moving from mouse to a 15″ touchscreen? Bulk-select each frame, scale W/H up in the properties panel, re-distribute, and export as a separate touch layout file — the original mouse layout stays untouched.

---

## Notes

- Widget rendering covers all standard VC widget types (buttons, sliders, frames, labels, cue lists, …); exotic layouts may render approximately.
- Edits happen in memory until *Apply & Save QXW…* — use ↺ Reload to discard and re-read the loaded workspace.
