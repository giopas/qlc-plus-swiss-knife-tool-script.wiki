# Brightness

> **In one minute.** Brightness makes one type of light brighter or dimmer in every scene of the show, and leaves the colours alone. You drag a slider for each fixture model, or for each fixture group of the show. Example: the pub is small and the six PARs dazzle the front row, so you set the PAR slider to 70% and every scene follows.

Adjust the **relative brightness of any fixture type across a whole show file** without rebuilding anything. Drag a slider per fixture model, preview how many values change, and export a new adjusted QXW. The tool touches only the **Master Dimmer channel**. Colour channel values are never modified, so your looks keep their colour balance.

---

## Before you start

- A show open. Brightness changes only the master dimmer channel of each fixture type.
- Scale from your master file, and not from an output that is already scaled, so the rounding does not add up.

## How it works

The tool groups every fixture in the workspace by **model and mode**. For each group you set a scale factor, which is applied to the dimmer channel value in **every Scene** of the show:

| Scale | Effect |
|---|---|
| 0% | Channel always off |
| 100% | Unchanged |
| 150% | Values × 1.5 (clamped to 255) |
| 200% | Maximum boost (clamped to 255) |

**✓ Apply to the show** scales the scenes of the [[Show in Progress]], and **Export a copy…** saves a separate file. The original workspace is never modified.

---

## Workflow

### 1. Load a workspace
The fixtures appear automatically, one card per fixture type (model and mode). Choose **Sliders by fixture group** to get one card per fixture group of the show instead, plus a card for the fixtures in no group. A fixture can be in several groups: it keeps the value you set last. You make groups in [[Stage and Meshes]] › Groups.

### 2. Check the dimmer channel
The tool finds the Master Dimmer offset by parsing the fixture's **QXF definition** from the standard QLC+ install paths (macOS app bundle, Linux system install, user fixture directories). If it can't find a QXF, you can:

- type the dimmer channel offset by hand,
- upload the `.qxf` file directly, or
- fetch the definition from the **QLC+ GitHub repository**.

Per-fixture QXF overrides are remembered in session files (`.qsk`).

### 3. Was it changed before? How much room is left?

The sliders always start at 100%: they say what you change now, not what was done before. Two things tell you the rest.

**Brightest scene and room.** Each card says how bright its brightest scene is, read from the scenes of the show:

- *Brightest scene: 75% of full* and *Room to go brighter: up to 134%*: you can raise it to 134% before its brightest scene is at full.
- *No room to go brighter*: the brightest scenes are already at full. Above 100%, they stay at full while the dimmer scenes catch up, so some scenes end up looking alike.

Each card also says where its scenes **usually** stop: *Usually up to 90%* means nine lit scenes in ten stay at or below 90%, and only a few go higher. That is often a limit someone chose long ago. Each fixture shows the same under its name (*max 100%, usually 90%*). This is read from the show itself, so it is right whatever happened before, in Swiss Knife or in QLC+.

**Earlier changes.** The box above the cards lists the Brightness changes Swiss Knife made to this show, for example *SangAKlang_v7.qxw: Eurolite LED 4C-12: 75%*. Swiss Knife reads them from the recipe saved next to each version. The recipe of v7 says it was made from v6, the recipe of v6 says v5, and so on. Each card and fixture then says *Changed before: 75%*. The box also says:

- where the list stops (a file with no recipe, or a file that is not in the folder);
- when the open file was changed after Swiss Knife saved it, in QLC+ for example: changes made there are not listed.

A change exported with *Export a copy…* has no recipe, so it is not listed. Use *Apply to the show* and *Save as new file…* to keep the history.

### 4. Set a level for the brightest scene

Sometimes you do not want *a bit dimmer*: you want *the brightest scene at 75%*, whatever was done before. Each card has **Brightest scene to __%**, and the bar above the cards does the same for every card at once:

| Button | What it does | Example with 90% |
|---|---|---|
| **Scale** | Moves the slider so the brightest scene lands at that level. Every scene changes in proportion, so the differences between scenes stay. | Brightest 100% → 90%, a 50% scene → 45% |
| **Limit** | Only the scenes above the level come down to it. The dimmer scenes stay as they are. | Brightest 100% → 90%, a 50% scene stays 50% |
| **✕ limit** | Removes the limit. | |

The card then says *After your change: brightest scene 90%* and, with a limit, *Limit now: 90%*. A limit is kept in the recipe like a slider change, so the history box shows it later (*limit 90%*). **↺ 100%** and **Reset All** also remove the limits.

Because both buttons work from what is in the show now, they give the same result however many times the show was scaled before.

