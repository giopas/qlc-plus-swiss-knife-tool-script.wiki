# Connect Claude to Swiss Knife

> **In one minute.** Connect Claude to Swiss Knife once, and you can ask Claude in plain words to work on your shows: start a new show from a list of fixtures, open a show, run the Doctor, shrink a rig, build looks, write the Dictionary. Claude uses the same tools you do, on the folders you list, and it saves new files only. Example: *Open Festival_14fix, run the Doctor and fix what is safe, save it as a new file.*

*New in 2.9.* Once Claude is connected, you can ask it in plain language to work on your shows, and it uses the Swiss Knife tools to do it. It can open a show, run the Doctor, shrink a rig, port functions from another show, build looks and chasers, edit the Virtual Console, turn a setlist into a chaser, compare two shows, and write the Dictionary descriptions for your functions. The result is always saved as a new file.

*New in 3.19.* Claude can also start from nothing. Tell it which fixtures you have, and it finds their definitions, makes the patch, the groups, the functions and the Virtual Console (the same show the [[Quick Start]] makes) and saves it as a new file. The folder can be empty, or not exist yet: Claude makes it inside a folder you shared. Then it carries on with the other tools, as with any show.

You do not need to know what MCP is. It is the way Claude Desktop (or Claude Code) starts Swiss Knife in the background and asks it to do things. You set it up once.

## Before you start

- Swiss Knife installed and started once.
- Claude Desktop or Claude Code.
- The folders you are happy for Claude to use. Anything outside them is refused.

## What Claude can and cannot reach

Through this connection Claude gets two things: the folders you list, and the Swiss Knife tools. Nothing else on your computer is reachable this way. It cannot browse your disk, run commands, open other programs or use the network on your behalf.

- **Folders.** Claude can open `.qxw` files (and the other shows and dictionary files a tool asks for) only inside the folders you chose, and their subfolders. A path outside them is refused, including paths that try to climb out with `../`.
- **Writing.** The only things written are new files: a show made from scratch (`Club_night_v1.qxw`) with the fixture definitions QLC+ does not have next to it, the show (`Show_v2.qxw`, then `_v3`), its report, its recipe, and a dictionary `.txt`. When you ask for a new show in a folder that does not exist yet, that folder is made, always inside one you shared. An existing file is never overwritten or deleted, so the show you opened stays as it was.
- **QLC+'s fixture library.** To find a fixture by name, Claude can look through the definitions that come with QLC+ and the ones you made in QLC+'s Fixture Editor. It only reads them and never changes them.
- **Reading.** Claude does not receive the raw file. It receives what the tools answer: names, counts, findings, short facts about each function. Those answers become part of your conversation with Claude, the same as anything you paste into a chat.
- **Same checks as the window.** A change that would leave the Doctor with new errors is refused here too, and Claude is told why.
- **Undo.** Every change is a step in the [[Show in Progress]] History, so it can be undone, and the recipe can replay the whole session to the same file.

You can narrow or end this at any time: change the folders in Claude Desktop under *Settings › Extensions › QLC+ Swiss Knife*, or uninstall the extension there.

## Set up (Claude Desktop, one click)

1. Install Swiss Knife and start it once, from the place where you keep it (on a Mac, the Applications folder). It leaves a small note for Claude saying where it is, so Claude still finds it after an update or a move.
2. In Swiss Knife, open **Settings** at the bottom of the side menu, click **Connect to Claude**, then **⬇ Connect Claude Desktop**.
3. Claude Desktop opens an install window for QLC+ Swiss Knife. Under *Folders with your shows*, add the folder or folders where you keep your shows, then click **Install**.
4. Open a new chat and ask: *"Which shows do you see in my Swiss Knife folders?"*

The button writes a small file called `QLC-Swiss-Knife-<version>-claude.mcpb` to your Downloads folder and opens it. The same file is attached to every release on GitHub, so you can double-click that one instead, or pass it to a colleague who has Swiss Knife installed. It holds no show and no Swiss Knife code, only the connection.

