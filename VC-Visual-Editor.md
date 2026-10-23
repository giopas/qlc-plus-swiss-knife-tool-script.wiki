# VC Visual Editor

> **In one minute.** The VC Visual Editor shows your Virtual Console, the screen of buttons and sliders you play, as a canvas. You can add and wire widgets, tidy the layout, and fit the console to a tablet or a small touchscreen. Example: a console that grew by accident gets its song buttons in a tidy grid, all the same size, ready for a touchscreen.

The editor draws your **Virtual Console as a canvas**, with every widget at its true position, size and colour. You can build on it (add and wire widgets, pages, label panels, screen sizes, templates) and tidy the layout by dragging, aligning, distributing, resizing and sorting, without moving pixels around inside QLC+.

> Pages, new widgets and wiring go straight into the [[Show in Progress]]. Moves, resizes and colours go in with **✓ Apply to the show**, or when you switch tool. **Save as new file…** in the header writes the result, and *Export a copy…* saves a separate file. The source file is never overwritten.

---

## Before you start

- A show open. The editor draws its Virtual Console at the true positions and sizes.
- Pages, new widgets and wiring go straight into the show in progress. Moves, resizes and colours go in with **Apply to the show**, or when you switch tool.

## Selection and zoom

- **Click** selects one widget.
- **Shift+click** or **⌘+click** adds a widget to the selection or removes it.
- **Drag** from anywhere to box-select (hold Shift/⌘ to add to the selection). A short click on a frame still selects the frame.
- **Drag a selected widget** to move the selection. Positions snap to the grid set under *Snap to grid*; untick *while moving* for 1 px moves.
- **The grid step** is the **Grid** box in the toolbar (the same number as *Snap to grid* at the bottom of the Selection tab). The two boxes next to *Mask ±* are something else: the alignment limits of the Mask view. The grid is drawn while you drag.
- **Drag a handle** to resize. A single selected widget or frame shows eight small squares, one on each corner and each side. Dragging one moves the edges it stands on: a corner changes the width and the height, a side changes one of them. The edges **always land on the grid**, whatever the *while moving* box says. The grid step is the number under *Snap to grid* (1 to 50 px): a bigger step is coarser, a smaller one finer. A widget cannot get smaller than 10 px (or one grid step, if that is bigger) and is not dragged out of its frame. One drag is one step for ↶ Undo. If you make a frame smaller than the widgets inside it, the status bar says how many now reach outside.
- **Delete** / **Backspace** deletes the selection, **⌘D** duplicates it.
- **⌘A** selects every widget on the page, **Esc** clears the selection.
- **Pinch** or **⌘/Ctrl + scroll** zooms around the mouse pointer. Plain scroll moves around the page.
- **⌘+ / ⌘− / ⌘0** zoom in, zoom out and fit. The − + fit buttons do the same.

## Properties panel

For the selected widgets you can edit **X / Y / W / H**, font size, **bold**, background colour and font colour.

## Layout tools (✥ Selection tab)

| Tool | What it does |
|---|---|
| Line up: ⇤ left / ↔ centre / ⇥ right / ⤒ top / ↕ middle / ⤓ bottom | Aligns the selection (2 or more widgets) |
| ⇹ / ⇳ space evenly | Gives the selected widgets equal spacing |
| same width / same height | Matches the first selected widget |
| fit to text | Resizes each widget to fit its caption |
| ▦ Arrange in grid | Sets columns, X/Y gaps and order (position, A to Z, natural `#`, colour hue, widget ID) |
| ↕ Sort | Swaps places among siblings and keeps the slots (A to Z, natural, colour, ID) |
| ⊞ Snap selection | Snaps to a pixel grid. With *while moving* ticked, moves snap too. Resizing by the handles always snaps |

## The right panel: three tabs

| Tab | What you do there |
|---|---|
| **✥ Selection** | Change what you clicked on the canvas: its **function**, duplicate or delete, position and size, look (font, colours), copy or move to another page. With several widgets selected you also get line up, same size, grid and snap. With nothing selected the tab shows the mouse and keyboard shortcuts. |
| **＋ Add & wire** | **▶ Setlist cue list** at the top, then ① add a new widget, ② wire widgets to functions (function list, drag onto the canvas) and ③ ready-made blocks: label panel. |
| **▤ Pages** | The current page (rename, move, make first, delete), a new or copied page, screen size and templates. |

