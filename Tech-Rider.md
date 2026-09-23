# 📋 Tech Rider

Generate a fixture-type summary from your workspace — grouped by manufacturer, model, and mode — and export it as a PDF for production planning, venue advance, or crew reference.

---

## What it shows

The Tech Rider table is built automatically from the fixtures in your loaded workspace:

| Column | Description |
|---|---|
| **Type** | Manufacturer name |
| **Model** | Full model identifier (manufacturer + model) |
| **Mode** | DMX mode (e.g. "16-Ch", "Standard") |
| **Qty** | Number of fixtures of this type |
| **Patch Range** | First and last DMX patch in the group (e.g. `U1.001 - U1.048`) |
| **Universe(s)** | Which DMX universes this type spans |

A **totals row** at the bottom sums the fixture count and lists all universes in use.

Below the table, a summary line shows the number of fixture types, total fixtures, and universes.

---

## Workflow

1. **Load a workspace** from the Start screen.
2. **Open the Tech Rider tab** — the table populates automatically.
3. **Export PDF** — choose a paper size and click **📄 Tech Rider PDF**. The filename is derived from the workspace name (e.g. `Festival_14fix_v39_TechRider.pdf`).

The show name and event date from the Start screen are printed in the PDF header (see [[Sessions and Files]]).

---

## Example use cases

**Venue advance.** Export the tech rider PDF and email it to the venue or production manager before load-in — they see exactly what fixtures you need patched and on which universes.

**Crew handout.** Print a copy for each tech on site so everyone knows the fixture inventory at a glance.

**Rental check.** Compare the tech rider against the rental company's packing list to catch missing or substituted fixtures before the truck leaves.
