# Words used here

> **In one minute.** Lighting has its own words, and QLC+ adds a few more. This page explains each one in a sentence, in everyday terms. If a page of this wiki uses a word you do not know, it is here. Example: a band of five plays a pub with six lights. The *scene* is one picture of those lights, the *chaser* plays several pictures in a row, and the *cue list* lets the guitarist step through the songs with a pedal.

The words are grouped by what they are about. Use your browser's search to find one.

## The signal and the lights

| Word | What it means |
|---|---|
| **DMX** | The signal that tells lights what to do. One thin cable carries it from the computer to the first light, and from there to the next. |
| **DMX universe** | One cable's worth of signal: 512 channels. A big show uses several universes, a small pub show usually one. |
| **Channel** | One thing a light can be told to do, for example *red*, *brightness* or *pan*. Its value goes from 0 (nothing) to 255 (full). |
| **Fixture** | One light, or one device that takes DMX: a PAR, a moving head, a strobe. |
| **Fixture definition** | A small file (`.qxf`) that tells QLC+ what the channels of a fixture do. Without it, QLC+ treats the light as a plain dimmer. |
| **Mode** | A fixture's choice of channels. The same light may have a 3-channel mode and a 12-channel mode. The mode you set on the light must match the mode in the show. |
| **Address** | The first channel a fixture listens to, from 1 to 512, set on the light itself. Two lights with the same address do the same thing. |
| **Patch** | The list of which fixture sits at which universe and address. To *re-patch* is to change that list. |
| **Dimmer** | The channel that sets brightness. |
| **Pan and tilt** | The two channels that turn a moving head: pan left and right, tilt up and down. |
| **Moving head** | A light that can turn and aim, usually with colours and gobos. |
| **Gobo** | A small metal or glass disc inside a light that shapes the beam into a pattern, for example stars or leaves. |
| **Strobe** | Fast flashing. Swiss Knife keeps strobe off in the looks it makes unless you ask for it. |
| **Colour wheel** | A spinning disc of coloured filters in lights that cannot mix colours. The look picks a slot on the wheel. |
| **DMX splitter** | A box that copies one DMX signal to several outputs, so a long chain can become shorter chains. |
| **Terminator** | A small plug on the last light of a DMX chain. It stops the signal from bouncing back and causing flicker. |
| **DIP switch** | A row of tiny switches on a light that sets its address. The patch sheet from [[Show Paperwork]] draws the switches for you. |

## The show

| Word | What it means |
|---|---|
| **Workspace** | The QLC+ file with the whole show (`.qxw`): lights, looks, chasers and the buttons you play. |
| **Scene** | A saved picture of the lights: a value for each channel. All red, front lights warm, back lights blue. |
| **Look** | Swiss Knife's word for a scene that is a finished picture, with a name you would say out loud: *Warm White*, *Red*, *Blackout*. |
| **Function** | Anything QLC+ can play: a scene, a chaser, an effect, a script. |
| **Chaser** | A list of scenes played one after the other, like a slide show. Each line is a **step**. |
| **Step** | One line of a chaser: which scene to show, how long to take getting there, how long to stay. |
| **Fade** | The time a step takes to change from the previous picture to its own. Short is sharp, long is smooth. |
| **Hold** | How long a step stays once it has arrived. After that the chaser moves to the next step. |
| **BPM** | Beats per minute: the speed of the song, the taps of a foot. 120 BPM is two beats every second. |
| **Beat** | One tap of that speed. |
| **Beats per step** | How many beats one step of a chaser lasts. With 1, the picture changes on every beat. With 4, once per bar. |
| **Effect** | A moving pattern made by QLC+, such as colours running along a row of lights. Swiss Knife also calls these looks when it builds them. |
| **Script** | A short list of commands QLC+ runs once. PANIC RESET is a script. |
| **Fixture group** | A name for several fixtures that belong together, such as *Front* or *Drums*. A look can then address the group. |
| **Palette** | A saved value in QLC+ 5, such as a dimmer level, a colour or a position, that many scenes can share. Change the palette and every scene that takes its value from it follows. |
| **Palette look** | A scene that takes its values from palettes: it names a fixture group and one or more palettes, and holds no values of its own. The QLC+ 5.3 Show Wizard builds its looks this way. A scene that stores its own values does not follow a palette. |
| **Fixture Remap** | A tool of QLC+ itself that sends the lights of a show to other lights, one to one or one to many, and moves the scenes and buttons with them. It works inside one show. |
| **Channel modifier** | A curve QLC+ puts on one channel of one light just before the signal goes out, for example to keep a light below 70%. It changes no scene. |
| **Highest value wins** | The QLC+ rule for brightness and colour: when two things set the same channel, the higher value is used. It is why a scene at 0 cannot switch off a look that is still running. |
| **LTP** | Latest takes precedence: the QLC+ rule for channels such as pan, tilt and gobo. The value set most recently stays, and the highest one does not win. |
| **PANIC RESET** | A button Swiss Knife adds. It stops everything that is playing and puts every light in a safe, dark state: shutter open, no internal programs, heads centred. |

