# Dictionary Manager

> **In one minute.** The Dictionary gives each function a plain description, such as *Warm front wash, verses*, so that a name like `S14 blue v2` still means something six months later. The descriptions show in the Setlist Manager, the Trigger Manager and the ID Browser. Example: you press **Draft descriptions**, and Swiss Knife writes a first line for every function from the show's colours and steps.

The Dictionary gives each QLC+ function a plain description, such as *Warm front wash, verses*. The description shows up in the Setlist Manager function list, the Trigger Manager and the ID Browser, so a cryptic name like `S14 blue v2` still means something six months later.

The descriptions live in their own `.txt` file, never in the `.qxw`. Your show stays as it is, and you can keep one dictionary per show.

---

## Before you start

- A show open.
- The descriptions live in their own `.txt` file, never in the `.qxw`. You can keep one dictionary per show.

## The file

A plain text file, one function per line, with the ID, the name and the description separated by `|`:

```
ID|Name|Description
42|Front Wash|Warm front wash, verses
43|Back Blinders|Audience blinders, choruses only
101|Opening|House-open loop before the show
```

Older files with a type column (`ID|Name|Type|Description`) load too.

---

## Working with it

**Load dictionary…** opens a dictionary `.txt`. The session remembers the file and stores it in `.qsk` session files, and every other tool sees the descriptions at once.

**Edit a description.** Click a row, type in the box at the bottom and press **Save**. The change stays in memory until you save the file.

**Draft descriptions** gives every function that has no description a first one, drawn from the show itself:

- a scene says which colours it shows and where, for example *Static look: red on Drums Floor and Logo / Banner, rest off*;
- a chaser says how it changes: through which colours, moving one colour across the fixtures, or keeping the same colours and only getting brighter and dimmer;
- a collection or script says what it starts (and how many functions a script stops);
- a helper scene, one that only exists as a step of a chaser and has no button, says where it sits: *Step 2 of Rock Loop. Orange on Drums Floor and Logo / Banner, green on the band pair.*

Colours come from the fixture definitions (`.qxf`) next to the show or in your QLC+ fixture library. Without a definition the draft says where a function sits but not its colours. Descriptions you already have are never replaced. Read the drafts before you save; they describe what the show does, not why you made it.

**Save as new file** writes `<show>_dictionary.txt` next to the show, or `_v2`, `_v3` when the name is taken. It never overwrites a file.

**Save dictionary** writes back to the dictionary you loaded. With none loaded it saves a new file next to the show, like the button before it.

**⬇ Export TXT** downloads the dictionary with every function, described or not, through a Save dialog.

---

## Filters

| Filter | What it narrows to |
|---|---|
| Search box | Any text: name, description or VC frame name |
| Function type | Scene, Chaser, Collection, EFX and the others |
| VC | Functions with a Virtual Console button, or without one |
| VC button name | Text in the button caption column only |
| Frame | Functions whose buttons sit in the chosen VC frame, nested frames included |

---

## Ask Claude to write it

When Claude is connected (see [[Connect Claude to Swiss Knife]]), the **Ask Claude…** button appears at the top. It opens a window with a ready request to paste in Claude Desktop. Swiss Knife cannot start Claude itself: Claude Desktop starts Swiss Knife and works through it.

In the window you choose what Claude writes:

- its own words for the functions with a button, and the app's draft for the rest (the default);
- only the functions without a description;
- a new description for every function.

You also choose whether Claude shows you the descriptions before it saves. If a dictionary is loaded, the request tells Claude to load it first and keep what it says.

**Copy** the request, start a new chat in Claude Desktop and paste it. Claude asks to use the Swiss Knife tools; only *Dictionary: save as new file* writes to disk. When Claude is done, use **Load dictionary…** here and pick the new `_dictionary.txt` next to the show.

Claude Desktop can also offer the same request from the connection, as *Write the Dictionary of a show*. Every tool Claude uses is described on [[Claude Tools]].

---

## Examples

**A 200-function show before the season.** Press **Draft descriptions** to fill everything, then spend an evening rewriting the lines for the functions you actually call from the console. The Setlist Manager list shows them from then on, and wrong matches become easy to spot.

**One VC frame at a time.** Pick `Chorus FX` in the Frame filter and only the functions wired to buttons in that frame remain. Describe them, then move to the next frame.

**A button you do not recognise.** Type its caption in the VC button name filter and read the function and its description.

**One dictionary per show.** `club_show_dictionary.txt` and `theatre_show_dictionary.txt` can describe the same workspace differently. Save each with its own session (`.qsk`) and the right one loads by itself.

## If it does not work

- **My description is gone.** A change stays in memory until you save the file. Save before you close the app.
- **The other tools do not show the descriptions.** Load the dictionary file with **Load dictionary…**. The session remembers it, and then every tool sees the descriptions.
- **The drafted text is too general.** Edit it row by row, or use **Ask Claude…**, which gives you the request to paste into Claude Desktop.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: function, scene, chaser.
