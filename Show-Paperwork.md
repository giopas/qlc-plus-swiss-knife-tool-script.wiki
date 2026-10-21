# Show Paperwork

> **In one minute.** Show Paperwork prints the same show for different readers: a tech rider for the venue, a checklist for the crew at load-in, a patch sheet for whoever sets the addresses, and a show book for you. Example: the venue asks what you are bringing. You send the tech rider, which lists your lights and the stage plot and nothing about how the show is built.

*New in 1.9 (WORKPLAN 2.6).* The Show Book, the Setup Checklist and the Tech Rider used to be three tools that printed the same rig for different readers. They are now **one tool**. Open it from the side menu (**6 · Document → Show Paperwork**) or from the Start card *Document* (Tech rider, Crew checklist, Show book).

Show Paperwork reads the [[Show in Progress]], so it prints the rig as it is now, with every change you applied. It never modifies the show.

## Before you start

- A show open.
- The show name and the event date, which you set here. They also appear in the header of the setlist PDF.

## The screen in four steps

Since 3.9.7 the screen reads from top to bottom, one number for each question.

1. **Who is it for?** Tap one or more readers. A tapped reader shows a tick, so it is never colour alone.
2. **What goes in.** The sections the readers need are ticked for you. The line above says how many (*14 of 16 sections*). Change a tick and a small tag says *Changed by hand*. The details of the tech rider and the patch sheet (event, logo, DIP switches, the thermal printer ticket) appear here, only when those sections are ticked.
3. **On every page.** The show name and the date, printed in the header. Both are optional. *Advanced* holds the folder with extra fixture definitions, which you rarely need.
4. **Check it.** *Preview* shows the pages in the app. It is optional: you can export straight away.

The exports are always at the bottom: **Paper**, **Export CSV (ZIP)…** and **Export PDF…**, with *Take the show elsewhere (.zip)…* on the left.

## Who is it for?

| Reader | Who | Sections |
|---|---|---|
| **Tech rider** | the venue, before the gig | fixture types (make, model, mode, quantity, channels, patch range, universes, totals) and the stage plot |
| **Crew checklist** | the crew at load-in | every fixture with a box to tick, its patch, groups and 3D position, plus the stage plot |
| **Patch sheet** | the crew at the rig | every fixture by universe and address, with its **DIP switches**; also available as a ticket for a thermal printer (see below) |
| **Show book** | you at the desk | summary, patch, function index, scenes with decoded values, chasers, collections, EFX, shows, scripts, the Virtual Console page by page with key and MIDI, Doctor |

The sections fall into three groups. **The rig** (tech rider, patch list, load-in checklist, stage plot) is what the venue and the crew need. **The show** (summary, function index, scenes, chasers, collections, EFX, shows, scripts) and **Console & checks** (VC layout, Doctor) stay with you.

The preview draws the **stage plot** from above and from the audience, like the PDF page.

Tap a second reader to combine both in **one PDF**, for example *Tech rider + Crew checklist* for a festival advance. The ticks follow the readers, and you can change them. Tap every reader off and the ticks are yours alone: the tag says *Your own selection*.

**What leaves your hands.** When you choose only *Tech rider*, *Crew checklist* and/or *Patch sheet*, the paper carries no function names, key or MIDI maps, Virtual Console or Doctor. Those boxes are locked (hover one to see why), and the server enforces the same rule. Only the rig, its patch and the stage plot go out.

### The rider's details *(new in 2.6)*
Under *Tech rider* you find three boxes, all on by default. Each adds something to the rider:

- **The patch of each fixture**: universe, address and channels.
- **Where it hangs and its tilt**: the centre measured from the stage's left and back edges, the height of the underside above the floor, and the tilt in words (*45° to the front*, *straight down*).
- **The set pieces on the stage**: the visible 3D meshes with their place and size. Hidden meshes are left out.

These values come from the 3D stage as you see it in [[Stage and Meshes]]. The paper still carries nothing about functions or the Virtual Console.

## Output