## Build (VC Builder)

Everything here lives in the **＋ Add & wire** and **▤ Pages** tabs.

**Build.** Pick a widget type (Button, Frame, SoloFrame, Slider, Label, CueList, Knob, XYPad, SpeedDial, Clock), type a caption and press **＋ Add**. The widget goes into the selected frame, or onto the page, at the first free spot. If the frame is full it lands on the frame's top-left corner, and you move it from there.

**Functions.** The list holds every function of the show. You can search it and filter by type. With a naming profile such as *two-letter prefix* you can also filter by **group letter** and **effect letter** (`AS · Red` is group A, effect S). There are two ways to wire:
- Select a button, CueList or slider and pick its function under **Function** in the properties (✕ unwires), or double-click a function in the list.
- Drag a function onto the canvas. Dropped on a button, CueList or slider, it wires that widget. Dropped on a frame or an empty part of the page, it creates a new button for the function there (hold ⌥ Alt to get a CueList for a chaser).

A CueList only runs chasers. A slider wired to a function becomes a *playback* slider; unwired, it is a submaster.

**Knob, XY pad, speed dial and clock.** These four are written exactly as QLC+ 5.3.0 saves them (the reference is a file made in QLC+ 5.3.0 with one of each). A knob is a slider shown as a dial; the XY pad starts in the middle and aims at the stage centre; the speed dial and the clock have no settings to fill in here. Set what they control in QLC+ itself, as for any widget the editor does not wire. **In a show saved before QLC+ 5.3**, adding one of them shows a note: the widgets were checked against QLC+ 5.3 only, with **Review the upgrade** (opens *Upgrade to QLC+ 5.3*, which shows its steps and writes nothing until you click) and **Not now**. Nothing is converted behind your back.

**▶ Setlist cue list.** This highlighted box sits at the top of *＋ Add & wire*. It tells you how many CueLists the show has (*This show has no CueList yet* on a Quick Start show). Pick what the CueList **plays**: **＋ a new, empty setlist chaser** (the default) or an existing chaser. Then press the button. With a CueList selected it reads **Wire “…”** and re-wires that one. Otherwise **＋ Add a CueList on this page** adds one where it doesn't cover other widgets (720 × 420, smaller if the page is full). The [[Setlist Manager]] then shows its slot, so you can fill it with tonight's songs. A selected CueList also has **▶ Use for a new setlist** under *Function* in ✥ Selection. Until the songs are in, the [[Workspace Doctor]] warns that the chaser is empty (D004, D014).

**Duplicate / Delete.** Both are in the ✥ Selection tab (or ⌘D / Delete). Duplicates land next to the originals (+20 px) without key or MIDI bindings. **⇶ Arrange by name group**, on a selected frame, puts the frame's buttons in one row per naming group (the name prefix), in the profile's group and effect order. Buttons without a prefix go last, by function type.

**Page** (▤ Pages tab). Rename the current page, move it with ◀ ▶, make it first with **★ First** (QLC+ opens on the first page), or delete it with 🗑.

The label panel is under *③ Ready-made blocks* in ＋ Add & wire. Screen size and templates are in ▤ Pages:

| Tool | What it does |
|---|---|
| Label panel | A frame of labels in columns. It holds the naming profile's legend (`A — all fixtures`, `·S — static colour` …) or your own lines |
| Screen size | Fits the page, or all pages, to a screen. See *Fitting the console to a screen* below |
| Templates | **Save page** stores the page's layout, colours and the *names* of its functions in `~/.qlc_swiss_knife/vc_templates/`. Keys and MIDI are left out unless you tick *keep keys and MIDI inputs* (see below). **＋ Page** adds a template to the open show as a new page. Each button finds its function by name and type, and the ones this show doesn't have are listed and left unwired |

### Templates with keys and MIDI inputs

