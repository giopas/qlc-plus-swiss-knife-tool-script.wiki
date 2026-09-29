# ⚡ QLC+ Swiss Knife — Wiki

Welcome to the documentation wiki for **QLC+ Swiss Knife** (v1.8.1), a toolkit for managing QLC+ 5.x workspace files (`.qxw`) — load your show file once and handle everything from one place, in your browser or in a **native app window**.

> ⚠️ **Early release** — some features may be incomplete or buggy. [Report issues here](https://github.com/giopas/qlc-plus-swiss-knife-tool-script/issues), every report helps.

> ℹ️ This is an independent community utility, **not affiliated with the QLC+ project**. All credit for QLC+ itself goes to the [QLC+ team](https://www.qlcplus.org/).

---

## Pages

Tools are grouped by job, numbered **1–6**. The side menu and the six cards on the Start screen use the same numbers and names: each card lists its tools as buttons, and hovering a card lights up the same tools in the menu (in the collapsed menu only the numbers show).

**1 · New show**

| Tool | What it does |
|---|---|
| [[Quick Start]] | Fixtures → stage → ready-to-run workspace with looks, effects, PANIC RESET; naming profiles and VC style cloned from a reference show |
| [[Fixture Configurator]] | Design your rig on a 2D canvas, auto-assign DMX addresses, generate a ready-to-use workspace |

**2 · Adapt a show**

| Tool | What it does |
|---|---|
| [[Rig Reducer]] | Keep the fixtures of a smaller rig — values, groups, empty functions and their buttons are cleaned up — and re-patch them, into a new file |
| [[Function Porter]] | Port looks, chasers and effects with their VC buttons and MIDI/key bindings into another rig — fan-in (14 → 6 fixtures), other fixture types translated by capability, Doctor-checked, with a port report |
| [[QXW Merger]] *(Alpha)* | Copy fixtures, groups, and functions from one workspace into another with automatic ID remapping |
| [[Brightness]] | Scale the Master Dimmer of any fixture type across every scene in the show file (0–200%) |

**3 · Create**

| Tool | What it does |
|---|---|
| [[Look Builder]] | Looks for your fixture groups from a palette and chasers from a pattern (chase, ping-pong, build-up, seeded random…) with BPM timing, song presets and a DMX preview, into a new file |
| [[VC Visual Editor]] *(Beta)* | Build and tidy the Virtual Console on a canvas — add and wire widgets (drag a function onto it), pages, label panels, screen profiles, page templates, setlist CueList; drag, align, distribute, sort; copy/move between pages |
| [[Stage and Meshes]] | Place the 3D meshes (band members, risers, truss) by what you see — put them on the floor in one click; push one or several to a stage edge, the centre, the floor or the ceiling, line them up, space them evenly, nudge with the arrow keys; rotate, scale, add models from your folders; plan and front views; into a new file |

**4 · Run the show**

| Tool | What it does |
|---|---|
| [[Setlist Manager]] | Build show cue lists from a plain-text setlist, map songs to QLC+ functions with fuzzy auto-match, generate a cloned QXW |
| [[Trigger Manager]] | Audit and edit all Virtual Console keyboard and MIDI bindings; find conflicts, bulk-shift MIDI addresses |
| [[Dictionary Manager]] | Create and edit `ID → description` annotation files for your function pool |

**5 · Check & fix**

| Tool | What it does |
|---|---|
| [[Workspace Doctor]] | Health check of the open workspace (duplicate IDs, broken references, LTP bleed, strobe left on, a PANIC RESET that can't reset, dead MIDI inputs…) and fixes what you tick into a new file — also gates every Quick Start and Porter export |
| [[ID Browser]] | Inspect every function and VC widget with live filter, sortable columns, CSV and PDF export |

**6 · Document**

| Tool | What it does |
|---|---|
| [[Show Book]] | Show paperwork from the open workspace — patch, scenes with decoded values, chasers, the VC page by page with key/MIDI bindings, Doctor summary — as PDF or CSV |
| [[Setup Checklist]] | Parse fixture patches and 3D positions; export blueprint PDFs and text checklists for crew |
| [[Tech Rider]] | Fixture-type summary grouped by manufacturer, model, and mode — export as PDF for venue advance |

**More**

- [[Show in Progress]] — one show for every tool: apply, History, undo any step, one Save as new file with one report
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
- **Advanced: paste a file path…** — expand this to load by absolute path (required for the Trigger Manager's *Save new version*; see [[Sessions and Files]])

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

- 🟢 **Green** — the tool saves to a **new file** via a Save dialog. Your original `.qxw` is never touched. This applies to everything: generated QXW workspaces, PDFs, CSVs, TXT exports, merged workspaces, brightness-adjusted files.
- Since v1.3.2 **no tool overwrites the loaded file** — the Trigger Manager saves `<name>_v<N+1>.qxw` next to it.

The app binds to `127.0.0.1` only — it is never reachable from other machines on your network.
