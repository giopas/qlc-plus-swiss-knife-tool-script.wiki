# 🖥 VC Visual Editor *(Beta)*

See your **Virtual Console as a canvas** — every widget rendered at its true position, size, and colour — and clean up the layout visually: select, align, distribute, resize, and sort widgets without dragging pixels inside QLC+.

> Output is always a **new file**: *💾 Apply & Save QXW…* patches the in-memory XML and opens a Save dialog. The source file is never overwritten.

---

## Selection and zoom

- **Click** — select one widget
- **Shift+click** or **⌘+click** — add/remove from the selection
- **Drag** from anywhere — box-select (hold Shift/⌘ to add to the selection). A short click on a frame still selects the frame.
- **⌘A** — select every widget on the page · **Esc** — clear
- **Pinch** or **⌘/Ctrl + scroll** — zoom around the mouse pointer · plain scroll — move around the page
- **⌘+ / ⌘− / ⌘0** — zoom in / out / fit (also the − + fit buttons)

## Properties panel

Editable **X / Y / W / H**, font size, **bold**, background colour, and font colour for the selected widget(s).

## Layout tools

| Tool | What it does |
|---|---|
| ← left / — H ctr / → right | Horizontal alignment of the selection |
| ↑ top / \| V ctr / ↓ bottom | Vertical alignment |
| ↔ distr H / ↕ distr V | Equal spacing between selected widgets |
| = W / = H | Match width/height to the first selected widget |
| fit text | Resize each widget to fit its caption |
| ▦ Arrange | Grid arrange: configurable columns, X/Y gaps, and sort order (position, A–Z, natural `#` numbering, colour hue, widget ID) |
| ↕ Sort | Sort-in-place: reorder siblings within the same parent frame (alpha, natural, colour, ID) without moving the frame |
| ⊞ Snap | Snap-to-grid with a configurable pixel grid |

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

In the **Pages** section:

- **＋ New page** — adds an empty page with the same size and settings as your first page.
- **⧉ Duplicate page** — copies the current page with all its frames and widgets (new IDs; key/MIDI bindings dropped unless you tick the box).

Type a name in the box first, or leave it empty for "New page" / "<page> (copy)".

> Everything (copies, moves, new pages, position edits) stays **in memory** until **💾 Apply & Save QXW…**, which writes a new file. Use ↺ Reload to discard, or reload the workspace from the Start screen.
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

- Beta: widget rendering covers all standard VC widget types (buttons, sliders, frames, labels, cue lists, …); exotic layouts may render approximately.
- Edits happen in memory until *Apply & Save QXW…* — use ↺ Reload to discard and re-read the loaded workspace.