A page of song buttons is much more useful when the buttons keep the keys and MIDI notes you press for them. Tick **keep keys and MIDI inputs** before **Save this page**, and every widget keeps its key and its MIDI input (universe and channel).

When you add such a template, a panel opens first and lists every key and MIDI input of the page:

| Mark | Meaning |
|---|---|
| ✓ *from the template* | The page gets it as saved. |
| ✎ *set again: already used by …* | Another widget of this show already uses that key or input, so the new page does **not** get it. Set it again, for example in the [[Trigger Manager]]. |
| ✎ *set again: used twice in the template* | Two widgets of the template share it. The first keeps it. |

The check is the one the Trigger Manager does: a key, or a universe and channel, may belong to one widget only. Adding a template can therefore never create a clash. Press **Add the page with N bindings**, or **Add it without keys and MIDI** to leave them all out.

One thing a template cannot carry is the **controller**. A MIDI input is only a universe and a channel; which device feeds that universe belongs to the show's input settings. If this show has no input device on that universe, the panel says so: the inputs are there but listen to nothing until a controller is patched. Templates saved without the box ticked work as before, with no keys and no MIDI.

### Fitting the console to a screen

QLC+ places Virtual Console widgets at fixed pixel positions, so a console made on a laptop overflows a small touchscreen and looks tiny on a big monitor. *Screen size* (▤ Pages) fits it.

1. Pick a **screen**: MacBook, HD laptop, Full HD, QHD, 4K, a 7-inch touchscreen (800 × 480 or 1024 × 600), the Raspberry Pi Touch Display 2 (1280 × 720), a tablet, or an iPad (mini, 10.2″, 10.9″ and Air 11″, 12.9″ and Air 13″). **Your own size…** takes a width and a height. Sizes are the pixels the screen, or the browser on it, reports. Check them on the real device.
2. Pick **Landscape** or **Portrait**, and **this page** or **all pages**.
3. Pick how to apply it:

| Way | What it does |
|---|---|
| **Fit** (default) | One factor for width and height, so buttons keep their shapes. Everything on the page, text included, is scaled by it and fits the screen. |
| **Stretch** | Width and height are scaled separately. Squares become rectangles. Text follows the smaller factor. |
| **Page size only** | Only the page changes. Widgets stay where they are; the status bar tells you how many now sit outside the page. |

Text is kept readable: it never goes below 8 pt (or the size it had, if that was smaller) and never above 28 pt.

**Check** says what applying would do, on a copy: the size, the factor, the widgets outside the page and, on a touch screen, the **buttons and sliders under 44 px** on their short side, by name. Caption-only buttons that serve as labels are not counted. **Draw the screen's outline over the page** shows the screen as a dashed frame on the canvas before you apply. **Apply size** does it as one step in the [[Show in Progress]]; it is recorded in the recipe, so a [[Show Profiles]] can fit another show to the same screen.

Your own screens can be saved as files in `~/.qlc_swiss_knife/vc_screens/` and shared through the [[Community Library]] (kind *Screen size*): a JSON file with `label`, `w`, `h` (landscape) and `touch`.

Every build step can be undone with ↶ Undo / ⌘Z. Like everything here, it is part of the [[Show in Progress]] and gets saved with **Save as new file…**.

## Undo

**↶ Undo** in the toolbar, or **⌘Z / Ctrl+Z**, steps back one edit at a time, up to 100 steps. It covers property and colour changes, align, distribute, arrange, sort and snap, copies, moves, new or duplicated pages, and *Fix duplicate IDs*. Undo also works after you have saved: the saved file stays as it is, and you save again to write the undone state. Opening another workspace or pressing ↺ Reload clears the history. Your unsaved edits are kept when you switch to another tool and come back.

## Copy and move across pages

Select one or more buttons, sliders or **frames** (a frame brings everything inside it), then use **Copy / move to** in the properties panel:

1. Pick the **target**: a page, any frame on any page, or **➕ New page…** (type a name).
2. Click **⧉ Copy** or **➜ Move**.

| | Copy | Move |
|---|---|---|
| Widget IDs | new (`highest + 1`, in order) | unchanged |
| Key / MIDI bindings | **dropped** by default, so the copy doesn't fire together with the original. Tick *keep key/MIDI on copies* to keep them | unchanged |
| Position | same X/Y as the original (offset +20 px when copying into the same frame) | same X/Y |
| Function links, colours, fonts | copied | unchanged |