## Playing it

| Word | What it means |
|---|---|
| **Virtual Console (VC)** | The screen of buttons and sliders you play during the show. |
| **Widget** | One item on the Virtual Console: a button, a slider, a frame, a cue list. |
| **Frame** | A box on the Virtual Console that holds other widgets. |
| **Solo frame** | A frame where only one button is on at a time. Press another and the first goes off. |
| **Submaster** | A slider that scales the brightness of the buttons around it. |
| **Page** | One screen of the Virtual Console. You switch pages the way you turn a page in a book. |
| **Cue list** | A list of steps you move through by hand, one press for the next. A setlist is a cue list: one step per song. |
| **Cue** | One entry of a cue list. On the tablet it is the line that is playing now. |
| **MIDI** | A signal from a controller, a keyboard or a foot pedal. A *binding* tells QLC+ which button or note triggers which widget. |
| **Binding** | The link between a key or MIDI note and a widget. |
| **Setlist** | Tonight's songs in order. The tool that builds it is the [[Setlist Manager]]. |

## The stage

| Word | What it means |
|---|---|
| **Mesh** | A 3D shape on the stage in QLC+'s 3D view, such as a drum riser, a speaker or a band member. Lights can be aimed at a mesh. |
| **Stage layout** | A saved plan of the stage and where the band stands, used to start a new show. |
| **Truss** | The metal frame that lights hang from. |
| **Plot** | A drawing of the stage seen from above, with lights and cables. |

## Swiss Knife's own words

| Word | What it means |
|---|---|
| **Show in progress** | The show you opened, as a working copy in memory. Every tool changes it, and nothing on disk changes until you save. See [[Show in Progress]]. |
| **Apply to the show** | Put this tool's result into the show in progress. It does not write a file. |
| **Save as new file** | Write the show in progress as a new file, `<name>_v2.qxw`. The file you opened is never overwritten. |
| **History** | The list of changes made since the show was opened. You can go back to any point. |
| **Recipe** | A record of those changes that Swiss Knife can replay to get the same file again. See [[Recipe]]. |
| **Show Profile** | A saved set of changes you can apply to another show, for example the changes that turn a festival show into a pub show. See [[Show Profiles]]. |
| **Workspace Doctor** | The check that reads a show for mistakes and tells you which ones matter. See [[Workspace Doctor]]. |
| **Library** | A file of things you can share with other users, such as VC templates and your cable kit. Nothing goes over the internet. |
| **Dictionary** | A short description for each function, shown in the other tools. |
| **Tablet on stage** | A page for a tablet on stage that shows the cue playing now and the next one, and a card for each song. Its live part used to be called the Stage Monitor. See [[Tablet on stage]]. |
| **Guided route** | A list of steps on the Start screen for a bigger job, such as *Adapt a show to a new venue*. |
| **Claude** | The AI assistant you can connect to Swiss Knife. It uses the same tools you do, only on the folders you allow, and it saves new files only. |

## How long is one step?

A step lasts `60 000 ÷ BPM × Beats per step`, in milliseconds.

| BPM | Beats per step | One step lasts |
|---|---|---|
| 120 | 1 | 500 ms, half a second |
| 128 | 1 | about 470 ms |
| 90 | 1 | about 670 ms |
| 90 | 4 | about 2.7 seconds |
