# 🔍 ID Browser

Inspect every function and Virtual Console widget in your workspace at a glance, in sortable, filterable tables with CSV and PDF export.

The tables use the Grid.js library from the internet. **Offline** (at the venue, say) they are plain tables, still sortable (click a header) and filterable. Before a show is open, the page says so.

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
All Virtual Console widgets. Every type is captured: Button, Frame, SoloFrame, Slider, Knob, SpeedDial, XYPad, Label, Clock, VUMeter, AudioTrigger, Animation, CueList.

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

**Live filter.** Type in the search bar to filter across all visible columns at once.

**Sortable columns.** Click a header to sort ascending, click again to reverse (▲ / ▼ indicator).

**⬇ Export CSV** exports the current view (with the active filter and sort) as UTF-8 CSV.

**Export PDF** gives the same view as a formatted PDF, with a paper and font-size selector. The default, landscape A4, suits the wide VC Widgets table.

---

## Example use cases

**Looking up an ID.** Need the function ID for a [[Dictionary Manager]] entry, or want to check a [[Setlist Manager]] assignment? Filter by name and read the ID.

**Finding orphaned widgets.** Sort the VC Widgets table by Func ID. Widgets with no linked function group together: dead buttons to delete or rewire.

**Spreadsheet analysis.** Export both tables as CSV and pivot them in your spreadsheet app: functions per type, buttons per frame, unused widgets.

**Archiving a show.** Export the Functions PDF alongside the workspace, so you or the next operator can read what's in the file without opening QLC+.

> To edit widget positions visually, use the [[VC Visual Editor]]. The ID Browser is read-only by design.