### 5. Set the sliders
Drag the per-group sliders (0 to 200%). **Linked-group mode** (the default) moves all fixtures of the same model and mode together. Untick "Link group" to control each fixture separately.

### Looks that use a Dimmer palette

Shows made by the QLC+ 5.3 Show Wizard build most looks as **palette looks**: the look names a fixture group and a Dimmer palette (*Dimmer Full*, *Dimmer Half*), and holds no level of its own. When such looks use a light you scale, a bar under the toolbar says so, for example *6 looks take their dimmer from a Dimmer palette (Dimmer Full, Dimmer Half)*.

- **By default they stay as they are.** The sliders change the levels stored in scenes, and these looks store none.
- **Tick *Also scale the Dimmer palettes*** to make them follow. When only the lights you scale use a palette, the palette itself is scaled. When other lights share it, Swiss Knife makes a scaled copy, for example *Dimmer Full 70%*, and only the looks of the scaled lights use it. The other lights keep the original.
- **Looks moved to palettes by [[Upgrade Older Shows|Upgrade to QLC+ 5.3]]** (*Dimmer from palettes*) are palette looks too, and are handled the same way.
- **A look that mixes lights at different levels** (an *All fixtures* group with PARs at 70% and spots at 100%) stays as it is. The bar counts these looks. Change them in QLC+, or give the lights the same level.

### 6. Preview and export
A live counter shows **how many scenes and channel values will change** before you commit, and the footer next to the button sums it up. It warns when values would go above full (they stay at 100%) or when lit values would go dark. **✓ Apply to the show** scales the scenes of the show in progress, and *Export a copy…* writes a separate file through a Save dialog. The *How it works* line under the toolbar opens a short help.

---

## Example use cases

**Venue swap, no re-programming.** Your show was built for a big club, and tonight's bar is tiny and the four PAR washes are blinding. Load the file, drop the PAR group to 60% and export `show_bar_edition.qxw`. Two hundred scenes are adjusted in one export, and the original file stays intact for the next club date.

**Replacing fixtures with brighter ones.** You swapped 100 W LED spots for 200 W ones. Instead of touching every scene, scale that model to 50% and everything sits back at its intended level.

**Fixing an unbalanced rig.** The front wash says *Brightest scene: 100%* and the back truss *Brightest scene: 55%*, a leftover from an earlier session. Raise the back truss to about 180% (its room says up to 185%) to bring it level.

**Did I already dim it?** You open `Gig_v8.qxw` and do not remember. The box says *Gig_v5.qxw: PAR 70%*. Leave the PARs alone.

**Rehearsal file for a small room.** Export a version with everything at 30% for programming rehearsals, and keep the 100% master for the show.

---

## Brightness, palettes and channel modifiers

QLC+ has two tools of its own that can do part of this job. Each fits a different case.

| You want | Use |
|---|---|
| The show was made with palettes (the Show Wizard), and every look should follow one level | Change the **Dimmer palette** in QLC+. Every palette look that uses it follows. Or tick *Also scale the Dimmer palettes* here. |
| A fixed output trim on some lights, without changing the show, that you can take off at any time | A QLC+ **channel modifier**: a curve on the light's dimmer channel, applied just before the signal goes out. Make it in QLC+'s channel modifier editor. QLC+ keeps your own curves as files on that computer, so copy them when you move the show. Swiss Knife does not make channel modifiers. |
| The scenes store their own levels (older shows, hand-built shows), one slider per light model or group, a history of earlier changes and a limit for the brightest scene | **Brightness**, this tool. |

See [[Swiss Knife and QLC]] for the other tools.

---

## Notes

- Scaling works on values and is clamped to the DMX range (0 to 255). Repeated exports from the *same source file* give the same result.
- Fixtures whose definitions have no dimmer channel (relays, for example) are listed but can't be scaled until you give an offset.
- Always scale from your master file rather than re-scaling an output that is already scaled, so rounding doesn't compound.

## If it does not work

- **A light cannot be scaled.** Its definition has no dimmer channel, a relay for example. It is listed, but it cannot be scaled until you give it an offset.
- **The values stop at 255.** Scaling is clamped to the DMX range, 0 to 255, so a light that is already at full cannot go brighter.
- **I scaled twice and it looks wrong.** Rounding adds up. Go back in the History and scale once from the master file.
- **The box says no earlier change, but I know I made one.** It was exported with *Export a copy…*. Or a version in between has no recipe, or is in another folder. The brightest scene of each card is still right.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: scene, channel, dimmer, fixture definition, palette, palette look, channel modifier.
