<p align="center"><img src="https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/static/logo/icon-512.png" alt="QLC+ Swiss Knife logo" width="140"></p>

# QLC+ Swiss Knife wiki

> **In one minute.** Swiss Knife is a free app that does the long, fiddly jobs on QLC+ 5 show files. You open a show once, use the tools you need, and save the result as a new file. The file you opened is never changed. Example: a band plays a festival with 14 lights and then a pub with 6, and Swiss Knife turns one show into the other in about 12 minutes. This wiki has a page for every tool, and a page that explains every lighting word: [[Words used here]].

Swiss Knife is a toolkit for QLC+ 5 workspace files (`.qxw`). You open your show once and work on it from one place, in your browser or in a native window. It is tested with QLC+ 5.x (5.2.2 and 5.3.0). This wiki describes every tool, step by step.

> ⚠️ Swiss Knife is young. [Report anything odd on the issues page](https://github.com/giopas/qlc-plus-swiss-knife-tool-script/issues); every report helps.

> ℹ️ This is an independent community project. It is not affiliated with the QLC+ project, and all credit for QLC+ goes to the [QLC+ team](https://www.qlcplus.org/).

---

## Start here

- **Install it.** Download the app for macOS, Windows or Linux and double-click it. [[Installing and updating]] covers the first run of an unsigned app and the update check.
- **Learn the idea.** [[Show in Progress]] explains how one open show serves every tool, with a History you can undo and a single *Save as new file…*.
- **Follow an example.** [[Tutorial Big Venue to Pub|From a big-venue show to a pub show in 30 minutes]] walks through the *adapt* route on a real show, with screenshots.
- **Look up a word.** [[Words used here]] explains each lighting and QLC+ word in one sentence.
- **Know what QLC+ already does.** [[Swiss Knife and QLC]] says, tool by tool, what QLC+ has built in (Fixture Remap, palettes, channel modifiers, the Show Wizard), when to use it, and what Swiss Knife adds.
- **Let Claude help.** [[Connect Claude to Swiss Knife]] shows how to connect Claude Desktop or Claude Code, what Claude can reach (only the folders you list and Swiss Knife itself), and what to ask.

## How the screens work

The side menu and the cards on the Start screen use the same six groups, numbered 1 to 6. Hovering a card lights up its tools in the menu. Under the tools, **Settings** folds open: the files in use, the colours (dark, grey or light), the language, the update check, **Connect to Claude** and the session file. It stays open or closed as you leave it.

Every tool works on the [[Show in Progress]]. Every screen follows the same layout: a short description at the top with a **?** that opens the tool's page in this wiki, the work area, and the main button at the bottom right, usually **✓ Apply to the show**. A footer next to the button says what Apply will change, for example *Apply will −6 fixtures · −11 functions · ✓ no new Doctor errors*.

For jobs that need several tools, the Start screen offers guided routes: *New show*, *Adapt a show to a new venue*, *Get ready for the gig*, *Finish a QLC+ wizard show*, *Upgrade a show to QLC+ 5.3* and *Do it again with a profile*. A route lists its steps above the tools. You can take any step in any order. See [[Show in Progress#guided-routes]] and [[Show Profiles]].

**⌘K** (Ctrl+K on Windows and Linux) opens *Go to…*. It lists the tools you used last at the top. Type a few letters to open a tool or run an action: undo, History, save, a route, a saved profile, the Doctor's check, the colours or this tool's help.

---

## The tools

### 1 · New show

| Tool | What it does |
|---|---|
| [[Quick Start]] | From your fixtures to a ready-to-run workspace with looks, effects and PANIC RESET. Naming and VC style can be copied from a show you like. |
| [[Fixture Configurator]] | Place your rig on a 2D stage, assign DMX addresses and save a workspace. **Open it as the show** continues in the other tools. |

### 2 · Adapt a show

| Tool | What it does |
|---|---|
| [[Rig Reducer]] | Keep the fixtures of a smaller rig. Values, groups, empty functions and their buttons are cleaned up, and you can re-patch. |
| [[Function Porter]] | Bring looks, chasers and effects, with their VC buttons and key or MIDI bindings, from another show. It also copies fixtures, groups and meshes. Other fixture types are translated by capability, and 14 fixtures can fan in to 6. The mapping can be saved for the next show. |
| [[Copy Colours]] | Give a light the colours another light shows, in every look. It keeps its own brightness, and different models are translated (RGB, RGBW, colour wheel). |
| [[Brightness]] | Scale the master dimmer of a fixture type across every scene, from 0 to 200%. Looks that take their dimmer from a QLC+ Dimmer palette can follow too. |

### 3 · Create

| Tool | What it does |
|---|---|
| [[Look Builder]] | Looks and effects for your fixture groups in the QLC+ 5.3 wizard's families: colours, gobos, strobes, chasers, movement effects and matrices, each greyed out when a group can't do it, with buttons on a page per group. Every look sets every channel. |
| [[VC Visual Editor]] | The Virtual Console as a canvas. Add and wire widgets, pages, label panels, screen sizes, templates and the setlist CueList. Align, distribute and sort. |
| [[Stage and Meshes]] | The 3D stage from above and from the front. Place band members and set pieces, aim fixtures at a mesh, hide meshes, and make and edit fixture groups. |
| [[Community Library]] | Share VC templates, palettes, look presets, naming profiles, VC styles and Show Profiles as one plain file, and install what other people shared. Everything is checked first, and nothing goes over the network. |

### 4 · Run the show

| Tool | What it does |
|---|---|
| [[Setlist Manager]] | Tonight's songs from a text file, the clipboard or a CSV, matched to functions with fades, in the setlist CueList. Setlist PDFs and a tablet page. |
| [[Song Builder]] | Builds a song's Show from a table of parts (a look, a length and a repeat each) with one music track that is never cut. |
| [[Trigger Manager]] | Every keyboard and MIDI binding in one table, with the input device of each universe and a MIDI simulator. Finds clashes and gaps, and shifts MIDI addresses in bulk. |
| [[Dictionary Manager]] | A description for every function, shown in the other tools. Swiss Knife drafts them from the show, and Claude can write them. |
| [[Tablet on stage]] | Put tonight's setlist on a tablet for the band: the cue playing now and the next one, a card for each song (tuning, tempo, who starts), a Next song banner and a view for each player. Live from QLC+, or one simple page with no network. |
| [[QLC Stage Monitor]] | The companion app for the gig: serves the Tablet on stage page, says whether QLC+ is ready, shows the QR code and prints the setlist. |
| [[Cabling]] | Plans the DMX cables with the kit you own: chains, cables, adapters and terminators, a plot, a pick list and a label per cable for the crew. |
| [[Test Shows]] | Cleaned-up shows to try the tools on, and which QLC+ version each was written by. |

### 5 · Check and fix

| Tool | What it does |
|---|---|
| [[Workspace Doctor]] | Finds duplicate IDs, broken references, scenes that leave channels unset, strobe left on, a PANIC RESET that cannot reset, dead MIDI inputs and more, and fixes what you tick. It also gates every export that rebuilds a show. |
| [[Wizard Repair]] | Finishes a show made by the Show Wizard of QLC+ 5.3: the effects it lost, buttons for what is off the console, group grids that follow the stage, palettes that do nothing on some fixtures, a PANIC RESET on every page. |
| [[Upgrade Older Shows|Upgrade to QLC+ 5.3]] | Gives a show made with QLC+ 5.0 to 5.2 what QLC+ 5.3 offers: folders, palettes named like the Show Wizard's, an All Fixtures group, positions for moving heads, a page per group with XY pads, locked fixtures. Your looks keep every channel. |
| [[Compare]] | The open show next to another one, by what they do: patch, groups, looks, chasers, VC pages and setlist. |
| [[ID Browser]] | Every function and VC widget in sortable, filterable tables, with CSV and PDF export. |

### 6 · Document

| Tool | What it does |
|---|---|
| [[Show Paperwork]] | The paper for each reader: a tech rider for the venue, a crew checklist, a patch sheet with DIP-switch diagrams, and a show book for you, with a stage plot. PDF or CSV. It replaces [[Show Book]], [[Setup Checklist]] and [[Tech Rider]]. |

---

## More pages

- [[Words used here]]: every lighting and QLC+ word in one sentence, from *address* to *universe*.
- [[Swiss Knife and QLC]]: what QLC+ already does by itself, when to use it, and what each Swiss Knife tool adds.
- [[Show in Progress]]: one show for every tool, with apply, History, undo and one save with one report.
- [[Recipe]]: every change since you opened the show, saved next to it. The command line replays it to the same file.
- [[Show Profiles]]: the changes of one show, done again on another show, in the app or from the command line.
- [[Connect Claude to Swiss Knife]]: connect Claude Desktop or Claude Code. Claude gets only the folders you list and Swiss Knife itself, and it always saves a new file.
- [[Claude Tools]]: every tool Claude can use, with its arguments and an example. Claude reads the same text.
- [[Installing and updating]]: the packages, the update check and *Update and restart*.
- [[Language]]: the interface in English, Italian, French, German, Spanish, Portuguese, Japanese or Chinese, and how to fix a translation or add a language.
- [[Sessions and Files]]: session files (`.qsk`), the Start screen, recent files and how loading and saving work.
- [[Troubleshooting]]: common problems and what to do about them.

---

## Running from the sources

The packages are the easy way. If you prefer the sources, you need Python 3.8 or newer and Flask. pywebview is optional and gives you a native window.

```bash
git clone https://github.com/giopas/qlc-plus-swiss-knife-tool-script.git
cd qlc-plus-swiss-knife-tool-script
bash run.sh
```

`run.sh` creates the virtual environment on the first run, installs Flask and starts the app. On Windows, or to set it up by hand, follow the install section of the [README](https://github.com/giopas/qlc-plus-swiss-knife-tool-script#install-and-run).

The app opens at `http://localhost:5731`. Use the red **Quit** button at the bottom of the sidebar to stop it cleanly. It asks first if the session has unsaved changes. In a terminal, press `Ctrl+C`.

Launchers are in the `launchers/` folder: `create-macos-app.sh` builds a `.app` for the Dock, `QLC_Swiss_Knife.bat` starts the app on Windows without a console window, and `qlc-swiss-knife.desktop` adds it to a Linux menu.

## Loading a workspace

On the Start screen, drag a `.qxw` workspace or a `.qsk` session file onto the window, or use **Open Workspace** and **Open Session**. The last five files you opened are listed as recents. **Open…** in the header works from every tool. In a plain browser without a native file dialog, paste the full path into the path field on the Start screen.

## File safety

Every tool page has a coloured footer that says what it writes. Tools that change the show in progress change a working copy in memory, and **Save as new file…** writes `<name>_v<N+1>.qxw` with a report. Quick Start and Fixtures create a new `.qxw`. Show Paperwork, the ID Browser and the Dictionary only read the show. No tool overwrites the file you opened.

The app listens on `127.0.0.1` only, so other computers on your network cannot reach it.
