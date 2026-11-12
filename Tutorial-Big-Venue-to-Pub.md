# Tutorial: from a big-venue show to a pub show in 30 minutes

> **In one minute.** This tutorial turns a festival show with 14 lights into a show for a pub with 6 PARs, using only Swiss Knife, in about 30 minutes. It follows the guided route *Adapt a show to a new venue*, step by step, with the screens. You end with one new `.qxw`, one report, and a Doctor at 0 errors.

*New in 2.0.* A worked example of the guided route **Adapt a show to a new venue**. A festival show with 14 fixtures becomes the show for a small pub with 6 PARs: same songs, same console logic, smaller rig, all done **in Swiss Knife alone**. The original file is never touched, and everything ends in one new `.qxw` and one report.

This is the *Pub test* the 2.0 release was measured against. It took **12 minutes** in the app, the Doctor showed **0 errors** at the end, and the show then opened and played in QLC+.

| | The festival show (start) | The pub show (goal) |
|---|---|---|
| Fixtures | 6 ceiling spots + 8 RGB PARs | the 6 PARs that fit the pub, renamed by position |
| Console | *MASTER SHOW* + one setlist page per band | **1. SETLIST** (the cue list) first, **2. EFFECTS** second, a **Looks** page |
| Setlist | one per band | tonight's 34 songs, in order |

**Before you start**
- Put the show's fixture definitions (`.qxf`) next to the `.qxw`, or have them in QLC+'s fixture library. The looks are previewed and checked with them.
- Have tonight's setlist as a text file, **one song per line**, written as the songs are named in the show (`Song 22`, `- Stage Patter`…). Close names are matched for you.
- Open the show (**Open…** top right). It becomes the **show in progress** ([[Show in Progress]]).

Then on the Start screen, under *Guided routes*, find the card **Adapt a show to a new venue** and click **▶ Start the route**. A strip of nine steps appears above every tool: it shows where you are, and the button at the bottom right of each tool moves you on (**Go on: 2 Clean up ›** once a step is done). You can skip any step or do them in another order.

---

## 1 · Keep the rig: Rig Reducer

![Rig Reducer: the 6 PARs kept and renamed, the preview on the right](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/01-rig-reducer.png)

1. **Untick** the fixtures the pub doesn't have (here the 6 ceiling spots and 2 PARs).
2. Give the kept ones the names the crew will use: *DR: Drums Floor*, *FLB: Front Left (Band)*, *FRB…*, *LG: Logo / Banner*, *FRS: Front Right (Singer)*, *FLS…*. Change **Universe / Address** only if the pub patch differs.
3. **Preview** lists everything that goes with the removed fixtures: their values in scenes, emptied groups and functions, and the sliders and buttons that only ran them. It also shows what the Doctor says about the result.
4. **✓ Apply to the show.** The step is ticked; **Go on: 2 Clean up ›** opens the next one.

## 2 · Clean up: Workspace Doctor

![Workspace Doctor after the reduction: duplicate ID, incomplete scenes, PANIC RESET, a dark setlist song](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/02-doctor.png)

Click **Check**, keep the **✓ Recommended** ticks (they never delete anything) and click **✓ Fix … selected in the show**. On this show that makes 429 fixes: a duplicate widget ID, 427 scenes that didn't declare every channel (looks bleeding into each other), and a PANIC RESET that couldn't darken running looks.

Then read the findings that have **no automatic fix**, because only you can decide those. Here **D018** says that *Song 12* lights nothing. In the festival show it is a chaser with no steps, so that song would be dark (see [[Workspace Doctor]]).

## 3 · Bring functions: skip

The festival's own looks survive step 1 for the kept PARs. Use the [[Function Porter]] only to bring looks from **another** show. Here, click **Not needed? Skip it** at the top right: the step is marked as skipped and the route moves on to *Groups*.

## 4 · Groups: Stage & Meshes › Groups

