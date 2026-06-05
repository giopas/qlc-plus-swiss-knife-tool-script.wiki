# 🔍 ID Browser

Inspect every function and Virtual Console widget in your workspace at a glance, with live filtering, sortable columns, and export options.

---

## Sub-tabs

### ⚙ Functions
Shows all Engine functions parsed from the workspace:

| Column | Description |
|---|---|
| ID | Numeric function ID |
| Type | Scene, Chaser, Collection, EFX, etc. |
| Name | Function name |
| Contains / Steps | Number of steps (Chasers) or member functions (Collections) |

### 🖥 VC Widgets
Shows all Virtual Console widgets:

| Column | Description |
|---|---|
| Widget ID | Numeric widget ID |
| Type | Button, Slider, Frame, CueList, etc. |
| Caption | Widget label |
| Func ID / Func Name | Linked function (if any) |
| Frame Path | Full nested frame ancestry |
| X, Y, W, H | Position and size on the VC canvas |

---

## Features

**Live filter** — type in the search bar to filter across all visible columns simultaneously.

**Sortable columns** — click any column header to sort ascending; click again to reverse. The active sort column shows ▲ / ▼.

**Export CSV** — exports the current view (with active filter and sort) to a UTF-8 CSV file.

**Export PDF** — same as CSV but as a formatted PDF. A paper/font-size selector appears first. Landscape A4 is the default for the wider VC Widgets table.

---

## Tips

- Use the Functions tab to quickly find a function ID to reference in the Dictionary or Setlist tabs.
- Use the VC Widgets tab to audit your Virtual Console layout and find orphaned widgets with no linked function.
