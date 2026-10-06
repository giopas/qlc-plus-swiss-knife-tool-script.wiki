# Show Paperwork

*New in 1.9 (WORKPLAN 2.6).* The Show Book, the Setup Checklist and the Tech Rider are **one tool**: they printed the same rig for different readers. Side menu → **6 · Document → Show Paperwork**, or the Start card *Document* (Tech rider · Crew checklist · Show book).

It reads the [[Show in Progress]] — the rig as it is now, with every change you applied — and never modifies it.

## Who is it for?

| Preset | Reader | Sections |
|---|---|---|
| 🎟 **Tech rider** | the venue, before the gig | fixture types (make, model, mode, quantity, channels, patch range, universes, totals) + stage plot |
| ✅ **Crew checklist** | the crew at load-in | every fixture with a box to tick, patch, groups, 3D position + stage plot |
| 🔌 **Patch sheet** | the crew at the rig | every fixture by universe and address, with its **DIP switches** — also as a ticket for a thermal printer (see below) |
| 📖 **Show book** | you at the desk | summary, patch, function index, scenes with decoded values, chasers, collections, EFX, shows, scripts, the Virtual Console page by page with key/MIDI, Doctor |
| ⚙ **Custom** | anyone | tick the sections you want |

The sections are in three groups — **The rig** (tech rider, patch list, load-in checklist, stage plot: what the venue and the crew need), **The show** (summary, function index, scenes, chasers, collections, EFX, shows, scripts) and **Console & checks** (VC layout, Doctor) — the last two stay with you.

The preview draws the **stage plot** from above and from the audience, like the PDF page.

**⇧-click** a second preset to combine them in **one PDF** (e.g. *Tech rider + Crew checklist* for a festival advance). The ticks follow the presets; you can change them.

**The rider leaves your hands.** When only *Tech rider*, *Crew checklist* and/or *Patch sheet* are chosen, the paper never carries function names, key/MIDI maps, the Virtual Console or the Doctor — those boxes are locked, and the server enforces the same rule. Only the rig, its patch and the stage plot go out.

### The rider's details *(new in 2.6)*
Under *Tech rider* three boxes (all on by default) add to the rider: **the patch of each fixture** (universe, address, channels), **where it hangs and its tilt** (centre from the stage's left and back edges, height of the underside above the floor, tilt in words — *45° to the front*, *straight down*) and **the set pieces on the stage** — the visible 3D meshes with their place and size (hidden ones are left out). They come from the 3D stage as you see it in [[Stage and Meshes]]; the paper still carries nothing about functions or the Virtual Console.

## Output

- **🔍 Preview** (optional) shows the paper in the app; **📄 Export PDF…** or **📊 Export CSV (ZIP)…** bottom right, next to the paper size.
- The file is named after the show and the presets: `<show>_TechRider.pdf`, `<show>_CrewChecklist.pdf`, `<show>_TechRider_CrewChecklist.pdf`, `<show>_ShowBook.pdf`.
- **Show name and date** for the page header and the file name: the *For the header* line above the preview (blank = the workspace file name and today). They are kept in the session. *(Until 1.9 they were on the Start screen.)*
- The **stage plot** has a page of its own (top and front view, from the 3D positions). Fixtures without a position are left out — place them in [[Stage and Meshes]] or QLC+'s 3D view.
- **Paper** (bottom right, next to *Export PDF…*): A4, A3 or US Letter, landscape or portrait — remembered in the session. CSV: `rider.csv`, `checklist.csv` (with an empty *Done* column), `stage_plan.csv`, and the show book files as before.
- Optional **QXF folder** for decoding DMX values in the show book (definitions next to the show and the QLC+ library are used anyway).

## Patch sheet

*New after 2.0.* For setting the fixtures on the rig: one table per **universe**, sorted by address. Each fixture shows its QLC+ ID, its address range (`015-021`), channels, name, fixture, mode, a **DIP-switch diagram** and the switches to turn ON.

- **DIP switches**: switch *n* is worth 2^(n−1) — switch 1 = 1, switch 2 = 2, switch 3 = 4 … switch 9 = 256, switch 10 = 512. The diagram looks like the real part — a blue body with white levers; a switch is ON (lever up) when its value is part of the start address: 15 = 1 + 2 + 4 + 8 → switches 1, 2, 3, 4. Choose **10** or **9** switches to match your fixtures (on some fixtures the 10th switch is a function switch, not part of the address). An address that doesn't fit on the switches is marked.
- **Event / venue** and a **🖼 Logo…** (PNG or JPEG) are printed at the top; the logo is remembered in this browser (**✕** removes it).
- **Thermal printer ticket**: **🧾 80 mm PDF…** / **🧾 58 mm PDF…** make one long page that width, one block per fixture with big address numbers and the DIP diagram in outline with black levers; **TXT 58… / TXT 80…** make plain text (32 / 48 characters a line, `DIP [##..#.....] ON 1,2,5`) for printer apps that print text. Swiss Knife doesn't talk to the printer itself: print the file from your computer or phone.
- **CSV**: `patch_sheet.csv` in the ZIP, with the columns proposed for QLC+'s own patch export (issue #2086): universe, address, manufacturer, model, mode, name — then channels, last address, DIP switches ON.

Inspired by OH Show's QLC+ patch tools (DMX patch PDF with DIP switches, receipt-printer patch list).

## Where did the old tools go?

- **Show Book** → preset *Show book* (same sections, same PDF).
- **Setup Checklist** → preset *Crew checklist* (the table with tick boxes, 3D positions and the blueprint page).
- **Tech Rider** → preset *Tech rider* (now with channels per fixture and totals).

An old link or session that opens *Checklist* or *Tech Rider* opens Show Paperwork with that preset.
