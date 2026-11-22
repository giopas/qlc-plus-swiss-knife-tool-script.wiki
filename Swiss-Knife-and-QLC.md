# Swiss Knife and QLC+

> **In one minute.** Swiss Knife grew out of one user's way of working: a band that takes the same show from a festival rig to a pub rig. QLC+ can already do much of what Swiss Knife does, in its own way. This page says, tool by tool, what QLC+ has built in, when to use QLC+ itself, and what Swiss Knife adds. Example: to swap six PARs for six other PARs in the same show, QLC+'s own Fixture Remap is the quickest way. To take the looks of a 14-light festival show into a pub show with 6 lights of other models, Swiss Knife's Function Porter is.

Swiss Knife is a companion to QLC+, not a replacement. It reads and writes QLC+ show files (`.qxw`) and never changes how QLC+ works. Every show it saves opens in QLC+ like any other.

## Tool by tool

| Swiss Knife | What QLC+ has built in | Use QLC+ when | What Swiss Knife adds |
|---|---|---|---|
| [[Rig Reducer]] | Delete fixtures in the fixture manager. *Fixture Remap* sends fixtures to other fixtures. | You remove one or two lights and will tidy up by hand. | It removes everything that used the lights you drop: empty scenes, chasers left with no steps, buttons, sliders, groups and 3D items. You can re-patch in the same table, and the Doctor checks the result. |
| [[Function Porter]] | *Fixture Remap* (back in QLC+ 5.2.2): inside one show, each fixture or channel goes to one or more other fixtures. | Same show, and the new lights are the same kind as the old ones. | It works between **two show files**. Several lights can feed fewer (*fan-in*). Lights of another kind get the look translated (an RGB colour becomes the nearest colour-wheel slot). It maps by stage position, brings the console buttons with their MIDI, and can save the mapping for next time. See [[Function Porter#function-porter-or-qlc-fixture-remap]]. |
| [[Brightness]] | **Dimmer palettes**, **channel modifiers** and the Grand Master. | The show was built with palettes (the QLC+ 5.3 Show Wizard does this): change the Dimmer palette. Or you want a fixed output trim on some lights: use a channel modifier. | It scales the dimmer of one light model, or one group, in every scene that stores its own values, which is how most older and hand-built shows are made. It keeps a history of earlier changes and can set a limit for the brightest scene. It can also make palette looks follow. See [[Brightness#brightness-palettes-and-channel-modifiers]]. |
| [[Look Builder]], [[Upgrade Older Shows\|Upgrade to QLC+ 5.3]], [[Wizard Repair]] | The **Show Wizard** of QLC+ 5.3 builds a new show with groups, palettes and console pages. | You start a new show and the wizard's looks are what you want. | These tools add the same kind of looks, palettes and pages to a show you already have, and finish what the wizard leaves out. |
| [[Cabling]] | Nothing: QLC+ does not plan cables. In professional work, CAD tools such as Vectorworks Spotlight draw the rig, and the MVR and GDTF formats carry it between programs. | | It plans the DMX cables of a small or medium rig with the kit you own: splitters, adapters, terminators, a plot, a pick list and a label per cable. |

## Swap one light model for another

- **Same kind of light** (a PAR for another PAR with the same colours): use QLC+'s **Fixture Remap**. It stays in the same show and keeps every look.
- **Another kind of light** (RGB PARs replaced by moving heads with a colour wheel): Remap matches channels by kind, and an RGB channel has nothing to match on a colour wheel. In Swiss Knife:
  1. In [[Quick Start]], make a small show with the new lights and save it.
  2. Open your show. In the [[Function Porter]], take the Quick Start show as the source and tick its lights under *Fixtures and groups to copy*.
  3. In step 3, under *The copies in the show's own looks*, say which old light each new one **plays like**. Every look of the show now sets the new light too, translated by what it can do.
  4. Apply, then remove the old lights with the [[Rig Reducer]].

## Palettes in short

A **palette** is a saved value, such as a dimmer level, a colour or a position, that many scenes can share. A scene that takes its values from palettes is a **palette look**: it holds a fixture group and one or more palettes, and no values of its own. Change the palette in QLC+ and every palette look that uses it follows. The QLC+ 5.3 Show Wizard builds its looks this way.

A scene that stores its own values does not follow a palette, even when the show has one. Older shows and hand-built shows store their own values in each scene. For those, Swiss Knife's tools change the values themselves. [[Upgrade Older Shows|Upgrade to QLC+ 5.3]] can move the dimmer of some looks into Dimmer palettes (*Dimmer from palettes*): only looks whose lit lights share one level, and only when they play exactly the same afterwards.

## Channel modifiers in short

A **channel modifier** is a curve QLC+ puts on one channel of one light, just before the signal goes out. A curve that tops out at 70% makes that light never go above 70%, whatever the scenes say. It changes no scene, and you can take it off at any time.

QLC+ keeps the curves you make yourself as files in its modifier templates folder on your computer. Swiss Knife changes show files only, so it does not make channel modifiers. Make them in QLC+ with its channel modifier editor, and remember to copy your own curves when you move the show to another computer.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: fixture, scene, look, palette, palette look, fixture group, channel modifier, Fixture Remap, fan-in.
