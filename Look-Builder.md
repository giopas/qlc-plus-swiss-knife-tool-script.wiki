# Look & Chaser Builder

> **In one minute.** The Look & Chaser Builder makes ready-made looks, chasers and movement effects for your groups of lights, and puts a button for each on the Virtual Console. You choose from families (colours, gobos, strobes, movement, matrices). A group that cannot do an effect is greyed out. Example: for a concert you click **Concert**, tick your groups, and get colour looks on every group and a circle for the moving heads, on a console page per group.

Build **looks**, **chasers**, **movement effects** and **RGB matrices** for your fixture groups straight into the [[Show in Progress]], with their buttons on the console. Since 3.3.0 the screen works the way the QLC+ 5.3 Show Wizard thinks: groups that say what they can do, effects sorted into the wizard's families, and buttons on a page per group. Every look still sets every channel of its fixtures.

## Before you start

- A show with fixture groups. Make them in Quick Start or in Stage & Meshes. Each group's abilities are read from its fixture definitions.
- Decide where the buttons go: a page per group, one page, or none.

## The screen

Open the show (Open…) and go to **Look Builder** (side menu, 3 · Create). The screen has three columns.

**Groups.** A card per fixture group, with its fixtures and what they can do, read from their definitions (`.qxf`): *Colour mixing*, *Colour wheel*, *Gobo*, *Strobe*, *Moves*, *Dimmer*, and *Grid* when the group is laid out as a grid for RGB matrices. Each group has a **role**, one of the wizard's nine (Key, Fill, Back, Side, Effect, Strip, Blinder, Hazer, Floor), suggested from its name and fixtures; change it in the card. Tick the groups you want to work on. A group whose fixtures have no definition is greyed out.

**Effects**, in four families like the wizard's step 4:

| Family | Effects |
|---|---|
| Colour | Colour looks, Rainbow, Split colour, Gobo looks, Ambient loop |
| Intensity | Full · Half · Off, Strobe slow · fast, Strobe chase, Blinder hit, Pulse |
| Movement | Places on the stage, Audience sweep, Fly out · Fly in, Circle · Figure eight |
| Matrix | Pixel chase, Wave, Plasma · Gradient · Stripes (and your pixel bars) |

Each effect is a card. It says what it makes ("12 looks, 3 colours × 4 groups") and shows the groups it goes to; click a group to leave it out. When none of your groups can do an effect, the card is greyed out and says why ("needs a gobo wheel"). *All / None* ticks a whole family.

**Start from** Club night, Concert, Theatre or Architectural ticks the effects the wizard ticks for that kind of show and gives each one to the groups whose role suits it (Blinder groups get the blinder and the strobes, Back groups gobos and movement, and so on). With no group picked, it picks them all. *Custom* starts empty. Change anything after.

**Will add**, on the right: the stage seen from above, with your lights lit by the colour looks; what Apply will add (looks, chasers, movement effects, matrices, buttons), worked out by the server as you tick, with the Doctor's verdict; where the buttons go; the folder and the names.

**✓ Apply to the show** (bottom right) puts it all in the show in progress as one step you can undo. *Export a copy…* saves it as a separate file instead.

## Colour looks

Tick **Colour looks** and the **colours** below the Colour family. The palettes are *Warm* (Warm White, Amber, Orange, Red, Pink), *Cold* (Cold White, Light Blue, Cyan, Blue, Lavender) and *Scenic* (Congo, Magenta, Purple, Green, Teal, Yellow). *all* ticks a whole palette, *+ add* a colour of your own, and *★ Save ticked as palette* keeps the ticked colours as a palette of yours (deletes one). Set the **level** with the slider.

A colour is written on a fixture like this:

| Fixture has | What is set |
|---|---|
| dimmer + RGB (+W) | dimmer = level, RGB = colour (Cold White and Warm White also use the white emitter) |
| RGB without a dimmer | RGB = colour × level |
| dimmer + colour wheel | the nearest wheel slot; dimmer = level |
| dimmer only | dimmer = level × brightness of the colour |

**Every channel is declared.** The shutter is open, pan and tilt are centred (or aimed at a place, below), and gobo, prism, macros and programs sit at their "no function" value. A look therefore never inherits what the one before left on an LTP channel (one where the last value set stays). This is where Swiss Knife differs from the wizard on purpose. The wizard's colour, gobo and position buttons each set one part and are meant to stack. Swiss Knife's are whole states, so the last one you press is exactly what you see.

