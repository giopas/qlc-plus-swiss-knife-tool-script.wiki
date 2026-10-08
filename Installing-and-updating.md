# 📦 Installing and updating

*New in 2.8.* Swiss Knife comes as an app you download — no Python, no terminal. Running from the sources still works and is described in the README.

## Download

Open the [latest release](https://github.com/giopas/qlc-plus-swiss-knife-tool-script/releases/latest) and take the file for your computer:

| Computer | File |
|---|---|
| macOS, Apple silicon (M1, M2, M3 …) | `QLC-Swiss-Knife-<version>-macos-arm64.dmg` |
| macOS, Intel | `QLC-Swiss-Knife-<version>-macos-x86_64.dmg` |
| Windows 10 / 11 | `QLC-Swiss-Knife-<version>-windows-x64-setup.exe` (installer) or `…-windows-x64.zip` |
| Linux | `QLC-Swiss-Knife-<version>-linux-x64.tar.gz` |
| Claude Desktop (optional) | `QLC-Swiss-Knife-<version>-claude.mcpb` |

macOS: open the `.dmg`, drag *QLC Swiss Knife* to *Applications*. Windows: run the `-setup.exe` (no administrator needed; Start menu entry; uninstall from *Apps & features*), or unzip the `.zip` anywhere and run `QLC Swiss Knife.exe`. Linux: unpack and run `QLC-Swiss-Knife` (it opens in your browser).

The `…-claude.mcpb` file is only for connecting Claude Desktop to an installed Swiss Knife. It holds no program and no show. Claude gets only the folders you choose and Swiss Knife's tools. See [[Connect Claude to Swiss Knife]].

## The first run: "unsigned app"

The packages are not signed (a signing certificate costs money; it may come later), so the system asks once.

- **macOS** — *"cannot be opened because the developer cannot be verified"*: right-click (or Control-click) the app › **Open** › **Open**. Or in Terminal: `xattr -dr com.apple.quarantine "/Applications/QLC Swiss Knife.app"`.
- **Windows** — *SmartScreen*: **More info** › **Run anyway**.

## Check the download (optional)

Each release has a `SHA256SUMS` file. In a terminal: `shasum -a 256 -c SHA256SUMS --ignore-missing` (macOS / Linux) or `certutil -hashfile <file> SHA256` (Windows) and compare.

## Updates

Once at start, Swiss Knife asks GitHub which version is the latest — one request, nothing about you or your shows. If a newer version is out, a badge **⬆ vX.Y.Z available** appears in the header; click it for the release notes.

- **Packaged app**: **⬇ Update and restart** downloads the file for your computer, checks it against the release's `SHA256SUMS`, and — after Swiss Knife quits — swaps the app and starts the new one. The old version stays next to it as `….old` until the new one has started. Save the show first: the app asks if there are unsaved changes.
- **Run from the sources**: the card says `git pull` (then restart).

**Switch it off:** untick *Check for updates* under the menu (Files panel). Nothing is then sent at all.

Your shows are not in the app folder, and your own templates, palettes, profiles and settings live in `~/.qlc_swiss_knife/` — an update never touches them.

## If something goes wrong

- *Could not update …* — the message says why (no checksum, mismatch, no download for this computer). Download the release by hand and replace the app.
- Two Swiss Knives at once: close the older one (the app uses port 5731).
- Report it on the [forum](https://forum.qlcplus.org/) or as a GitHub issue — say the system and the version.
