# Song Builder

Build a song's **Show** from a table, as a list of parts, and not by dragging boxes on a timeline. The result is one Show with the whole song, music included. In the Setlist Manager that Show is one cue for the song, so the cue-per-section problem does not arise.

![The Song Builder with the demo song: parts, lengths in bars, and the coloured bar](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/25-song-builder.png)

## When to use it

- A song with a click or a backing track, where the lights must follow the song's parts (intro, verse, chorus…).
- You already have the looks (scenes and chasers) and want to string them together with lengths, repeats and fades.

For fine hand work (moving a single item by a fraction of a second) QLC+'s own Show Manager stays the better tool.

## How to use it

1. Open the show, then **Song Builder** in the side menu (group 4, Run the show).
2. Give the Show a name (it is the name of the Show the tool makes, usually the song's). Choose **Lengths in**: *Seconds*, *Bars* or *Beats*. It is one choice for the whole song (you do not mix them). For bars and beats fill in the **BPM** (and the beats per bar, 4 by default).
3. **Music** (optional): leave it on *no music* for a song with no track, pick a sound function already in the show, or choose *music file by path* and press **Browse…** to pick the file (or type its path). A file in the show's folder is written as its name only, the way QLC+ does it, so the show and its music can move together; a name on its own is looked for next to the show. The length of a `.wav` and most `.mp3` files is read from the file; otherwise type it (for example `3:45`). The music is one track and is never cut. No recording yet, or a band that plays to a click? Press **Make a click track** (see below).
4. One row for each part of the song:
   - **Part**: its name. Rows with the same name share a track, as in a hand-made Show.
   - **Look**: click the box and pick a scene or chaser from the same list as in the Setlist Manager (search, type filter, button and description).
   - **Length**: a number in the unit you chose (`8` bars, `16` beats, or `8s` / `0:08` in seconds). Two more ways to say it:
     - **to the end**: runs up to the end of the music. Only the last part can use it, and it needs the music's length.
     - **⇥** (button beside the box): writes the number that makes this part end exactly where the music ends, in your unit.
     - **until 1:20** (or `until bar 17`, `until beat 33`): stops at that point *counted from the start of the song*, not from the start of the part. The point must be after where the part starts. A bar or beat count is worked out with the tempo in force at each part along the way, so it still lands right in a song whose speed changes.
   - **Repeat**: how many times the part runs, back to back. (Not with *to the end* or *until*.)
   - **⧉**: copies the row just below it, handy for a second verse or the refrain. Change what differs.
   - **Starts**: when the part starts, as a time, or as a bar or beat number (counted from 1) in a song that counts in bars or beats.
   - **Fade in / Fade out**: for a scene. The tool makes a copy of the scene with that fade. An **empty** box keeps the scene's own fade (a scene can carry one, for example 1 second); type **0** when you want no fade at all.
   - **Beats/step**: for a chaser. The tool makes a copy of the chaser whose steps last that many beats at the song's BPM, and which loops for the length of the part.
   - **BPM**: only fill this in on the part where the song's tempo changes. From there on, this part and every one after it run at this tempo, until another part sets its own; leave it empty to keep the tempo already running. Useful for a song with a bridge or an outro at a different speed, instead of one BPM for the whole song.
5. The **coloured bar** under the table is there from the start and follows every key you type: one segment per part, in the colour of its track, and the music below on the same scale. A part whose tempo differs from the one before it carries a small **♩ BPM** mark. A **hatched area labelled *Free*** is what the music still has left (the time, or bars or beats, that no part covers). A hatched grey segment is a part that is not finished yet (no look, or a length that is not a length); the line under the bar says why. Lights that run past the music are hatched on the music bar. **Preview** also shows when each part starts, the total length and warnings (the music is shorter or longer than the parts, a fade longer than its part, a music file not found).
6. **Build the Show** adds the Show to the show in progress. It is a step in the History, so Undo works.
7. Build again after a change: the tool **replaces** the Show it made and the copies it made for it. Pick the song in *Built before* to open its table again. If the Setlist Manager already plays a copy of that Show, the copy is updated too, so the Setlist Manager always plays the latest build (before 3.10.0 the copy was left pointing at lights that had been deleted, and played without them).
8. In the Setlist Manager, assign the built Show to the song. Leave the cue on **Wait for the pedal**.

## Make a click track

**Make a click track** (next to the music box) writes a plain sound file with a click on every beat and a different, louder click on the first beat of each bar. Pick the **sound** in the box beside it: **Beep** (a clean tone, the default), **Wood block** or **Soft tick** (a short, quiet noise). In all three the first beat of the bar is higher or fuller, and louder, so you hear where the bar starts. It uses the song's **BPM** and **beats per bar**, and it is as long as the parts add up to. When a part sets its own BPM, the click changes tempo there, starting again on the first beat of a bar, so it follows the song as you built it. Fill in the BPM and give the parts their lengths first.

- The file is saved **next to the saved show**, as `<song name> click <BPM> BPM.wav`. If that name is taken, the next free one is used (`… 2.wav`). An existing file is never replaced.
- It becomes the music of the song at once, so the bar below the table shows the music and the parts ending together.
- It is a `.wav` file with one channel, so any player and QLC+ can use it. A click track is at most 20 minutes long.
- Nothing in the show changes until you build the Show. Because the path is on this computer, put the file next to the show when you move it, as with any music file.

A click track is mostly useful to try the lights against a known tempo, or as a guide track for a band that wants one on a separate output; many bands take the click from the drummer's own gear instead, and then you do not need it.

Claude can do the same: `song_builder` with `click` set to true (and `sound` set to `beep`, `wood` or `tick`) makes the file and answers with its path, which you then pass as the music.

## Play it in QLC+ (a quick test)

1. Save the show and open it in QLC+ (5.2.2 or 5.3).
2. Click **Show Manager** at the top, then click the song's name (the one with the little clapperboard) in the list on the right.
3. Press the grey **▶** above the timeline. You hear the clicks and the coloured bars light up in turn: the lights change on the beat where each part starts, and everything ends together with the click.
4. Press **■** to stop. In the Virtual Console, the setlist cue list plays the same song with its ▶ button.

No sound? Check the Mac's or PC's volume and **Input/Output → Audio** in QLC+, and check that the click file is still where the show says it is (the show remembers its place on this computer).

## Try it on the demo

`tests/corpus/SongBuilder_demo.qxw` (with `SongBuilder_demo.wav` next to it) is a QLC+ 5.3 show with two songs already built: *Demo Song* with a short music file and *Demo Instrumental* with none. Open it in Swiss Knife, go to Song Builder and pick a song in *Shows built here*. More test shows are on [[Test Shows]].

## See any Show as a picture

Any Show of the open file, not only the ones this tool built, can be shown as the same coloured bars: one row for each track and one bar for each item, with the sound and video items marked when their file is not found. It is only a picture, with nothing to drag. QLC+'s own Show Manager stays the place for fine work.

- In the [[Setlist Manager]], a song that plays a Show has a **Picture** button next to its Show tag.
- In the [[Workspace Doctor]], a finding about a Show (an empty Show, a cue shorter than its Show) has a **Picture** button.

## What it does not do

- It does not cut a music file. QLC+ always plays a sound from its start.
- It has no timeline to drag. Parts follow each other in the order of the table.
- A scene's own copy is used only when a fade is set; without fades the Show points to your original scene.

## If it does not work

- **"a part has no look".** Pick the scene or chaser from the list that opens when you type in the Look box.
- **"needs a tempo".** A song that counts in bars or beats needs the BPM at the top.
- **"to the end" says it needs the length of the music.** Pick a music file (or type its length) first.
- **The music file is "not found".** The path is for this computer. If the show moves to another computer, put the file there and rebuild.
