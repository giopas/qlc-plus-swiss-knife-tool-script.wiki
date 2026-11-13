# Workspace Doctor

> **In one minute.** The Workspace Doctor reads your show for mistakes and says which ones matter. It never changes your file. It can fix most of them, as a step you can undo. Example: before a gig the Doctor pill in the top bar is amber. You open the Doctor, read that some scenes leave channels unset, apply the recommended fix, and the pill turns green.

A health check for QLC+ workspaces (`.qxw`). It never changes your file. Fixes go into the [[Show in Progress]], which you then save as a new file.

## Before you start

- A show open in Swiss Knife, or a file for the command line (`python -m core.doctor Show.qxw`).
- The Doctor only reads. Fixes go into the show in progress, and you save them as a new file.

## The Workspace Doctor tab

1. Open your show (Open…) and go to **Workspace Doctor** (side menu → 5 · Check & fix, or click the Doctor pill in the header). It checks the show in progress at once, and **Check** runs it again. The pill is red, amber or green.
2. Findings are grouped by check (errors red, warnings orange; tick **Show info** for the info ones). Each group says what its fix does, or says *no automatic fix*.
3. Tick what to fix, per finding or per group. **✓ Recommended** ticks every fix that doesn't delete functions (this is the default). **✓ All** also ticks the removals of empty, unnamed-unused and unused functions (D004, D015, D016). Next to the button, a footer line says what Apply will do, for example *D005 × 801 · D017 × 1*.
4. **✓ Fix selected in the show** turns the fixes into a step of the [[Show in Progress]], and the Doctor in the header follows. *Export a fixed copy…* saves only a copy instead. You choose where to save (default `<name>_v<N+1>.qxw`), and the **fix report** `<name>_v<N+1>_fix_report.txt` goes next to it, listing every change, what could not be fixed and what is still open. The open workspace stays unchanged, so open the new file to continue.

**Where it runs**
- **Before every export** of [[Quick Start]] and [[Function Porter]]. Errors stop the export (nothing is written), and warnings are listed in the result and the port report. The Porter only blocks on errors the target didn't already have.
- In the [[Show Book]] as the optional *Doctor summary* section.
- From the command line, on any file:

```bash
python -m core.doctor Show_v41.qxw                 # text report, exit code 1 if there are errors
python -m core.doctor Show_v41.qxw --all           # every finding, not only the first 10 per code
python -m core.doctor Show_v41.qxw --qxf ~/fixtures
python -m core.doctor Show_v41.qxw --json          # machine-readable
python -m core.doctor Show_v41.qxw --allow-fx 401,602 --min-severity warning
python -m core.doctor Show_v41.qxw --fix           # recommended fixes → Show_v42.qxw + fix report
python -m core.doctor Show_v41.qxw --fix --remove  # … plus removals (D004, D015, D016)
```

Fixture definitions (`.qxf`) next to the workspace are always loaded; add more with `--qxf`. Without a definition the channel-aware check D006 is skipped for that fixture (info I003).

## Checks

