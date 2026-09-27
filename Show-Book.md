# Show Book *(Alpha)*

Turns the open workspace into **show paperwork**: a PDF to print or keep on the tablet, or a ZIP of CSV files for a spreadsheet. Read-only — your workspace is never changed.

## Sections

Tick the sections you want, then **🔍 Generate Preview** and **Export PDF** / **Export CSV (ZIP)**.

| Section | What it shows |
|---|---|
| Summary | Fixtures, functions by type, VC widgets and pages, universes |
| Patch List | Every fixture: ID, name, manufacturer, model, mode, universe.address, groups — sorted by address |
| Function Index | Every function with its type and the Dictionary description |
| Scenes | Every scene, per fixture, every channel with its **decoded value** (see below) |
| Chasers | Steps with fade in / hold / fade out / duration |
| Collections, EFX, Shows, Scripts | Members, fixtures, timeline tracks, script lines |
| VC Layout | The Virtual Console **page by page**: every frame and widget in order (frames indented), ID, position and size, the function it runs (or *stop all functions*), and its **key / MIDI bindings** — including a CueList's *Next / Prev / Stop* |
| Doctor summary | The [Workspace Doctor](Home) result: numbers of errors, warnings and info findings, and every error and warning |

## Decoded values

Scene values are shown in words when the fixture definition (`.qxf`) is found: dimmers as a percentage (`78% (200)`), pan/tilt in degrees (`268.9° (127)`), other channels by the capability they fall in (`No flash (0)`, `Gobo 2 (64)`). Definitions are looked up next to the workspace, in the installed QLC+, and in the optional **QXF fixture definitions folder**. Without one, the raw value is shown.

## Notes

- The PDF uses the standard PDF fonts: emoji in captions are left out, long cells are cut with `~` (the CSV has the full text).
- The same workspace gives the same CSV and PDF files byte for byte (except the date).
