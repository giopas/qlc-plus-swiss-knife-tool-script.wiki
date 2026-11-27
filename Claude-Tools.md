# Claude's tools

> **In one minute.** Once Claude is connected, you ask it in plain words and it uses these tools, the same ones you use in the window, only on the folders you list and saving new files only. Example: *Open Festival_14fix, run the Doctor and fix what is safe, save it as a new file.* You do not need to know the tool names. This page is the reference that Claude reads.

This page lists every tool Claude can use through the Swiss Knife connection: what it is for, its arguments, what it answers and an example. Claude reads the same text with the `guide` tool, so the two never differ. Setting up the connection is on [[Connect Claude to Swiss Knife]].

*This page is written by `python tools/make_claude_tools_wiki.py`; edit `core/mcp_guide.py`, not this page.*

## Ready requests

Claude Desktop can offer these from the Swiss Knife connection. The Dictionary's **Ask Claude…** button copies the first one with your show filled in.

| Request | What Claude does |
|---|---|
| Write the Dictionary of a show | Describe every function of a show and save the dictionary next to it. |
| Start a new show from scratch | From a list of fixtures to a new show file with its patch, groups, functions and buttons. |
| Check and fix a show | Run the Doctor, explain the findings, fix what is safe and save a new file. |
| Adapt a show to fewer fixtures | Keep some fixtures, preview what goes, then reduce and save. |
| A tablet page for the stage | Choose the setlist cue list, set up the Stage Monitor page and export it next to the show. |
| Plan the DMX cabling for tonight | Kit, where the computer stands, alternatives, then the pick list and labels. |
| Add a fixture to my kit | From a name, a link or a photo of the back panel: connectors, termination, power. |
| Buttons for looks that have none | Find the chasers and scenes the setlist uses that have no button and put them on a page. |

## Usual sequences

- A new show from nothing (empty folder): find_fixtures → new_show (preview) → new_show → looks_options → build_looks → edit_vc → save_show.
- Check a show: list_shows → open_show → doctor_check → doctor_fix → save_show.
- The same on many shows: list_shows → batch (save=false, to see) → batch (save=true).
- Smaller venue: open_show → rig_fixtures → reduce_rig (preview) → reduce_rig → doctor_check → save_show.
- One light takes another's colours: open_show → rig_fixtures → copy_colours (preview) → copy_colours → save_show.
- QLC+ 5.3 Show Wizard show: open_show → doctor_check → wizard_repair (no steps, to see) → wizard_repair (steps) → doctor_check → save_show.
- Older show to QLC+ 5.3: open_show → doctor_check → upgrade_show (no steps, to see) → upgrade_show (steps) → doctor_check → save_show.
- Bring looks from another show: source_functions → port_functions (preview) → port_functions → save_show.
- New looks and buttons: looks_options → build_looks (check_only) → build_looks → vc_pages → save_show.
- Buttons for existing functions: vc_pages → edit_vc new_page → edit_vc create (SoloFrame) → edit_vc create (Button, func_id) → save_show.
- A song with music as one Show: list_shows → open_show → song_builder (apply=false) → song_builder → setlist → save_show.
- Tonight's setlist: setlist (apply=false) → show the matches → setlist → save_show.
- Dictionary: dictionary_context → dictionary_set (auto_steps, draft_missing) → dictionary_save.
- A tablet on stage: stage_monitor (to see the cue lists) → stage_monitor config → stage_monitor export.
- DMX cables for tonight: cabling kit → cabling plan (show the alternatives) → cabling plan choose → cabling check (export).
- A fixture for the kit: cabling fixture (proposal, shown to the user) → cabling fixture confirmed=true.

Every change is a History step (show_history, undo). Only new_show, save_show and dictionary_save write show files, always new ones; stage_monitor writes only its settings and its own page; cabling writes only the kit, the plan next to the show and new export files.

QLC+ itself first (3.21.0): when a request fits a feature QLC+ already has, say so before using a tool, and let the user choose. Same show, and the new lights are the same kind as the old ones (a PAR for another PAR): QLC+'s Fixture Remap. Every palette look of a Show Wizard show should follow one level: change the Dimmer palette in QLC+. A fixed output trim that changes no scene: a QLC+ channel modifier, made in QLC+. The Swiss Knife tools are for what those do not cover: looks from another show file (port_functions), fewer lights than before (fan-in), lights of another kind (values translated by capability), and removing lights with everything that used them (reduce_rig).

## The tools

*Reads* tools only look. *Changes* tools change the show in progress, which you can undo; only `new_show`, `save_show` and `dictionary_save` write a file, and always a new one.

