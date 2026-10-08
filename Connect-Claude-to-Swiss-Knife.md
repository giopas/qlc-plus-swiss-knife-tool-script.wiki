# 🔌 Connect Claude to Swiss Knife

*New in 2.9.* Once connected, you can **talk to Claude about your shows** and Claude uses the Swiss Knife tools to do the work: open a show, check it with the Doctor, shrink a rig, port functions from another show, build looks and chasers, edit the Virtual Console, turn a setlist into a chaser, compare two shows, **draft the Dictionary descriptions** — and save the result as a **new file**.

You do not need to know what MCP is. It is just the way Claude Desktop (or Claude Code) is allowed to start Swiss Knife in the background and ask it to do things. You set it up once.

## The rules Swiss Knife keeps

- Claude only sees the **folders you list**. Nothing else on your computer can be opened or written.
- Claude saves its work as a **new file** (`Show_v2.qxw`, then `_v3`…) with the usual report and the [[Recipe]]. **Your original is never changed**, and no file is ever overwritten.
- Every change is a step in the [[Show in Progress]] History, so it can be undone, and the recipe can replay the whole session to the same file.
- Claude reads your show only through what the tools answer (names, counts, findings) — never the raw file — and only inside your Claude conversation.
- The same safety checks as in the window apply: a change that would make the Doctor report new errors is refused, and Claude is told why.

## What you need

- Swiss Knife 2.9 or later (installed app, or run from the sources).
- **Claude Desktop** (the Claude app for Mac or Windows, signed in) — or Claude Code.

## Set up, step by step (Claude Desktop) — one click

1. **Install and start Swiss Knife once**, from the place where you keep it (on a Mac: the Applications folder). It leaves a small note for Claude about where it is, so Claude finds it again even after an update or a move.
2. In Swiss Knife, in the left menu, click **🔌 Connect to Claude**, then **⬇ Connect Claude Desktop**.
3. **Claude Desktop opens an install window** for "QLC+ Swiss Knife". Under *Folders with your shows* add the folder (or folders) where you keep your shows — one folder is enough, its subfolders are included. Click **Install**.
4. Done. In a new chat in Claude Desktop, ask: *"Which shows do you see in my Swiss Knife folders?"* To change the folders later: Claude Desktop › *Settings › Extensions › QLC+ Swiss Knife*.

The button makes a small file named `QLC-Swiss-Knife-<version>-claude.mcpb` in your **Downloads** folder and opens it. You can also take the same file from the **release page** on GitHub (it is attached to every release) and double-click it — or send it to a friend who has Swiss Knife installed. It contains no show and no Swiss Knife code, only the connection.

If Claude Desktop does not open by itself, find the `.mcpb` file in Downloads and double-click it, or drag it into Claude Desktop's *Settings › Extensions* window.

## Other ways to connect

These are for Claude Code, for running Swiss Knife from the sources, or if the one-click way is not for you. Both use the **🔌 Connect to Claude** card: **+ Add a folder…** first, then:

**Claude Desktop, with one command.** From the Swiss Knife folder (Mac/Linux; use the same Python you start the app with):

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

It makes a backup (`claude_desktop_config.json.bak-swissknife`) and adds the entry next to your other servers; nothing else in the file is touched. Then quit and reopen Claude Desktop (⌘Q on a Mac).

**Claude Desktop, by hand.** In Claude Desktop open **Settings › Developer › Edit config**. This does *not* open an editor: it opens a Finder window with `claude_desktop_config.json` selected. Open the file with a plain-text editor (in TextEdit first choose *Format › Make Plain Text*, otherwise the quotes turn curly and the file stops working). Find the line `"mcpServers": {` and paste the inner `"qlc-swiss-knife": { … }` part of the card's snippet right after that `{`, **followed by a comma**. Do not paste the outer `{ "mcpServers": …` lines again. Save, then quit and reopen Claude.

What goes into the file looks like this (yours has your own paths):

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

