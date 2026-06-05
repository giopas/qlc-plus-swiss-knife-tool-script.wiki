# 🎵 Setlist Manager

Build a complete show cue list from a plain-text setlist and map each song to a QLC+ function — without touching any XML by hand.

---

## Workflow

### 1. Load your workspace
Paste the path to your `.qxw` file in the header bar and click **Load**, or use **Browse…** to pick it from a file dialog. All tabs populate from the same loaded file.

### 2. Build your setlist
The left panel is your **setlist** — a list of songs. You can:
- Type song names directly into the table
- Paste a plain-text setlist (one song per line) using the **Paste setlist** button

### 3. Assign functions
The right panel shows your **function pool** — every function parsed from the workspace. For each song, pick the matching QLC+ function from the pool. You can:
- Drag a function row onto a song row
- Use **Auto-match** to let the tool fuzzy-match names automatically (exact → substring → token → fuzzy)
- Override any assignment manually

The pool shows usage counts and marks already-generated clones with ✦.

### 4. Set timing (optional)
For each song you can set **Fade In**, **Hold**, and **Fade Out** times (in seconds). These are written into the generated Chaser steps.

### 5. Generate QXW
Click **Generate QXW** to produce a new workspace containing cloned Chaser functions for each assigned song. A native Save dialog opens — choose where to save. Your original file is untouched.

### 6. Export PDF
Click **Export PDF** to produce a formatted setlist document with song names, assigned functions, and timing. A paper/font-size selector appears first.

---

## Tips

- **Used / Not Used filter** — toggle in the pool toolbar to see only unassigned or already-used functions.
- **Slot tabs** — if your workspace has multiple CueLists, each gets its own slot tab. Switch between them to manage multiple cue lists in one session.
- **✦ star** — click the star on a pool row to copy its name into the clipboard for reference.
- The **Rename to CueList** button renames the underlying Chaser in the XML to match its CueList caption, keeping your show file clean.