| Tool | Name in Claude | Kind | What it does |
|---|---|---|---|
| `guide` | Guide: how to use a tool | Reads | Read this guide: the arguments, answers and an example for any tool, or the list of all of them. |
| `list_shows` | List shows | Reads | Find the .qxw shows in the folders the user shared with Claude, newest first. |
| `open_show` | Open a show | Changes | Open a show to work on. Everything after this works on this show in progress. |
| `find_fixtures` | Find fixture definitions | Reads | Find the fixture definitions for a new show: QLC+'s own fixture library on this computer and the .qxf files in the shared folders. |
| `new_show` | New show from scratch | Changes | Create a new show from nothing, in a shared folder that may still be empty or not exist yet. It then becomes the show in progress, so every other tool works on it. |
| `show_summary` | Show summary | Reads | Say what is open now: name, steps, unsaved changes, Doctor counts, a short overview. |
| `doctor_check` | Doctor: check | Reads | Run the Workspace Doctor on the show in progress. |
| `doctor_fix` | Doctor: fix | Changes | Fix Doctor findings in the show in progress (one History step). |
| `wizard_repair` | Wizard Repair | Changes | Finish a show made by the QLC+ 5.3 Show Wizard: the effects it lost, buttons for what it left off the console, group grids that follow the stage, palettes that do nothing on some fixtures, a PANIC RESET on every page of its frame. |
| `upgrade_show` | Upgrade to QLC+ 5.3 | Changes | Give a show made with QLC+ 5.0 to 5.2 what QLC+ 5.3 offers, without touching its looks: folders, palettes, an All Fixtures group, positions on the stage, a page per group, locked fixtures. |
| `rig_fixtures` | List fixtures | Reads | List the fixtures of the show in progress (id, name, universe, address). Use it before `reduce_rig`. |
| `reduce_rig` | Reduce the rig | Changes | Shrink the rig to the fixtures you keep; what only the dropped fixtures used goes too. |
| `copy_colours` | Copy colours between fixtures | Changes | Give a fixture the colours another fixture shows, in every scene and sequence step. Its own brightness stays unless asked. |
| `source_functions` | Porter: source functions | Reads | Open another show as the source for porting and list its functions. |
| `port_functions` | Porter: port functions | Changes | Bring functions, with everything they need, from another show into the show in progress. |
| `looks_options` | Looks: options | Reads | See what the Looks builder offers for this show before `build_looks`. |
| `build_looks` | Build looks and chasers | Changes | Build looks (scenes) and chasers with their Virtual Console buttons. |
| `vc_pages` | Virtual Console pages | Reads | List the Virtual Console pages and their frames (ids you need for `edit_vc`). |
| `edit_vc` | Edit the Virtual Console | Changes | One Virtual Console edit (one History step each). Read `guide` with `edit_vc:<op>` for one operation. |
| `setlist` | Setlist to chaser | Changes | Turn a setlist into the cue list chaser: songs are matched to the show's functions by name. |
| `song_builder` | Song Builder: a song as a Show | Changes | Build a song's Show from a table of parts (intro, verse, chorus…) with its music and, if wanted, a click track on a track of its own (both never cut). |
| `stage_monitor` | Tablet on stage page | Changes | Make the Stage Monitor page: a tablet on stage shows the cue that is playing and the next one, live from QLC+, for a player who steps through the setlist with a pedal and cannot see the laptop. |
| `cabling` | Cabling: DMX cables | Changes | Plan the DMX cables of the show with the user's kit: which splitter output feeds which fixtures, in what order, which cable goes where, the adapters and terminators, the pick list and the labels. |
| `compare` | Compare shows | Reads | Compare the show in progress with another .qxw (read only). |
| `dictionary_context` | Dictionary: read functions | Reads | Read what every function is, to write the Dictionary. |
| `dictionary_set` | Dictionary: set descriptions | Changes | Store descriptions (in memory; `dictionary_save` writes the file). |
| `dictionary_load` | Dictionary: load | Changes | Load an existing dictionary .txt (ID|Name|Description) to extend it. |
| `dictionary_save` | Dictionary: save as new file | Changes | Write the Dictionary as a NEW .txt (`<show>_dictionary.txt`, then `_v2` …). |
| `show_history` | History | Reads | List the steps made so far on the show in progress. |
| `undo` | Undo | Changes | Go back to before step n (default: the last step). |
| `redo` | Redo | Changes | Redo what was undone. |
| `save_show` | Save as a new file | Changes | Save the show in progress as a NEW .qxw with its report and recipe. |
| `batch` | Batch: the same steps on many shows | Changes | Do the same steps on many shows in one call and get one short table back. |

### `guide`

Read this guide: the arguments, answers and an example for any tool, or the list of all of them.

| Argument | Meaning |
|---|---|
| `topic` | A tool name (e.g. `edit_vc`), `edit_vc:<op>` for one Virtual Console operation, `workflows` for the usual sequences, or empty for the index. |

Answers: Plain text.

```json
{"topic": "edit_vc:create"}
```

### `list_shows`

Find the .qxw shows in the folders the user shared with Claude, newest first.

| Argument | Meaning |
|---|---|
| `query` | Keep only the paths that contain this text (a venue, a folder, a show name). |
| `limit` | How many to return (default 25, at most 200). |
| `offset` | Skip this many; use `next_offset` from the previous answer. |

Answers: `folders`, `total`, `shows` [{path, name, bytes, modified}], `next_offset` when there are more, `problems` when a folder could not be read.

```json
{"query": "Festival", "limit": 10}
```

### `open_show`

Open a show to work on. Everything after this works on this show in progress.

| Argument | Meaning |
|---|---|
| `path` | Full path of a .qxw inside a shared folder (from `list_shows`). |

Answers: A summary of the show: fixtures, functions, widgets, Doctor counts, the suggested next file name.

