# Compare

> **In one minute.** Compare puts the show in progress next to another show and lists what is the same and what differs, by what the shows do and not by their IDs. Example: you rebuilt the pub show with Swiss Knife, and you want to see how it differs from the one you made by hand.

Compare puts the **show in progress** next to another show and lists what is the same and what differs. It looks at what the shows **do**, not at their XML or their IDs. You find it in menu 5 (Check & fix).

Use it to:
- check a show you rebuilt with Swiss Knife against the hand-made one (the *Pub test*);
- see what changed since you opened the file (**⤵ Opened file**);
- compare two versions of a show before a gig.

## Before you start

- Open one show, then choose the other with **Other show…**, or **Opened file** for the file the show came from.
- Compare only reads. Nothing is changed.

## How

1. Open the show. It becomes the show in progress.
2. Go to **Compare** and choose **Other show…** (or *⤵ Opened file*). The comparison runs at once. **⇄ Compare** runs it again after you make more changes.
3. Read the sections. **Copy report** or **Save report…** gives you the result as a text file.

Neither show is changed.

## What is compared, and how things are matched

IDs differ between files, so Compare matches things by meaning.

| Section | Matched by | Compared |
|---|---|---|
| Fixtures and patch | universe + address, then name | name, model, mode, universe, address |
| Fixture groups | name | heads (through the fixture match) and their order |
| Scenes (looks) | type + name (`[imported]` and two-letter prefixes like `AS · ` are ignored); a Scene here and a Collection there with the same name are paired too | per fixture: level and colour decoded with the fixture definitions (±6 %), otherwise the channel values |
| Chasers and sequences | type + name | steps (the function of each step by name, fade in / hold / fade out), direction, run order |
| Collections | type + name | members |
| EFX | type + name | algorithm, fixtures |
| RGB matrices | type + name | algorithm, fixture group (by name) |
| Scripts and shows | type + name | present or not |
| Virtual Console | page caption | buttons, sliders and cue lists by caption and the function they run |
| Setlist cue lists | caption, then the songs (the most in common, at least half), then the only one left on each side | the songs (step names) of the chaser they run |

Each section lists **≠ different**, **+ only in this show** and **− only in the other file**, and says how many are the same.

**Unused functions** are listed per section as *· unused* and left out of the result count. A function is unused when nothing plays it: no button, slider or cue list, and it is not a step or member of another function (the Doctor's D016). A big show often carries many of them (*[1000] Collection - Unassigned* and the like), and the Doctor can remove them.

## Notes
- A look counts as the same when every fixture gives the same light. A different channel layout, for example after the Porter translated the look, can still be the same look.
- Fixture definitions (`.qxf`) are looked up next to both shows and in QLC+'s library. Without them, looks are compared channel by channel.
- Fixtures that were renamed but keep the same patch count as *different*. The name is shown on both sides.
- If you have connected Claude to Swiss Knife, Claude can run the same comparison for you. See [[Connect Claude to Swiss Knife]].

## If it does not work

- **A look is listed as different but seems the same.** A look counts as the same when every fixture gives the same light. Without the fixture definitions, looks are compared channel by channel. Put the `.qxf` files next to both shows.
- **A renamed fixture shows as different.** A fixture that was renamed but keeps the same patch counts as different. Its name is shown on both sides.
- **My latest changes are not in the result.** Click **Compare** again. It runs when you choose the other show, and again each time you click it.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: patch, scene, chaser, Virtual Console, setlist, fixture definition.
