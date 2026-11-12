# Installing and updating

> **In one minute.** Swiss Knife is an app you download and open, with no Python and no terminal. When a newer version is out, a badge appears and one click updates and restarts it. Example: on a Mac, you download the `.dmg`, drag the app to Applications, right-click and choose Open once because the app is not signed, and you are in.

*New in 2.8.* Swiss Knife comes as an app you download, with no Python and no terminal. Running from the sources still works and is described in the README.

## Download

Open the [latest release](https://github.com/giopas/qlc-plus-swiss-knife-tool-script/releases/latest) and take the file for your computer:

| Computer | File |
|---|---|
| macOS, Apple silicon (M1, M2, M3 …) | `QLC-Swiss-Knife-<version>-macos-arm64.dmg` |
| macOS, Intel | `QLC-Swiss-Knife-<version>-macos-x86_64.dmg` |
| Windows 10 / 11 | `QLC-Swiss-Knife-<version>-windows-x64-setup.exe` (installer) or `…-windows-x64.zip` |
| Linux | `QLC-Swiss-Knife-<version>-linux-x64.tar.gz` |
| Claude Desktop (optional) | `QLC-Swiss-Knife-<version>-claude.mcpb` |
| QLC+ Stage Monitor (optional companion app) | `QLC-Stage-Monitor-<version>-…` for each computer, see [[QLC Stage Monitor]] |

On macOS, open the `.dmg` and drag *QLC Swiss Knife* to *Applications*. On Windows, run the `-setup.exe` (no administrator needed, with a Start menu entry and an uninstaller in *Apps & features*), or unzip the `.zip` anywhere and run `QLC Swiss Knife.exe`. On Linux, unpack the archive and run `QLC-Swiss-Knife`, which opens in your browser.

The `…-claude.mcpb` file is only for connecting Claude Desktop to an installed Swiss Knife. It holds no program and no show. Claude gets only the folders you choose and Swiss Knife's tools. See [[Connect Claude to Swiss Knife]].

## The first run: "unsigned app"

The packages are not signed (a signing certificate costs money, and it may come later), so the system asks once.

- **macOS**, *"cannot be opened because the developer cannot be verified"*: right-click (or Control-click) the app, then choose **Open** and **Open** again. Or run this in Terminal: `xattr -dr com.apple.quarantine "/Applications/QLC Swiss Knife.app"`.
- **Windows**, *SmartScreen*: click **More info**, then **Run anyway**.

## Check the download (optional)

Each release has a `SHA256SUMS` file. In a terminal, run `shasum -a 256 -c SHA256SUMS --ignore-missing` (macOS / Linux) or `certutil -hashfile <file> SHA256` (Windows) and compare the result.

## Updates

Once at start, Swiss Knife asks GitHub which version is the latest. It sends one request, with nothing about you or your shows. If a newer version is out, a badge **⬆ vX.Y.Z available** appears in the header, and clicking it shows the release notes. **Check now**, under **Settings** at the bottom of the side menu, next to *Check for updates*, asks again right away. If a check fails, the reason is shown there.

- **Packaged app**: **⬇ Update and restart** downloads the file for your computer and checks it against the release's `SHA256SUMS`. After Swiss Knife quits, it swaps the app and starts the new one. The old version stays next to it as `….old` until the new one has started. On macOS the update comes as a `.tar.gz`, while the `.dmg` is for the first install. Save the show first: the app asks if there are unsaved changes.
- **Run from the sources**: the card says `git pull`, and then you restart.

**To switch it off,** untick *Check for updates* under the menu (Files panel). Nothing is sent after that.

Your shows are not in the app folder, and your own templates, palettes, profiles and settings live in `~/.qlc_swiss_knife/`. An update never touches them.

## If something goes wrong

- *Could not update …*: the message says why (no checksum, mismatch, no download for this computer). Download the release by hand and replace the app.
- Two Swiss Knives at once: close the older one, because the app uses port 5731.
- Report the problem on the [forum](https://forum.qlcplus.org/) or as a GitHub issue, and give your system and the version.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: show in progress.
