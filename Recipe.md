# 🧾 Recipe — replay a show's changes

*New in 2.0.* When you **💾 Save as new file…**, Swiss Knife writes three files side by side:

| File | What it is |
|---|---|
| `Show_v2.qxw` | the show |
| `Show_v2_report.txt` | what every step changed, for you to read |
| `Show_v2.recipe.json` | the same steps **for the computer**: every change made since you opened the show, in order |

The recipe makes a show **repeatable**: the command line replays it on the file you opened and checks that the result is the same file, byte for byte.

## Replay

From the Swiss Knife folder (with its virtual environment, as for `python app.py`):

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

`python -m core.recipe show Show_v2.recipe.json` lists the steps without replaying.

## On another show

*New in 2.1.* `--onto` replays the same changes on **another** show: every step finds what it changes by what it is (name, type, place), not by its ID — see [[Show Profiles]] for how.

```bash
python -m core.recipe replay Show_v2.recipe.json --onto Venue.qxw --out Venue_v2.qxw
```

Steps naming something the other show doesn't have are left out, and listed. A recipe saved by Swiss Knife 2.0 is first replayed on its own show to learn what its IDs are (that show must be found, as for a normal replay).

**Exit codes**: `0` identical (or nothing to compare with), `1` the replay failed (the message says which call and why), `3` replayed but the file differs, `2` the recipe can't be read.

## What is recorded

Every action that changes the show, as the tool sent it: *✓ Apply* in each tool, each Stage & Meshes and VC Editor edit, the Setlist steps, key/MIDI edits, **↶ Undo** and **↷ Redo**. Nothing that only reads, previews or exports (Compare, paperwork, *Export a copy…*) is recorded.

Opening another show starts a new recipe. Saving again later writes a recipe with everything since the show was opened. **History › ↻ Do it again › 📋 Save the recipe…** saves it at any time, without saving the show (*New in 2.1*).

## Moving it to another computer

Put the recipe, the opened show and the other files it lists in one folder and replay there: files that are not at their recorded place are looked up **by name next to the recipe** (or in `--inputs`). The opened show is checked by its SHA-256: if it is not the same file, the replay warns.

A recipe recorded with another version of Swiss Knife still replays, with a warning: a newer tool may now give a slightly different result.

> ℹ️ The recipe contains the **full paths** of the files you used (your folders and user name) — keep that in mind before sharing one.

## Limits

- A save through a plain browser download (no folder known) writes no report and no recipe — use the native window or the *Save* dialog.
- To do the steps on other shows, and share them, make a [[Show Profiles|profile]]: no paths of your computer, files as parameters.

See also: [[Show in Progress]].
