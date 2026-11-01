# Sessions and Files

> **In one minute.** This page explains how Swiss Knife opens, remembers and saves files: the Start screen, the recent files, session files and the save step. Example: you close the laptop mid-way through adapting a show. A session file brings the setup back, but unsaved edits are not in it, so save them as a new file first.

How the app loads, remembers and saves files: the Start screen, session (`.qsk`) files, recent files and the save pipeline.

---

## Before you start

- A session file (`.qsk`) remembers your working setup: the show you opened, the dictionary, the setlist files, the Quick Start rig and more. It does not keep unsaved edits, so save those as a new file first.
- Saving always makes a new file and never overwrites the one you opened.

## The Start screen

The landing page when the app opens. It has:

- a **personalised greeting** (the name comes from `settings.json`, or your OS username)
- a **drag and drop zone**: drop a `.qxw` workspace or a `.qsk` session anywhere on the window
- **Open Workspace / Open Session** buttons
- **Recent files**: the last 5 opened files with relative timestamps, stored locally
- **Session management**: create (**+ New Session**), open and manage saved sessions
- a **path field** (only in a plain browser without a native file dialog) to load a file by absolute path (**path mode**)
- **What the app is for**, **New in this version**, and a **?** that leads to this wiki
- **What do you want to do?**: **six cards, numbered 1 to 6** (*New show, Adapt a show, Create, Run the show, Check & fix, Document*), matching the numbered groups of the side menu. Each card lists its tools as buttons, and a click opens the tool. Hovering a card lights up those tools in the menu. Cards 2 and 4 start a **guided route** (see [[Show in Progress#guided-routes]]).
- **Sessions** below the cards.

Starting a show from a saved profile is also done from Start. See [[Show Profiles]].

### Show Name & Event Date

These two fields live in **[[Show Paperwork]]** (*For the header*), where they are used. They used to be on the Start screen.

- **Show Name** appears in PDF headers and is used to build export filenames (for example `Festival_14fix_v39_Checklist.pdf`). If you leave it blank, the name is derived from the workspace filename.
- **Event Date** is printed on PDF exports (setlists, checklists, blueprints, tech riders). It defaults to today's date if empty.

Both values are saved in the session file (`.qsk`), so they survive restarts. All tools share them, and the Setlist Manager PDFs use them too.

### How opening files works

Four rules apply on every screen:

1. **One open workspace.** Most tools (Setlist Manager, Trigger Manager, Dictionary, Checklist, Tech Rider, Brightness, ID Browser, VC Visual Editor, Show Book) work on the workspace shown in the header strip. Open it from **Open…** in the header (available on every screen), from the **Open workspace…** banner a tool shows when nothing is open, from the Start screen, or by dropping a `.qxw` anywhere on the window. **↻ Reload** in the header re-reads it from disk.
2. **Every file is picked with Browse…** (the native Mac/Windows dialog). There are no paste-a-path fields, except in a plain browser without a native dialog. The name of the chosen file appears next to the button and it loads immediately.
3. **Two-file tools pick their own files.** The Function Porter has its own Source and Target fields, and **⤵ Open workspace** fills either one with the file open in the header. Loading a file there does **not** change the open workspace.
4. **Saving never gets stuck.** If the app doesn't know the folder (because the file was dropped or uploaded), *Save new version* opens a Save dialog.

| | Opened with / Browse / pasted path | Dropped or uploaded |
|---|---|---|
| App knows the file's folder | Yes | No |
| Trigger Manager *Save new version* | next to the file (`_v<N+1>`) | asks where to save |
| ↻ Reload from disk | | (open it with instead) |
| ⤵ Open workspace in Porter | | (use Browse…) |

---

## Session files (`.qsk`)

A session file stores **all the file paths and metadata of your working setup**. It remembers:

- the workspace (`.qxw`)
- the dictionary (`.txt`)
- the per-slot setlist file paths
- the per-fixture QXF overrides used by [[Brightness]], and the slider values
- the show name and event date (see *Show Name & Event Date* above)
- the Function Porter source and target
- the Show Book QXF folder and sections
- the PDF paper sizes
- the **Quick Start setup**: the rig, its fixture files, groups, naming and style options, the stage size and the project name

Unsaved edits inside the workspace (VC editor, Trigger Manager, Setlist Manager) are **not** saved. Save those as a new `.qxw` first.

Open the `.qsk` (with the button, by drag and drop, or from the recents) and everything reloads: assignments, timing, descriptions and dimmer configs are back where you left them, and Quick Start shows the rig as you left it.

### Dirty state and prompts

- A **●** indicator appears when paths have changed since the last save.
- Loading a **new workspace** while the session has unsaved changes prompts you to save, with the previous showfile's name pre-filled (for example `MyShow.qsk`).
- The **Quit** button and closing the tab also warn about unsaved session changes.

### The Change… button

Next to each stored path, **Change…** pre-fills the input so you can swap to a different version of the same file (for example `show_v2.qxw` to `show_v3.qxw`) without navigating the folder tree again.

---

## How saving works

All exports (QXW, PDF, CSV, TXT) go through a **Save dialog**. Nothing is written server-side behind your back. The save pipeline tries these in order:

1. `showSaveFilePicker`, the native dialog in Chrome and Edge
2. the native OS dialog through the built-in picker bridge, used automatically in **pywebview native-window mode**
3. a plain browser download, the fallback for Firefox and Safari

There are no exceptions to this: the [[Trigger Manager]] also saves a new version (`_v<N+1>.qxw`).

Files that Swiss Knife writes for you follow the same `_vN` rule. Quick Start saves `<project>_v1.qxw` and then `_v2`, `_v3` after each save. When Claude is connected (see [[Connect Claude to Swiss Knife]]), it writes new files only: the show as `_v2`, `_v3` and so on, its report, its recipe and a dictionary `.txt`. It never overwrites or deletes an existing file.

---

## Example use cases

**One `.qsk` per show.** `SummerTour.qsk`, `JazzTrio.qsk` and `XmasShow.qsk` each bundle their workspace, dictionary, setlists and QXF overrides. Opening the right session replaces five file dialogs.

**Band rotation night.** Three bands share one laptop. Each band's `.qsk` restores its own complete setup between sets in seconds.

**Version swapping.** The FOH engineer sends `show_fixed.qxw`. Use **Change…** on the workspace path and re-save the session. The dictionary and setlists carry over unchanged.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: show in progress, recipe, History.
