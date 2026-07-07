# 📋 Sessions and Files

How the app loads, remembers, and saves files: the Start screen, session (`.qsk`) files, recent files, and the save pipeline.

---

## The Start screen

The landing page when the app opens:

- **Personalised greeting** (name from `settings.json`, or your OS username)
- **Drag & drop zone** — drop a `.qxw` workspace *or* a `.qsk` session anywhere on the window
- **📂 Open Workspace / 📋 Open Session** buttons
- **Recent files** — the last 5 opened files with relative timestamps, persisted locally
- **Session management** — create (**+ New Session**), open, and manage saved sessions
- **Advanced: paste a file path…** — load by absolute path (**path mode**)

### Path mode vs. Browse mode

| | Browse / drag-drop | Path mode |
|---|---|---|
| How | File picker or drop | Paste absolute path, click Load |
| Server knows the file's location | No (content upload) | Yes |
| Trigger Manager "Save" (overwrite) | ❌ | ✅ |
| ↺ Reload from disk | ❌ | ✅ |

Everything else works identically in both modes.

---

## Session files (`.qsk`)

A session file stores **all the file paths of your working setup**:

- the workspace (`.qxw`)
- the dictionary (`.txt`)
- the per-slot setlist file paths
- per-fixture QXF overrides used by [[Brightness]]

Open the `.qsk` (button, drag & drop, or recents) and everything reloads automatically — assignments, timing, descriptions, and dimmer configs are back exactly where you left them.

### Dirty state and prompts

- A **●** indicator appears when paths change since the last save.
- Loading a **new workspace** with unsaved session changes prompts to save, pre-named after the previous showfile (e.g. `MyShow.qsk`).
- The **Quit** button and closing the tab also warn about unsaved session changes.

### The Change… button

Next to each stored path, **Change…** pre-fills the input so you can swap to a different version of the same file (e.g. `show_v2.qxw` → `show_v3.qxw`) without re-navigating the whole folder tree.

---

## How saving works

All exports (QXW, PDF, CSV, TXT) are streamed to a **Save dialog** — nothing is written server-side behind your back. The save pipeline tries, in order:

1. `showSaveFilePicker` — Chrome/Edge native dialog
2. Native OS dialog via the built-in picker bridge — used automatically in **pywebview native-window mode**
3. Plain browser download — Firefox/Safari fallback

The one intentional exception is the [[Trigger Manager]]'s overwrite-save (orange footer).

---

## Example use cases

**One `.qsk` per show.** `SummerTour.qsk`, `JazzTrio.qsk`, `XmasShow.qsk` — each bundles its workspace + dictionary + setlists + QXF overrides. Opening the right session takes one double-click's worth of effort instead of five file dialogs.

**Band rotation night.** Three bands share one laptop. Each band's `.qsk` restores its own complete setup between sets in seconds.

**Version swapping.** The FOH engineer sends `show_fixed.qxw`. Use **Change…** on the workspace path, re-save the session — dictionary and setlists carry over unchanged.
