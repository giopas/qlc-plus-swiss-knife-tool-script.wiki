# Tablet on stage

> **In one minute.** Tablet on stage puts tonight's setlist on a tablet the band can read in the dark. The player with the pedal sees the song playing now and the next one, and every player can see a card for the song: the tuning, the tempo, who starts and how. Example: the drummer counts in four bars, and before the song that needs Drop D the guitarist's tablet shows the tuning change in words and in its own colour.

A page for a tablet on stage. It shows the cue QLC+ is playing now, in big type, and the next one, and it follows QLC+ live. It was made for the player who steps through the setlist with a MIDI pedal and cannot see the laptop: when the order changes during the show, a look down at the tablet says which song the lights are on.

The page only shows by default; the pedal stays the controller. Swiss Knife reads the show to make the page and never changes the `.qxw`.

![The Stage Monitor page while a pedal moves through the setlist, then QLC+ drops out and comes back](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/stage-monitor.gif)

QLC+ itself offers two other ways to follow a show from a tablet. They do other jobs:

| | Stage Monitor | QLC+'s web interface | A QLC+ client |
|---|---|---|---|
| What it is | this page, served from the folder Swiss Knife exports | QLC+'s built-in web server, opened in a browser | a second QLC+ (another computer, or QLC+ for Android) connected to the QLC+ that runs the show |
| How to start it | QLC+ with web access, then Start Stage Monitor | QLC+ with web access, then `http://<computer>:9999` | *Server setup* on the main QLC+, *Client setup* on the other one |
| What it shows | the current and the next cue, big | the whole Virtual Console at its desktop layout, scaled down on a tablet | the whole QLC+ |
| Can a tap change the show | only in Control mode, with a long press | yes, every widget | yes, everything |

