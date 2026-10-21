# Show Profiles: do it again, on another show

> **In one minute.** A Show Profile keeps the changes you made to one show and does them again on another show. Example: you adapted the festival show for the pub: you kept six PARs, fixed the Doctor's findings, made a group, built looks and filled the setlist. Next month it is another venue, and one click does the same changes there.

Say you adapted a show. You kept six PARs, let the Doctor fix it, made a group, built looks, added a page and filled the setlist. Next month it is another venue with another rig, or a friend wants the same for their show. A **profile** keeps those changes and does them again on **any** show.

## Before you start

- A show open to apply the profile to. For a brand new rig, make it with Quick Start first.
- A profile is made from the History: open it and look for *Do it again*.

## In the app

Open the **History** (in the header, or *All ›* under *Changes*) and go to the box titled `↻ Do it again — on this show or another`.

| Button | What it does |
|---|---|
| **Save the recipe…** | saves the [[Recipe]] so far, without saving the show |
| **★ Save as a profile…** | keeps the changes you made to this show under a name and a description, in `~/.qlc_swiss_knife/profiles/` |
| **▶ Apply** | applies the profile picked in the list to the show you have open |
| **From a file…** | loads a `.profile.json` (or a `.recipe.json`) from anywhere |
| **Open folder** | opens the folder where the profiles are kept |

Applying a profile adds its steps to the **History** like any other tool. You can look at them, **↶ undo** any of them, keep working, and **Save as new file…** when you are happy. Under the buttons, the result lists:

- the steps **left out**, and why (*not in this show: Scene 'Song 22'*);
- the steps that **failed**, with the tool's own message;
- what was **matched by place** instead of by name (*'Silhouette (Drums)' → 'FL: Drums' (same address 1.8)*).

If the profile uses files (a setlist `.txt`, another show for the Function Porter, a mesh), it asks for them. It also looks for them by name next to the profile.

To change a profile's steps, pick it in the History box and press **✎ Edit steps**. You can drop a step, move it up or down, rename it, and then save. The reasons for left-out steps stay visible while you edit.

## How a step finds what it changes

Each step was recorded with **what** it changed, and not only with its ID in the show it was made on:

| Thing | Found on the other show by |
|---|---|
| Function | type and name (the 2nd of two with the same name is the 2nd) |
| Fixture | name, otherwise the fixture at the **same address** (the result says so) |
| Fixture group, mesh | name |
| VC widget, page, CueList | its place: page › frame › caption, otherwise the only widget of that type and caption |
| Key / MIDI binding | its widget |
| Workspace Doctor fixes | *the same kinds of fixes* (D005, D017…) on this show |

**Nothing is guessed silently.** A step that names something the show doesn't have is left out whole and never cut down. A Rig Reducer *keep* list that is missing one fixture would otherwise remove it.

## Start a show from nothing

A profile can carry the **rig** too. In [[Quick Start]], once the rig is set up, **★ Save the rig as a profile** keeps the fixtures (with their fixture files), groups, options and stage. On the Start screen, **Start a show from a profile** rebuilds that rig as a new show and then applies the profile's steps. On the command line, `python -m core.profile rig` saves the rig, and `build` without `--show` builds the show.

## From the command line

Run this from the Swiss Knife folder, with its virtual environment, as you do for `python app.py`:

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

`Venue.qxw` is never changed. The result is `Venue_v2.qxw` (the next free version), with its report and recipe.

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

A profile holds **no paths of your computer**. The files it uses are named parameters, and the VC page templates it uses travel inside it (they are added to the VC Editor's templates when you apply it). Send the `.profile.json` together with the files it needs.

You can also share profiles through the Library (menu 3, Create). It packs profiles with your VC templates, palettes and look presets into one `*.qsklib.json` file, and lets you install what others sent you. Nothing is installed before you have seen every item and chosen *skip*, *replace* or *keep both*. A profile that names a folder of your computer is flagged. See [[Community Library]].

## Limits

- A profile applies to a show that is **open**. For a new rig, make it with [[Quick Start]] first and then apply the profile, or start the show from a rig profile as described above.
- Channels *inside* a fixture (for example a Porter pan/tilt mapping) are not translated between different fixture types.
- An **undo** recorded after a step that was left out may undo another step. The result marks it.

See also: [[Recipe]] · [[Show in Progress]].

## If it does not work

- **A step was left out.** Each step finds what it changes by name, type and place. When it cannot find it in the new show, it says so and moves on. The result lists what it left out.
- **An undo changed the wrong thing.** An undo recorded after a step that was left out may undo another step. The result marks it, so read it before you save.
- **Pan and tilt were not translated.** Channels inside a fixture are not translated between different fixture types by a profile. Use the Function Porter for that.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: Show Profile, recipe, History, fixture group.
