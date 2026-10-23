# Test shows

The repository carries real, cleaned-up show files in `tests/corpus/` to play with. Nothing private is in them: band, venue and song names are neutral and the interface serial numbers are zeroed. Open one with **Open…** in Swiss Knife, change what you like and save as a new file; the originals are never touched.

| File | QLC+ version | Good for trying |
|---|---|---|
| `SongBuilder_demo.qxw` (+ `.wav`) | 5.3.0 | [[Song Builder]]: two songs already built, one with music and one without; Shows in the [[Setlist Manager]]. |
| `VC_widgets_qlc530.qxw` | 5.3.0 | [[VC Visual Editor]]: a knob, an XY pad, a speed dial and a clock as QLC+ 5.3.0 saves them; the reference the editor's new widgets are checked against. |
| `Wizard530_small.qxw`, `Wizard530_video.qxw` | 5.3.0 | Made with the Show Wizard of QLC+ 5.3.0: palettes, layers, page-switch lights, Wizard Repair, Rig Reducer, Function Porter. |
| `QuickStart_club_qlc530.qxw` | 5.3.0 | What Quick Start writes for a club rig. |
| `Pub_6fix.qxw` | 5.2.2 | A clean 6-light pub show with a setlist cue list: [[Workspace Doctor]], [[Setlist Manager]]. |
| `FloorShow_8fix.qxw` | 5.2.2 | A floor show with RGB matrices and a MIDI controller. |
| `Festival_14fix.qxw` | 5.2.2 | A big 14-light show with some real mistakes to find: [[Workspace Doctor]], [[Rig Reducer]]. |
| `QuickStart_6fix.qxw`, `QuickStart_club.qxw`, `QuickStart_multiuni.qxw` | 4.13.1 | Plain Quick Start results. |

## Older files and QLC+ 5.3.0

The files marked 5.2.2 or 4.13.1 were written by older versions. Swiss Knife reads them without trouble. To use them in QLC+ 5.3.0 the same way as a 5.3 show, run them through **Upgrade to QLC+ 5.3** (it adds folders, palettes, an All group and positions, and removes nothing), then **Save as new file…**.

The test suite relies on these files staying as they are, so they are kept in their original version on purpose.