QLC+ documents the web interface in [Web Interface](https://docs.qlcplus.org/v5/advanced/web-interface). Its documentation has no page on the client yet; in QLC+ 5 both setups are in the Actions menu under *Network* (*Server setup* and *Client setup*).

## Before you start

- A show with a cue list on its Virtual Console. The Setlist Manager makes one, with a step for each song.
- For the **Live monitor**: QLC+ running with web access on the computer, and a tablet on the same network. The page itself is shown by a small server that Swiss Knife exports.
- For the **Simple page**: nothing. It is one file with no network.
- Swiss Knife reads the show and never changes the `.qxw`. Your choices and the song cards are kept in `<show>.stage.json` next to it.

## Two ways to use it

The screen has two modes, chosen at the top. They do the same job, which is to put the setlist in front of the band on stage, and they suit different nights.

| | Live monitor | Simple page |
|---|---|---|
| What it is | A page that follows QLC+ while the show plays | One `.html` file with every song |
| Needs | QLC+ with web access, the page server and a network | Nothing. Send the file by AirDrop, mail or a cloud drive |
| Shows | The cue playing now and the next one, the song card, the Next song banner | Every song, big. A tap ticks a song off |
| Moves with the pedal | Yes, at once | No |
| Song cards | Yes | Yes, if you tick *with the song cards* when you export |
| Use it when | A player steps through the setlist with a pedal and cannot see the laptop | You want a safe page that cannot fail, or the network is not allowed |

The Setlist Manager's **Tablet page…** button opens this screen in Simple page mode.

## Song cards

A song card is what a player needs to know before a song starts. You write it on the **Song card** tab: pick a song in the list and fill in the fields.

| Field | What to put there | Example |
|---|---|---|
| **Tuning** | The tuning for the song. The list offers the common ones, or type your own | `Drop D` |
| **Tempo** | Shown from the Setlist Manager's BPM for this song. Type your own number to override it | `128` |
| **Starts** | Who starts the song and how | `Drums, 4 bars count-in` |
| **Per player** | A line for each player, up to eight: who, and the pedal or effect setting | `Guitar` and `Delay on, drive off` |
| **Note** | Anything else, a few words | `Capo 2` |

If the show's Dictionary describes the song's function, **Use the Dictionary text** offers that text as a start. **Clear this card** empties it. The card is kept next to the show and is shared by every version of it, so `Gig_v7.qxw` and `Gig_v8.qxw` use the same cards.

## The Next song banner

When the cue list reaches a new song, the tablet shows that song's card in large type for six seconds. If the tuning is different from the song before, the banner says so in words first, for example *TUNING CHANGE from E standard to Drop D*, and also in its own colour. The words are there because colour alone is not enough in a dark room.

## Views by role

Each player can have a page that shows only what that player needs. A view is an address that ends in `?role=` and a word. Three come with the page:

| View | What it shows | Made for |
|---|---|---|
| `?role=commander` | The cue list and the card side by side, with the Previous, Stop and Next buttons | The player with the pedal |
| `?role=band` | A small cue list and a large card | The rest of the band |
| `?role=vocals` | The card alone, with the tempo and the note | The singer |

Add `&who=Guitar` to any of them to show only the guitarist's line. On the **Page** tab you can add a view, rename it, choose its layout and fields, or remove it. Each view shows its name and the word its address ends with: the page address followed by `?role=` and that word. The tablet opens the one you send it, so nobody sets anything up on the tablet.

**Use views by role** (on the **Page** tab) switches them on or off. Off, every tablet shows the same plain page, even when its address ends with `?role=`, and *Send to the tablet* lists only the page address. Your views are kept, greyed, for when you switch them on again.

**Name shown on the tablet.** In the list of cues, the last column changes the name the tablet shows for a step, for example a shorter title. Leave it empty and the tablet shows the name of the cue. QLC+ is not changed.

## Send it to the tablet

On the **Send to the tablet** tab, export the page and serve it. The tab lists the address and a QR code for each view. Point the tablet's camera at the code and the right page opens. The code is made on the computer, so no network is used to make it.

**At the gig, QLC+ Stage Monitor does this job.** *Open in QLC+ Stage Monitor* hands the exported folder to the companion app: it serves the page, says whether QLC+ is ready, shows the addresses and QR codes and prints the setlist, while Swiss Knife can stay closed. See [[QLC Stage Monitor]]. When the app is not installed, the button reads *Get QLC+ Stage Monitor* and **▶ Serve** works as before.

The old name of the Live monitor was the Stage Monitor, and the sections below keep that name.

## Use the live monitor

![The Stage Monitor screen in Swiss Knife](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/19-stage-monitor.png)

1. Open the show and go to **Stage Monitor** (side menu, 4 · Run the show).
2. Tick the cue lists to show. Each card says where the CueList sits (page, frame, frame page), which chaser it plays, how many steps it has and which keys or MIDI notes move it. The `#` number is the widget ID the page asks QLC+ about.
3. For each ticked list, set a label (empty means the CueList's caption), the mode (*Read-only* or *Control*, see below) and its place on the page (↑ ↓). Under *Steps*, untick the steps that are not songs and type the name a step should have on the page. A hidden step is left out of the list and of *Next*; if the show lands on one anyway, the page shows it.
4. On the right: the title, the text size (S to XL), the colours, whether to show the next cue, the time, step numbers and step notes, and the ports (QLC+ 9999, the page 8080).
5. *Preview* opens the page in your browser, connected to the QLC+ on this computer. From the app's own window it opens your default browser; from a browser tab it opens a new tab in that browser.
6. *⤓ Export the page* writes a `stage_monitor` folder next to the show (or in the folder you choose): `index.html`, `serve_stage.py` and **Start Stage Monitor**, the file you double-click at the gig (`.command` on macOS, `.bat` on Windows, `.sh` on Linux). *Show the folder* opens it. See *Exporting again* below for what happens when the folder already has a page.
7. *Open in QLC+ Stage Monitor* opens the folder in the companion app ([[QLC Stage Monitor]]), which serves it and checks QLC+. Or *▶ Serve* shares the folder from Swiss Knife itself. Either way you get this computer's addresses and the full address to type on the tablet, for example `http://192.168.2.1:8080/`.

Your choices are kept in `<show>.stage.json` next to the show, without the version number, so `Gig_v7.qxw` and `Gig_v8.qxw` share them. Lists are matched by widget ID: after you change the show, the screen names the lists that are gone and the new ones, and the next export keeps your labels.

## Step notes

QLC+ lets you write a note on each step of a CueList (the *Note* column in the CueList). It is a good place for what the player needs to know before a song: the key, a capo, who counts in. With *Show step notes* ticked (the default) the page shows each note in small type under the step's name; untick it for a cleaner page. The notes come from the show, so change them in QLC+ and export again.

## Read-only or Control

Each cue list on the page has a mode. It decides whether the tablet can move the show.

| | Read-only (default) | Control |
|---|---|---|
| What the tablet shows | the current and the next cue | the same |
| What the tablet can do | nothing: taps and swipes only scroll the list | three buttons at the bottom: *Previous*, *Stop* and *Next* |
| Who moves the cue list | the pedal, or the operator in QLC+ | the pedal and QLC+ as before, plus anyone holding the tablet |
| When to use it | the usual case: the pedal is the controller and the tablet is a display | there is no pedal, the pedal fails mid-show, or someone without the pedal has to step through the songs |

In Control mode *Previous* and *Next* do exactly what the pedal or the CueList's own buttons in QLC+ do on that list. By default they act only after a 0.6 s press (the button fills while you hold it), so a stray tap or a guitar neck brushing the screen does nothing.

### Safety hold

*Safety hold*, under *The page*, sets how long *Previous* and *Next* must be held: 0.3, 0.6 (the default), 1 or 1.5 seconds, or *Off: a tap acts*. With a hold, skipping several songs takes a hold per song. When the setlist changes mid-show and you have to jump four songs, four taps are quicker than four holds, so choose *Off*. Then a tap acts at once, and anything that touches the screen moves the list too. It applies to every list in Control mode. Export again after changing it.

*Stop* keeps a longer hold in every case: twice the safety hold and never less than 1.2 s. Even with the hold off, a tap on Stop does nothing.

*Stop* (since 3.5.5) is the CueList's own Stop button, so it stops that list the way the Stop button in QLC+ would, with the list's own fade. It needs a longer press, 1.2 s with the default safety hold (see *Safety hold* below). While the list plays or is paused it stops it. While the list is stopped the same button turns green and reads *Start list* (since 3.25.0): hold it and the CueList's own Play starts the list from the selected step, or the first. It never sends Stop to a stopped list, because in QLC+ that would send it back to its first step. If the CueList uses the *Play/Stop/Pause* layout (set in the CueList's properties in QLC+), its second button pauses instead of stopping, and the tablet's button follows: it reads *Pause*, then *Resume*.

The buttons cannot play a different list, stop the other lists or jump to a step: in QLC+ 5.3.0 selecting a step while the list plays does not change what plays, so the page leaves it out. There is no blackout button either: QLC+ 5's web connection has no blackout command, only Virtual Console buttons set to *Blackout*, and those can get out of step with the real blackout.

Read-only is the safer choice when the tablet stands where people can reach it. Choose Control for one list when you want a backup for the pedal.

## Exporting again

Export again whenever the setlist or the step names change. When the folder already has a page from an earlier export, Swiss Knife lists the files and asks before replacing them. Choose *Cancel* to keep the earlier page.

This is the only place where Swiss Knife writes over files. Everywhere else it writes new files and never replaces one (a changed show is saved as `<name>_v<N+1>.qxw`). The exception is limited:

- only `index.html`, `serve_stage.py` and the Start Stage Monitor files are replaced, and only when the Stage Monitor wrote them itself; a folder with another `index.html` in it is refused;
- the show and every other file in the folder are never touched;
- Claude can replace them too, but its tool stops and names the files first, and it calls again only after you said yes.

The settings file `<show>.stage.json` next to the show is also the Stage Monitor's own. Swiss Knife saves it whenever you change a setting on the screen, without asking, because it holds nothing but those settings.

## Colours

| Choice | What it looks like |
|---|---|
| Dark | Dark grey, the current song on a yellow band, the next one in blue. |
| High contrast | Black and white, the current song on a bright yellow band. |
| Black, white song | A black screen. Only the current song is lit, in white; the rest is dark grey. |
| Black, grey song | The same with the current song in grey, for the darkest stage. |

The two black choices are for shows where a bright tablet would show in the audience's photos or spill onto the band. Turn the tablet's own brightness down as well; the page cannot do that.

![The page in Black, white song](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/21-stage-page-black.png)

## On the tablet

The dot in the corner is green when the page is connected, amber while it connects and red when it is not. When the connection drops, the current song greys out and a red note says so. The page tries again after 1 s, 2 s and then every 5 s, so it never shows an old position as if it were live.

With several lists the page has tabs, and it switches to the list that just moved. When a list is stopped, the step that *Play* would start from has a dashed outline.

⛶ makes the page full screen on Android. On an iPad, add the page to the home screen instead. A triple tap on the title shows the last 30 messages from QLC+, which helps when something does not move.

The page keeps the tablet's screen on. It plays a tiny silent video in a loop, and phones and tablets do not dim or lock the screen while something plays. Browsers only allow this after a tap, so touch the page once after it opens. ☀ in the corner means the screen stays on; tap it to turn this off (☾) and tap again to turn it back on. The tablet remembers your choice.

Keep the tablet on its charger during a show. The computer running QLC+ must not go to sleep either: on a Mac, run `caffeinate -dis` in Terminal for the length of the show.

In Control mode *Previous*, *Stop* and *Next* sit at the bottom. With the default safety hold, hold *Previous* or *Next* for 0.6 s, *Start list* for 0.6 s and *Stop* for 1.2 s (the middle button is *Start list* while the list is stopped); with the hold off, tap *Previous* or *Next* (see *Safety hold* above).

## At home and at the gig

At home, with Swiss Knife: choose the cue lists and export the page. Export again whenever the setlist or the step names change, because the page carries the names it was exported with.

At the gig you need two things running on the computer, and Swiss Knife is not one of them:

1. **QLC+ with web access** and the show loaded, for example `/Applications/QLC+.app/Contents/MacOS/qlcplus5 -w -o "/path/to/show.qxw"`. On QLC+ 5.2 the program is called `qlcplus`; with your own build, `ls /Applications/QLC+.app/Contents/MacOS/` shows the name. Instead of `-w` you can start the web server from QLC+ itself: Actions menu → *Network* → *Server setup* → *Web server*. See [Web Interface](https://docs.qlcplus.org/v5/advanced/web-interface) in the QLC+ documentation.
2. **The page server**: double-click **Start Stage Monitor** in the exported `stage_monitor` folder. A window opens with the address to type on the tablet (the computer's own Wi-Fi first), says whether QLC+ answers and, if not, the exact command to start it with `-w` and your show. It also lists each device that opens the page. *▶ Serve* in Swiss Knife does the same when the app is open.

**Keep that window open for the whole show.** The window is the server, so closing it stops it; minimize it or move it aside instead. On a Mac, closing the Terminal window asks whether to end the running process, and yes stops the server. A page already open on the tablet keeps following QLC+ for a while, because the live cue comes straight from QLC+ on port 9999. But the next time the tablet reloads the page (after waking from sleep, a pull to refresh, or Chrome reloading the tab on its own) it gets *connection refused*. Start the window before the show and close it after, like QLC+.

Two things stop the server without you touching the window. The first is the computer going to sleep: keep it on power (with Internet Sharing on and the Mac on power, macOS does not sleep), or on battery run `caffeinate -d` in another Terminal tab for the length of the show. The second is logging out or restarting; double-click Start Stage Monitor again and the tablet reconnects by itself. The `.bat` on Windows and the `.sh` on Linux behave the same way. When something goes wrong (the port is busy, the folder has no page) the window stays open with the message.

Start Stage Monitor uses the installed Swiss Knife app, so Python is not needed. Without the app it uses Python 3 (`python3 serve_stage.py` in the folder is the same thing by hand). The first time on a Mac, Terminal may ask to open a file in Documents: allow it.

On the tablet, type the address with **`http://`**, for example `http://192.168.2.1:8080/`. Chrome on Android often tries `https://` by itself and then shows `ERR_SSL_PROTOCOL_ERROR`. The page cannot work over https, because its connection to QLC+ is plain `ws://`. Type `http://` in full, or switch off *Always use secure connections* in Chrome's privacy settings, then add the page to the home screen. When a device asks for https, the script and the Serve screen say so.

To check that everything is listening, run this in Terminal on the Mac:

```
lsof -nP -iTCP:8080 -sTCP:LISTEN; lsof -nP -iTCP:9999 -sTCP:LISTEN
```

You should see the page server on 8080 and QLC+ on 9999. If the tablet shows *connection refused*, the page server is not running; a red dot means QLC+ is not running with `-w`.

## The computer's own Wi-Fi (macOS)

The Mac can make a Wi-Fi network for the tablet with no router and no internet.

1. System Settings → General → Sharing → **Internet Sharing** (the ⓘ button).
2. *Share your connection from*: a wired port, such as a USB-C Ethernet adapter. It cannot be Wi-Fi, because Wi-Fi is what you are handing out.
3. *To devices using*: **Wi-Fi**. Under *Wi-Fi Options…* set a name, a password and WPA2 Personal (some Android tablets fail with WPA3).
4. Switch Internet Sharing on. The Mac becomes `192.168.2.1` and the tablet gets an address by itself.
5. The first time, allow incoming connections for QLC+ and for Swiss Knife or Python when macOS asks.

The port you share from needs a link, though not internet. With an adapter that has nothing on its other end, macOS switches sharing on but does not start the Wi-Fi network. Check in Terminal: `ifconfig bridge100 | grep "inet "` must print `inet 192.168.2.1`. If it prints nothing, plug in a USB-C Ethernet adapter, or give it a cable to anything powered (a switch, a router, an Art-Net node), then switch sharing off and on again. While it shares, the Mac cannot join another Wi-Fi network.

Without Internet Sharing, any network the computer and the tablet both join works the same way. A pocket travel router powered from the Mac's USB port is the most reliable at a gig. The tablet's own hotspot also works, and so does a phone hotspot with mobile data off.

## Linux and Windows

The exported folder and `serve_stage.py` work everywhere. Only the network setup differs.

| Step | Linux | Windows |
|---|---|---|
| Start QLC+ with web access | `qlcplus -w` | `qlcplus.exe -w` (shortcut target or terminal) |
| Serve the page | `python3 serve_stage.py` | `py serve_stage.py` |
| Without the script | `python3 -m http.server 8080 --directory stage_monitor` | `py -m http.server 8080 --directory stage_monitor` |
| Create the Wi-Fi network | `nmcli device wifi hotspot ifname wlan0 ssid StageMonitor password <password>` (NetworkManager, with DHCP) | Settings → Network & internet → Mobile hotspot, share over Wi-Fi |
| Usual address of the computer | `10.42.0.1` | `192.168.137.1` |
| Firewall | `sudo ufw allow 8080/tcp` and `sudo ufw allow 9999/tcp` (if ufw is on) | Allow Python and QLC+ on **Private** networks at the first prompt, and set the hotspot network to Private |
| Address on the tablet | `http://10.42.0.1:8080/` | `http://192.168.137.1:8080/` |

The Wi-Fi adapter has to support access-point mode; most laptop adapters do (`iw list` on Linux tells you). Windows' Mobile hotspot wants an internet connection to share on some builds; if it refuses, use a travel router. Any other web server (nginx, Caddy, IIS) works too, as long as it serves the `stage_monitor` folder on the network.

## Checklist at home

- [ ] The computer's Wi-Fi is on, the tablet joins it, and the address shown in Swiss Knife opens the page.
- [ ] A press on the pedal moves the highlight at once.
- [ ] Tablet Wi-Fi off and on: the page comes back by itself.
- [ ] Quit QLC+ and start it again: the page comes back by itself.
- [ ] Touch the page once and leave the tablet alone for longer than its screen timeout: the screen stays on (☀ in the corner).
- [ ] Two hours with the screen on: the page and QLC+ still agree.

## Asking Claude

When Claude is connected (see [[Connect Claude to Swiss Knife]]), ask it to set up the Stage Monitor for a show. The `stage_monitor` tool lists the cue lists and their steps, changes the settings and exports the page; the ready request *A tablet page for the stage* does the whole job for the setlist. Claude cannot serve the page: double-click Start Stage Monitor in the folder, or press *▶ Serve* in the window. See [[Claude Tools]].

## How it works

The page talks to QLC+ over QLC+'s web socket (`ws://<computer>:9999/qlcplusWS`); Swiss Knife does not sit in between. It asks QLC+ for each list's status every 2 seconds, and QLC+ tells it at once when a list moves. QLC+ 5 sends those messages only after its own web page has been drawn once, so the stage page asks for that page (`/vc.json`) every time it connects. The messages are listed in `docs/STAGE_MONITOR_PROTOCOL.md` in the repository, and `tools/stage_probe.html` logs them as they come.

To retake the pictures on this page: `python3 tools/shots.py stage` (no QLC+ needed; `--lang it` for Italian).

## If it does not work

- **The dot is red.** QLC+ is not running with web access. Start it with `-w` (the Start Stage Monitor window shows the exact command for your show), or start the web server from QLC+'s Actions menu under *Network*.
- **The tablet says *connection refused* or `ERR_SSL_PROTOCOL_ERROR`.** The page server is not running, or the address was opened as `https://`. Type the address with `http://` in full. The page cannot work over `https`.
- **A song has no card on the page.** Cards belong to a step of a cue list. Check that the song's step still has the same name, and for the Simple page that *with the song cards* was ticked when you exported. Export again after you change the setlist.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: cue list, cue, BPM, binding, Virtual Console, setlist.
