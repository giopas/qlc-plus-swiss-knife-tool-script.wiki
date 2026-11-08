# Setlist Manager

> **In one minute.** Setlist Manager turns tonight's song list into a cue list in QLC+: one step per song, each playing the look or chaser you chose. The player with the pedal steps through it during the gig. Example: a band of five plays 34 songs. You paste the list, press **Auto-match**, fix the few songs it missed, and apply.

Build a complete show cue list from a plain-text setlist and map each song to a QLC+ function, without touching any XML by hand. The **multi-slot design** gives every QLC+ CueList in your workspace its own tab, so you can manage an entire multi-set show in one session.

---

## Before you start

- A show with the looks or chasers you want to use, one per song or a few shared by many.
- Your songs, one per line, as a text file, from the clipboard or typed in.
- A song with no function chosen is left out of the cue list. Apply tells you which ones.

## Layout

The view has three columns, in the style of FileBot:

| Column | Contents |
|---|---|
| **Slots** | One tab per CueList/Chaser pair detected in the workspace, plus `+ Add Slot` / `× Remove Slot` |
| **Songs** | Your setlist, as editable rows with per-song timing |
| **Function pool** | Every function parsed from the workspace, with usage counts and descriptions |

The function pool sits in a drawer on the right. On wide windows (1500 px and up) it docks beside the slots, and on narrower ones it opens as an overlay. The filled **Show QLC+ functions ▸** button in the Actions column opens it, and it then reads **Hide QLC+ functions ◂**; ✕ in the drawer's header closes it too. While the drawer is closed, a tab on the right edge also opens it, and the song list takes the free room. Swiss Knife remembers your choice.

---

## Workflow

### 1. Load your workspace
Open a `.qxw` with Open… in the header, from the Start screen, or by drag and drop. Every CueList found gets its own slot tab, linked automatically by position, and the VC CueList caption is shown for orientation.

The first CueList opens by itself, **with the songs it already plays**. Each step of its chaser becomes a song row with its fades and hold. A step that plays a copy made by an earlier *Apply* is matched to the original function, so you see the same matches as when you made it. Nothing in the show changes until you press *Apply* again. A CueList whose chaser is empty starts with an empty list.

**Rename a CueList.** Press ✎ beside it, type the new name and press *Rename* (or Enter). Tick *rename its chaser too* to give the chaser it plays the same name; the box is ticked when the two names are the same already. When another function has that name, the chaser keeps its own. A rename is one step of the History.

### 2. Build your setlist
- Type song names directly into the song table.
- **Paste a plain-text setlist**, one song per line.
- Use **Load setlist…** to open a setlist `.txt` you saved earlier (see *Setlist files* below).

Loading or pasting a setlist into a slot that already has songs keeps their functions: a song with the same name keeps its function, fades and hold, and the file brings the order, new songs and BPMs (`Song | 128 BPM`). Songs still without a function are auto-matched right away; the status line says how many kept their function, how many were matched and how many are left.

Reorder rows with the ▲/▼ buttons, and add or remove rows as you need.

### 3. Assign functions
For each song, pick the matching QLC+ function from the pool:

- **Auto-match** runs a four-stage fuzzy matcher (exact, substring, token, fuzzy) and maps all unassigned songs in one click. When both exist, it prefers base functions over existing clones, and a song that matches a copy from an earlier Apply gets the function the copy was made from.
- **Manual**: select a song, then click a pool function (or press ◀ Assign).
- **Bulk assignment**: `Ctrl+click` (⌘+click on macOS) toggles songs in a multi-selection, and `Shift+click` selects a range. Clicking a pool function then assigns it to **all selected songs at once**, and ✕ Clear Song clears them all.

Each assigned song shows an **origin line** with the function ID, its **VC button caption** (blue monospace) and its dictionary description (italic grey), so you can see what will fire. A song assigned to a generated clone also shows `↑ [ID] Parent Name`, the base function the clone came from.

**Notes in the cue list.** When Swiss Knife builds the setlist, each cue gets a note that names the Virtual Console button that plays the same look, so the operator knows which button it is. The cue list already shows the cue's name, so the note does not repeat it. Some examples:

- `↪ [5225] button: XM · TMO Drive`: a button plays this look;
- `↪ [5222] buttons: ▪ STAGE PATTER, AS · Stage Patter`: two buttons do;
- `↪ [5220] no button · plays SONG: 1979 Haze Drift`: no button plays it, and the note says what the cue plays.

