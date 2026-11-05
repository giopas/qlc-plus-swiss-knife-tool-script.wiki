# Library

> **In one minute.** The Library lets you share what you built with other QLC+ users as one plain file, and install what they share with you. There is no server and no account. Example: a friend in another band sends you a file with her console layout and her naming profile. You open it, see what is inside, and install only the items you want.

*New in 2.7 (menu 3 · Create).* The Library lets you share what you built with other QLC+ users as **one plain file**, and install what they shared with you. There is no server and no account. You send the file the way you send any file: mail, chat, a forum post or a USB stick.

## Before you start

- Nothing to install. You send the file the way you send any file: mail, chat, a forum post or a USB stick.
- Nothing is replaced unless you say so, and a library file never changes a show by itself.

## What can be shared

| Kind | What it is | Made in |
|---|---|---|
| **VC template** | A Virtual Console page: layout, colours and the *names* of its functions (no keyboard or MIDI bindings) | VC Visual Editor › Pages › save as template |
| **Palette** | A set of named colours | Look Builder › Looks › save palette |
| **Look preset** | A chaser preset (pattern, timing, colours) | Look Builder › Chasers › save preset |
| **Naming profile** | How functions are named (the two-letter prefix is one) | By hand, see the last section |
| **VC style** | Button size, gaps and fonts of a Virtual Console | By hand, see the last section |
| **Screen size** | A screen to fit the Virtual Console to: width, height (landscape) and whether it is a touch screen | By hand: a file in `~/.qlc_swiss_knife/vc_screens/` |
| **Show Profile** | The changes of a show, to do again on another show | History › *↻ Do it again* › save as profile |
| **Cabling kit** | Your DMX kit: interfaces, splitters, adapters, terminators, cables and your fixtures, listed as *My kit* (venue and borrowed items stay out) | [[Cabling]] › Kit › *Keep as my kit* |

Your controllers (their UIDs belong to your computer), sessions, mesh folders and shows are never shared.

## Share

1. Open **Library** and tick what you want to share. Only your own items are listed, because the built-in ones are in every copy of Swiss Knife.
2. If you like, add a title, your name and a line about the content.
3. Click **Save library file…**. You get a `*.qsklib.json` file, which is plain, readable JSON.

A Show Profile that names a folder of your computer is marked **⚠ has a folder path**, and whoever opens the file can see that path. Untick it, or remake the profile without that step.

## Get

1. Click **Open a library file…**. Nothing is installed yet. You see every item with a status:

| Status | Meaning |
|---|---|
| **new** | You do not have it. It is installed unless you choose *Leave out*. |
| **you have it** | You already have exactly this item. It is skipped. |
| **name taken** | You have a different item with that name. Choose *Keep mine* (the default), *Replace mine*, or *Keep both* (the new one becomes "name (2)"). |
| **built-in name** | The name belongs to a built-in item, which is never replaced. Skip the item or keep it under another name. |
| **refused** | The reason is shown (see *Safety*). The other items are still installed. |

2. Click **⬇ Install**.

A **Cabling kit** works a little differently, because you have one kit. *Replace mine* on *My kit* makes the shared kit yours; *Keep both*, or a kit under another name, adds to your kit the items you do not have yet (same kind and name) and leaves the others as they are.

Installed items appear where they are used. Palettes and presets show up in the Look Builder, templates and screen sizes in the VC Editor, naming profiles and VC styles in Quick Start, profiles in the History and in ⌘K, and the cabling kit in Cabling.

**Where my items are** shows the folders and files, all under `~/.qlc_swiss_knife/`, among them *My kit* (`cabling_kit.json`), your Cabling kit.

## Safety

A library file comes from someone else, so Swiss Knife checks every item before it writes anything:

- the file may be at most 8 MB, with at most 500 items and 80 characters per name;
- a Virtual Console page must be plain XML with no DOCTYPE and no entity;
- a naming format may only use `{group}`, `{effect}` and `{name}`;
- a Show Profile may only contain the steps Swiss Knife records itself (changes to the show), and no file dialogs, saves, exports or anything else;
- nothing is replaced unless you say so.

A profile applies to the show in progress, and each of its steps is a History step you can undo. A library file never changes a show by itself.

## Making a naming profile or a VC style by hand

Both are small JSON files. Put them in `~/.qlc_swiss_knife/nomenclature/` or `~/.qlc_swiss_knife/vc_style/`. The built-in ones are in `core/quick_start/profiles/`, so you can copy one and edit it. They then show up in Quick Start and in **Library › Share**.

## If it does not work

- **The file is refused.** A library file may be at most 8 MB, with at most 500 items and 80 characters per name.
- **One item is refused.** Every item is checked before anything is written. A Virtual Console page must be plain XML, a naming format may only use `{group}`, `{effect}` and `{name}`, and a Show Profile may only hold the steps Swiss Knife records itself.
- **I applied a profile and want it back the way it was.** A profile applies to the show in progress, and each step is a History step. Undo it there.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: Show Profile, Virtual Console, palette, History, mesh.
