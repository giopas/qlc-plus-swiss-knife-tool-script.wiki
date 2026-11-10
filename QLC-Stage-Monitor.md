# QLC+ Stage Monitor

> **In one minute.** QLC+ Stage Monitor is a small app that comes with Swiss Knife. At the gig it serves the Stage Monitor page to the tablets, tells you whether QLC+ is ready for it, shows the address and a QR code for the band, and prints the setlist. Example: you open the laptop at the venue, start QLC+ with web access, open QLC+ Stage Monitor, see a green light, and the bass player scans the code from the screen.

![QLC+ Stage Monitor serving a page, with QLC+ ready and the QR code](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/28-stage-monitor-app.png)

Swiss Knife makes and changes the page ([[Tablet on stage]]). QLC+ Stage Monitor only serves it and prints it, so it never changes a show or a page. The two apps come from the same release and carry the same version number.

## Before you start

- A Stage Monitor page exported from Swiss Knife: the `stage_monitor` folder next to the show, with `index.html` in it.
- QLC+ Stage Monitor installed. It is its own download on the [release page](https://github.com/giopas/qlc-plus-swiss-knife-tool-script/releases/latest), next to Swiss Knife (see *Install* below).
- For the tablets: QLC+ running with web access (`qlcplus -w`) and the tablets on the same network as the computer.

## Use it

1. In Swiss Knife, on the Stage Monitor's **Send to the tablet** tab, export the page and press **Open in QLC+ Stage Monitor**. The app opens on that folder. At the gig you can also open the app on its own: it remembers the last folder, and **Choose…** picks another one.
2. Look at the **QLC+** light:

   | Light | What it says | What to do |
   |---|---|---|
   | green | *QLC+ is ready* | nothing: QLC+ answers and has every cue list of the page |
   | orange | *QLC+ has another show open* | open the show the page was exported from (the app names the cue lists it cannot find) |
   | red | *QLC+ is not running* | start QLC+ with web access and open the show |
   | red | *QLC+ runs without web access* | close QLC+ and start it again with `-w` |
   | red | *Another program uses port 9999* | close that program, or export the page with another QLC+ port |

   The app asks QLC+ about the page's cue lists every few seconds. It only reads: it never moves a cue list.
3. Press **Start serving to the tablet**. The app shows this computer's address, one address for each player's view, and a QR code. *QR code* next to an address shows the code for that address. Point the tablet's camera at it.
4. To print the setlist, choose a layout and press **Make the PDF**. The PDF is saved in the page's folder and opens in your PDF viewer, where you print it.
   - *Big, to tape to the floor*: A4 portrait, one cue list per page, the song names as large as fits, the tempo and the tuning small on the right (orange when the tuning changes).
   - *With the song cards*: A4 landscape, a table with the tempo, the tuning, who starts, the note and each player's line.
5. **Stop** stops serving. Closing the window stops it too.

The page's language (chosen in Swiss Knife when you export) is the app's language the first time. The menu at the top right changes it.

## Install

| Computer | File | Then |
|---|---|---|
| macOS, Apple silicon | `QLC-Stage-Monitor-<version>-macos-arm64.dmg` | drag *QLC Stage Monitor* to Applications |
| macOS, Intel | `QLC-Stage-Monitor-<version>-macos-x86_64.dmg` | drag *QLC Stage Monitor* to Applications |
| Windows 10 / 11 | `QLC-Stage-Monitor-<version>-windows-x64-setup.exe` | run it (no administrator needed) |
| Linux | `QLC-Stage-Monitor-<version>-linux-x64.tar.gz` | unpack it next to Swiss Knife's folder, or in `~/.local/share` |

Like Swiss Knife, the app is not signed, so the system asks once (see [[Installing and updating]]). On macOS it also asks once whether it may use the local network: say yes, or the tablets cannot reach the page.

Swiss Knife finds the app in these places: next to Swiss Knife, in Applications (macOS), in your programs folder (Windows), next to Swiss Knife's folder or in `~/.local/share/QLC-Stage-Monitor` (Linux). Swiss Knife run from the sources starts the app from the same sources (`python3 qlc_stage_monitor.py`), so the two always match.

## Updates

The app checks for a newer version once at start, as Swiss Knife does: one request to GitHub, nothing about you or your shows. When a newer version is out, a card at the top says so. **Update and restart** downloads the app for your computer, checks it against the release's `SHA256SUMS`, and after the app quits swaps it and starts the new one, on the same folder. **Open the release page** is there too. *Check for updates* at the bottom of the window switches the check off; *Check now* asks again.

Each app updates only itself: Swiss Knife's *Update and restart* updates Swiss Knife, and this one updates QLC+ Stage Monitor. Both come from the same release, so update both when you update one. Run from the sources, the card says to use `git pull`.

## If it does not work

- **Swiss Knife says *Get QLC+ Stage Monitor* instead of *Open in…***: the app is not installed where Swiss Knife looks. Install it as above. **▶ Serve** in Swiss Knife and *Start Stage Monitor* in the folder still work without it.
- ***There is no Stage Monitor page (index.html) in this folder***: export the page from Swiss Knife first, then choose the `stage_monitor` folder, not the folder of the show.
- ***Port 8080 is busy***: another program, or Swiss Knife's own ▶ Serve, uses the port. *Open in QLC+ Stage Monitor* stops Swiss Knife's own server first. Otherwise close the other program, or export the page with another page port.
- **The tablet shows a blank page or an error**: type the address with `http://`, not `https://`. The app warns you when a tablet asks for `https://`.
- **Names print as `?`**: the PDF uses the standard fonts, which print Western European letters only. The app says so when it happens.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: cue list, web access, view.