![Stage & Meshes › Groups: the pub's groups, the new one highlighted](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/03-groups.png)

The Look Builder makes looks **per group**, so create the groups the pub show plays with: *Singer Pair* (FLS, FRS), *Band Pair* (FLB, FRB), *Front Band*, *Logo* (LG) and *All 6*.

For each one, type the **Name**, tick its fixtures (or select them in the views and click **⬚ From the selection**), keep **Order: left → right on the stage**, and click **＋ Create group**. The new group is highlighted in the list. Groups left over from the festival (*Floor*, *Side_Wings*…) can stay, or you can remove them with **Edit → Delete** (refused while an RGB matrix uses one).

## 5 · Looks: Look Builder

![Look Builder: three groups, warm colour looks on the two pairs, a rainbow on All 6](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/04-looks.png)

1. Under **Groups**, tick *Singer Pair*, *Band Pair* and *All 6*.
2. Under **Colour**, tick **Colour looks** and click the **Warm** palette's colours (or **all**). On the card, click *All 6* to leave it out: two groups × 5 colours give 10 looks.
3. Tick **Rainbow** and click *Singer Pair* and *Band Pair* on its card, so it runs on *All 6* only.
4. **Edit…** on the Rainbow card opens the effect panel. The route's second row says where you are (*Looks, in Look Builder › Rainbow*). Pick a recipe (for example *Ping-pong 1/8 at 120 BPM*), watch it with **▶ Play**, and click **Keep these settings ›** at the bottom.

![The Rainbow in the effect panel: the route's second row shows where you are](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/05-looks-effect.png)

5. On the right (**Will add**), check the counts and the Doctor's verdict. **On the console** is *A page per group, like the QLC+ wizard*, on a page called *Looks*. Click **✓ Apply to the show**, then **Go on: 6 Console ›**.

## 6 · Console: VC Visual Editor

![VC Editor › Pages: 1. SETLIST first](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/06-vc-pages.png)

Open the **▤ Pages** tab in the right panel, pick a page in the page list at the top left, and then:
- *Band A* (tonight's band): **Rename** it to `1. SETLIST` and click **★ Make first**. QLC+ opens on page 1, and the Doctor warns (D010) when the setlist page isn't first.
- *MASTER SHOW*: **Rename** it to `2. EFFECTS`.
- The other bands' pages: **Delete page**.

The pages, buttons and their wiring stay as they were. Drag, align or resize anything you like on the canvas.

## 7 · Stage: Stage & Meshes

This step is optional for the show itself, but it helps the paperwork and QLC+'s 3D view (**Skip this step** at the top right moves on without it). On the **Stage** tab, enter the pub's stage size in metres (for example 5 × 3.5 × 3) and click **Apply**. Then use **Place** to push the band meshes back onto the stage, on the floor, lined up. Meshes whose model file isn't found are listed but not drawn.

## 8 · Setlist Manager

![Setlist: 34 songs matched; Song 12 flagged as dark](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/07-setlist.png)

1. Click the cue list slot (*Setlist: Band A*).
2. **Load setlist…** takes tonight's `.txt`, and **Re-Match** matches every song to a function in the show (34 of 34 here).
3. Check the list. A song that **lights nothing** has an orange dot and a warning (here *Song 12*). Assign another look to it, or give it one in the Look Builder.
4. **✓ Apply to the show.** The cue list on *1. SETLIST* now plays tonight's songs, in order.

## 9 · Final check: Workspace Doctor

![Final check: 0 errors; the unused festival functions ticked for removal](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/08-final-check.png)

Click **Check** again. **0 errors** is the goal. What usually remains:
- **D016 Unreferenced function**: the festival's functions that nothing plays any more. Tick the group and click **Fix** to remove them, then check again, because removing some can free others.
- **D012 Input bindings but no input device**: the festival's MIDI controller isn't patched. Patch it in QLC+ if the pub has one.
- **D018**: a setlist song that lights nothing, until you fix it in step 8.

Then click **Finish the route** and **Save as new file…** (top right). Next to the `.qxw` you get **one report** with every step. It says what each tool did, including what the Stage, VC Editor and Setlist Manager steps changed, and gives the Doctor's result after each tool that rebuilt the show.

---

## Then: check it

**In QLC+**, open the new file, run the setlist from *1. SETLIST*, try PANIC RESET and play a few looks from *Looks*.

**Compare** (menu 5) puts the show next to another one by **what it does**. Here the other show is the hand-made pub show. Compare covers fixtures and patch, groups, looks decoded to level and colour, chasers, VC pages and the setlist, and lists functions nothing plays apart. See [[Compare]].

![Compare with the hand-made pub show: fixtures and setlist the same](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/09-compare.png)

The rebuilt show matches the hand-made one in **patch, groups and setlist**. Many looks differ by design: the hand-made show was tuned by hand afterwards (the singer PARs, for example), and no tool should guess that part.

## Tips
- Every step is in **History**. You can undo any step and the later ones are kept. The file you opened is never written.
- If you change your mind about a fixture after building looks, redo the steps in any order. The route only guides you.
- To bring a look from another show (a band's signature intro, say), use the [[Function Porter]] at step 3.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: fixture, patch, fixture group, look, chaser, Virtual Console, setlist, mesh, PANIC RESET.
