# ⇄ Compare

*New in 2.0 (menu 5 · Check & fix).* Put the **show in progress** next to another show and see what is the same and what differs — by what the shows **do**, not by their XML or their IDs.

Use it to:
- check a show you rebuilt with Swiss Knife against the hand-made one (the *Pub test*);
- see what changed since you opened the file (**⤵ Opened file**);
- compare two versions of a show before a gig.

## How

1. Open the show (it becomes the show in progress).
2. **Compare** → **📂 Other show…** (or *⤵ Opened file*). The comparison runs at once; **⇄ Compare** runs it again after more changes.
3. Read the sections; **📋 Copy report** or **💾 Save report…** for a text file.

Nothing is changed in either show.

## What is compared, and how things are matched

IDs differ between files, so things are matched by meaning.

| Section | Matched by | Compared |
|---|---|---|
| Fixtures and patch | universe + address, then name | name, model, mode, universe, address |
| Fixture groups | name | heads (through the fixture match) and their order |
| Scenes (looks) | type + name (`[imported]` and two-letter prefixes like `AS · ` ignored); a Scene here and a Collection there with the same name are paired too | per fixture: level and colour decoded with the fixture definitions (±6 %) — else the channel values |
| Chasers and sequences | type + name | steps (the function of each step by name, fade in / hold / fade out), direction, run order |
| Collections | type + name | members |
| EFX | type + name | algorithm, fixtures |
| RGB matrices | type + name | algorithm, fixture group (by name) |
| Scripts and shows | type + name | present or not |
| Virtual Console | page caption | buttons, sliders and cue lists by caption and the function they run |
| Setlist cue lists | caption, then the songs (most in common, at least half), then the only one left on each side | the songs (step names) of the chaser they run |

Each section lists **≠ different**, **+ only in this show**, **− only in the other file**, and how many are the same.

**Unused functions** — nothing plays them: no button, slider or cue list, and not a step or member of another function (the Doctor's D016) — are listed per section as *· unused* and **not counted** in the result. A big show often carries many (*[1000] Collection - Unassigned* …); the Doctor can remove them.

## Notes
- A look is "the same" when every fixture gives the same light: a different channel layout (e.g. after the Porter translated it) can still be the same look.
- Fixture definitions (`.qxf`) are looked up next to both shows and in QLC+'s library; without them, looks are compared channel by channel.
- Renamed fixtures with the same patch count as *different* (the name is shown on both sides).
