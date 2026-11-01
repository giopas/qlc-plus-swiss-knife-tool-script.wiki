# Recipe: replay a show's changes

> **In one minute.** A recipe is the list of everything you did to a show, saved next to the file. Swiss Knife can replay it later to get exactly the same file again. Example: you rebuilt the pub show by hand in 12 minutes. A month later you replay the recipe on the same festival file and get the same pub show, byte for byte.

When you **Save as new file…**, Swiss Knife writes three files side by side:

| File | What it is |
|---|---|
| `Show_v2.qxw` | the show |
| `Show_v2_report.txt` | what every step changed, written for you to read |
| `Show_v2.recipe.json` | the same steps written **for the computer**: every change made since you opened the show, in order |

The recipe makes a show **repeatable**. The command line replays it on the file you opened and checks that the result is the same file, byte for byte.

## Before you start

- The recipe is written when you click **Save as new file…**, together with the show and one report.
- You do not have to do anything. If you never use it, it is just a small file.

## Replay

Run this from the Swiss Knife folder, with its virtual environment, as you do for `python app.py`:

```bash
python -m core.recipe replay Show_v2.recipe.json
```

```
RESULT: IDENTICAL — 19 call(s) replayed, same .qxw (sha256 1ca089563936…).
```

| Option | |
|---|---|
| `--out New.qxw` | keep the replayed show (and its report) |
| `--source Show.qxw` | the file to start from, if it moved |
| `--inputs folder` | where the other files are (a show the Porter took looks from, a setlist `.txt`…) |
| `-v` | list every call while replaying |

`python -m core.recipe show Show_v2.recipe.json` lists the steps without replaying them.

## On another show

`--onto` replays the same changes on **another** show. Each step finds what it changes by what it is (name, type, place) and never by its ID. [[Show Profiles]] explains how.

```bash
python -m core.recipe replay Show_v2.recipe.json --onto Venue.qxw --out Venue_v2.qxw
```

Steps that name something the other show doesn't have are left out and listed. A recipe saved by Swiss Knife 2.0 is replayed first on its own show, so the tool can learn what its IDs are. That show must be found, as for a normal replay.

**Exit codes**: `0` identical (or nothing to compare with), `1` the replay failed (the message says which call and why), `3` replayed but the file differs, `2` the recipe can't be read.

## What is recorded

The recipe records every action that changes the show, as the tool sent it: *✓ Apply* in each tool, each Stage & Meshes and VC Editor edit, the Setlist Manager steps, key/MIDI edits, **↶ Undo** and **↷ Redo**. Anything that only reads, previews or exports (Compare, paperwork, *Export a copy…*) is not recorded.

Opening another show starts a new recipe. Saving again later writes a recipe with everything done since the show was opened. **History › ↻ Do it again › Save the recipe…** saves it at any time, without saving the show.

When Claude changes a show through the connection described in [[Connect Claude to Swiss Knife]], saving writes the recipe too, next to the new show and its report.

## Moving it to another computer

Put the recipe, the opened show and the other files it lists in one folder and replay there. Files that are not at their recorded place are looked up **by name next to the recipe** (or in `--inputs`). The opened show is checked by its SHA-256, and the replay warns if it is not the same file.

A recipe recorded with another version of Swiss Knife still replays, with a warning, because a newer tool may give a slightly different result.

> ℹ️ The recipe contains the **full paths** of the files you used (your folders and user name). Keep that in mind before you share one.

## Limits

- A save through a plain browser download (no folder known) writes no report and no recipe. Use the native window or the *Save* dialog.
- To do the same steps on other shows and share them, make a [[Show Profiles|profile]]. A profile holds no paths of your computer and takes files as parameters.

See also: [[Show in Progress]].

## If it does not work

- **There is no recipe next to my file.** A save through a plain browser download, with no folder known, writes no report and no recipe. Use the native window or the *Save* dialog.
- **I want the same steps on another show.** Make a Show Profile. A profile holds no paths from your computer and takes files as parameters.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: recipe, Show Profile, History.