The number in brackets is the original function, the one you assigned, and not the copy the cue plays. Its name is added only when the cue has a different name. QLC+ keeps step notes in the show and shows them in the cue list, so they survive a relaunch. When QLC+ re-saves a show it forgets Swiss Knife's copy marker, and the Setlist reads the reference back from the note.

**Notes stay up to date.** When a show opens, every setlist cue without a note gets one, and Swiss Knife's own notes (they start with `↪`) are rewritten when they no longer match the show: the functions were renumbered, or a button was added or removed. **Save as new file…** does the same check before it writes, when the show changed. A note you typed yourself in QLC+ is never touched. Refreshing the notes is one step of the [[Show in Progress|History]], so ↶ undoes it. Swiss Knife finds the original through its copy marker, from the name of an old-style copy (*Song (Setlist)*), or, for a copy whose marker QLC+ dropped, as the one function with the same content that a button plays. To do it by hand, use *Actions › Workspace › ↪ Add references to the cue notes*.

> To type a note in QLC+ 5, double-click the Note cell, type, and press **Enter**. Clicking elsewhere or switching view drops the text. QLC+ doesn't mark the show as changed for a note, so **save it yourself** (⌘S / Ctrl+S).

If the show has no cue list yet (a Quick Start show, for example), the slot list says so and offers **▶ ＋ Add a setlist CueList**. That adds a CueList to the first Virtual Console page, playing a new, empty chaser called *Setlist*, and its slot appears at once. To choose the page or the position yourself, use the [[VC Visual Editor]] (*＋ Add & wire* › **▶ Setlist cue list**, at the top).

A song with **no function assigned** can't become a cue. On Apply, the Setlist Manager tells you which songs it left out, and the show report lists them.

A song whose function **lights nothing** gets an **orange dot** and a warning, because the stage would go dark on that song. This happens with an empty scene, or with a chaser or collection that has no steps. Assign another function, or give the song a look in the [[Look Builder]]. The [[Workspace Doctor]] reports the same case as **D018** on the cue list.

### Import and tablet
- **Import / paste…** (in the Setlist TXT group) takes a paste, **From the clipboard**, or a .txt / .csv / .tsv file. Numbering (*1.*, *2)*, *03 -*, bullets) is dropped. A line of its own such as `--- Set 2 ---`, *Encore* or *Set 2* starts a new set, while a song like *Set Fire to the Rain* stays a song. A CSV with a header row may have the columns *Song / Title, Set, Fade in, Hold, Fade out* (in seconds or m:ss). You see the songs and the sets found first, then import them into this slot, replacing its songs or adding after them.
- **Tablet page…** writes one `.html` file with every setlist. It has big type, a tap on a song ticks it off (the tablet remembers it), set tabs, A− / A+ buttons, light and dark themes, and optionally the QLC+ function names. It needs no app and no network: send it by AirDrop, mail or a cloud drive and open it in the tablet's browser. The button opens the *Tablet on stage* screen in Simple page mode. For a page that follows QLC+ live (the current cue moves when the pedal does), and for song cards, see [[Tablet on stage]].

### 4. Set timing (optional)
Each song has its own **In**, **Hold** and **Out** times, written into the generated chaser steps, in milliseconds.

- **In** is how long the look takes to fade up from dark. 0 snaps it on.
- **Hold** is how long it stays fully on before the next step. The tick **Wait for the pedal (Inf)** makes the hold infinite: the look stays until you step on the pedal or press Go. This is the default. Untick it to type a time. An empty box means 0.
- **Out** is how long it takes to dim down. 0 snaps it off.

When you select several songs, the timing panel reads `— N songs selected —` and is disabled.

### Tempo per song (optional)

A chaser is a row of looks that change one after another. Each look is a **step**. By default every step lasts the time stored in the chaser, whatever the song does. With a tempo, the steps follow the music.

**BPM** is the speed of the song: beats per minute, the taps of a foot or of the drummer's hi-hat. 120 BPM is 2 beats every second. 60 BPM is 1 beat per second, a slow song.

**Beats** (the field under BPM) is how many of those taps one step lasts. It is a number of beats, not a time. The default is 1: the look changes on every beat.

| Beats | The look changes | Feels like |
|---|---|---|
| 0.5 | twice per beat | very busy |
| 1 | on every beat | the default |
| 2 | every second beat | calmer |
| 4 | once per bar of 4/4 | slow, one look per bar |