| ID | Severity | Check |
|---|---|---|
| D001 | error | File is not a valid QLC+ workspace: no XML declaration, no `<!DOCTYPE Workspace>`, not well-formed, wrong root |
| D002 | error | Duplicate fixture / fixture-group / function / VC-widget ID (widgets across all pages) |
| D003 | error | Dangling reference: step/bound scene/show/script → missing function; scene → missing fixture; RGB Matrix → missing group; button/slider → missing function; CueList with no chaser or a non-chaser |
| D004 | warning | Empty scene, degenerate chaser (0 or 1 steps), empty collection |
| D005 | warning | Scene sets some but not all channels of a fixture (LTP bleed). Layer scenes are not reported (see I004). |
| D006 | warning | Strobe (Shutter) or internal-program (Effect) channel at a non-neutral value in a scene that is not intentional FX |
| D007 | warning | Same scene on a VC button and in a chaser step (latch conflict) |
| D008 | warning | No PANIC RESET function, or it is not on a VC button (a VC button with the action *Stop All* or *Blackout* counts as a panic button) |
| D009 | warning | DMX address overlap. A fixture that runs on into the next universe is checked there too, with its channels placed as QLC+ 5.3.1 places them. |
| D010 | info | The only page with a CueList (the setlist) is not page 1 (QLC+ opens on page 1) |
| D011 | warning | Widget sticks out of its page or frame by more than 8 px (partly hidden) |
| D012 | warning | VC input bindings on a universe whose input device is not patched (saved as None). The finding names the widgets; it is fine when the controller is only plugged in at the venue. |
| D013 | warning | Chaser steps that last 0 ms (Common duration 0 and no fade-in, or per-step hold and fade-in 0) |
| D014 | warning | CueList runs a chaser with no steps |
| D015 | info | Unnamed function (`[NNN] Scene - Unassigned`) |
| D016 | warning | Function not used by any function or VC widget (a script that only *stops* it doesn't count). The original of a setlist copy counts as used. |
| D017 | warning | PANIC RESET is a plain Scene: a scene at 0 can't darken looks that are still running (dimmer/colour are HTP) |
| D018 | warning | A song in the setlist lights nothing (an empty scene, or a chaser / collection with no steps): the stage goes dark on that cue. Not fixed automatically: give the song a look in the Look Builder or the Setlist Manager |
| D019 | error | A scene or XY pad uses a palette or fixture group that does not exist |
| D020 | warning | A palette sets nothing on the fixtures of its scene: QLC+ finds no channel or capability it can use. The finding says when [[Wizard Repair]] can add the values these fixtures need. Needs the fixture definitions. |
| D021 | warning | The fixture's mode is not in its definition. QLC+ opens it as a generic dimmer with the channel count stored in the show, so sliders, channel names and colours are wrong. Needs the fixture definitions. |
| D022 | warning | The show stores a channel count that differs from the definition's mode. QLC+ uses the definition's, so addresses and scenes may not match. |
| D023 | warning | A scene sets a channel the fixture does not have. QLC+ ignores those values. |
| D024 | warning | A sound or video file a show plays is not on this computer (or the function has no file). The show plays in silence. Relative paths are looked up next to the show. |
| D025 | warning | A cue lasts less time than the Show it plays, so QLC+ moves on and cuts the Show off. Set the cue to wait for the pedal. A finding about a Show (D004, D025) has a **Picture** button that draws the Show as bars. |
| D026 | warning | A fixture runs past channel 512 of its universe and is not set to continue in the next one. QLC+ moves it to address 1 when it opens the show, where it may overlap other fixtures. Give it a lower address, or set it to cross universes in QLC+. |
| D027 | warning | A fixture crosses universes with the setting saved by QLC+ 5.3.0 or older. QLC+ 5.3.1 reads it as *whole heads only* and puts some channels on other addresses. Reported only when the addresses really change. |
| I001 | info | Button with no function (label use); StopAll/Blackout buttons are excluded |
| I002 | info | VC pages in order |
| I003 | info | No fixture definition loaded, so channel checks are skipped (QLC+'s built-in *Generic* dimmer needs none) |
| I004 | info | Layer scenes: scenes that set one family of channels on purpose (colour, gobo, shutter, position, intensity or lamp) to be combined with others, such as the buttons of the QLC+ 5.3 Show Wizard. Never filled in by D005. |
| I005 | info | Show Wizard functions on no button, folder by folder. They are not unused functions (D016), so removing unused functions leaves them alone. |
| I006 | info | Page-switch fixtures of a Show Wizard frame: 1-channel dimmers on the Loopback universe. They are not lights. |
| I007 | info | A Show Wizard effect that QLC+ 5.3.0 never created (its step scenes exist, the chaser does not) |
| I009 | info | The definition of a fixture is not in QLC+'s stock library (it comes from your user folder or from the show's folder), so it has to travel with the show. Silent on a computer with no QLC+ library, where nothing can be said. See *Taking the show to another computer* below. |
| I010 | info | A sound plays on an output of its own, for example a click for the drummer's in-ears (set in QLC+'s Audio editor or by the [[Song Builder]]). If that device is not connected when the show runs, QLC+ plays the sound on the main output instead, without a warning. Check it at the venue. |
| I008 | info | What the show holds that QLC+ 5.2.2 ignores: Position3D palettes and the scenes that use them, locked fixtures, XY pads in floor mode or with only a fixture group, speed dials that set the BPM, EFX with dimmer control. The rest of the show works in 5.2.2. See [[Upgrade Older Shows]]. |

