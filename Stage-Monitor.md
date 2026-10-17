# Stage Monitor

A page for a tablet on stage that shows where the show is: the cue that is playing, in big type, and the next one, live from QLC+. It is made for the player who steps through the setlist with a MIDI pedal and cannot see the laptop. When the setlist changes during the show, a look down is enough to know which song the lights are on.

The page is read-only by default; the pedal stays the controller. Swiss Knife only reads the show. It writes the page and a settings file, never the `.qxw`.

How it fits with the other pages for a tablet:

| | Stage Monitor | Setlist's 📱 Tablet page ([[Setlist Manager]]) | QLC+'s own web page (`qlcplus -w`) |
|---|---|---|---|
| Live from QLC+ | yes | no, you tick songs by hand | yes |
| Needs a network | yes, the tablet and QLC+ on the same one | no | yes |
| What it shows | the current and the next cue, big | the setlists, big | the whole Virtual Console at its desktop layout, scaled down |
| Can it change the show on stage | only in Control mode, with a long press | no | every widget, with a tap |

## Use it

1. Open the show and go to **Stage Monitor** (side menu, 4 · Run the show).
2. Tick the cue lists to show. Each card says where the CueList is (page, frame, frame page), which chaser it plays, how many steps and which keys or MIDI move it. The `#` number is the widget ID the page asks QLC+ about.
3. For each ticked list: a label (the CueList's caption when empty), the mode, the order on the page (↑ ↓), and under **Steps** which steps to show and the name each one gets on the page. Hidden steps are left out of the list and of *Next*, but if the show lands on one it is still shown.
4. On the right, the page: title, text size (S, M, L, XL), dark or high-contrast colours, the next cue, the time, step numbers, and the ports (QLC+ 9999, page 8080).
5. **👁 Preview** opens the page here, connected to the QLC+ on this computer.
6. **⤓ Export the page** writes a folder `stage_monitor` next to the show (or the folder you choose) with `index.html` and `serve_stage.py`.
7. **▶ Serve** shares the folder on the network. The screen shows this computer's addresses and the full address to open on the tablet, for example `http://192.168.2.1:8080/`.

Everything you set is kept in `<show>.stage.json` next to the show, without the version number, so `Gig_v7.qxw` and `Gig_v8.qxw` share it. Lists are matched by widget ID: after you change the show, the screen says which lists are gone and which are new, and Export again keeps your labels.

## On the tablet

- **The dot** in the corner: green connected, amber connecting, red not connected. When the connection drops, the current cue turns grey and a red note says so, and the page tries again by itself (after 1 s, 2 s, then every 5 s). It never shows an old position as if it were live.
- **Several lists** get tabs. The page follows the list that just moved.
- **Stopped**: the step that *Play* would start from has a dashed outline.
- **⛶** goes full screen (on Android; on iPad add the page to the home screen instead).
- **Triple tap on the title** shows the last 30 messages from QLC+, for when something does not move.
- Set a long screen timeout on the tablet: a page served over plain `http` cannot keep the screen on by itself.

**Control mode** adds *Previous* and *Next* at the bottom. They act only after a long press (0.6 s, the button fills up while you hold), so a stray tap or a guitar neck does nothing. There is no jump to a step: in QLC+ 5.3.0 selecting a step while the list plays does not change what plays.

## Before the show (macOS)

The Mac makes its own Wi-Fi network for the tablet, so no router is needed.

1. System Settings → General → Sharing → **Internet Sharing** (the ⓘ button).
2. *Share your connection from*: a wired port (Thunderbolt Bridge or a USB-C Ethernet adapter). *To devices using*: **Wi-Fi**.
3. Set the network name, a password and, if offered, a 5 GHz channel. Switch Internet Sharing on.
4. The Mac is usually `192.168.2.1`; the tablet gets an address by itself.
5. Start QLC+ with web access: `/Applications/QLC+.app/Contents/MacOS/qlcplus5 -w` (QLC+ 5.2: `qlcplus -w`; adapt the path to your build).
6. The first time, allow incoming connections for QLC+ and for Swiss Knife (or Python) when macOS asks.

Things to know:

- Some macOS versions refuse to share from a port with no cable plugged in. Try it at home first; a small USB-powered travel router is the fallback.
- While it shares, the Mac cannot join the venue's Wi-Fi.
- Without Swiss Knife running, serve the page from Terminal in the export folder: `python3 serve_stage.py`.

## Linux and Windows

The exported folder and `serve_stage.py` work everywhere; only the network differs.

| Step | Linux | Windows |
|---|---|---|
| Start QLC+ with web access | `qlcplus -w` | `qlcplus.exe -w` (shortcut target or terminal) |
| Serve the page | `python3 serve_stage.py` | `py serve_stage.py` |
| Without the script | `python3 -m http.server 8080 --directory stage_monitor` | `py -m http.server 8080 --directory stage_monitor` |
| Create the Wi-Fi network | `nmcli device wifi hotspot ifname wlan0 ssid StageMonitor password <password>` (NetworkManager, with DHCP) | Settings → Network & internet → Mobile hotspot, share over Wi-Fi |
| Usual address of the computer | `10.42.0.1` | `192.168.137.1` |
| Firewall | `sudo ufw allow 8080/tcp` and `sudo ufw allow 9999/tcp` (if ufw is on) | Allow Python and QLC+ on **Private** networks at the first prompt; set the hotspot network to Private |
| Address on the tablet | `http://10.42.0.1:8080/` | `http://192.168.137.1:8080/` |

- The Wi-Fi adapter must support access-point mode (most laptop adapters do; `iw list` on Linux).
- Windows' Mobile hotspot may want an internet connection to share on some builds. If it refuses, use a travel router.
- Any other web server (nginx, Caddy, IIS) works too: it only has to serve the `stage_monitor` folder on the network.

## Checklist at home

- [ ] Wi-Fi from the computer on, the tablet joins, the address shown in Swiss Knife opens the page.
- [ ] A press on the pedal moves the highlight at once (well under a second).
- [ ] Tablet Wi-Fi off and on: the page comes back by itself.
- [ ] Quit QLC+ and start it again: the page comes back by itself.
- [ ] Two hours with the screen on: the page and QLC+ still agree.

## How it works

The page talks to QLC+ directly over QLC+'s web socket (`ws://<computer>:9999/qlcplusWS`); Swiss Knife does not sit in between. The page asks QLC+ for each list's status every 2 seconds and QLC+ tells it at once when a list moves. QLC+ 5 sends those messages only after its own web page has been drawn once, so the stage page asks for it (`/vc.json`) when it connects. The details are in `docs/STAGE_MONITOR_PROTOCOL.md` in the repository, and `tools/stage_probe.html` logs every message if you want to look yourself.