If Claude Desktop does not open by itself, double-click the `.mcpb` file in Downloads, or drag it into *Settings › Extensions*.

To reinstall after a change, remove the extension under *Settings › Extensions* first, then click the button again.

## Other ways to connect

These are for Claude Code, for running Swiss Knife from the sources, or if you prefer to edit a file. Add the folders in the **Connect to Claude** card first (**+ Add a folder…**).

**Claude Desktop with one command.** From the Swiss Knife folder (Mac or Linux), using the same Python you start the app with:

```bash
python3 - <<'EOF'
import json, os, shutil, sys
cfg = os.path.expanduser("~/Library/Application Support/Claude/claude_desktop_config.json")
shutil.copy(cfg, cfg + ".bak-swissknife")
d = json.load(open(cfg))
d.setdefault("mcpServers", {})["qlc-swiss-knife"] = {"command": sys.executable, "args": [os.path.abspath("app.py"), "--mcp"]}
json.dump(d, open(cfg, "w"), indent=2)
print("added:", d["mcpServers"]["qlc-swiss-knife"])
EOF
```

It backs up the file as `claude_desktop_config.json.bak-swissknife`, adds the entry next to your other servers and touches nothing else. Then quit Claude Desktop (⌘Q on a Mac) and reopen it.

**Claude Desktop by hand.** Open *Settings › Developer* and click **Edit config**. That opens a Finder window with `claude_desktop_config.json` selected, not an editor. Open the file in a plain-text editor. In TextEdit, choose *Format › Make Plain Text* first, or the quotes turn curly and the file stops working. Find the line `"mcpServers": {` and paste the inner `"qlc-swiss-knife": { … }` part of the card's snippet right after that brace, followed by a comma. Do not paste the outer `{ "mcpServers": …` lines again. Save, quit and reopen Claude.

What goes into the file looks like this, with your own paths:

```json
{
  "mcpServers": {
    "qlc-swiss-knife": {
      "command": "/Applications/QLC Swiss Knife.app/Contents/MacOS/QLC Swiss Knife",
      "args": ["--mcp"]
    }
  }
}
```

On Windows the command is `QLC Swiss Knife MCP.exe` in the install folder. Run from the sources, it is your Python and `app.py --mcp`.

**Claude Code.** Run the single line the card shows under *Claude Code*, once, in a terminal.

The Swiss Knife window does not need to be open. Claude starts the program itself when it needs it, in its own session. The show Claude works on is not the one in your window; you open the saved file afterwards.

## Why only Claude for now

Swiss Knife connects to Claude because Claude Desktop and Claude Code can start a program on your own computer and talk to it there. That is what keeps the limits described above in place: Swiss Knife runs on your machine, opens only the folders you listed and writes only new files. Your show files stay on your computer, and Claude receives only what the tools answer. The work counts against your usual Claude plan, with no separate bill.

The Gemini app (Gems included), and potentially also ChatGPT, run on their makers' servers. As of October 2026 they can add outside tools only from an address on the internet, so they cannot start Swiss Knife on your computer or reach your show folders. Making that possible would mean putting your computer and your shows online behind a login. For a lighting tool that is too much risk and upkeep, so it is not planned.

You can still ask those assistants general QLC+ questions. If one of them writes show XML for you, keep in mind that it skipped the Doctor, the History and the recipe, and check the file in QLC+ before a gig.

Some programs that run on your computer can also start local tools like this one, for example Gemini CLI and some code editors. They may work with the same command shown under *Claude Desktop by hand* (the program with `--mcp`). That has not been tested and is not supported yet. Keep the cost in mind too: since June 2026, Gemini CLI on a personal account works with an API key billed per use, not with a Gemini subscription. If you try it, a short note on the forum or a GitHub issue helps.

## How to ask

Name the show, say what you want, and say whether Claude should save. Adding *"show me first"* makes it stop and wait for you. Some requests to copy and adapt:

**Check and clean a show**

