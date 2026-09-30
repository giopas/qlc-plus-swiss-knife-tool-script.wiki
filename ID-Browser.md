# 🔍 ID Browser

Inspect every function and Virtual Console widget in your workspace at a glance — sortable, filterable tables with CSV and PDF export.

The tables use the Grid.js library from the internet; **offline** (e.g. at the venue) they are plain tables — still sortable (click a header) and filterable. Before a show is open, the page says so.

---

## Sub-tabs

### ⚙ Functions
All Engine functions parsed from the workspace:

| Column | Description |
|---|---|
| ID | Numeric function ID |
| Type | Scene, Chaser, Collection, EFX, … |
| Name | Function name |
| Contains / Steps | Steps (Chasers) or member functions (Collections) |

### 🖥 VC Widgets
All Virtual Console widgets — every type is captured: Button, Frame, SoloFrame, Slider, Knob, SpeedDial, XYPad, Label, Clock, VUMeter, AudioTrigger, Animation, CueList.

| Column | Description |
|---|---|
| Widget ID | Numeric widget ID |
| Type | Widget type |
| Caption | Widget label |
| Func ID / Func Name | Linked function (if any) |
| Frame Path | Full nested frame ancestry |
| X, Y, W, H | Position and size on the VC canvas (read from each widget's `WindowState`) |

---

## Features

**Live filter** — type in the search bar to filter across all visible columns simultaneously.

**Sortable columns** — click a header to sort ascending, again to reverse (▲ / ▼ indicator).

**⬇ Export CSV** — exports the current view (with active filter and sort) as UTF-8 CSV.

**Export PDF** — same view as a formatted PDF, with paper/font-size selector. Landscape A4 default suits the wide VC Widgets table.

---

## Example use cases

**Looking up an ID.** Need the function ID for a [[Dictionary Manager]] entry or to check a [[Setlist Manager]] assignment? Filter by name, read the ID.

**Finding orphaned widgets.** Sort the VC Widgets table by Func ID: widgets with no linked function group together — dead buttons to delete or rewire.

**Spreadsheet analysis.** Export both tables as CSV and pivot in your spreadsheet app: functions per type, buttons per frame, unused widgets.

**Archiving a show.** Export the Functions PDF alongside the workspace so future-you (or the next operator) can read what's in the file without opening QLC+.

> For editing widget positions visually, see the [[VC Visual Editor]] — the ID Browser is read-only by design.
