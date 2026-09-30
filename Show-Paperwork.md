# Show Paperwork

*New in 1.9 (WORKPLAN 2.6).* The Show Book, the Setup Checklist and the Tech Rider are **one tool**: they printed the same rig for different readers. Side menu → **6 · Document → Show Paperwork**, or the Start card *Document* (Tech rider · Crew checklist · Show book).

It reads the [[Show in Progress]] — the rig as it is now, with every change you applied — and never modifies it.

## Who is it for?

| Preset | Reader | Sections |
|---|---|---|
| 🎟 **Tech rider** | the venue, before the gig | fixture types (make, model, mode, quantity, channels, patch range, universes, totals) + stage plot |
| ✅ **Crew checklist** | the crew at load-in | every fixture with a box to tick, patch, groups, 3D position + stage plot |
| 📖 **Show book** | you at the desk | summary, patch, function index, scenes with decoded values, chasers, collections, EFX, shows, scripts, the Virtual Console page by page with key/MIDI, Doctor |
| ⚙ **Custom** | anyone | tick the sections you want |

The sections are in three groups — **The rig** (tech rider, patch list, load-in checklist, stage plot: what the venue and the crew need), **The show** (summary, function index, scenes, chasers, collections, EFX, shows, scripts) and **Console & checks** (VC layout, Doctor) — the last two stay with you.

The preview draws the **stage plot** from above and from the audience, like the PDF page.

**⇧-click** a second preset to combine them in **one PDF** (e.g. *Tech rider + Crew checklist* for a festival advance). The ticks follow the presets; you can change them.

**The rider leaves your hands.** When only *Tech rider* and/or *Crew checklist* are chosen, the paper never carries function names, key/MIDI maps, the Virtual Console or the Doctor — those boxes are locked, and the server enforces the same rule. Only the rig, its patch and the stage plot go out.

## Output

- **🔍 Preview** (optional) shows the paper in the app; **📄 Export PDF…** or **📊 Export CSV (ZIP)…** bottom right, next to the paper size.
- The file is named after the show and the presets: `<show>_TechRider.pdf`, `<show>_CrewChecklist.pdf`, `<show>_TechRider_CrewChecklist.pdf`, `<show>_ShowBook.pdf`.
- **Show name and date** for the page header and the file name: the *For the header* line above the preview (blank = the workspace file name and today). They are kept in the session. *(Until 1.9 they were on the Start screen.)*
- The **stage plot** has a page of its own (top and front view, from the 3D positions). Fixtures without a position are left out — place them in [[Stage and Meshes]] or QLC+'s 3D view.
- **Paper** (bottom right, next to *Export PDF…*): A4, A3 or US Letter, landscape or portrait — remembered in the session. CSV: `rider.csv`, `checklist.csv` (with an empty *Done* column), `stage_plan.csv`, and the show book files as before.
- Optional **QXF folder** for decoding DMX values in the show book (definitions next to the show and the QLC+ library are used anyway).

## Where did the old tools go?

- **Show Book** → preset *Show book* (same sections, same PDF).
- **Setup Checklist** → preset *Crew checklist* (the table with tick boxes, 3D positions and the blueprint page).
- **Tech Rider** → preset *Tech rider* (now with channels per fixture and totals).

An old link or session that opens *Checklist* or *Tech Rider* opens Show Paperwork with that preset.