## Gobo, level and strobe looks

- **Gobo looks**: one look per gobo and colour, in the colours you ticked (open white when none is ticked). Only the static gobos of the wheel are offered, not the shake or scroll slots. Below the family, pick the gobos per group; the card says how many looks that makes, since a 17-gobo Sharpy in 3 colours is already 51.
- **Full · Half · Off**: the group in white at 100, 50 and 0 %.
- **Strobe slow · fast**: white strobing at 20 % and 85 % of each fixture's own strobe range, like the wizard's Strobe Slow and Fast. Unlike the wizard's Shutter palettes, this also works on fixtures whose strobe is described differently, such as a Clay Paky Sharpy or a GLP JDC1. Only fixtures with a strobe are in these looks.
- **Blinder hit**: every light of the ticked groups at full, on a **flash** button (on while you hold it).

## Places on the stage

**Places on the stage** (Movement) aims the moving heads of your colour and gobo looks at a place: the stage centre, the audience, or each musician model you placed in [[Stage and Meshes]]. Pick the place below the family. Swiss Knife works out pan and tilt for each fixture from where it hangs on the stage, the way a QLC+ Position3D palette does, so the heads converge on the singer. The look is named `<colour> @ <place>`.

## Movement effects

These are QLC+ EFX functions, made the way the wizard makes them:

| Effect | What it does |
|---|---|
| Circle · Figure eight | A circle or a figure eight around where the heads point now. It rides on the aim of the look that is playing: start a look aimed at the singer, then Circle circles around the singer. |
| Audience sweep | A wide, shallow sweep from side to side, also riding on the current aim. |
| Fly out · Fly in | The beams fly up and down in a cascade. These set the aim themselves, mirrored for heads turned upstage or hanging the other way up. |

The swing is worked out from each fixture's pan and tilt range, so a 50° circle is 50° on a Sharpy and on a spot alike. They work in QLC+ 5.2.2 too: Swiss Knife leaves out the 5.3-only dimmer control.

## Chasers

**Rainbow**, **Split colour**, **Ambient loop**, **Strobe chase** and **Pulse** are chasers with a ready recipe. **Edit…** on a ticked card opens the **effect panel** to change it; **+ New chaser** (in *Your chasers*) builds one of your own on any group.

**Cancel** and **Keep these settings ›**, in the footer, close the panel; the settings go into the show only with **✓ Apply to the show**. Inside a guided route, the route's second row shows *Looks, in Look Builder › Rainbow*; click the tool's name to go back without keeping the changes.

The panel shows the basics:

- **Recipe**: the song presets fill the form; *★ Save as recipe* keeps yours (deletes one of yours). The built-in ones are *Drive (8 steps, 280 ms, cut)*, *Ping-pong 1/8 at 120 BPM*, *Slow build (1/2 at 90 BPM, fade)*, *Left/right hit (1/4, cut)* and *Random sparkle (1/16)*. Yours are saved in `~/.qlc_swiss_knife/look_presets.json`, and the [[Community Library]] can share them.
- **Pattern**, one tile each:

| Pattern | Steps (4 fixtures, left to right) |
|---|---|
| All-hit | all on / all off (with 2+ colours: all on, and the colour changes each step) |
| Left/right | left half / right half, or odd / even |
| Chase | 1 · 2 · 3 · 4 |
| Ping-pong | 1 · 2 · 3 · 4 · 3 · 2 |
| Build-up | 1 · 1-2 · 1-2-3 · 1-2-3-4 |
| Random | *n* fixtures per step, from a **seed**: the same seed always gives the same chaser |

- **Colours** in order: click them below; ✕ removes one.
- **Speed**: BPM (or **Tap** it) and a note length. A quarter note is one beat, so at 120 BPM 1/4 = 500 ms, 1/8 = 250 ms and 1/16 = 125 ms.
- **Fade**: *Cut* or *Soft*.

**More** holds every other setting: *Steps* (repeat or cut the pattern; empty is its natural length), *Seed* and *On per step* (Random), *Split* (Left/right: halves or odd/even), *Timing* in milliseconds instead of BPM, *follow the QLC+ tempo* (steps in beats), the *% of step* a soft fade takes, *Colours* per step or one per fixture, *Type* (dynamic, pulse, movement, special FX: the second letter with the two-letter naming profile), *Background* (lights that are off show a colour at a level instead of going dark), where the moving heads aim (a place or a pan/tilt preset), and the *Name*.

