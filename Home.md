<p align="center"><img src="https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/static/logo/icon-512.png" alt="QLC+ Swiss Knife logo" width="140"></p>

# QLC+ Swiss Knife — Wiki

Welcome to the documentation wiki for **QLC+ Swiss Knife**, a toolkit for managing QLC+ 5.x workspace files (`.qxw`) — load your show file once and handle everything from one place, in your browser or in a **native app window**.

> ⚠️ Some features may still be incomplete or buggy. [Report issues here](https://github.com/giopas/qlc-plus-swiss-knife-tool-script/issues), every report helps.

> ℹ️ This is an independent community utility, **not affiliated with the QLC+ project**. All credit for QLC+ itself goes to the [QLC+ team](https://www.qlcplus.org/).

---

## Pages

Tools are grouped by job, numbered **1–6**. The side menu and the six cards on the Start screen (*What do you want to do?*) use the same numbers and names: each card lists its tools as buttons, and hovering a card lights up the same tools in the menu (in the collapsed menu only the numbers show).

Every tool works on the **[[Show in Progress]]** — the show you opened — and every screen is laid out the same way: what the tool does at the top, with a **?** that opens its page of this wiki; the work area; the main action bottom right (usually **✓ Apply to the show**), with a note on what it changes.

**Guided routes** — for jobs that take several tools, the Start screen opens with them: *Adapt a show to a new venue* (9 steps), *Get ready for the gig* (4 steps) and *Do it again with a profile* ([[Show Profiles]]), each with its steps listed. See [[Show in Progress#guided-routes]].

**What Apply will do** — the tools that change the show say it in the footer, next to the button (*Apply will −6 fixtures · −11 functions · ✓ no new Doctor errors*).

**⌘K / Ctrl+K — Go to…** — type a few letters to open any tool or run an action: undo, History, save, a guided route, a saved profile, the Doctor's check, the theme, this tool's help. Also the *Go to…* button in the header.

**🎓 Tutorial** — [[Tutorial Big Venue to Pub|From a big-venue show to a pub show in 30 minutes]]: the *adapt* route step by step on a real show, with screenshots.

**1 · New show**

| Tool | What it does |
|---|---|
| [[Quick Start]] | Fixtures → stage → ready-to-run workspace with looks, effects, PANIC RESET; naming profiles and VC style cloned from a reference show |
| [[Fixture Configurator]] | Design your rig on a 2D canvas, auto-assign DMX addresses, generate a ready-to-use workspace |

**2 · Adapt a show**

| Tool | What it does |
|---|---|
| [[Rig Reducer]] | Keep the fixtures of a smaller rig — values, groups, empty functions and their buttons are cleaned up — and re-patch them, in the show in progress |
| [[Function Porter]] | Bring looks, chasers and effects with their VC buttons and MIDI/key bindings — and fixtures and groups (the old [[QXW Merger]]) — from another show into the show in progress — fan-in (14 → 6 fixtures), other fixture types translated by capability, Doctor-checked, with a port report |
| [[Brightness]] | Scale the Master Dimmer of any fixture type across every scene in the show file (0–200%) |

**3 · Create**

| Tool | What it does |
|---|---|
| [[Look Builder]] | Looks for your fixture groups from a palette and chasers from a pattern (chase, ping-pong, build-up, seeded random…) with BPM timing, song presets and a DMX preview (tabs *Looks · Chasers*), added to the show in progress |
| [[VC Visual Editor]] | Build and tidy the Virtual Console on a canvas — add and wire widgets (drag a function onto it), pages, label panels, screen profiles, page templates, setlist CueList; drag, align, distribute, sort; copy/move between pages |
| [[Stage and Meshes]] | Place the 3D meshes (band members, risers, truss) by what you see — put them on the floor in one click; push one or several to a stage edge, the centre, the floor or the ceiling, line them up, space them evenly, nudge with the arrow keys; rotate, scale, add models from your folders; plan and front views; tabs *Selection · Place · Add · Stage · Groups* (make and edit fixture groups); every edit goes into the show in progress |
| [[Community Library]] | Share your VC templates, palettes, look presets, naming profiles, VC styles and Show Profiles as one plain file, and install what other QLC+ users shared — checked before anything is written; local files only |
| [[Language]] | The interface in English, Italian or French — where to change it, what is and is not translated, how to fix a translation or add a language |
| [[Installing and updating]] | Download the app for macOS, Windows or Linux, the first run of an unsigned app, the update check and *Update and restart*, how to switch it off |

**4 · Run the show**

| Tool | What it does |
|---|---|
| [[Setlist Manager]] | Build show cue lists from a plain-text setlist, map songs to QLC+ functions with fuzzy auto-match, build the setlist chasers in the show in progress |
| [[Trigger Manager]] | Audit and edit all Virtual Console keyboard and MIDI bindings; find conflicts, bulk-shift MIDI addresses |
| [[Dictionary Manager]] | Create and edit `ID → description` annotation files for your function pool |

**5 · Check & fix**

| Tool | What it does |
|---|---|
| [[Workspace Doctor]] | Health check of the open workspace (duplicate IDs, broken references, LTP bleed, strobe left on, a PANIC RESET that can't reset, dead MIDI inputs…) and fixes what you tick in the show in progress — also gates every Quick Start and Porter export |
| [[Compare]] | The show in progress next to another show, by what they do: patch, groups, looks (decoded colour and level), chasers, VC pages, setlist |
| [[ID Browser]] | Inspect every function and VC widget with live filter, sortable columns, CSV and PDF export |

**6 · Document**

| Tool | What it does |
|---|---|
| [[Show Paperwork]] | The paper for each reader from the show in progress — **tech rider** for the venue (never carries function names, key/MIDI, VC or Doctor), **crew checklist** for load-in with the stage plot, **show book** for you (decoded scenes, VC with bindings, Doctor) — combined in one PDF or CSV. Replaces [[Show Book]], [[Setup Checklist]] and [[Tech Rider]] |

**More**

- [[Show in Progress]] — one show for every tool: apply, History, undo any step, one Save as new file with one report
- [[Recipe]] — every change since you opened the show, saved next to it; the command line replays it to the same file
- [[Connect Claude to Swiss Knife]] — let Claude open, check and fix your shows with these tools. Claude gets only the folders you list and Swiss Knife itself, and always saves a new file (*new in 2.9*)
- [[Show Profiles]] — the changes of a show done again on **another** show, in the app or from the command line (*new in 2.1*)
- [[Sessions and Files]] — session files (`.qsk`), the Start screen, recent files, and how file loading/saving works
- [[Troubleshooting]] — common issues and how to fix them

---

## Quick Start

### The easy way (macOS / Linux)

```bash
git clone https://github.com/giopas/qlc-plus-swiss-knife-tool-script.git
cd qlc-plus-swiss-knife-tool-script
bash run.sh
```

`run.sh` does everything on first run: creates the `.venv`, installs Flask, and starts the app. Double-clicking the file also works on most systems.

### Manual setup (all platforms)

**macOS / Linux — first time only**

```bash
git clone https://github.com/giopas/qlc-plus-swiss-knife-tool-script.git
cd qlc-plus-swiss-knife-tool-script
python3 -m venv .venv
source .venv/bin/activate
pip install flask
pip install pywebview   # optional — native window mode
python3 app.py
```

**Windows (Command Prompt) — first time only**

```bat
git clone https://github.com/giopas/qlc-plus-swiss-knife-tool-script.git
cd qlc-plus-swiss-knife-tool-script
python -m venv .venv
.venv\Scripts\activate.bat
pip install flask
pip install pywebview
python app.py
```

**Every subsequent run**

```bash
cd qlc-plus-swiss-knife-tool-script
python3 app.py              # native window (if pywebview is installed)
python3 app.py --browser    # force browser mode
```

The `.venv` is detected automatically after the first setup — no need to activate it manually.

The app opens at **http://localhost:5731**. Quit with the red **Quit** button at the bottom of the sidebar (it shuts the server down cleanly and prompts if the session has unsaved changes), or press `Ctrl+C` in the terminal.

### Native window mode

Install `pywebview` (optional) and the app opens in a **native OS window** instead of a browser tab — no URL bar, a real close button, and closing the window stops the server. Without pywebview, the app falls back to browser mode automatically.

### Platform launchers

Ready-to-use launchers live in `launchers/`:

- **macOS** — `create-macos-app.sh` builds a `.app` bundle you can put in Launchpad or the Dock
- **Windows** — `QLC_Swiss_Knife.bat` double-click launcher (hides the console window)
- **Linux** — `qlc-swiss-knife.desktop` for the application menu

---

## Loading a workspace

The **Start screen** is the landing page:

- **Drag & drop** a `.qxw` workspace or a `.qsk` session file anywhere onto the window
- **📂 Open Workspace** / **📋 Open Session** buttons
- **Recent files** — the last 5 opened files, with relative timestamps
- **📂 Open…** in the header works from every tool
- In a plain browser without a native file dialog, a path field on the Start screen loads a `.qxw` by its full path

---

## Requirements

| Requirement | Details |
|---|---|
| Python | 3.8 or newer |
| Flask | the only required dependency |
| pywebview | *optional* — native window mode |
| Browser | Chrome or Edge recommended (best native Save dialog support); Firefox/Safari also work |
| Workspace | `.qxw` (QLC+ 5.x format) |

---

## File Safety

Every tool page has a colour-coded footer telling you what it writes:

- 🟢 **Changes the show in progress** — the tool changes the working copy of the open show; **💾 Save as new file…** in the header writes it as a new file (`<name>_v<N+1>.qxw` + a report). Your original `.qxw` is never touched.
- **Writes a new file / Read-only** — Quick Start and Fixtures create a new `.qxw`; Show Paperwork, the ID Browser and the Dictionary only read the show.
- **No tool overwrites the file you opened.**

The app binds to `127.0.0.1` only — it is never reachable from other machines on your network.