**Intentional FX (D006).** A scene is FX when its own name or the name of any function that contains it (transitively) matches *strob, flash, `*`, punk, macro, program, audio, sound, reactive, fx*, or when its ID (or a container's) is allow-listed. A value is neutral when it falls in a capability labelled *No function / No flash / Open / Off / DMX mode* or with preset `ShutterOpen`, or labelled *default*; without capabilities only 0 is neutral.

Findings are deterministic: checks run in ID order, items in document order.


## Fixes

| ID | Fix | Ticked by default |
|---|---|---|
| D002 | Duplicate function IDs: later copies get `max + 1` (references keep pointing at the first). Duplicate VC widget IDs: renumbered. Duplicate fixture/group IDs: not fixed. | yes |
| D003 | Remove the broken reference: chaser/collection steps, show items, script commands → missing function; scene values, EFX entries, slider channels for missing fixtures; a button → missing function becomes caption-only. Not fixed: CueList without chaser, RGB matrix → missing group, missing bound scene. | yes |
| D004 | Remove empty scenes/collections with every step, script command and button that used them. Degenerate chasers: see *Fixes with a choice* below. | no (removes) |
| D005 | Add the missing channels at the fixture's neutral value (0 without a definition). | yes |
| D006 | Set the strobe/program channel to its neutral value. | yes |
| D007 | Give the chaser its own copy of the scene (`<name> (chaser)`); the button keeps the original. | yes |
| D008 | No PANIC RESET: create *Reset: neutral state* (every fixture neutral, intensity 0) + a *PANIC RESET* script (stop every function, start the reset scene, stop itself) + a button on page 1. Not on a button: add the button. | yes |
| D010 | Move the setlist page to page 1. | no (info) |
| D011 | Move the widget back inside its page/frame (not when it is larger than it). | yes |
| D015 | Remove the unnamed function if nothing uses it. | no (removes) |
| D016 | Remove the unused function. | no (removes) |
| D017 | Wrap the scene in a *PANIC RESET* script with the scene's name: stop every function, start the scene (renamed `… (state)`), stop itself; the scene's buttons now run the script. | yes |
| D019 | Remove the reference to the missing palette or group (the scene keeps its own values). | yes |
| D026 | Let the fixture continue in the next universe (*Fill*), so it keeps its address instead of QLC+ moving it to address 1. It changes what sits in the next universe, so check D009 afterwards. | no |
| D027 | Write *Fill*: the channels run straight on, as in QLC+ 5.3.0. Every QLC+ 5 reads it, so the fixture keeps its addresses in every version. | yes |

Fixes run in code order, items in document order; new IDs are `max + 1`, so the same input and selection give the same file. The report lists every change, what was selected but could not be fixed, and what is still open after the fix. Removals can make other functions unused: run the Doctor again on the result.


## Fixes with a choice

Some fixes can be done more than one way. Open the group (D003, D004, D013, D015) and pick above the findings:

| Code | Choice |
|---|---|
| D003 | broken button / CueList: **remove the link** (default) or **rewire** to the function (chaser) with the same name, else remove |
| D004 | a chaser with one step: **merge** it into its scene (default) or **remove** it; an empty chaser is removed |
| D013 | 0 ms chaser steps: a duration in **ms** (default 500) or a tempo in **BPM** (one beat per step) |
| D015 | unnamed function: **remove** when unused (default) or **name it** from the button that starts it, else *Parent chaser - step N* |


D013 is not ticked by "Recommended", because it changes how a show plays. Each choice is opt-in, the result goes into a new file, and the report lists it. Command line: `--fix --codes D013 --timing 120bpm`, `--d004 merge|remove`, `--d003 rewire`, `--d015 rename`.

## Shows saved by QLC+ 5.3.1

QLC+ 5.3.1 saves the Virtual Console pages without a number of their own. Swiss Knife gives each page one when it opens the show, the same one every time, so the Doctor, the Pages screen and every tool that works on a page behave as with an older show. QLC+ 5.3.1 ignores the number when it reads the file, and QLC+ 5.2.2 and 5.3.0 need it.

## QLC+ 5.3 script commands

QLC+ 5.3.0 rewrites script commands when it saves a workspace: `stopfunction:6` becomes `Engine.stopFunction(6);`, and `startfunction`, `stoponexit` and `wait` change the same way. The Doctor reads both forms, so it no longer reports a false *unreferenced function* (D016) for the PANIC RESET scene of a file saved by QLC+ 5.3.0. The fixes edit a script in its own style, and new scripts are still written in the old form, which QLC+ 5.2 and 5.3 both open.

## Taking the show to another computer

A `.qxw` names each fixture's manufacturer, model, mode and channel count, but it does not carry the definition. QLC+ looks for it in its stock library, in the user folder, and next to the workspace as `<Manufacturer>-<Model>.qxf`. On another computer a custom definition is missing, and QLC+ opens the fixture as a generic dimmer.

**Take the show elsewhere (.zip)…** (in the bar above the findings here, and in the footer of [[Show Paperwork]]) saves one zip with:

- the show in progress;
- every definition that is not in QLC+'s stock library, saved under the name QLC+ looks for next to a workspace, so the show loads with no copying;
- the side files `<show>.stage.json` and `<show>.cabling.json`, if they exist;
- a short `READ ME.txt` with where definitions go to install them once: `~/Library/Application Support/QLC+/Fixtures` on macOS, `~/.qlcplus/fixtures` on Linux and a Raspberry Pi, `%USERPROFILE%\QLC+\Fixtures` on Windows.

The zip is a new file every time. The same show gives the same zip, byte for byte. Definitions Swiss Knife could not find on this computer are named in the text and left out.

## Checked against a real QLC+

The repository has a live check (`tools/qlc_check.py`) that opens the golden workspaces in a headless QLC+ 5.2.2, presses every button and checks the result. It runs in CI as an advisory job, and it watches one whole cycle of a look before calling a button dark.

## Using it from Claude

When Claude is connected to Swiss Knife (see [[Connect Claude to Swiss Knife]]), it can run the Doctor check and the Doctor fixes on a show. `save_show` with `with_definitions` also writes the zip for another computer. Every change is a History step you can undo, the Doctor refuses a result with new errors, and the fixed show is saved as a new file (`_v2`, `_v3`…). Claude receives names, counts and findings, never the raw XML.

## If it does not work

- **The pill is red and an export is blocked.** Errors (D001 to D003) stop exports that rebuild a show. Open the group, read what it says, and apply its fix.
- **A check is skipped for a light (info I003).** The Doctor found no fixture definition for it, so the channel check cannot run. Put the `.qxf` next to the workspace or in QLC+'s fixtures folder.
- **A fix removed things I wanted.** **Recommended** never removes functions. **All** also removes empty or unused ones (D004, D015, D016). Undo in the History and apply only the recommended fixes.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: scene, chaser, channel, fixture definition, PANIC RESET, highest value wins, Virtual Console.