```json
{"path": "/Users/me/Shows/Club/Club_v3.qxw"}
```

The file on disk is never changed. The Swiss Knife window does not show this session: the user opens the saved file there afterwards.

### `find_fixtures`

Find the fixture definitions for a new show: QLC+'s own fixture library on this computer and the .qxf files in the shared folders.

| Argument | Meaning |
|---|---|
| `query` | Words of the model; every word must match (spaces and dashes do not count, so `7ch` finds 7-Ch). Example: `par rgbw`, `slim spot`. |
| `manufacturer` | Keep only this manufacturer (or part of its name). |
| `modes` | true: give the type and the modes (with channel counts) of every hit, not only when there are 5 or fewer. |
| `limit` | How many hits (default 20, at most 100). |

Answers: `total`, `fixtures` [{manufacturer, model, library (stock, user or shared), path, type, modes [{name, channels}]}], `more` when there are more. With no query and no manufacturer: the list of manufacturers.

```json
{"query": "par", "manufacturer": "Eurolite"}
```

QLC+'s library is only read, never changed. A definition the user made in QLC+'s Fixture Editor is in the user library and is found too; one that is only a file: put it in a shared folder.

### `new_show`

Create a new show from nothing, in a shared folder that may still be empty or not exist yet. It then becomes the show in progress, so every other tool works on it.

| Argument | Meaning |
|---|---|
| `name` | The show's name; the file is `<name>_v1.qxw`. |
| `fixtures` | One line per kind of fixture: `manufacturer` and `model` exactly as `find_fixtures` gives them (or `qxf`, the path of a .qxf in a shared folder), `mode` (its name or its channel count; default the first mode), `quantity` (default 1), `name` (default the model; several become `PAR 1`, `PAR 2`…), `universe` and `address` (1 to 512: the first fixture of the line starts there and the others follow; leave out to patch it in the first free channels), `at` {x_m from the left, z_m from the back, height_m, spacing_m (default 0.5) between the fixtures of the line}. Without `at` the line is spread across the stage, one row per line from the back. |
| `folder` | Where to create it: a shared folder or a folder inside one (made if missing), or a .qxw path. Default: the shared folder, when only one is shared. |
| `stage_m` | [width, depth] or [width, depth, height] in metres (height default 4). |
| `groups` | Your own fixture groups [{name, fixtures: [fixture names like `PAR 2`, or line names like `PAR` for the whole line]}]. Default: one group per fixture name. |
| `nomenclature` | How functions are named (`plain` default, `prefix`, or a profile of the user). |
| `style` | Look of the Virtual Console (`default`, `compact`, or a saved style). |
| `stage_layout` | A stage layout to start from (riser, members, backline as meshes), e.g. `builtin:full_band`. The preview lists them. |
| `preview` | true: write nothing; show the patch, the groups, what it would make and the choices for nomenclature, style and stage_layout. |

Answers: `created` (the new file), `patch` (one line per fixture: name, model, mode, universe, channels, position), `groups`, `made` (how many scenes, chasers, RGB matrices, functions), `doctor`, `definitions_written` (the .qxf QLC+ does not have, put next to the show), `next_save`.

```json
{"name": "Club night", "folder": "/Users/me/Shows/Club", "stage_m": [8, 5], "fixtures": [{"manufacturer": "Generic", "model": "7-Ch RGB LED PAR", "quantity": 4, "name": "PAR"}, {"manufacturer": "Eurolite", "model": "LED 4C-12 Silent Slim Spot", "quantity": 2, "name": "Spot", "address": 100, "at": {"x_m": 2, "z_m": 1, "height_m": 3, "spacing_m": 4}}], "preview": true}
```

Call it with preview=true first and show the user the patch. It builds what the window's Quick Start builds and the Doctor checks it; a show with Doctor errors is not written. It never writes over a file: a taken name becomes _v2, _v3…, and a different .qxf already in the folder is left alone. Then go on with the other tools and finish with save_show.

### `show_summary`

Say what is open now: name, steps, unsaved changes, Doctor counts, a short overview.

No arguments.

Answers: `open`, `show` (steps, unsaved, doctor, suggested_name) and `overview`.

### `doctor_check`

Run the Workspace Doctor on the show in progress.

No arguments.

Answers: `by_code` counts and up to 30 findings sorted errors first: key, code, severity, location, message, fixable, default (ticked by default).

Pass the `key` of a finding to `doctor_fix`. D021 to D023 are about definitions (a mode or channel count that does not match, a scene channel the fixture lacks); I009 names a definition that is not in QLC+'s stock library, so it has to travel: `save_show` with `with_definitions` writes the zip.

### `doctor_fix`

Fix Doctor findings in the show in progress (one History step).

| Argument | Meaning |
|---|---|
| `keys` | The `key` of each finding to fix. Without keys: every finding the Doctor ticks by default. |
| `options` | Choices for the fixes that have one, by code in lower case, e.g. `{"d003": "rewire", "d015": "rename"}`. Without options the Doctor's default choice is used. |

Answers: What was done, the Doctor counts after, the History step.

```json
{"keys": ["D016|Function 30 'Spare'|Scene not used by any function or VC widget"]}
```

A fix that would leave new errors is refused.

### `wizard_repair`