How long is one step? `60 000 ÷ BPM × Beats`, in milliseconds. At 128 BPM one beat is about 469 ms, so with Beats 1 a step lasts about 469 ms, with Beats 4 about 1 875 ms. At 90 BPM with Beats 1 a step lasts about 667 ms.

**How to use it**

1. Type the speed in the **BPM** field of the song (20 to 400), or write it in the list: `Song name | 128BPM`. Leave it empty and the chaser stays exactly as it is.
2. If the chaser should change more slowly or faster than once per beat, set **Beats**. Leave it at 1 if you do not know.
3. A badge beside the song says what the check found: the steps already fit, they do not fit, or the song's function cannot be timed (it is a scene, it follows the QLC+ tempo, or its steps wait for the pedal).
4. **✓ Apply to the show** rewrites the time of every step of that song's chaser. The proportion between fade and hold is kept, so a soft chaser stays soft.

**What stays safe**

- The original chaser is never changed. The new timing goes into the copy built for that song, so a chaser used by two songs at two tempos gives two copies, each with its own speed.
- A song without a BPM is built as before.
- The change is in the show in progress, so it is in the History, can be undone, and the Doctor checks it.
- A title that starts with a number, such as "99 Luftballons", stays a title: the word BPM is needed unless a bar `|` comes first.

Beats here are not the "beats" of QLC+'s own tempo setting. A chaser that is set to follow the QLC+ tempo is left alone and marked as such.

