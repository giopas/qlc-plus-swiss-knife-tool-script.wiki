# ⚡ QLC+ Swiss Knife — Wiki

Welcome to the documentation wiki for **QLC+ Swiss Knife**, a web-based toolkit for managing QLC+ 5.x workspace files (`.qxw`) — load your show file once and handle everything from one browser tab.

> ⚠️ **Early release** — some features may be incomplete or buggy. [Report issues here](https://github.com/giopas/qlc-plus-swiss-knife-tool-script/issues), every report helps.

---

## Pages

| Tab | What it does |
|---|---|
| [[Setlist Manager]] | Build show cue lists from a plain-text setlist, map songs to QLC+ functions, generate cloned QXW |
| [[Dictionary Manager]] | Create and edit ID→description annotation files for your function pool |
| [[Setup Checklist]] | Parse fixture patches and 3D positions; export blueprint PDFs and text checklists for crew |
| [[Trigger Manager]] | Audit and edit all Virtual Console keyboard and MIDI bindings |
| [[Fixture Configurator]] | Design your rig on a 2D canvas, auto-assign DMX addresses, generate a ready-to-use workspace |
| [[ID Browser]] | Inspect every function and VC widget with live filter, sortable columns, CSV and PDF export |
| [[QXW Merger]] | Copy fixtures, groups, and functions from one workspace into another with automatic ID remapping |
| [[Troubleshooting]] | Common issues and how to fix them |

---

## Quick Start

**macOS / Linux — first time only**

```bash
git clone https://github.com/giopas/qlc-plus-swiss-knife-tool-script.git
cd qlc-plus-swiss-knife-tool-script
python3 -m venv .venv
source .venv/bin/activate
pip install flask
python3 app.py
```

**Every subsequent run**

```bash
cd qlc-plus-swiss-knife-tool-script
python3 app.py
```

Opens automatically at **http://localhost:5731**. Press `Ctrl+C` to quit. The `.venv` is detected automatically after the first setup.

---

## File Safety

All generated outputs (new QXW workspaces, PDFs, CSVs) are saved to a **new file** via the OS Save dialog — your original `.qxw` is never overwritten. The only exception is the **Trigger Manager "Save" button**, which intentionally writes keyboard/MIDI bindings back to the file you loaded by path.
