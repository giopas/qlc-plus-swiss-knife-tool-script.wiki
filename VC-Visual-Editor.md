# 🖥 VC Visual Editor *(Beta)*

See your **Virtual Console as a canvas** — every widget rendered at its true position, size, and colour — and clean up the layout visually: select, align, distribute, resize, and sort widgets without dragging pixels inside QLC+.

> Output is always a **new file**: *💾 Apply & Save QXW…* patches the in-memory XML and opens a Save dialog. The source file is never overwritten.

---

## Selection

- **Click** — select one widget
- **Shift+click** — add/remove from the selection
- **Drag** on empty canvas — rubber-band multi-select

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

## Alignment mask mode

Toggle **Mask** and every widget is colour-coded by how far it deviates from its row/column neighbours (configurable minor/major thresholds). Misaligned buttons light up instantly — switch back to **Normal** once the layout is clean.

---

## Example use cases

**Taming a grown-organically VC.** Two years of "just add a button" left the console a jumble. Rubber-band a frame's buttons, ▦ Arrange into 4 columns with 8 px gaps sorted A–Z, fit-text the captions, Apply & Save. Minutes instead of an evening of pixel-dragging.

**Same-size song buttons.** Select all song buttons, click the intended reference first, = W and = H — a uniform bank for touch operation.

**Pre-show OCD pass.** Flip on Mask mode: anything orange/red is off-grid. Nudge, snap, re-check, save.

**Touchscreen conversion.** Moving from mouse to a 15″ touchscreen? Bulk-select each frame, scale W/H up in the properties panel, re-distribute, and export as a separate touch layout file — the original mouse layout stays untouched.

---

## Notes

- Beta: widget rendering covers all standard VC widget types (buttons, sliders, frames, labels, cue lists, …); exotic layouts may render approximately.
- Edits happen in memory until *Apply & Save QXW…* — use ↺ Reload to discard and re-read the loaded workspace.
