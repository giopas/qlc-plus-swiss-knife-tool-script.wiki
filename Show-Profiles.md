# ↻ Show Profiles — do it again, on another show

*New in 2.1.* You adapted a show — kept six PARs, let the Doctor fix it, made a group, built looks, added a page, filled the setlist. Next month it's another venue, another rig, or a friend wants the same for their show. A **profile** keeps those changes and does them again on **any** show.

## In the app

Open the **History** (🕘 in the header, or *All ›* under *Changes*) › **↻ Do it again — on this show or another**.

| Button | What it does |
|---|---|
| **📋 Save the recipe…** | the [[Recipe]] so far, without saving the show |
| **★ Save as a profile…** | the changes you made to this show, with a name and a description, kept in `~/.qlc_swiss_knife/profiles/` |
| **▶ Apply** | the profile picked in the list, on the show you have open |
| **From a file…** | a `.profile.json` (or a `.recipe.json`) from anywhere |

Applying a profile adds its steps to the **History** like any tool: look at them, **↶ undo** any of them, keep working, **💾 Save as new file…**. Under the buttons, the result lists:

- the steps **left out**, and why (*not in this show: Scene 'Song 22'*);
- the steps that **failed** (the tool's own message);
- what was **matched by place** instead of by name (*'Silhouette (Drums)' → 'FL: Drums' (same address 1.8)*).

If the profile uses files (a setlist `.txt`, another show for the Function Porter, a mesh), it asks for them — or finds them by name next to the profile.

## How a step finds what it changes

Each step was recorded with **what** it changed, not only its ID in the show it was made on:

| Thing | Found on the other show by |
|---|---|
| Function | type and name (the 2nd of two with the same name is the 2nd) |
| Fixture | name — else the fixture at the **same address** (and the result says so) |
| Fixture group, mesh | name |
| VC widget, page, CueList | its place: page › frame › caption — else the only widget of that type and caption |
| Key / MIDI binding | its widget |
| Workspace Doctor fixes | *the same kinds of fixes* (D005, D017…) on this show |

**Nothing is guessed silently.** A step that names something the show doesn't have is left out, never cut down: a Rig Reducer *keep* list missing one fixture would otherwise remove it.

## From the command line

From the Swiss Knife folder (with its virtual environment, as for `python app.py`):

```bash
python -m core.profile build "Pub night" --show Venue.qxw
```

```
    1  applied  Rig Reducer — apply — matched by place: 'Silhouette (Drums)' → 'FL: Drums' (same address 1.8); …
    2  applied  Workspace Doctor — fixes — the same kinds of fixes (D002, D005, D017): 161 in this show
    3  applied  Stage & Meshes — group_new 'Band Pair'
    4  applied  Look Builder — apply
    5  applied  VC Editor — new_page 'Extra'
Pub night on Venue.qxw: 5 applied, 0 left out, 0 failed.
Saved: Venue_v2.qxw — Doctor 0 errors, 176 warnings
```

`Venue.qxw` is never changed; the result is `Venue_v2.qxw` (the next free version), with its report and recipe.

| | |
|---|---|
| `build <profile> --show S.qxw` | apply and save; the profile is a file, or a name from the profiles folder |
| `--out X.qxw` | where to save |
| `--param Setlist.txt=~/tonight.txt` | a file the profile needs (repeat for more) |
| `--inputs folder` | where to look for the files it needs |
| `--dry-run` | apply and report, save nothing |
| `show <profile>` | its steps and what it needs |
| `list` | the profiles in the profiles folder |
| `make <recipe> --name "…"` | a profile from a recipe file (`--source` for recipes from 2.0) |

Exit codes: `0` done, `1` it could not run (the message says why), `3` done but a step failed.

## Sharing a profile

A profile holds **no paths of your computer**: the files it uses are named parameters, and the VC page templates it uses travel inside it (they are added to the VC Editor's templates when you apply it). Send the `.profile.json`, plus the files it needs.

## Limits

- A profile applies to a show that is **open**: for a new rig, make it with [[Quick Start]] first, then apply the profile.
- Channels *inside* a fixture (e.g. a Porter pan/tilt mapping) are not translated between different fixture types.
- An **undo** recorded after a step that was left out may undo another step: the result marks it.
- To change a profile's steps, edit the JSON (each step has a `title`); a step editor is a next step.

See also: [[Recipe]] · [[Show in Progress]].


## Start a show from nothing *(new in 2.3)*

A profile can carry the **rig** too. In [[Quick Start]], after the rig is set up, **★ Save the rig as a profile** keeps the fixtures (with their fixture files), groups, options and stage. On **Start**, **Start a show from a profile** rebuilds that rig as a new show, then applies the profile's steps. Command line: `python -m core.profile rig` saves the rig; `build` without `--show` builds the show.

## Edit the steps *(new in 2.3)*

Pick a profile in the History box and press **✎ Edit steps**: drop a step, move it up or down, rename it, then save. The left-out reasons stay visible.