The idea comes from mjcmatrix (Matt C), [QLC+ wiki](https://github.com/mjcmatrix/qlcplus/wiki).

### 5. Save Songs
**Save Songs** stores assignments and timing on the server, and you need it before generating. Switching slots **auto-saves silently**, so nothing is lost when you move around.

### 6. ✓ Apply to the show
**✓ Apply to the show** (earlier called *Generate QXW*) builds the chasers in the [[Show in Progress]]. *Export a copy…* saves a separate file instead. Apply processes **every slot that has at least one assignment** and builds the cloned Chaser sequences, so one click covers the whole show. Slots that have songs but no assignments are skipped and never wiped. **Save as new file…** in the header then writes the show, and your original file stays untouched.

Clones are tagged internally with a `SwissKnifeClone` XML attribute and not with a name suffix, so QLC+'s Show Manager displays **clean song names**. QLC+ ignores the attribute, so playback is unaffected. Clone-of-clone chains cannot form, because regenerating always traces back to the ultimate original.

### 7. Export
- **Export PDF** makes a formatted per-slot setlist document (song names, functions, timing) with a paper and font-size selector. Print it and tape it to the desk. Cue names show the **original function name** and not the cloned ID, so the PDF reads "Warm Wash" instead of "Warm Wash (Setlist)".
- **Multi PDF**: tick the checkboxes next to each slot in the slot list, then click **Multi PDF** to combine several setlists into one PDF. This is handy for printing an entire multi-set show in one go.
- **Export XML text summary** gives the raw chaser block as text, for pasting or inspection.

Export filenames come from the workspace name and the setlist or cuelist name (for example `Festival_14fix_v39_Set1.pdf`). The show name and event date, set in Show Paperwork, appear in the PDF header (see [[Sessions and Files]]).

If you have connected Claude to Swiss Knife, Claude can also work with your setlists through the same connection. See [[Connect Claude to Swiss Knife]].

---

## The function pool

| Marker | Meaning |
|---|---|
| ★N | The function is assigned to N songs |
| ✦ (orange) | The function is a Swiss Knife-generated clone |
| Used / Unused filter | Show only assigned or only free functions |
| ↺ refresh | Re-fetch the functions with the latest descriptions from the [[Dictionary Manager]] |

Descriptions entered in the Dictionary appear inline in the pool. They help most here, because they tell you which of five similarly named scenes is the right one.

---

## Cleaning up clones

Two buttons deal with generated clones. They differ in **scope** and in **what they touch**:

| | Purge Clones | Delete Clones from WS |
|---|---|---|
| Scope | Active slot only | Whole workspace, all slots |
| Touches | Song **assignments** only | Clone **function definitions** in the XML |
| Clone functions | Stay in the workspace | Deleted (including legacy unmarked leftovers from versions before 1.1.2) |
| Affected songs | Unassigned, so Re-Match or assign by hand | Re-pointed to the surviving original function; unassigned only if none exists |
| Typical use | "My matches in this slot are wrong, start over" | "Strip all clone bloat from previous generations" |

- **Purge Clones** unassigns the songs in the active slot that are linked to a generated clone, so you can match them afresh. Nothing is deleted from the workspace.
- **Delete Clones from WS** removes every generated clone function from the in-memory workspace. That covers clones marked with the `SwissKnifeClone` attribute, legacy `(Setlist)`-suffixed ones, and unmarked structural duplicates left by older versions. Songs assigned to a removed clone are re-pointed to their original function, so assignments and their VC button display survive the cleanup.

**To get a clean showfile**, click **Delete Clones from WS**, then **✓ Apply to the show** and **Save as new file…**. Applying also runs an integrity pass that strips empty or dangling chaser steps and empty leftover `(Auto)` chasers, so the saved file holds no residue from earlier iterations.

- ✎ **Rename to CueList** renames the underlying Chaser in the XML to match its CueList caption, which keeps the show file tidy.
- **Unassign All** clears every assignment in the active slot (after a confirmation).

---

## Setlist files

Each slot remembers its own setlist `.txt`. **Save setlist…** writes the songs and their functions, one song per line:

```
Song title|qxw_id|qxw_name|fade_in|hold|fade_out
```

**Load setlist…** opens it again into the slot. Assignments, re-match data and timing all survive a restart. Session files (`.qsk`) remember the per-slot paths and reload everything automatically (see [[Sessions and Files]]).

---

## Example use cases

**Weekly cover-band gig.** Your master workspace has one polished function per song. Each week you paste the new setlist, hit Auto-match (most titles match instantly), fix the two or three odd ones by hand, press ✓ Apply to the show, press Save as new file…, and load the output file on the gig laptop. It takes ten minutes and no XML.

**Three-set wedding show.** The workspace has three CueLists (Set 1 / Set 2 / Dance), and each gets its own slot tab. Paste each set's songs into its slot and assign them. A single ✓ Apply to the show then writes all three cue lists into the show.

**Re-matching an updated setlist.** The band swaps two songs the day before. Load your saved `.qsk` session, edit the two rows, run Auto-match again (it finds the existing clones and shows their `↑ parent` origin), and regenerate. The generator traces clones to their originals, so repeated regeneration never stacks clones.

**Generic filler cues.** To give all five in-between talking moments the same "Warm wash" function, Ctrl+click the five rows and click the function.

## Songs with a click: a Show as the cue

A cue can run a QLC+ **Show** (a timeline from the Show Manager, with lights and, if you like, a sound file) instead of a plain scene. Assign the Show to the song like any other function.

- The cue should **wait for the pedal** (the default). The Show then plays to its end and the next press moves on. A cue with a time shorter than the Show cuts it off; the song shows an orange pill ("Show 90 s · cut off after 30 s") and the Doctor says D025.
- The pill shows the Show's length. A Show with nothing on its timeline says "empty Show".
- The **Picture** button next to the tag draws the Show as coloured bars (a row for each track, a bar for each item, sound files marked when they are not found). It is only a picture; see [[Song Builder]].
- To cut a song into several cues, make one cue for each section by hand in the cue list. A Show is one cue.
- **One entry for each function.** In the list of QLC+ functions, each scene, chaser or Show appears once. The copies the Setlist Manager makes for its cues are not listed beside the originals (since 3.10.0); a ✦ beside an original says it has a copy.
- **Built a song again in the Song Builder?** The Setlist Manager's copy of that Show follows the new build by itself (since 3.10.0), so the cue plays the latest version.
- **Edit the original Show, not the copy.** Apply makes a copy of each Show for its cue and rebuilds the copies every time. Something you add to a copy inside QLC+ is lost on the next Apply, and Apply tells you when that happens.
- A sound file is stored as a path. If you move the show to another computer, the Doctor (D024) warns when the file is not there, and *Take the show elsewhere* lists the files to copy by hand.

## If it does not work

- **A song is missing from the cue list.** A song with no function assigned cannot become a cue. Apply lists the songs it left out, and so does the show report.
- **A song has an orange dot.** Its function lights nothing, for example an empty scene or a chaser with no steps, so the stage would go dark. Assign another function or build a look for it in the Look Builder.
- **A note I typed in QLC+ was lost.** In QLC+ 5, double-click the Note cell, type and press Enter. QLC+ does not mark the show as changed for a note, so save it yourself with Ctrl+S or ⌘S.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: setlist, cue list, cue, chaser, fade, hold, BPM, beat, beats per step, function.