The editor then jumps to the target page with the new widgets selected, ready to arrange.

## Pages

In the **▤ Pages** tab:

- **＋ Empty page** adds an empty page with the same size and settings as your first page.
- **⧉ Copy of this page** copies the current page with all its frames and widgets (new IDs; key/MIDI bindings dropped unless you tick the box).

Type a name in the box first, or leave it empty to get "New page" or "<page> (copy)".

> Copies, moves, new pages and position edits are all part of the [[Show in Progress]] until **Save as new file…** writes them. Use ↺ Reload to discard them, or reload the workspace from the Start screen.
>
> A widget ID that is used twice in the workspace can't be copied or moved safely. A yellow warning at the **top of the right panel** then lists the duplicates with a **Fix duplicate IDs** button. The first widget (in file order) keeps its ID and the others get new ones. Nothing else in the file refers to widget IDs, so the fix is safe.

## Alignment mask mode

Toggle **Mask** and every widget is colour-coded by how far it strays from its row and column neighbours (the minor and major thresholds are configurable). Misaligned buttons light up at once. Switch back to **Normal** when the layout is clean.

## Sharing and asking Claude

- Your VC templates can be shared with other users through the [[Community Library]], together with VC styles (button size, gaps and fonts of a console) and your palettes and presets. You see every item before anything is installed. Installed templates appear in this editor.
- When Claude is connected (see [[Connect Claude to Swiss Knife]]), it can edit the Virtual Console with the same operations you have here: copy, move, new page, copy page, fix duplicate IDs, create, delete, duplicate, wire, rename page, move page, delete page, label panel, auto arrange, screen, apply template and setlist CueList. For `apply_template` it takes `bindings` (`keep` or `drop`) and `preview`, and the answer lists which keys and MIDI inputs were taken and which must be set again. For `screen` it takes the screen or a width and height, the orientation, the way to apply it (fit, stretch, page) and `preview`, which answers what it would do without changing the show. It can also list the pages and their widgets. Each edit is a History step you can undo, and the result is saved as a new file.

---

## Example use cases

**Taming a console that grew by accident.** Two years of "just add a button" left the console a jumble. Box-select a frame's buttons, use ▦ Arrange in grid with 4 columns and 8 px gaps sorted A to Z, fit the captions to their text and apply. It takes minutes instead of an evening of pixel-dragging.

**Same-size song buttons.** Select all the song buttons, click the reference button first, then use same width and same height. You get a uniform bank for touch operation.

**Pre-show tidy.** Switch on Mask mode. Anything orange or red is off-grid. Nudge, snap, check again and save.

**Pub version of a festival show.** Duplicate the MASTER SHOW page, rename it, delete what the small rig doesn't need, and move the looks you use most into one frame.

**Sharing a bank of looks.** Select the *STATIC LOOKS* frame and copy it onto every band page. Each band gets the same looks, and no keys clash.

**Touchscreen conversion.** Moving from a mouse to a 15″ touchscreen? Select each frame in bulk, scale W/H up in the properties panel, distribute again, and export the result as a separate touch layout. The original mouse layout stays untouched.

---

## Notes

- Widget rendering covers all standard VC widget types (buttons, sliders, frames, labels, cue lists and so on). Exotic layouts may render approximately.
- Edits happen in memory until you save them with **Save as new file…**. Use ↺ Reload to discard them and re-read the loaded workspace.

## If it does not work

- **My moves are not in the saved file.** Click **Apply to the show** first, then **Save as new file…**. **Reload** throws the edits away and reads the loaded show again.
- **A widget looks a little different from QLC+.** All the usual widget types are drawn. An unusual layout may be drawn approximately. QLC+ is the reference.
- **Buttons are too small to tap on the tablet.** When you fit the console to a touch screen size, the check lists the buttons and sliders that end up too small, by name. Make them bigger or choose a bigger screen size.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: Virtual Console, widget, frame, solo frame, page, submaster, cue list, binding.