The **preview** shows the colour of each fixture on each step, decoded from the DMX values that will be written, and **▶ Play** runs it at the step time. Each distinct step is one scene (identical steps share it), kept next to the chaser. The chaser uses *Common* fade and duration, so you can still change its speed in QLC+.

## Matrices

**Pixel chase**, **Wave** and **Plasma · Gradient · Stripes** run as RGB matrices on any group laid out as a grid (*Grid* on the card), such as a row of PARs on a truss or the wizard's grids. Groups with colour mixing run them in colour; groups without run them on their dimmers. [[Wizard Repair]] and [[Upgrade Older Shows|Upgrade to QLC+ 5.3]] can lay out grids that follow the stage.

**Pixel bars** (fixtures with several heads in their mode) keep their own form under the Matrix family: tick the bars, pick Chase, Even/Odd, Gradient, Plasma, Waves or Stripes, the colours and the speed, and *+ Add matrix pattern*. The bars make one grid, a row per bar. A bar with a master dimmer gets a Collection that opens the dimmer with the matrix.

## On the console

| Choice | What you get |
|---|---|
| A page per group, like the QLC+ wizard (default) | A new console page with one frame and a page per group, picked in the frame's header (no Loopback universe needed). Each page has an intensity slider, the group's looks in one solo frame (one at a time; a row for the colours, the levels, the strobes and each colour of gobos), its effects as toggle buttons, the blinder as a flash button, PANIC RESET when the show has one, and an XY pad for the moving heads in its own column (it aims at the floor in QLC+ 5.3). |
| One page with every button | The form before 3.3.0: one page, a solo frame per group of looks, one for the chasers, one for the movement effects and one for the matrices. |
| No buttons | The functions only. The Doctor then lists them as *D016 not used*. |

Look buttons wear their look's colour. A page that is full says in the report what did not fit. Move, resize or rename anything afterwards in the [[VC Visual Editor]].

## Names, folders and palettes

- **Names**: *Plain names* give `Back group · Amber` (no group name for *All fixtures*). The *two-letter prefix* profile gives `BS · Amber` and `PD · Rainbow` (group letter + type letter). A name already used in the show gets ` (2)`.
- **Folder**: with *a folder per group* (the default), looks go to *<folder>/<group>/Looks* and everything else to *<folder>/<group>/Effects*, like the wizard's folders. Untick it for the old single folder (*<folder>/Looks*, *<folder>/Chasers/<name>*, *<folder>/Matrices*).
- **Also add QLC+ palettes**: the Dimmer, Shutter, Color and Position3D palettes of [[Upgrade Older Shows|Upgrade to QLC+ 5.3]], for the looks just made, so you can also use them in QLC+ itself. These palettes are added beside the looks: the looks Look Builder makes keep their own values, so changing a palette in QLC+ does not change them.
- An existing **PANIC RESET** script also stops every new look, chaser, movement effect and matrix.
- New Doctor errors block Apply and the export; *Will add* shows them before you press anything.

## Asking Claude

When Claude is connected (see [[Connect Claude to Swiss Knife]]), describe what you want in plain language: "colour looks in red, blue and amber on every group, gobo looks on the Sharpys, a circle and a fly out on the movers, buttons on a page per group". `looks_options` tells Claude what each group can do and where the musicians stand; `build_looks` checks first and then builds. See [[Claude Tools]].

## Example: a band with four PARs and two moving heads

1. Open the show and go to **Look Builder**. The groups show what they can do: the PARs mix colours, the moving heads move.
2. Click **Concert** under *Start from*. Swiss Knife ticks the effects the wizard ticks for a concert and gives each to the groups it suits.
3. Read **Will add** on the right. It lists the looks, chasers, effects and buttons, and the Doctor's verdict.
4. Click **Apply to the show**. It is one step in the History.
5. Open QLC+ and look at the console page of each group.

## If it does not work

- **An effect card is greyed out.** None of your groups can do it. The card says why, for example *needs a gobo wheel*.
- **Apply is blocked.** The result would add a Doctor error. **Will add** shows it before you press anything, so read the Doctor line there.
- **The looks have no buttons.** You chose *No buttons*, so the Doctor lists the functions as *D016 not used*. Choose a page per group, or add buttons in the VC Visual Editor.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: look, chaser, effect, fixture group, gobo, strobe, moving head, pan and tilt, solo frame, palette, Virtual Console.