- **Preview** (optional, step 4) shows the paper in the app, with *Expand all* and *Collapse all* once it is drawn. **Export PDF…** and **Export CSV (ZIP)…** sit at the bottom right, next to the paper size.
- The file is named after the show and the presets: `<show>_TechRider.pdf`, `<show>_CrewChecklist.pdf`, `<show>_TechRider_CrewChecklist.pdf`, `<show>_ShowBook.pdf`.
- **Show name and date** go in the page header and the file name. Type them in step 3, *On every page*; if you leave it blank, the workspace file name and today's date are used. The session remembers them. *(Until 1.9 they were on the Start screen.)*
- The **stage plot** has a page of its own, with a top and a front view drawn from the 3D positions. Fixtures without a position are left out, so place them in [[Stage and Meshes]] or in QLC+'s 3D view.
- **Paper** (bottom right, next to *Export PDF…*): A4, A3 or US Letter, landscape or portrait. The session remembers your choice. The CSV export holds `rider.csv`, `checklist.csv` (with an empty *Done* column), `stage_plan.csv` and the show book files as before.
- **Take the show elsewhere (.zip)…** sits next to the exports. It saves the show with the fixture definitions QLC+ does not ship with, the side files and a short text, for another computer. See [[Workspace Doctor]].
- Under *Advanced* in step 3 you can add a **QXF folder** for decoding DMX values in the show book. The definitions next to the show and the QLC+ library are used anyway.

## Patch sheet

*New after 2.0.* The patch sheet is for setting the fixtures on the rig. It has one table per **universe**, sorted by address. Each fixture shows its QLC+ ID, its address range (`015-021`), channels, name, fixture, mode, a **DIP-switch diagram** and the switches to turn ON.

- **DIP switches**: switch *n* is worth `2^(n-1)`, so switch 1 = 1, switch 2 = 2, switch 3 = 4, up to switch 9 = 256 and switch 10 = 512. The diagram looks like the real part, with a blue body and white levers. A switch is ON (lever up) when its value is part of the start address: 15 = 1 + 2 + 4 + 8, so switches 1, 2, 3 and 4. Choose **10** or **9** switches to match your fixtures (on some fixtures the 10th switch selects a function and is not part of the address). An address that does not fit on the switches is marked.
- **Event / venue** and a **Logo…** (PNG or JPEG) are printed at the top. The browser remembers the logo, and **Remove logo** clears it.
- **Thermal printer ticket**: **80 mm PDF…** and **58 mm PDF…** make one long page of that width, with one block per fixture, big address numbers and the DIP diagram in outline with black levers. **TXT 58…** and **TXT 80…** make plain text (32 or 48 characters a line, `DIP [##..#.....] ON 1,2,5`) for printer apps that print text. Swiss Knife does not talk to the printer itself, so print the file from your computer or phone.
- **CSV**: `patch_sheet.csv` in the ZIP. Its first columns follow the layout proposed for QLC+'s own patch export (issue #2086): universe, address, manufacturer, model, mode, name. Then come channels, last address and DIP switches ON.

The patch sheet was inspired by OH Show's QLC+ patch tools (DMX patch PDF with DIP switches, receipt-printer patch list).

## Where did the old tools go?

- **Show Book**: preset *Show book*, with the same sections and the same PDF.
- **Setup Checklist**: preset *Crew checklist*, the table with tick boxes, 3D positions and the blueprint page.
- **Tech Rider**: preset *Tech rider*, now with channels per fixture and totals.

An old link or session that opens *Checklist* or *Tech Rider* opens Show Paperwork with that preset.

## If it does not work

- **Some boxes are locked.** When you choose only the tech rider, the crew checklist or the patch sheet, the paper carries no function names, key or MIDI maps, Virtual Console or Doctor. That is on purpose. Choose *Show book* for yourself, or tap every reader off to tick your own sections.
- **I want two papers in one PDF.** Tap a second reader, for example *Tech rider + Crew checklist* for a festival advance.
- **The cabling plan is not in the crew checklist.** Keep a plan next to the show first in [[Cabling]]. Then the checklist carries the load-in order, the cables and the plot.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: patch, address, DIP switch, DMX universe, plot.
