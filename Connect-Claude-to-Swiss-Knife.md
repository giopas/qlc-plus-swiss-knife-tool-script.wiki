# 🔌 Connect Claude to Swiss Knife

*New in 2.9.* Swiss Knife can work as an **MCP server**, so that Claude (Claude Desktop, Claude Code…) uses the same tools you do: open a show, run the Doctor, shrink the rig, port functions from another show, build looks and chasers, edit the Virtual Console, turn a setlist into a chaser, compare two shows, undo — and save the result.

You keep the control:

- Claude only sees the **folders you list**. Nothing else on your computer can be opened or written.
- Claude saves its work as a **new file** (`Show_v2.qxw`, `_v3`…, never an existing name) with the usual report and the [[Recipe]]. **Your original is never changed.**
- Every change is a step in the [[Show in Progress]] History, so it can be undone, and the recipe replays the whole session to the same file.
- Nothing is sent anywhere by Swiss Knife: the show is read by Claude only through what a tool answers (counts, findings, names — never the raw file).

## Set up (once)

1. In Swiss Knife, under the menu, click **🔌 Connect to Claude**.
2. **+ Add a folder…** and choose the folder (or folders) with your shows. You can remove it again at any time.
3. **Claude Desktop:** open *Settings › Developer › Edit config*, add the snippet the card shows (**Copy**) to `claude_desktop_config.json`, save and restart Claude.
   **Claude Code:** run the one-line command the card shows.

The snippet points Claude at the Swiss Knife program with `--mcp`. It looks like this:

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

On Windows the command is `QLC Swiss Knife MCP.exe` in the install folder (the same program, with a console, which Claude needs to talk to it). Run from the sources it is your Python and `app.py --mcp`. If you move or update the app, open the card again: it always shows the current command.

The window does not need to be open: Claude starts the server itself when it needs it. It is a separate session — the show Claude has open is not the one in your window.

## What Claude can do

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
| `show_history`, `undo`, `redo` | the steps, and going back |
| `save_show` | a **new** file in a shared folder, with report and recipe |

Try: *"Open Festival_14fix in my Shows folder, reduce it to the six fixtures of the pub rig, fix what the Doctor can fix, add amber and blue looks, and save it."* Then look at the report next to the new file — and, if you like, replay the recipe to see the same file come out.

## Good to know

- One show is open per Claude session; opening another starts a new History.
- A tool that Swiss Knife would refuse in the window (the Doctor finds new errors, a fixture mapping is missing) is refused here too, and Claude is told why.
- `python app.py --mcp --selftest` checks that the server starts and answers; `--folder DIR` shares a folder for one run only.
