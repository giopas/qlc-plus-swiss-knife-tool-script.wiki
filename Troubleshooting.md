# 🛠 Troubleshooting

Common issues and how to fix them.

---

## Flask is not installed / app won't start

**Error:** `ModuleNotFoundError: No module named 'flask'`

**Easiest fix (macOS / Linux):** run `bash run.sh` — it creates the `.venv` and installs Flask automatically.

**Manual fix:**

```bash
python3 -m venv .venv
source .venv/bin/activate   # macOS / Linux
pip install -r requirements.txt
python3 app.py
```

On Windows (Command Prompt):

```bat
python -m venv .venv
.venv\Scripts\activate.bat
pip install flask
python app.py
```

---

## App opens in the browser instead of a native window

Native window mode requires the optional `pywebview` package:

```bash
.venv/bin/pip install pywebview      # macOS / Linux
.venv\Scripts\pip install pywebview  # Windows
```

On Linux, pywebview also needs a GTK WebKit backend (e.g. `sudo apt install gir1.2-webkit2-4.1`). If pywebview can't start, the app falls back to the browser automatically. To *deliberately* use the browser even with pywebview installed, run `python3 app.py --browser`.

---

## Saves silently fail / raw file content appears (native window)

Fixed in **v1.1.1** — all save operations (QXW, PDF, CSV, session, exports) now use a picker chain that works inside pywebview. If you see this, update:

```bash
cd qlc-plus-swiss-knife-tool-script
git pull origin main
```

---

## Browser doesn't open automatically

The app tries to open `http://localhost:5731` after one second. If it doesn't, open the URL manually.

---

## Port 5731 already in use

A previous instance may still be running. Quit it with the sidebar **Quit** button, or find and stop the process (`lsof -i :5731` on macOS/Linux), then relaunch.

---

## Can't load a .qxw file

- Only QLC+ **5.x** workspace files with a `.qxw` extension are accepted.
- In path mode, use the **full absolute path** (e.g. `/Users/you/show.qxw`, `C:\Users\you\show.qxw`).
- Files over 50 MB are rejected by the XML safety guard.

---

## Trigger Manager "Save" button does nothing / shows an error

**Save new version** requires the workspace to have been loaded **by path** (Start screen → "Advanced: paste a file path…"), not via Browse/upload/drag-drop. Either reload by path, or use **Save as new file…**, which works in any mode.

---

## Setlist: generated clones show odd names in QLC+

Files generated before v1.0.6 used a `(Setlist)` name suffix; current versions tag clones with an invisible `SwissKnifeClone` attribute instead, so QLC+ shows clean names. Old files are still recognised — just regenerate from your master to get clean naming.

---

## Brightness: "no dimmer channel found" for a fixture

The QXF definition wasn't found in the standard QLC+ install paths. Either upload the `.qxf` manually, fetch it from the QLC+ GitHub repository (button in the group row), or type the dimmer channel offset by hand. The override is remembered in your `.qsk` session.

---

## Blueprint PDF orientation looks wrong

Fixed in **v1.0.1** (top-view Z axis was inverted). Update with `git pull origin main`.

---

## Merger: source/destination won't load

Use the **Browse…** buttons in the Merger panels. Path-only entry requires the exact absolute path.

---

## Session (.qsk) restores nothing

`.qsk` files store **paths**, not file contents. If the referenced files were moved or renamed, use the **Change…** button next to each stale path to point at the new location, then re-save the session.

---

## Quick Start: PANIC RESET does nothing

Regenerate the workspace with the current Swiss Knife. QLC+ 5.2.2 loses a script's commands when the script ends too quickly (the button seems dead, but works when QLC+ is started from Terminal); current Quick Start scripts wait 100 ms to avoid this. Values such as Pan 127 or shutter 4 staying in the DMX view after a reset are normal — only brightness and colour go to 0.

## Quick Start: Virtual Console is empty except one slider

QLC+ 5.2.2 loses every VC widget after a slider with no channels when the file is written on one line (a loader bug with the empty `<Level/>` tag). Quick Start now writes indented files like QLC+ itself. Regenerate the workspace.

## Quick Start: colours or RGB effects stay dark / fixtures look like plain dimmers

QLC+ didn't find the fixture definitions. Quick Start saves a `<Manufacturer>-<Model>.qxf` next to the `.qxw` for every fixture the installed QLC+ doesn't have — keep them together — or install the `.qxf` in QLC+'s user fixtures folder (macOS: `~/Library/Application Support/QLC+/Fixtures`).

## Something else is broken

Please [open an issue on GitHub](https://github.com/giopas/qlc-plus-swiss-knife-tool-script/issues) with:

1. Your OS and Python version (`python3 --version`)
2. App version (shown in the sidebar / status bar) and whether you run browser or native-window mode
3. Steps to reproduce
4. Any error message shown in the UI or browser console (F12 → Console)

All bug reports are welcome — this tool is in active development.