On Windows the command is `QLC Swiss Knife MCP.exe` in the install folder. Run from the sources it is your Python and `app.py --mcp`.

**Claude Code:** run the single line the card shows under *Claude Code* in a terminal, once.

The Swiss Knife window does not need to be open: Claude starts the server itself when it needs it. It is its own session — the show Claude is working on is not the one in your window. Claude's result is a file you open afterwards.

## How to ask

Name the show (Claude can find it in your folders), say what you want, and say it should **save a new file** when you are happy. Claude asks before it saves if you tell it to *"show me first"*. Some examples to copy and adapt:

### Check and clean a show

> *Open Festival_14fix in my shows folder. Run the Doctor and tell me in plain words what is wrong. Fix what can be fixed safely and save it as a new file.*

Claude opens the show, lists the findings (counts and the first ones), applies the fixes, tells you the counts before and after, and saves `Festival_14fix_v2.qxw` with its report.

### Make a smaller rig for a smaller venue

> *Open Festival_14fix. I only have six fixtures at the pub: 6, 7, 8, 9, 11 and 12. Show me what would be removed first, then do it, rename fixture 6 to "DR: Drums", fix what the Doctor finds, and save.*

### Add looks and chasers

> *In Pub_6fix add an amber/blue look and a red ping-pong chaser at 120 bpm on all fixtures, with buttons on a page called Looks. Then save.*

### Bring scenes from another show

> *Open Pub_6fix. From Festival_14fix take the first three scenes (and what they need) and put them in this show. Then save.*

### Turn a setlist into a chaser

> *Open Pub_6fix. My setlist for tonight is: Song A, Song B, Song C. Match them to the functions of the show, show me what matched and what did not, and when I say OK build the chaser.*

### Compare two versions

> *Compare Pub_6fix_v3 with Pub_6fix and tell me what changed, in a few sentences.*

### Write the Dictionary — descriptions of your functions

The [[Dictionary Manager]] keeps a plain-language description for every function ("Warm front wash, verses"). Claude can **draft them for you**, from the function names, types, the Virtual Console buttons that start them, and what is inside (the steps of a chaser, how many fixtures a scene uses).

> *Open club_show. Draft the Dictionary descriptions for all the functions that don't have one. Show me the proposal in a table first; I'll correct what's wrong.*

Claude reads the undescribed functions (in batches), writes one short sentence each, and shows you the table. You answer *"1 and 7 are wrong, 7 is the blackout"* — and once you say OK:

> *Good. Store them and save the dictionary.*

The result is `club_show_dictionary.txt` next to the show (or `_v2`… if it exists). Load it in the [[Dictionary Manager]] with **Browse TXT**: it then appears in the Setlist pool, the Trigger Manager and the ID Browser. You can also say *"just do it, don't ask first"*, or *"describe only the chasers"* or *"only what is on the Chorus FX frame"*.

Claude only writes what the names and structure tell it, and says *"unclear"* where it cannot tell — better that than inventing. Read the proposal before you accept it.

### A whole evening, in one go

> *Open Festival_14fix, reduce it to fixtures 6, 7, 8, 9, 11 and 12, run the Doctor and fix what it can, add amber/blue looks, then draft descriptions for the new functions, and save the show and the dictionary. At the end give me the report and what I should check in QLC+.*

## Tips

- **Claude cannot see the screen of the app** — it works on files. Open the saved file in Swiss Knife (📂 Open…) and look at the History and the report, as always.
- **Say which fixtures/IDs you mean**, or ask first: *"List the fixtures of the show with their IDs."*
- **Undo is available**: *"Undo the last step"* or *"go back to before the looks were added"*.
- Ask for the **report** or *"what did you change?"* — Claude can read the History.
- **Open the result in QLC+** before the gig, as with any generated file (§ open-check in the wiki *Troubleshooting*).
- Long lists are cut: ask for *"the next batch"* or filter (*"only chasers"*, *"only the ones on the Chorus FX frame"*).

## The tools Claude has