> Open Festival_14fix in my shows folder. Run the Doctor and tell me in plain words what is wrong. Fix what can be fixed safely and save it as a new file.

Claude lists the findings, applies the fixes, reports the counts before and after, and saves `Festival_14fix_v2.qxw` with its report.

**Start a show from scratch**

> In my Shows folder, make a new show called Club night: four RGB PARs from Generic, two Eurolite slim spots hanging at 3 metres, and a stage 8 by 5 metres. Put the PARs in a group called Front. Show me the patch before you create it.

Claude looks the fixtures up, tells you which definition and mode it picked, and shows you the patch. When you say OK it writes `Club_night_v1.qxw`. You can go on straight away: *"Now add a warm look and a blue look with buttons, then save."*

**Make a smaller rig for a smaller venue**

> Open Festival_14fix. I only have six fixtures at the pub: 6, 7, 8, 9, 11 and 12. Show me what would be removed, then do it, rename fixture 6 to "DR: Drums", fix what the Doctor finds, and save.

**Add looks and chasers**

> In Pub_6fix add an amber and blue look and a red ping-pong chaser at 120 bpm on all fixtures, with buttons on a page called Looks. Then save.

**Bring scenes from another show**

> Open Pub_6fix. From Festival_14fix take the first three scenes, with whatever they need, and put them in this show. Then save.

**Turn a setlist into a chaser**

> Open Pub_6fix. Tonight's setlist is Song A, Song B, Song C. Match the songs to the functions of the show and show me what matched and what did not. When I say OK, build the chaser.

**The same job on many shows**

> In my Venues folder, upgrade every show to QLC+ 5.3.1 (only the cross-universe step), fix what the Doctor fixes by default, and tell me what is left in each. Don't save yet.

