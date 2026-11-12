# Song Builder

Build a song's **Show** from a table, as a list of parts, and not by dragging boxes on a timeline. The result is one Show with the whole song, music included. In the Setlist Manager that Show is one cue for the song, so the cue-per-section problem does not arise.

![The Song Builder with the demo song: parts, lengths in bars, and the coloured bar](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/25-song-builder.png)

## When to use it

- A song with a click or a backing track, where the lights must follow the song's parts (intro, verse, chorus…).
- You already have the looks (scenes and chasers) and want to string them together with lengths, repeats and fades.

For fine hand work (moving a single item by a fraction of a second) QLC+'s own Show Manager stays the better tool.

## How to use it

Open the show, then **Song Builder** in the side menu (group 4, Run the show). The screen has three numbered blocks, filled in from top to bottom, and one button at the bottom right.

### 1. Song

- **Song**: *A new song*, or one built here before, to change it.
- **Name**: the name of the Show the tool makes, usually the song's.
- **Tempo (BPM)** and **Time** (4/4 by default). Leave the tempo empty for a song without one.
- **Count lengths in**: *Bars*, *Beats* or *Seconds*, one choice for the whole song. When you type a tempo into a new song, it switches to bars by itself.

### 2. Music

One choice:

- **No music**: the Show is as long as its parts.
- **A sound file…**: press **Browse…** and pick it (or type its path). A file in the show's folder is written as its name only, the way QLC+ does it, so the show and its music can move together. A box for the length only appears when the file's length can't be read, or the file isn't on this computer.
- **A click track, made for this song**: pick the click sound and press **Make the click track** (see below).
- **A sound already in the show**, listed by name.

The line under it says what was found, for example *Found, 0:32.0 long*.

### 3. Parts

One row for each part, in the order they play:

- **Part**: its name. Rows with the same name share a track, as in a hand-made Show.
- **Look**: click the box and pick a scene or a chaser from the same list as in the Setlist Manager.
- **Length**: a number in the unit you chose (`8` bars, `16` beats, or `8s` / `0:08`). On the last row, **⇥** plays it **to the end** of the music. You can also type `until 1:20` (or `until bar 17`) to stop at that point counted from the start of the song.
- **Tempo**: the tempo the part plays at. A part that changes it shows it in colour with a ♩; the parts that carry it on show it in grey. Click it to change it.
- **Starts**: where the part starts, as a bar or beat number, or a time.
- **⋯** opens what most songs never need, and a closed row shows what is set there as small tags:
  - **Repeat**: how many times in a row.
  - **Fade in / Fade out**, in seconds. Empty keeps the look's own fade; **0** means no fade.
  - **Tempo from here**: a new tempo for this part and every part after it, until another part sets its own. Empty carries on with the tempo before it.
  - **Chaser steps**, only for a chaser: *its own timing*, *every beat*, *every 2 beats* or *every bar*, at the tempo of the part. A scene has no steps, so it isn't offered.
- **↑ ↓** move a row, **⧉** copies it just below (handy for a second verse), **×** removes it.
- **Start from a typical song**, on an empty table, fills in Intro, Verse, Chorus, Verse, Chorus and Outro with usual lengths. You then pick the looks.

The **coloured bar** under the table follows every key you type: one segment per part in the colour of its track, a small ♩ mark where the tempo changes, and the music below on the same scale. A hatched *Free* area is music that no part covers; a hatched grey segment is a part that isn't finished yet, and the line under the bar says why.

### Build

**Build the Show** sits at the bottom right like Apply on the other tools. It waits for a name, and says so beside it. The line next to it says what is left to do (a look for a part) or that the song is ready. **Build the Show** adds the Show to the show in progress as one step in the History, so Undo works. Build again after a change: the tool **replaces** the Show it made and the copies it made for it, and a copy the Setlist Manager plays is updated too. Then assign the Show to the song in the Setlist Manager and leave the cue on **Wait for the pedal**.

## Make a click track

Choose **A click track, made for this song** in block 2, pick the sound (**Beep**, **Wood block** or **Soft tick**) and press **Make the click track**. It writes a sound file with a click on every beat and a louder one on the first beat of each bar, next to the show, and uses it as the music. It follows the tempo of each part: where a part changes the tempo, the click changes too, starting on the first beat of a bar. It lasts as long as the parts, or the music if that is longer. Fill in the tempo and the lengths first, and make it again after you change them.

## Play it in QLC+ (a quick test)

1. Save the show and open it in QLC+ (5.2.2 or 5.3).
2. Click **Show Manager** at the top, then click the song's name (the one with the little clapperboard) in the list on the right.
3. Press the grey **▶** above the timeline. You hear the clicks and the coloured bars light up in turn: the lights change on the beat where each part starts, and everything ends together with the click.
4. Press **■** to stop. In the Virtual Console, the setlist cue list plays the same song with its ▶ button.

No sound? Check the Mac's or PC's volume and **Input/Output → Audio** in QLC+, and check that the click file is still where the show says it is (the show remembers its place on this computer).

## Try it on the demo

`tests/corpus/SongBuilder_demo.qxw` (with `SongBuilder_demo.wav` next to it) is a QLC+ 5.3 show with two songs already built: *Demo Song* with a short music file and *Demo Instrumental* with none. Open it in Swiss Knife, go to Song Builder and pick it in the **Song** box of block 1. More test shows are on [[Test Shows]].

## See any Show as a picture

Any Show of the open file, not only the ones this tool built, can be shown as the same coloured bars: one row for each track and one bar for each item, with the sound and video items marked when their file is not found. It is only a picture, with nothing to drag. QLC+'s own Show Manager stays the place for fine work.

- In the [[Setlist Manager]], a song that plays a Show has a **Picture** button next to its Show tag.
- In the [[Workspace Doctor]], a finding about a Show (an empty Show, a cue shorter than its Show) has a **Picture** button.

## What it does not do

- It does not cut a music file. QLC+ always plays a sound from its start.
- It has no timeline to drag. Parts follow each other in the order of the table.
- A scene's own copy is used only when a fade is set; without fades the Show points to your original scene.

## If it does not work

- **"a part has no look".** Click the Look box and pick a scene or chaser from the list.
- **"needs a tempo".** A song that counts in bars or beats needs the tempo in block 1.
- **"to the end" says it needs the music.** Choose the music in block 2 first.
- **The chaser steps setting is missing.** It is only offered when the look is a chaser; a scene has no steps.
- **The music file is "not found".** A name on its own is looked for next to the show. Press **Browse…** and pick the file again, or type its length in the box that appears to carry on.
