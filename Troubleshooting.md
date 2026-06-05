# 🛠 Troubleshooting

Common issues and how to fix them.

---

## Flask is not installed / app won't start

**Error:** `ModuleNotFoundError: No module named 'flask'`

**Fix:**
```bash
python3 -m venv .venv
source .venv/bin/activate   # macOS / Linux
pip install flask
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

## Browser doesn't open automatically

The app tries to open `http://localhost:5731` after one second. If it doesn't, open it manually in your browser.

---

## Can't load a .qxw file

- Make sure the file has a `.qxw` extension — only QLC+ 5.x workspace files are accepted.
- If you pasted a path, check it is the **full absolute path** (e.g. `/Users/you/show.qxw` on macOS, `C:\Users\you\show.qxw` on Windows).
- If using Browse, the file picker filters to `.qxw` files automatically.

---

## Trigger Manager "Save" button does nothing / shows an error

The Save button requires the workspace to have been loaded **by path** (not via Browse/upload). Paste the full file path into the header bar and click Load, then use the Trigger Manager.

---

## Blueprint PDF orientation looks wrong

Make sure you are on version **1.0.1** or later — earlier versions had the top-view Z axis inverted (downstage and upstage swapped). Update by pulling the latest code:

```bash
cd qlc-plus-swiss-knife-tool-script
git pull origin main
python3 app.py
```

---

## Merger: source/destination won't load

Use the **Browse…** button in the Merger tab to pick a file directly. Path-only entry requires the exact absolute path.

---

## Something else is broken

Please [open an issue on GitHub](https://github.com/giopas/qlc-plus-swiss-knife-tool-script/issues) with:
1. Your OS and Python version (`python3 --version`)
2. Steps to reproduce
3. Any error message shown in the status bar or browser console (F12 → Console)

All bug reports are welcome — this tool is in active development.
