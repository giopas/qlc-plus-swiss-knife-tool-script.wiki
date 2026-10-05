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
- **Path field** (plain browser without a native file dialog only) — load by absolute path (**path mode**)
- **What the app is for**, **New in this version**, and a **?** to this wiki
- **What do you want to do?** — **six cards, numbered 1–6** — *New show, Adapt a show, Create, Run the show, Check & fix, Document* — the same numbered groups as the side menu. Each card lists its tools as buttons (click one to open it); hovering a card lights up those tools in the menu. Cards 2 and 4 start a **guided route** (see [[Show in Progress#guided-routes]]).
- **Sessions** below the cards.

### Show Name & Event Date

Since 1.9 these two fields are in **[[Show Paperwork]]** (*For the header*), where they are used — they used to be on the Start screen:

- **Show Name** — appears in PDF headers and is used to build export filenames (e.g. `Festival_14fix_v39_Checklist.pdf`). If left blank, the name is derived automatically from the workspace filename.
- **Event Date** — printed on PDF exports (setlists, checklists, blueprints, tech riders). Defaults to today's date if empty.

Both values are saved in the session file (`.qsk`), so they persist across restarts. They are shared across all tools — the Setlist PDFs use them too.

### How opening files works (since v1.3.2)

Four rules, the same on every screen:

1. **One open workspace.** Most tools (Setlist, Trigger Manager, Dictionary, Checklist, Tech Rider, Brightness, ID Browser, VC Visual Editor, Show Book) work on the workspace shown in the header strip. Open it from **📂 Open…** in the header (every screen), the **📂 Open workspace…** banner a tool shows when nothing is open, the Start screen, or by dropping a `.qxw` anywhere on the window. **↻ Reload** in the header re-reads it from disk.
2. **Every file is picked with 📂 Browse…** (the native Mac/Windows dialog); there are no paste-a-path fields. The chosen file's name is shown next to the button and it loads immediately. Only in a plain browser without a native dialog does a paste-path field appear.
3. **Two-file tools pick their own files.** QXW Merger and Function Porter have their own Source/Target fields; **⤵ Open workspace** fills either one with the file open in the header. Loading a file there does **not** change the open workspace.
4. **Saving never gets stuck.** If the app doesn't know the folder (the file was dropped or uploaded), *Save new version* opens a Save dialog instead.

| | Opened with 📂 / Browse / pasted path | Dropped or uploaded |
|---|---|---|
| App knows the file's folder | Yes | No |
| Trigger Manager *Save new version* | next to the file (`_v<N+1>`) | asks where to save |
| ↻ Reload from disk | ✅ | ❌ (open it with 📂 instead) |
| ⤵ Open workspace in Merger / Porter | ✅ | ❌ (use Browse…) |

---

## Session files (`.qsk`)

**What a session remembers (since v1.3.2):** workspace · dictionary · setlist slot files · show name and event date · Brightness forced QXFs **and slider values** · Function Porter source + target · QXW Merger source + destination · Show Book QXF folder and sections · PDF paper sizes. **Not** saved: unsaved edits inside the workspace (VC editor, Trigger Manager, Setlist) — save those as a new `.qxw` first. Opening a session via *Open .qsk*, recents or drag & drop behaves the same.


A session file stores **all the file paths and metadata of your working setup**:

- the workspace (`.qxw`)
- the dictionary (`.txt`)
- the per-slot setlist file paths
- per-fixture QXF overrides used by [[Brightness]]
- show name and event date (see *Show Name & Event Date* above)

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

Since v1.3.2 there are no exceptions: the [[Trigger Manager]] also saves a new version (`_v<N+1>.qxw`).

---

## Example use cases

**One `.qsk` per show.** `SummerTour.qsk`, `JazzTrio.qsk`, `XmasShow.qsk` — each bundles its workspace + dictionary + setlists + QXF overrides. Opening the right session takes one double-click's worth of effort instead of five file dialogs.

**Band rotation night.** Three bands share one laptop. Each band's `.qsk` restores its own complete setup between sets in seconds.

**Version swapping.** The FOH engineer sends `show_fixed.qxw`. Use **Change…** on the workspace path, re-save the session — dictionary and setlists carry over unchanged.

## Quick Start in the session *(new in 2.4)*

A `.qsk` also keeps the **Quick Start setup**: the rig, its fixture files, groups, naming and style options, the stage size and the project name. Open the session and Quick Start is as you left it.
