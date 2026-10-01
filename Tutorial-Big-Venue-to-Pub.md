# 🎓 Tutorial — from a big-venue show to a pub show in 30 minutes

*New in 2.0.* A worked example of the guided route **Adapt a show to a new venue**: a festival show with 14 fixtures becomes the show for a small pub with 6 PARs — same songs, same console logic, smaller rig — **using only Swiss Knife**. The original file is never touched; everything ends in one new `.qxw` and one report.

This is the *Pub test* the 2.0 release was measured against: done in the app in **12 minutes**, Doctor at the end **0 errors**, then opened and played in QLC+.

| | The festival show (start) | The pub show (goal) |
|---|---|---|
| Fixtures | 6 ceiling spots + 8 RGB PARs | the 6 PARs that fit the pub, renamed by position |
| Console | *MASTER SHOW* + one setlist page per band | **1. SETLIST** (the cue list) first, **2. EFFECTS** second, a **Looks** page |
| Setlist | one per band | tonight's 34 songs, in order |

**Before you start**
- The show's fixture definitions (`.qxf`) next to the `.qxw`, or in QLC+'s fixture library — the looks are previewed and checked with them.
- Tonight's setlist as a text file, **one song per line**, written as the songs are named in the show (`Song 22`, `- Stage Patter`…). Close names are matched for you.
- Open the show (📂 **Open…** top right). It becomes the **show in progress** ([[Show in Progress]]).

Then on the Start screen, card **2 · Adapt a show** → **▶ Guided route: adapt a show to a new venue**. A strip of nine steps appears above every tool; **Done, next ›** moves on. Any step can be skipped or done in another order.

---

## 1 · Keep the rig — Rig Reducer

![Rig Reducer: the 6 PARs kept and renamed, the preview on the right](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/01-rig-reducer.png)

1. **Untick** the fixtures the pub doesn't have (here the 6 ceiling spots and 2 PARs).
2. Give the kept ones the names the crew will use — *DR: Drums Floor*, *FLB: Front Left (Band)*, *FRB…*, *LG: Logo / Banner*, *FRS: Front Right (Singer)*, *FLS…*. Change **Universe / Address** only if the pub patch differs.
3. **🔍 Preview** lists everything that goes with the removed fixtures (their values in scenes, emptied groups and functions, the sliders and buttons that only ran them) and what the Doctor says about the result.
4. **✓ Apply to the show.**

## 2 · Clean up — Workspace Doctor

![Workspace Doctor after the reduction: duplicate ID, incomplete scenes, PANIC RESET, a dark setlist song](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/02-doctor.png)

**🔍 Check**, keep the **✓ Recommended** ticks (they never delete anything) and **✓ Fix … selected in the show**. On this show that is 429 fixes: a duplicate widget ID, 427 scenes that didn't declare every channel (looks bleeding into each other), and a PANIC RESET that couldn't darken running looks.

Read what has **no automatic fix** — only you can decide those. Here **D018** says that *Song 12* lights nothing: in the festival show it is a chaser with no steps, so that song would be dark (see [[Workspace Doctor]]).

## 3 · Bring functions — skip

The festival's own looks survive step 1 for the kept PARs. Use the [[Function Porter]] only to bring looks from **another** show; here click the step's number to tick it as skipped.

## 4 · Groups — Stage & Meshes › Groups

