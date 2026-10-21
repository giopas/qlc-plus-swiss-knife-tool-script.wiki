# Troubleshooting

> **In one minute.** Common problems and what to do about them, from an app that will not start to a file that will not load. Look for the title that sounds like yours. If nothing fits, the forum and the GitHub issues page are at the end.

Common problems and how to fix them.

---

## Flask is not installed / app won't start

**Error:** `ModuleNotFoundError: No module named 'flask'`

**Easiest fix (macOS / Linux):** run `bash run.sh`. It creates the `.venv` and installs Flask automatically.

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

The native window needs the optional `pywebview` package:

```bash
.venv/bin/pip install pywebview      # macOS / Linux
.venv\Scripts\pip install pywebview  # Windows
```

On Linux, pywebview also needs a GTK WebKit backend (e.g. `sudo apt install gir1.2-webkit2-4.1`). If pywebview cannot start, the app falls back to the browser automatically. To use the browser even with pywebview installed, run `python3 app.py --browser`.

---

## Saves silently fail / raw file content appears (native window)

This was fixed in **v1.1.1**: every save operation (QXW, PDF, CSV, session, exports) now uses a picker chain that works inside pywebview. If you still see it, update:

```bash
cd qlc-plus-swiss-knife-tool-script
git pull origin main
```

---

## Browser doesn't open automatically

The app tries to open `http://localhost:5731` after one second. If nothing opens, type that address into your browser.

---

## Port 5731 already in use

Another instance may still be running. Quit it with the sidebar **Quit** button, or find and stop the process (`lsof -i :5731` on macOS/Linux), then start the app again.

---

## Can't load a .qxw file

- The app accepts only QLC+ **5.x** workspace files with a `.qxw` extension.
- In path mode, type the **full absolute path** (e.g. `/Users/you/show.qxw`, `C:\Users\you\show.qxw`).
- The XML safety guard rejects files over 50 MB.

---

## Trigger Manager "Save" button does nothing / shows an error

*(Up to 1.8)* **Save new version** in the Trigger Manager worked only when you had loaded the workspace by path. Since 1.9 every tool changes the [[Show in Progress]], and **Save as new file…** in the header works in any mode.

---

## Setlist: generated clones show odd names in QLC+

Files generated before v1.0.6 used a `(Setlist)` name suffix. Current versions tag clones with an invisible `SwissKnifeClone` attribute, so QLC+ shows clean names. Swiss Knife still recognises old files, and regenerating from your master gives you the clean names.

---

## Brightness: "no dimmer channel found" for a fixture

Swiss Knife did not find the QXF definition in the standard QLC+ install paths. Upload the `.qxf` yourself, fetch it from the QLC+ GitHub repository (button in the group row), or type the dimmer channel offset by hand. Your `.qsk` session remembers the override.

---

## Blueprint PDF orientation looks wrong

The top-view Z axis was inverted until **v1.0.1**. Update with `git pull origin main`.

---

## Merger: source/destination won't load

The QXW Merger is now part of the [[Function Porter]] (see [[QXW Merger]]). If a file will not load, use the **Browse…** button. Typing a path only works with the exact absolute path.

---

## Session (.qsk) restores nothing

A `.qsk` file stores **paths** and no file contents. If you moved or renamed the referenced files, click the **Change…** button next to each stale path to point at the new location, then save the session again.

---

## Quick Start: PANIC RESET does nothing

Regenerate the workspace with the current Swiss Knife. QLC+ 5.2.2 loses a script's commands when the script ends too quickly. The button seems dead, but it works when QLC+ is started from Terminal. Current Quick Start scripts wait 100 ms to avoid this. Values such as Pan 127 or shutter 4 staying in the DMX view after a reset are normal, because only brightness and colour go to 0.

## Quick Start: Virtual Console is empty except one slider

When a file is written on one line, QLC+ 5.2.2 loses every VC widget that follows a slider with no channels (a loader bug with the empty `<Level/>` tag). Quick Start now writes indented files like QLC+ itself, so regenerate the workspace.

## Quick Start: colours or RGB effects stay dark / fixtures look like plain dimmers

QLC+ did not find the fixture definitions. For every fixture the installed QLC+ does not have, Quick Start saves a `<Manufacturer>-<Model>.qxf` next to the `.qxw`. Keep the files together, or install the `.qxf` in QLC+'s user fixtures folder (macOS: `~/Library/Application Support/QLC+/Fixtures`).

## The system warns about an unsigned app

The packages are not signed, so macOS and Windows warn you the first time you open the app. On macOS, right-click (or Control-click) the app, choose **Open**, then **Open** again; or run `xattr -dr com.apple.quarantine "/Applications/QLC Swiss Knife.app"` in Terminal. On Windows (SmartScreen), click **More info** and then **Run anyway**. See [[Installing and updating]].

## The Windows app does not start

The first Windows package (before 2.8.6) failed at start with `UnicodeEncodeError: 'charmap' codec can't encode character '\u26a1'`, because the start message could not be printed on a console in cp1252. Download a newer release; the Windows installer (`-setup.exe`) exists since that fix.

## Update and restart: the app does not open afterwards (macOS)

Updating on macOS from 2.8.2 to 2.8.3 could leave an app that would not open, because unpacking the `.zip` update turned the app's internal symbolic links into plain text files. Since 2.8.4 the macOS update is a `.tar.gz`, so updating from 2.8.3 or earlier already uses the fixed file. If an old update left you with a broken app, install the latest `.dmg` by hand. The previous version stays next to the app as `….old` until the new one has started.

## The update check never offers a new version

The first packaged versions could not reach GitHub, because the bundled Python had no list of trusted certificates. Versions since 2.8.2 fix this, show the reason under the menu when a check fails, and have a **Check now** button that ignores the answer remembered from the last 12 hours.

## Claude does not connect to Swiss Knife

Open *Connect to Claude* in the menu. The card shows whether Claude Desktop already has Swiss Knife (it looks for the extension, the settings entry and the launcher log) and when Claude last started it. **Check again** reads this anew, and **Reinstall the connection** repeats the setup. The launcher writes its log to `~/.qlc_swiss_knife/mcp-launcher.log`. Claude can only use the folders you listed, and a path outside them is refused. See [[Connect Claude to Swiss Knife]].

## Claude says there are no shows after an update

Claude Desktop keeps the Swiss Knife it started running, so after *Update and restart* it can still talk to the old version. Quit Claude Desktop completely (⌘Q on a Mac), open it again and ask once more. When a shared folder cannot be read or does not exist, Claude now names it. See [[Connect Claude to Swiss Knife]].

## Something else is broken

Please [open an issue on GitHub](https://github.com/giopas/qlc-plus-swiss-knife-tool-script/issues) and include:

1. Your OS and Python version (`python3 --version`)
2. App version (shown in the sidebar / status bar) and whether you run browser or native-window mode
3. Steps to reproduce
4. Any error message shown in the UI or browser console (F12 → Console)

Bug reports are welcome. The tool is still in active development.
