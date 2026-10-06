# 📚 Library

*New in 2.7 (menu 3 · Create).* Share what you built with other QLC+ users as **one plain file**, and install what they shared with you. There is no server and no account: you send the file the way you send any file (mail, chat, a forum post, a USB stick).

## What can be shared

| Kind | What it is | Made in |
|---|---|---|
| **VC template** | A Virtual Console page: layout, colours, the *names* of its functions (no keyboard or MIDI bindings) | VC Visual Editor › Pages › save as template |
| **Palette** | A set of named colours | Look Builder › Looks › save palette |
| **Look preset** | A chaser preset (pattern, timing, colours) | Look Builder › Chasers › save preset |
| **Naming profile** | How functions are named (the two-letter prefix is one) | By hand — see the last section |
| **VC style** | Button size, gaps, fonts of a Virtual Console | By hand — see the last section |
| **Show Profile** | The changes of a show, to do again on another show | History › *↻ Do it again* › save as profile |

Never shared: your controllers (their UIDs belong to your computer), sessions, mesh folders, shows.

## Share

1. **Library** → tick what you want to share. Your own items only: the built-in ones are in every copy of Swiss Knife.
2. Optionally a title, your name and a line about it.
3. **💾 Save library file…** → a `*.qsklib.json` file. It is plain, readable JSON.

A Show Profile that names a folder of your computer is marked **⚠ has a folder path**: whoever opens the file sees it. Untick it, or remake the profile without that step.

## Get

1. **📂 Open a library file…** — nothing is installed yet. You see every item with a status:

| Status | Meaning |
|---|---|
| **new** | You do not have it. Installed unless you choose *Leave out*. |
| **you have it** | Exactly this item is already yours. Skipped. |
| **name taken** | You have a different item with that name: *Keep mine* (default), *Replace mine*, or *Keep both* (the new one becomes “name (2)”). |
| **built-in name** | The name belongs to a built-in item, which is never replaced: skip it or keep it under another name. |
| **refused** | The reason is shown (see *Safety*). The other items are still installed. |

2. **⬇ Install.**

Installed items appear where they are used: palettes and presets in the Look Builder, templates in the VC Editor, naming profiles and VC styles in Quick Start, profiles in the History and in ⌘K.

**📁 Where my items are** shows the folders (all under `~/.qlc_swiss_knife/`).

## Safety

A library file comes from someone else, so every item is checked before anything is written:

- the file may be at most 8 MB, 500 items, 80 characters per name;
- a Virtual Console page must be plain XML with no DOCTYPE and no entity;
- a naming format may only use `{group}`, `{effect}` and `{name}`;
- a Show Profile may only contain the steps Swiss Knife records itself (changes to the show) — not file dialogs, saves, exports or anything else;
- nothing is replaced unless you say so.

A profile applies to the show in progress and every step is a History step you can undo; a library file never changes a show by itself.

## Making a naming profile or a VC style by hand

Both are small JSON files. Put them in `~/.qlc_swiss_knife/nomenclature/` or `~/.qlc_swiss_knife/vc_style/`; the built-in ones are in `core/quick_start/profiles/` (copy one and edit it). They then show up in Quick Start and in **Library › Share**.