| Tool | What it does |
|---|---|
| `list_shows`, `open_show`, `show_summary` | find and open a `.qxw` in a shared folder; what is open now |
| `doctor_check`, `doctor_fix` | the [[Workspace Doctor]] — findings, and fixing them |
| `rig_fixtures`, `reduce_rig` | the [[Rig Reducer]], with a preview |
| `source_functions`, `port_functions` | the [[Function Porter]] from another show |
| `looks_options`, `build_looks` | the [[Look Builder]] — looks, chasers, their VC buttons |
| `vc_pages`, `edit_vc` | the Virtual Console ([[VC Visual Editor]] operations) |
| `setlist` | a setlist into a chaser ([[Setlist Manager]]) |
| `compare` | [[Compare]] with another show |
| `dictionary_context`, `dictionary_set`, `dictionary_load`, `dictionary_save` | read what the functions are, store descriptions, load/save the Dictionary `.txt` (new file only) |
| `show_history`, `undo`, `redo` | the steps, and going back |
| `save_show` | a **new** `.qxw` in a shared folder, with report and recipe |

## Fewer permission questions

Claude Desktop asks before it uses a tool. Swiss Knife has many small tools, so at first you will see many questions. They are safe to answer with **Always allow**, because the safety is in Swiss Knife itself, not in the question: only your listed folders can be touched, files are only ever created new, and nothing is deleted or overwritten.

- When a question appears, choose **Always allow** (not *Allow once*). It remembers that tool; after a short session you will have allowed the ones you use.
- Swiss Knife tells Claude which tools only **read** (list shows, summary, Doctor check, fixtures, compare, History, Dictionary read…) and which **change** the show in progress. Where Claude Desktop offers it (*Settings › Connectors / Developer › qlc-swiss-knife › tool permissions*), allow the read-only group once, and keep **Save as a new file** and the other changing tools on *Needs approval* if you like to confirm each save.
- Nothing is written to disk except by `save_show` and `dictionary_save`; if you only want to approve those, allow all the others.

## If something does not work

| What you see | What to do |
|---|---|
| **You are lost at the config file** | Use the one-click way instead (**⬇ Connect Claude Desktop**), or the command. In *Settings › Developer* the list only shows servers Claude has already started; after you add yours and restart, it appears there next to the others, with a *running* badge. |
| **The connection file installs but Claude says the server stopped** | Swiss Knife was not found: start it once from where it is installed (so it can leave its note), then restart Claude. In *Settings › Extensions › QLC+ Swiss Knife* you can see the log. On Windows it needs the installer or the `.zip` version, which include `QLC Swiss Knife MCP.exe`. |
| **Claude shows "Server disconnected" / Failed** | Open *Settings › Developer › QLC+ Swiss Knife › View logs*; Swiss Knife's own lines start with `[qsk-mcp]`. The launcher also keeps `~/.qlc_swiss_knife/mcp-launcher.log` (what it started, and how it ended). Send both with your report. |
| **qlc-swiss-knife is not in Claude's tool list** | The config file has a typo (a missing comma or brace is the usual one), or Claude was not fully restarted. Paste the file into a JSON checker, save, quit Claude completely and reopen. |
| Claude says it **cannot find the show / "outside the folders shared"** | Add the folder in *🔌 Connect to Claude*. Only listed folders (and their subfolders) are visible. |
| It worked, then **stopped after an update or moving the app** | The path in the config is old. Open the card again, **Copy**, replace the entry in the config file, restart Claude. |
| *"No show is open"* | Ask Claude to open one first (it is one show per conversation). |
| Claude saved **`_v2`** instead of the name you gave | Intended: an existing file is never overwritten. |
| On Windows, a black window flashes | That is `QLC Swiss Knife MCP.exe`, the small console program Claude talks to. It closes by itself. |
| macOS asks to allow the app | Allow it once (right-click › Open the first time, as for the app itself). |

`python app.py --mcp --selftest` (or `"QLC Swiss Knife" --mcp --selftest`) checks that the server starts and answers; `--folder DIR` shares a folder for one run only.