![Stage & Meshes › Groups: the pub's groups, the new one highlighted](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/03-groups.png)

The Look Builder makes looks **per group**, so make the groups the pub show plays with: *Singer Pair* (FLS, FRS), *Band Pair* (FLB, FRB), *Front Band*, *Logo* (LG), *All 6*.

For each: type the **Name**, tick its fixtures (or select them in the views and **⬚ From the selection**), keep **Order: left → right on the stage**, **＋ Create group**. The new group shows highlighted in the list. Groups left over from the festival (*Floor*, *Side_Wings*…) can stay — or **Edit → 🗑 Delete** them (refused while an RGB matrix uses one).

## 5 · Looks — Look Builder

![Look Builder, Looks tab: two groups × the warm palette, simulated output](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/04-looks.png)

1. **Looks** tab: tick *Singer Pair* and *Band Pair*, click the **Warm** palette's colours (or **all**), **＋ Add looks** — 2 groups × 5 colours = 10 looks.
2. **Chasers** tab: **Group** *All 6*, a **Song preset** (e.g. *Ping-pong 1/8 at 120 BPM*), **▶ Play** to see it, **＋ Add chaser**.
3. On the right (**To build**): names, the function folder, and **Buttons on a new VC page** *Looks*. **🔍 Check**, then **✓ Add to the show**.

![To build: 10 looks and 1 chaser, buttons on a new page 'Looks'](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/05-looks-to-build.png)

## 6 · Console — VC Visual Editor

![VC Editor › Pages: 1. SETLIST first](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/06-vc-pages.png)

Right panel, **▤ Pages** tab — pick the page in the page list top left, then:
- *Band A* (tonight's band) → **Rename** to `1. SETLIST`, **★ Make first** — QLC+ opens on page 1, and the Doctor warns (D010) when the setlist page isn't first;
- *MASTER SHOW* → **Rename** to `2. EFFECTS`;
- the other bands' pages → **🗑 Delete page**.

The pages, buttons and their wiring stay as they were; drag, align or resize anything you want on the canvas.

## 7 · Stage — Stage & Meshes

Optional for the show itself, useful for the paperwork and QLC+'s 3D view: **Stage** tab — the pub's stage size in metres (e.g. 5 × 3.5 × 3) → **Apply**; then **Place** to push the band meshes back onto the stage, on the floor, lined up. (Meshes whose model file isn't found are listed but not drawn.)

## 8 · Setlist

![Setlist: 34 songs matched; Song 12 flagged as dark](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/07-setlist.png)

1. Click the cue list slot (*Setlist: Band A*).
2. **📂 Load Slot File** → tonight's `.txt`; **🎯 Re-Match** matches every song to a function in the show (34 of 34 here).
3. Check the list: a song that **lights nothing** has an orange dot and a warning (here *Song 12*) — assign another look to it, or give it one in the Look Builder.
4. **✓ Apply to the show** — the cue list on *1. SETLIST* now plays tonight's songs, in order.

## 9 · Final check — Workspace Doctor

![Final check: 0 errors; the unused festival functions ticked for removal](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/08-final-check.png)

**🔍 Check** again — **0 errors** is the goal. What is usually left:
- **D016 Unreferenced function** — the festival's functions nothing plays any more. Tick the group and **Fix** to remove them (check again: removing some can free others).
- **D012 Input bindings but no input device** — the festival's MIDI controller isn't patched; patch it in QLC+ if the pub has one.
- **D018** — a setlist song that lights nothing, until you fix it in step 8.

Then **💾 Save as new file…** (top right). Next to the `.qxw` comes **one report** with every step — what each tool did, including what the Stage, VC Editor and Setlist steps changed — and the Doctor's result after each tool that rebuilt the show.

---

## Then: check it

**In QLC+** — open the new file, run the setlist from *1. SETLIST*, PANIC RESET, a few looks from *Looks*.

**Compare** (menu 5) — put the show next to another one by **what it does**: here the hand-made pub show. Fixtures and patch, groups, looks decoded to level and colour, chasers, VC pages, setlist; functions nothing plays are listed apart. See [[Compare]].

![Compare with the hand-made pub show: fixtures and setlist the same](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/tutorial/09-compare.png)

The rebuilt show matches the hand-made one in **patch, groups and setlist**; many looks differ by design — the hand-made show was tuned by hand afterwards (e.g. the singer PARs), which is the part no tool should guess.

## Tips
- Every step is in **🕘 History**: undo any step, the later ones are kept. The file you opened is never written.
- Changed your mind about a fixture after building looks? Steps can be redone in any order — the route only guides.
- To bring a look from another show (a band's signature intro, say), use the [[Function Porter]] at step 3.