Finish a show made by the QLC+ 5.3 Show Wizard: the effects it lost, buttons for what it left off the console, group grids that follow the stage, palettes that do nothing on some fixtures, a PANIC RESET on every page of its frame.

| Argument | Meaning |
|---|---|
| `steps` | Leave out to see what each step would do. Otherwise any of: `chasers` (build the Color Rainbow, Split Color and Strobe Chase chasers QLC+ 5.3.0 forgets), `palettes` (values for fixtures a Shutter or Color palette leaves untouched), `panic` (PANIC RESET script and buttons), `buttons` (buttons for wizard functions on no button), `grids` (group grids from the stage), `hide` (hide page-switch fixtures), `lock` (lock fixtures in 2D/3D, QLC+ 5.3) and `captions` (name the gobo picture buttons). The app ticks chasers, palettes, panic, buttons, grids and hide by default. |

Answers: Without steps: `wizard` (true when the show was made by the Show Wizard) and `steps` [{id, count, items}]. With steps: what was done and the Doctor counts after.

```json
{"steps": ["chasers", "palettes", "panic", "buttons", "grids"]}
```

Only adds functions, buttons and flags, and re-lays group grids. The Doctor's I005, I007 and D020 point at what it repairs.

### `upgrade_show`

Give a show made with QLC+ 5.0 to 5.2 what QLC+ 5.3 offers, without touching its looks: folders, palettes, an All Fixtures group, positions on the stage, a page per group, locked fixtures.

| Argument | Meaning |
|---|---|
| `steps` | Leave out to see what each step would do. Otherwise any of: `folders` (a folder for every function with none), `palettes` (Dimmer, the Shutter palettes the rig can take, a Color palette per colour the looks use), `allgroup` (an All Fixtures group when no group holds the whole rig), `grids` (group grids from the stage; changes how matrices run), `positions` (Position3D palettes: centre, audience, each musician model; QLC+ 5.3), `frame` (a Groups page: one page per group with an intensity slider, its looks, its effects and an XY pad for moving heads), `hide` (hide page-switch fixtures), `lock` (lock fixtures in 2D/3D; QLC+ 5.3) and `dimmerpal` (looks whose lit lights share one dimmer level take it from a Dimmer palette, only where the look plays exactly the same; QLC+ 5.3; ask the user first, it is never ticked by default). The app ticks folders, palettes, allgroup, positions and hide by default. |
| `target` | `5.3` (default) or `5.2.2`: with 5.2.2 the 5.3-only steps are skipped. |

Answers: Without steps: `version` (in the file), `wizard`, `steps` [{id, count, items, only53, note}]. With steps: what was done and the Doctor counts after.

```json
{"steps": ["folders", "palettes", "allgroup", "positions", "frame"]}
```

Only adds. Generated scenes still declare every channel; positions are palettes and XY pads, not position-only scenes. On a Show Wizard show use `wizard_repair` instead. The Doctor's I008 lists what QLC+ 5.2.2 would ignore.

### `rig_fixtures`

List the fixtures of the show in progress (id, name, universe, address). Use it before `reduce_rig`.

No arguments.

Answers: A list of fixtures.

### `reduce_rig`

Shrink the rig to the fixtures you keep; what only the dropped fixtures used goes too.

| Argument | Meaning |
|---|---|
| `keep` | Fixture ids to keep. |
| `repatch` | Optional new name, universe or address per kept fixture: `{"6": {"name": "DR: Drums", "address": 1}}`. |
| `preview` | true: say what would be removed and change nothing. |

Answers: The preview, or what was removed and the Doctor counts after.

```json
{"keep": ["6", "7", "8"], "preview": true}
```

### `copy_colours`

Give a fixture the colours another fixture shows, in every scene and sequence step. Its own brightness stays unless asked.

| Argument | Meaning |
|---|---|
| `pairs` | Fixture that changes → fixture it copies (ids from `rig_fixtures`): `{"7": "6", "8": "6"}`. |
| `brightness` | `keep` (default): its dimmer and level stay, only the colour changes; a look where either is dark is left as it is. `source`: it also takes the other fixture's level, so it looks the same. |
| `add` | true: also put it into the looks that set the other fixture but not it; there it plays like the other. |
| `preview` | true: say what would change and change nothing. |

Answers: The preview (`pairs` with scenes, steps, added, same, dark per fixture, `problems`, `lines`, the Doctor), or the step and the Doctor counts after, with `lines`.

```json
{"pairs": {"7": "6"}, "brightness": "keep", "preview": true}
```

Different models are translated by capability (RGB, RGBW, the nearest colour-wheel slot). Both need their .qxf. PANIC RESET, palette looks (QLC+ 5.3) and RGB matrices are left as they are and named in `lines`. Doing it twice changes nothing more.

### `source_functions`

Open another show as the source for porting and list its functions.

| Argument | Meaning |
|---|---|
| `source_path` | The other .qxw, in a shared folder. |
| `query` | Keep the functions whose name contains this. |
| `type` | Keep one type: Scene, Chaser, Collection, EFX, RGBMatrix, Script, Sequence. |

Answers: id, name, type and folder path of each function.

### `port_functions`

Bring functions, with everything they need, from another show into the show in progress.

