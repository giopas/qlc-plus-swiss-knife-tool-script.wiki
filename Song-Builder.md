# Song Builder

Build a song's **Show** from a table, as a list of parts, and not by dragging boxes on a timeline. The result is one Show with the whole song, music included, and a click track beside it if you want one. In the Setlist Manager that Show is one cue for the song, so the cue-per-section problem does not arise.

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

### 2. Music and click

The music, one choice:

- **No music**: the Show is as long as its parts.
- **A sound file…**: press **Browse…** and pick it (or type its path). A file in the show's folder is written as its name only, the way QLC+ does it, so the show and its music can move together. A box for the length only appears when the file's length can't be read, or the file isn't on this computer.
- **A sound already in the show**, listed by name.

The line under it says what was found, for example *Found, 0:32.0 long*.

Once there is music, two more things appear:

- **Find the tempo** listens to the music and fills in the **Tempo (BPM)** of block 1 and **First beat at**. See [Find the tempo](#find-the-tempo) below.
- **First beat at**: where bar 1 starts in the music, for example `0:01.250`. Most recordings don't start on the beat at 0:00. The first part still starts at 0:00 and also covers the time before the first beat; its length, and every bar and beat after it, count from the first beat. Leave it empty when the music starts on the beat.

Under it, tick **Click track** for a click beside the music, on a track of its own. See [Make a click track](#make-a-click-track).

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

Tick **Click track** in block 2, pick the sound (**Beep**, **Wood block** or **Soft tick**) and press **Make the click track**. It writes a sound file with a click on every beat and a louder one on the first beat of each bar, next to the show. The click goes on a track of its own called *Click*, beside the music, so the band hears the song and the drummer hears the click as well. With no music, the click is the only sound of the song.

- It follows the tempo of each part: where a part changes the tempo, the click changes too, starting on the first beat of a bar.
- It starts on the **first beat**. Before it, the clicks are counted back from the first beat at the same tempo, so a pick-up before bar 1 has its click too.
- It lasts as long as the parts, or the music if that is longer.
- Fill in the tempo, the first beat and the lengths first, and make it again after you change them. The bar says so when the click is shorter than the song.

### The click on its own output

The **output** box next to it takes the name of a sound device, for example the interface that feeds the drummer's in-ear monitors. QLC+ then plays the click there and the music on its main output. Use the name exactly as QLC+ shows it in its **Audio** editor (the list offers the outputs already used in this show). Leave it empty for QLC+'s main output.

If that device is not connected when the show runs, QLC+ plays the click on the main output instead, without a warning, and the audience hears it. The [[Workspace Doctor]] lists every sound sent to an output of its own (I010) so you remember to check it at the venue. Two separate sound devices each keep their own time, so on a long song the click and the music can drift apart by a few milliseconds: try a full song once.

## Find the tempo

**Find the tempo** in block 2 listens to the music and proposes two numbers: the tempo and the first beat. It fills them in; nothing is built until you press **Build the Show**.

- Check them by ear: make the click track and play the song in QLC+ with the click (see below).
- A tempo can come out at half or double the real one. The line under the music offers both: click one to use it instead.
- *Not sure* means the beat is weak or uneven, for example a song without drums. Check it, or type the tempo.
- The first beat is usually right to a few milliseconds, but on some songs it lands one beat or one bar off. Change the box if the click's high beat does not fall on the start of the bar.
- A song that speeds up or slows down (a band not playing to a click) has no single tempo, and no click will stay with it.
- It reads `.wav`, `.mp3`, `.ogg`, `.flac` and `.aiff`, the first six minutes. An `.m4a` cannot be read: use a copy in another format, or type the tempo.

Finding the tempo needs two add-ons, *numpy* and *soundfile*. The downloaded apps include them. When Swiss Knife runs from its sources without them, the line says so: run `pip install numpy soundfile` and start it again. The rest of the Song Builder works without them.

## Play it in QLC+ (a quick test)

1. Save the show and open it in QLC+ (5.2.2 or 5.3).
2. Click **Show Manager** at the top, then click the song's name (the one with the little clapperboard) in the list on the right.
3. Press the grey **▶** above the timeline. You hear the music and the clicks, and the coloured bars light up in turn: the lights change on the beat where each part starts, and everything ends together.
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
- It is not a mixer: one music track and one click, with no volumes. QLC+'s Show Manager can add more sounds by hand.
- It has no timeline to drag. Parts follow each other in the order of the table.
- A scene's own copy is used only when a fade is set; without fades the Show points to your original scene.

## If it does not work

- **"a part has no look".** Click the Look box and pick a scene or chaser from the list.
- **"needs a tempo".** A song that counts in bars or beats needs the tempo in block 1.
- **"to the end" says it needs the music.** Choose the music in block 2 first.
- **The click is a beat or a bar off the music.** Change **First beat at** and make the click track again.
- **The click comes out of the main speakers.** The output named for the click is not connected, or its name differs from the one QLC+ shows in its Audio editor.
- **Find the tempo says it needs numpy and soundfile.** Run `pip install numpy soundfile` and start Swiss Knife again, or type the tempo.
- **The chaser steps setting is missing.** It is only offered when the look is a chaser; a scene has no steps.
- **The music file is "not found".** A name on its own is looked for next to the show. Press **Browse…** and pick the file again, or type its length in the box that appears to carry on.
