# Copy Colours

> **In one minute.** Copy Colours gives one light the colours another light shows, in every look of the show. Example: at the pub the singer's front PAR should follow the colours of the drum riser light. You choose *Front Left (Singer)* takes the colours of *Drums Floor*, and in every scene where the drums go blue, the singer's light goes blue too. It keeps its own brightness, so a soft front light stays soft.

The change goes into the [[Show in Progress]]. The file you opened is never changed.

## When to use it

- A light should match another one in colour, while its level stays its own: a front light that follows the back light, a banner light that follows the wash.
- The show was made for other lights, and the lights you have now should carry the old colours.
- Two lights are different models. A colour from an RGB PAR becomes the nearest colour on a moving head's colour wheel, and RGB becomes RGBW.

QLC+ can copy the values of one light to another in a single scene. Copy Colours does it in every scene and sequence step at once, and it changes only the colour.

## Before you start

- Open the show.
- Both lights need their fixture definition (`.qxf`): the one QLC+ has, or one next to the show. Swiss Knife reads it to know which channels make the colour.
- The light that changes must be able to make colours (red, green and blue, or a colour wheel). A plain dimmer cannot.

## Use it

1. Open the show and go to **Copy Colours** (side menu, 2 · Adapt a show).
2. On the left, choose the light that changes. On the right, choose the light whose colours it takes. *＋ Another fixture* adds a line, so several lights can change in one step.
3. Choose the **brightness**:
   - *Keep its own brightness* (the default). Its dimmer is not touched, and without a dimmer the new colour is as bright as the old one. A look where it was dark stays dark. A look where the other light is dark leaves it as it was.
   - *Same brightness as the other*. It also takes the other light's level, so in every look it looks like the other one, and it is dark where the other is dark.
4. If you like, tick **Also add it to the looks it is not in**. In the looks that light the other fixture but not this one, it is added too, and there it plays like the other light, with its level.
5. **What Apply will do** appears on the right as you choose. The footer sums it up: *Apply will 48 looks change · ✓ no new Doctor errors*.
6. **✓ Apply to the show** makes it one step of the [[Show in Progress]]. Undo it in the History.

## What changes, and what does not

| Where | What happens |
|---|---|
| Scenes and sequence steps | The light's colour channels take the other light's colour: red, green, blue and the other emitters, the colour wheel, and colour macro channels (set to their neutral value, so they do not cover the new colour). Every channel of the light is declared, so no old value leaks in |
| Its dimmer, position, strobe, gobo | Kept as they are, unless you chose *Same brightness as the other* (then the dimmer follows too) |
| Chasers, collections, cue lists, buttons | Nothing to change: they play the scenes, so they follow |
| PANIC RESET | Left as it is, so it stays dark |
| Palette looks (QLC+ 5.3) | Left as they are, and counted on the right. Their colour comes from a palette: change the palette or the fixture group in QLC+ |
| RGB matrices | Left as they are, and named on the right. They make their own colours on a fixture group |

Doing it twice changes nothing more.

## Asking Claude

When Claude is connected (see [[Connect Claude to Swiss Knife]]), ask in plain words, for example *"in my pub show, the two singer lights take the colours of the drum light, keep their brightness"*. Claude lists the lights, shows the preview, then applies it as one step.

## If it does not work

- **"The fixture definition (.qxf) … was not found".** Put the `.qxf` next to the show, or in QLC+'s own fixtures folder (macOS: `~/Library/Application Support/QLC+/Fixtures`), then open the show again.
- **A light is greyed out in the list.** It cannot make colours, or its definition is missing.
- **Some looks did not change.** The right side says why: the two lights were already the same, one of them was dark, the light that changes is not in that look (tick *Also add it to the looks it is not in*), or the look takes its colour from a palette.
- **The colour on a moving head is close but not the same.** A colour wheel has a few fixed colours, so it takes the nearest one.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: fixture, scene, sequence, look, dimmer, colour wheel, palette, palette look, RGB matrix, Show in Progress.