| Argument | Meaning |
|---|---|
| `source_path` | The other .qxw. |
| `function_ids` | Ids from `source_functions`. |
| `strategy` | How source fixtures map onto yours: `fan_in` (default, many to fewer), `same_id` or `all`. |
| `options` | Extra Porter plan fields: `name_prefix`, `vc` (bring the buttons), `drop_unmapped`, … |
| `preview` | true: validate only. |

Answers: What was ported and the Doctor counts after.

```json
{"source_path": "/Users/me/Shows/Festival.qxw", "function_ids": ["12", "40"], "preview": true}
```

### `looks_options`

See what the Looks builder offers for this show before `build_looks`.

No arguments.

Answers: Fixture groups with `caps` (mix, wheel, gobo, strobe, moves, dimmer, grid), a suggested `role` and `gobo_names`; palettes, patterns (all, alternate, chase, pingpong, buildup, random), note lengths (1/1 to 1/16), positions, `places` on the stage, `efx_kinds`.

### `build_looks`

Build looks (scenes) and chasers with their Virtual Console buttons.

| Argument | Meaning |
|---|---|
| `looks` | [{group, colours, level, position, place}]: group from `looks_options`, colours as names or #RRGGBB, level 0 to 1, place a name from `places` (the moving heads aim there). |
| `levels` | [{group}]: Full, Half and Off in white (or `levels` [{name, level}]). |
| `strobes` | [{group}]: Strobe slow and fast, each fixture in its own strobe range (or `speeds` [{name, speed 0 to 1}]). |
| `gobos` | [{group, colours, gobos}]: one look per gobo and colour; gobos are numbers from `gobo_names` (default all). Can make many buttons. |
| `blinder` | {groups}: one flash button, every light of the groups at full. |
| `chasers` | [{group, pattern, colours, bpm, note, fade, fade_pct, name, place}]. |
| `efx` | [{group, kind}]: kind fly_out, fly_in, circle, eight or sweep. Circle, eight and sweep ride on the aim of the look playing. |
| `matrices` | [{group, pattern}] on a group with a grid, or [{fixtures, pattern}] on pixel bars. |
| `vc` | `pages` (a page per group, like the QLC+ wizard), `one` (one page) or `none`. |
| `folders` | `group`: functions in <folder>/<group>/Looks and /Effects. |
| `palettes` | true: also add QLC+ palettes (Dimmer, Shutter, Color, Position3D). |
| `folder` | Function folder (default `Look Builder`). |
| `vc_page` | Name of the page for the buttons. |
| `nomenclature` | `plain` (default) or a naming profile. |
| `check_only` | true: check and change nothing. |

Answers: What was built and the Doctor counts after.

```json
{"looks": [{"group": "all", "colours": ["amber", "blue"], "level": 1}], "chasers": [{"group": "all", "pattern": "pingpong", "colours": ["red"], "bpm": 120}], "efx": [{"group": "2", "kind": "circle"}], "vc": "pages", "vc_page": "Looks", "folders": "group"}
```

### `vc_pages`

List the Virtual Console pages and their frames (ids you need for `edit_vc`).

No arguments.

Answers: `pages` [{caption, id, frames [{caption, id, depth}]}] and `duplicate_ids`.

### `edit_vc`

One Virtual Console edit (one History step each). Read `guide` with `edit_vc:<op>` for one operation.

| Argument | Meaning |
|---|---|
| `op` | The operation, see below. |
| `…` | The arguments of that operation, at the same level as `op`. |