Claude uses the `batch` tool: it opens each show in turn, runs the same steps and gives back one short table, one line per show. Nothing is written until you say so. When the table looks right, say *"now save them"*: each show that changed is saved as a new file with its report and recipe, next to the original. A show where a step fails is skipped and named; the others go on. See [Many shows at once](#many-shows-at-once).

**Compare two versions**

> Compare Pub_6fix_v3 with Pub_6fix and tell me in a few sentences what changed.

## The Dictionary

The [[Dictionary Manager]] keeps a plain description for each function ("Warm front wash, verses"). Claude can write them. For each function it sees the name, the type, the Virtual Console button that starts it, the chasers and scripts that use it, and what is inside it: the steps of a chaser and the colours they show, the colours of a scene read from the fixture definitions, what a script starts and stops.

The easiest way is the **Ask Claude…** button in the Dictionary. It opens a window with the request already written for the show you have open; you choose what Claude writes, copy it and paste it in Claude Desktop. You can also write it yourself:

> Open club_show. Write the Dictionary descriptions for the functions that have a button, let the draft cover the rest, and show me your lines as a table before you store anything.

Claude stores its own lines, asks Swiss Knife for a first draft of everything else (`draft_missing`) and names the helper steps ("Step 3 of Color Fade. Red on the band pair"). You correct what is wrong, say OK, and Claude saves `club_show_dictionary.txt` next to the show, or `_v2` if that name is taken. Load it in the Dictionary with **Load dictionary…**.

Claude writes only what the names and the structure support. Read the table before you accept it. You can also say *"just do it, don't ask first"*, or limit it: *"only the chasers"*, *"only the Chorus FX frame"*.

## Many shows at once

Without `batch`, Claude opens a show, calls a tool, reads the whole answer, calls the next tool, and does it again for the next show. With ten shows that is slow and long answers fill the chat. `batch` takes the list of shows and the list of steps once, does all of it inside Swiss Knife and answers with a table.

It stays as predictable as one show at a time:

- The steps are the same tools Claude calls one by one, with the same arguments. A batch cannot open, save or delete anything by itself: opening each show and saving it as a new file is done by `batch` the way `open_show` and `save_show` do it.
- Shows run in the order of their paths, at most 50 per batch, so the same request gives the same result.
- `save` is off unless asked. Try it, read the table, then save.
- Every saved file has its recipe next to it. The recipe rebuilds that file byte for byte, so you can always check what a batch did to a show.
- Fixture and function IDs differ from show to show. Steps that need no ID (the Doctor's default fixes, the upgrade steps, new looks for *all*) are the ones that fit a batch.

## Scripts with Claude Code

For a job `batch` cannot describe (*"list every chaser slower than 60 BPM in all my shows"*, *"which shows use fixture model X?"*), Claude Code can write a short Python script that calls the same tools. Run it from the sources, in the repository folder:

```python
from core.sk_api import SwissKnife
sk = SwissKnife()                    # the folders of Connect to Claude
for s in sk.list_shows(limit=200)["shows"]:
    sk.open_show(path=s["path"])
    print(s["name"], sk.doctor_check()["by_code"])
```

Each tool is a function with the same name and arguments (`sk.doctor_fix()`, `sk.save_show(where=...)`), `SwissKnife.help("batch")` prints the guide, and a refusal raises `SwissKnifeError` with the text Claude would read. The rules are the same as for the connection, because the script goes through the same door: only your folders, new files only, the Doctor before saving, a recipe with every saved file. The script itself is ordinary code that Claude Code runs on your computer, so Claude Code asks you before running it, as it does for any command.

To let Claude Code know about it, copy `docs/claude-code/SKILL.md` from the repository to `.claude/skills/swiss-knife/SKILL.md` in the folder where you use Claude Code.

## Ready requests and Claude's guide

The connection offers Claude Desktop a few ready requests: *Start a new show from scratch*, *Write the Dictionary of a show*, *Check and fix a show*, *Adapt a show to fewer fixtures*, *Buttons for looks that have none* and *A tablet page for the stage* (the [[Tablet on stage]]). Each asks for the show (for a new show, the fixtures and the folder; for the smaller venue, the fixtures to keep) and fills in the rest.

Claude also has a `guide` tool. It answers with the arguments, the answer and an example for any tool, and with the usual sequences of tools for a job. Claude reads it when it is unsure how to call a tool, so you do not need to explain the tools yourself. The same text is on the wiki page [[Claude Tools]].

## Tips

- Claude works on files and cannot see the Swiss Knife window. Open the saved file with **Open…** and look at the History and the report as usual.
- Give fixture numbers or ask first: *"List the fixtures of the show with their IDs."*
- Undo works: *"Undo the last step"* or *"go back to before the looks were added."*
- Ask for the report: *"What did you change?"* Claude can read the History.
- Open the result in QLC+ before the gig, as with any generated file.
- Long lists are cut. Ask for the next batch, or filter by type or frame.

## Fewer permission questions

Claude Desktop asks before it uses a tool, and Swiss Knife has many small ones, so you will see a lot of questions at first. Choosing **Always allow** is reasonable, because the limits live in Swiss Knife and not in the question: only your folders, only new files, nothing deleted or overwritten. The one exception is a page from an earlier [[Tablet on stage]] export: Claude's tool stops and names the files, asks you, and replaces them only after you said yes. Files the Stage Monitor did not write are never replaced.

Each tool also tells Claude whether it only reads or whether it changes the show in progress. Reading tools are the guide, the show list, summary, Doctor check, fixtures, source functions, looks options, Virtual Console pages, compare, Dictionary read and History. Where Claude Desktop lets you set permissions per tool (*Settings › Extensions › QLC+ Swiss Knife*), you can allow the reading group once and keep **Save as a new file**, **Dictionary: save as new file** and **Batch** on *Needs approval*. Those three are the only tools that write to disk (Batch only with `save` on).

## The tools

Every tool, with its arguments and an example, is on [[Claude Tools]]. In short:

| Tool | What it does |
|---|---|
| `guide` | How to use any tool, and the usual sequences |
| `list_shows`, `open_show`, `show_summary` | Find and open a `.qxw` in a shared folder, and say what is open |
| `doctor_check`, `doctor_fix` | The [[Workspace Doctor]]: findings, and fixing them |
| `rig_fixtures`, `reduce_rig` | The [[Rig Reducer]], with a preview |
| `source_functions`, `port_functions` | The [[Function Porter]], from another show |
| `looks_options`, `build_looks` | The [[Look Builder]]: looks, chasers and their buttons |
| `vc_pages`, `edit_vc` | The Virtual Console ([[VC Visual Editor]] operations) |
| `setlist` | A setlist into a chaser ([[Setlist Manager]]) |
| `compare` | [[Compare]] with another show |
| `dictionary_context`, `dictionary_set`, `dictionary_load`, `dictionary_save` | Read what the functions are, store descriptions, load and save the Dictionary `.txt` (new file only) |
| `show_history`, `undo`, `redo` | The steps so far, and going back |
| `save_show` | A new `.qxw` in a shared folder, with report and recipe |
| `batch` | The same steps on many shows, one short table back ([Many shows at once](#many-shows-at-once)) |

## Is this computer online?

The dot beside **Connect to Claude** and **Check now** (under **Settings** in the side menu), and in the Connect to Claude card, says whether Claude can be reached:

| Dot | Means |
|---|---|
| green | claude.ai answers: Claude works |
| orange | this network answers, but claude.ai does not, or only slowly (a venue Wi-Fi with a login page, a firewall): Claude may not work |
| red | this computer is offline |

Claude Desktop needs the internet even when the connection to Swiss Knife is in place: the Swiss Knife part runs on your computer, Claude does not. The check only opens a connection to claude.ai and github.com and closes it; nothing is sent. Click the dot to check again. When the update check fails because the computer is offline, it says so.

## If something does not work

| What you see | What to do |
|---|---|
| Claude says "Server disconnected" or the extension shows *Failed* | Open *Settings › Developer › QLC+ Swiss Knife › View logs*. Swiss Knife's own lines start with `[qsk-mcp]`. The launcher also keeps `~/.qlc_swiss_knife/mcp-launcher.log`, which says what it started and how it ended. Send both with your report. |
| The extension installs but the server stops at once | Swiss Knife was not found. Start it once from where it is installed so it can leave its note, then restart Claude. On Windows you need the installer or the `.zip`, which include `QLC Swiss Knife MCP.exe`. |
| Claude says it cannot find a show, or that a path is outside the shared folders | Add the folder under *Settings › Extensions › QLC+ Swiss Knife* (or in the **Connect to Claude** card for the other ways). Only listed folders and their subfolders are visible. |
| Claude says there are no shows, but the files are in your folder | Claude Desktop may still be running an old copy of Swiss Knife, for example after *Update and restart*. Quit Claude Desktop completely (⌘Q on a Mac) and open it again, then ask once more. If Claude now reports a folder it cannot read, allow access under *System Settings › Privacy & Security › Files and Folders*. |
| It worked, then stopped after moving the app | Start Swiss Knife once from its new place. With the manual config, copy the card's snippet again. |
| "No show is open" | Ask Claude to open one first. A conversation works on one show at a time. |
| Claude saved `_v2` when you gave a name | An existing file is never overwritten, so the next free name is used. |
| You cannot remove the entry under *Settings › Developer* | Entries installed from a `.mcpb` file are removed under *Settings › Extensions*. |
| Claude Desktop does not list qlc-swiss-knife (config file way) | Usually a typo in the file, often a missing comma or brace, or Claude was not fully restarted. Check the file in a JSON checker, save, quit Claude completely and reopen it. |
| On Windows a black window flashes | That is `QLC Swiss Knife MCP.exe`, the small console program Claude talks to. It closes by itself. |

`python app.py --mcp --selftest` (or `"QLC Swiss Knife" --mcp --selftest`) checks that the server starts and answers. `--folder DIR` shares a folder for one run only.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: Show Profile, recipe, History, Workspace Doctor, Claude.