| Operation | Arguments |
|---|---|
| `create` | parent_id (page or frame id), kind (Button, Frame, SoloFrame, Slider, Label, CueList, Knob, XYPad, SpeedDial, Clock), caption, x, y, w, h (optional), func_id (wire a Button to a function), bg_color (#RRGGBB). |
| `wire` | widget_id, func_id: make a button start a function. |
| `delete` | ids: widgets to remove (with what is inside a frame). |
| `duplicate` | ids, keep_bindings (copy key and MIDI bindings too; default no). |
| `copy` | ids, target_id (page or frame), x, y, keep_bindings. |
| `move` | ids, target_id, x, y. |
| `new_page` | caption: an empty page styled like the first one; answers `page_id`. |
| `copy_page` | page_id, caption, keep_bindings. |
| `rename_page` | page_id, caption. |
| `rename_widget` | widget_id, caption, chaser_too (a CueList's chaser gets the same name, when no other function has it). |
| `move_page` | page_id, index (0 = first). |
| `delete_page` | page_id. |
| `label_panel` | parent_id, lines (texts), columns, title, label_w, label_h: a frame of labels, e.g. a legend. |
| `auto_arrange` | frame_id, profile (naming profile), columns: lay the buttons out in rows by name prefix. |
| `screen` | Fit pages to a screen. profile_id (the list is at the end) or width + height of your own (touch: true to warn about small buttons); orientation (landscape, portrait); mode: fit (one factor, shapes and text keep their proportions; the usual choice), stretch (width and height separately), page (page size only); page_ids (default: all pages). Answers the size, the factor, widgets outside the page and, on a touch screen, the buttons and sliders too small to tap. Add preview: true to see that without changing the show. Screens: macbook (1650x884), hd (1366x768), fullhd (1920x1080), qhd (2560x1440), uhd (3840x2160), touch7_800 (800x480, touch), touch7_1024 (1024x600, touch), pi_touch2 (1280x720, touch), tablet (1280x800, touch), ipad (1024x768, touch), ipad_mini (1133x744, touch), ipad_10_2 (1080x810, touch), ipad_10_9 (1180x820, touch), ipad_12_9 (1366x1024, touch). Without mode, scale true stretches and false sets the page size only (older recipes). |
| `apply_template` | name, caption, bindings: add a saved VC template as a page. A template saved with its keys and MIDI inputs brings them (bindings keep, the default for it) except those the show already uses (Trigger Manager's check): it never makes a clash. Those come back in `bindings` with status clash/repeat/dropped = set them again; `kept` are taken from the template; `universes` says whether the MIDI universe has an input device in this show. bindings drop leaves all out. Add preview: true to see this without changing the show. |
| `setlist_cuelist` | chaser_id, cuelist_id, page_id: show a setlist chaser in a CueList widget. |
| `fix_ids` | (no arguments): give duplicate widget ids new ones. |

Answers: `result` with the new ids (`new_ids`, `page_id`), what was wired, and the Doctor counts.

```json
{"op": "create", "parent_id": "9704", "kind": "Button", "caption": "AD · Rock Loop", "x": 10, "y": 40, "w": 260, "h": 90, "func_id": "104", "bg_color": "#9ED8FF"}
```

Positions are in pixels inside the parent; without x and y the first free spot is used. A SoloFrame lets one button play at a time.

### `setlist`

Turn a setlist into the cue list chaser: songs are matched to the show's functions by name.

| Argument | Meaning |
|---|---|
| `songs` | Song titles in order. A tempo may follow a bar: "Song name | 128BPM". |
| `text` | Or a pasted list (numbering, set breaks and `| 128BPM` are understood). |
| `slot` | Which CueList slot (default the first). |
| `rows` | Override the matches: [{txt_name, qxw_id, in, hold, out, bpm, beats}]. bpm 20 to 400 times the song's chaser steps; beats = beats per step (default 1). |
| `apply` | false: only show the matches. |
| `target_chaser_id` | The chaser to fill (default the slot's own). |

Answers: The matches, then what was built, `left_out` (songs with no function) and, when songs have a tempo, `tempo` {fitted, already_right, left_alone, lines}.

Show the matches to the user before applying. Each cue note names the button that plays the same look. A tempo changes a copy of the song's chaser, never the original; scenes, chasers that follow QLC+'s own tempo and chasers that wait for the pedal are left alone and listed in `left_alone`.

### `song_builder`

Build a song's Show from a table of parts (intro, verse, chorus…) with its music and, if wanted, a click track on a track of its own (both never cut).

| Argument | Meaning |
|---|---|
| `name` | The Show's name (usually the song's). |
| `unit` | seconds, bars or beats: one for the whole song. Bars and beats need `bpm`. |
| `bpm` | Beats per minute; `beats_per_bar` defaults to 4. |
| `music` | {function_id} of a sound function in the show, or {path, length} for a file on this computer (length like "3:45" only when the file's length cannot be read). |
| `parts` | [{name, function_id, length, repeat, fade_in, fade_out, beats, bpm}] in order. function_id is a scene or chaser. Same name = same track. `beats` = beats per step of a chaser. `bpm` (3.13.0) is optional: when set, it becomes the tempo from that part on, until another part sets its own; leave it out to keep the tempo already running (a bridge or an outro at a different speed). |
| `first_beat` | (3.20.0) Where bar 1 starts in the music, e.g. "0:01.250" or "1.25". The first part starts at 0:00 and also covers the time before it; bars, beats and the click count from the first beat. Empty: the music starts on the beat. |
| `click` | (3.20.0) {path} of a click track (or {function_id} of a sound in the show), with an optional `device`: the name of the sound output QLC+ plays it on, as QLC+'s Audio editor lists it (the drummer's interface). Empty device: QLC+'s main output. It goes on a track of its own beside the music. `true` instead makes the click track file (see below). |
| `find_tempo` | (3.20.0) true, with `music`: listen to it and propose `bpm` and `first_beat`, plus `half`, `double` and `sure`. Changes nothing. Needs numpy and soundfile; .m4a cannot be read. |
| `show_id` | Rebuild this Show instead of making a new one. |
| `apply` | false: only show the starts, the free time, each part's tempo and warnings. |
| `click=true` | Make a click track instead of building (needs `bpm` and `parts` with lengths): a new .wav next to the show, at the tempo of each part, from `first_beat` (the lead-in counted back from it) to the end of the parts or the music. Then call again with click {path, device} set to the file it returns; the music stays. |
| `sound` | With click: beep (default), wood (a wood block) or tick (a soft tick). The first beat of each bar is always higher or fuller, and louder. |

Answers: Preview: parts with start_ms, end_ms, bpm and any issue, length_ms, music_ms, free_ms, warnings. Build: the Show's id and name, and what was written. Click: the new file's path, name and length.

length is a number in the unit, `to the end` (last part only; needs the music's length) or `until 1:20` / `until bar 17` (a point counted from the start of the song; a bar or beat target is worked out with each part's own tempo along the way, so it still lands right across a tempo change). Show the preview first. The music is never cut and QLC+ always plays it from its start. A fade makes a copy of the scene. A tempo found by listening is a proposal: say so, and offer half or double if the user hears it wrong. QLC+ plays the click on the main output when its device is missing (Doctor I010).

### `stage_monitor`

Make the Stage Monitor page: a tablet on stage shows the cue that is playing and the next one, live from QLC+, for a player who steps through the setlist with a pedal and cannot see the laptop.

| Argument | Meaning |
|---|---|
| `config` | Settings to change; leave out to read them. `lists` [{id, label, mode, steps}] in page order (the whole list): `mode` is `read` (default) or `control` (Previous and Next with a long press, and the CueList's own Stop with a longer one, only while the list plays); `steps` maps a step index (from 0) to `{hide: true}`, `{label: "…"}` or `{card: {tuning, bpm, starts, note, players: [{who, note}]}}` (the song card). `views` [{id, label, layout, fields, who}] are the role views, opened with `?role=<id>`: `layout` is `commander` (cues and card, with the buttons), `band` (small cue list, large card) or `vocals` (the card alone), `fields` any of `tuning`, `bpm`, `starts`, `players`, `note`, `who` one player's line only; give the whole list, leave it out for commander, band and vocals. Also `title`, `font` (S, M, L, XL), `theme` (`dark`, `light`, `contrast`, `black` for a white song on black, `dim` for a grey song on black), `show_next`, `show_clock`, `show_numbers`, `show_notes` (the CueList step notes), `hold_ms` (Control mode: how long Previous and Next must be held, 0 300 600 1000 1500; 0 = a tap acts; Stop needs at least 1200 and twice this), `ws_port` (QLC+, 9999), `http_port` (the page, 8080). |
| `export` | true writes `index.html`, `serve_stage.py` and the Start Stage Monitor launchers. |
| `folder` | Where to export, inside a shared folder. Default: `stage_monitor` next to the show. |
| `replace` | true replaces a page from an earlier export in that folder. Without it the export stops and names the files: ask the user first. |
| `lang` | Language of the words on the page: en, it, fr, de, es, pt, ja or zh. |
| `open_app` | true opens the exported folder in QLC+ Stage Monitor, the companion app: it serves the page to the tablet, says whether QLC+ is ready, shows the QR code and prints the setlist. With `export` it opens the folder just written. |

Answers: `cuelists` [{id, caption, where, chaser, steps, inputs}], `config`, `missing` (configured lists gone from the show), `not_on_page`, `settings_file`, after an export `exported` and `next`, and with `open_app` an `app` block (`opened`, or `installed: false` with the `download` page).

```json
{"config": {"theme": "black", "lists": [{"id": "4001", "label": "Set 1", "mode": "read", "steps": {"0": {"label": "Walk-in"}}}]}, "export": true}
```

The show is never changed. Settings go to <show>.stage.json next to the show. An export replaces a page and server the Stage Monitor wrote only with replace=true, after asking the user; files it did not write are never replaced. The tablet needs QLC+ started with `-w`; at the gig, open the exported folder in QLC+ Stage Monitor (`open_app`), or double-click Start Stage Monitor in it (or ▶ Serve in the Swiss Knife window). QLC+ Stage Monitor is a separate download from the same release page.

### `cabling`

Plan the DMX cables of the show with the user's kit: which splitter output feeds which fixtures, in what order, which cable goes where, the adapters and terminators, the pick list and the labels.

| Argument | Meaning |
|---|---|
| `action` | `kit`, `fixture`, `plan` or `check`. |
| `kit` | kit: `{items: [...]}` to keep as the user's kit (leave out to read it and the presets). |
| `manufacturer` | fixture: the maker. |
| `model` | fixture: the model. |
| `connectors` | fixture: DMX connectors, e.g. `["xlr3"]` or `["xlr3", "xlr5"]`. |
| `thru` | fixture: false when it has no DMX thru. |
| `termination` | fixture: `none`, `switch`, `auto` (terminates itself) or `unknown`. |
| `power_w` | fixture: power draw in watts. |
| `sources` | fixture: where each value comes from: `{"connectors": "photo", "power_w": "manual"}` (manual, photo, qxf, guess). |
| `count` | fixture: how many the user owns. |
| `confirmed` | fixture: true only after the user said the proposal is right. |
| `controller` | plan: `{mode: stand | foh | auto, side: stage-left | stage-right | back | front, distance_m, route: wall | taped | overhead | unknown, computer: laptop | pi | other}` (auto: the planner chooses where the computer stands; a pi or other computer needs an outlet). |
| `stage_m` | plan: `[width, depth]` in metres, tonight's stage when it is not the show's (the show is not changed). |
| `owners` | plan: `{fixture id: mine | borrowed | venue}` for fixtures not in the kit (a venue's house rig). |
| `choose` | plan: the key of the alternative to keep (A, B, C). |
| `export` | check: files to write: plot_pdf, plot_svg, pick_pdf, pick_csv, pick_txt, labels_pdf, labels_txt, loadin_txt. |
| `folder` | check: where to write them (a shared folder; default next to the show). |

Answers: kit: the kit and presets. fixture: the proposal, or what was added. plan: the alternatives (cable, longest hop, crossings, adapters, missing, chains) and `kept` after choose. check: totals, issues (C codes), load-in order, pick list, numbered cables, `written`.

```json
{"action": "fixture", "manufacturer": "Eurolite", "model": "LED PAR-64 RGB", "connectors": ["xlr3"], "termination": "none", "power_w": 18, "sources": {"connectors": "photo", "power_w": "manual"}}
```

The show is never changed: the plan is kept in <show>.cabling.json next to it, the kit in Swiss Knife's settings. For a fixture, read the back-panel photo or the manual; mark every value you could not see as `guess`; show the proposal and wait for the user's OK before confirmed=true. The QLC+ definition stays the reference for channels and modes.

### `compare`

Compare the show in progress with another .qxw (read only).

| Argument | Meaning |
|---|---|
| `path` | The other .qxw. |

Answers: A plain-text report of the differences (cut at 9000 characters).

### `dictionary_context`

Read what every function is, to write the Dictionary.

| Argument | Meaning |
|---|---|
| `only_missing` | Only the functions without a description. |
| `skip_steps` | Hide helper steps (steps of a chaser or collection with no button). |
| `type` | One function type. |
| `query` | Name contains. |
| `frame` | VC frame name contains. |
| `limit` | Page size (default 60); pages also stop before a reply would be cut. |
| `offset` | Use `next_offset`. |

Answers: For each function: id, name, type, description, vc_button, vc_frames, facts (steps, colours read from the fixture definitions, what a script starts), used_by.

Write one short plain sentence per function, only from the facts and names. Show the user a table before storing unless they asked you to just do it.

### `dictionary_set`

Store descriptions (in memory; `dictionary_save` writes the file).

| Argument | Meaning |
|---|---|
| `entries` | [{id, description}]. |
| `overwrite` | Replace descriptions that exist (default: keep them). |
| `auto_steps` | Describe the helper steps: "Step 3 of Rock Loop. Red on …". |
| `draft_missing` | Give every function still without a description the app's own first draft. |

Answers: `set`, `kept_existing`, `unknown_ids`, how many were drafted.

```json
{"entries": [{"id": "104", "description": "Three-step rock chase for driving songs."}], "auto_steps": true, "draft_missing": true}
```

### `dictionary_load`

Load an existing dictionary .txt (ID|Name|Description) to extend it.

| Argument | Meaning |
|---|---|
| `path` | The .txt, in a shared folder. |

Answers: How many descriptions were loaded.

### `dictionary_save`

Write the Dictionary as a NEW .txt (`<show>_dictionary.txt`, then `_v2` …).

| Argument | Meaning |
|---|---|
| `where` | A folder or a .txt path (default: next to the opened show). |

Answers: `saved`: the path written.

### `show_history`

List the steps made so far on the show in progress.

No arguments.

Answers: Each step: tool, title, Doctor counts after it.

### `undo`

Go back to before step n (default: the last step).

| Argument | Meaning |
|---|---|
| `n` | The step number from `show_history`. |

Answers: The show status after.

### `redo`

Redo what was undone.

No arguments.

Answers: The show status after.

### `save_show`

Save the show in progress as a NEW .qxw with its report and recipe.

| Argument | Meaning |
|---|---|
| `where` | A folder or a .qxw path (default: next to the opened show). |
| `with_definitions` | true: also write `<show>_to_go.zip` for another computer: the show, the fixture definitions QLC+ does not ship with (saved as QLC+ looks for them), the side files, a short text. |

Answers: `saved`, `report`, `recipe`, the Doctor counts; with `with_definitions` also `zip`, `definitions_in_zip`, `definitions_not_found`.

Never overwrites: a taken name becomes _v2, _v3. Setlist cue notes are brought up to date first.

### `batch`

Do the same steps on many shows in one call and get one short table back.

| Argument | Meaning |
|---|---|
| `shows` | A list of .qxw paths in the shared folders. |
| `query` | Instead of `shows`: the shows of list_shows whose path contains this text. |
| `steps` | A list of {tool, args}, run in order on each show after it is opened. A step can be: show_summary, doctor_check, doctor_fix, wizard_repair, upgrade_show, rig_fixtures, reduce_rig, copy_colours, source_functions, port_functions, looks_options, build_looks, vc_pages, edit_vc, setlist, song_builder. |
| `save` | true: save each show that changed as a NEW file with its report and recipe. false (default): nothing is written. |
| `where` | A shared folder for the new files (default: next to each show). |

Answers: `shows`, `ok`, `failed`, `saved` and one row per show: its steps with a short answer (doctor_check gives `total` and `by_code`), `changed`, the Doctor counts, `saved` and `recipe`, or `error`.

```json
{"query": "Venues/", "steps": [{"tool": "upgrade_show", "args": {"steps": ["crossuniverse"]}}, {"tool": "doctor_fix"}, {"tool": "doctor_check"}], "save": false}
```

Shows run in path order, at most 50. A failing step stops that show only and nothing is saved for it. IDs differ from show to show: use steps without IDs (doctor_fix with no keys, upgrade_show steps) unless the shows share them. The last show stays open. Run with save=false first.
