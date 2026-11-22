# Cabling

> **In one minute.** Cabling plans the DMX cables with the kit you own: which splitter output feeds which lights, in what order, which cable goes where, and what is missing. It ends with a plot, a pick list for the bag, a label for each cable and a load-in order for the crew. Example: you find out on Tuesday that you are short of a terminator, and not at load-in on Saturday.

![Cabling: the kit, the stage, three alternatives and the checks](https://raw.githubusercontent.com/giopas/qlc-plus-swiss-knife-tool-script/main/screenshots/cabling.gif)

Plans the DMX cables of the show with the kit you own: which splitter output feeds which fixtures, in what order, which cable goes where, which adapters and terminators you need, and what is missing. It ends with a cabling plot, a pick list for the bag, a label for each cable and a load-in order for the crew.

Cabling is for small and medium rigs and the kit you own. It is not a CAD lighting plot: in professional work, tools such as Vectorworks Spotlight draw the rig, and the MVR and GDTF formats carry it between programs. QLC+ itself does not plan cables. See [[Swiss Knife and QLC]].

Swiss Knife only reads the show. The plan is kept in `<show>.cabling.json` next to it, without the version number, so `Gig_v7.qxw` and `Gig_v8.qxw` share it. Your kit is kept in Swiss Knife's settings and every new plan starts from a copy of it.

The idea of a planner came from a cheap DMX splitter, bought to stop running one long daisy chain around the stage. The interface (an Enttec DMX USB Pro) has a 5-pin output. The splitter and the fixtures are 3-pin, and the splitter has no termination switch. Cabling knows none of those products by name. It knows **sockets**: in, out or thru, 3-pin or 5-pin (or RJ45, USB, radio), male or female. That is enough for it to see that a 5-pin plug needs an adapter and that a splitter without a switch needs a terminator on its thru.

## Before you start

- A show open. Cabling only reads it.
- Your kit: the interface, splitters, adapters, terminators and cables you own. You enter it once and every plan starts from a copy.
- The lights placed on the 3D stage, so the lengths of cable can be worked out.

## Use it

Open the show and go to **Cabling** (side menu, 4 · Run the show). It has four steps.

### 1 · Kit

Two views, switched at the top: **Tonight's kit** (this show) and **My kit** (every show).

**My kit** is what you own. It is kept in Swiss Knife's settings (`~/.qlc_swiss_knife/cabling_kit.json`, the path is shown under the title) and saved as you change it; it can be edited without a show open, and shared as a file through the [[Library|Community-Library]] (*Cabling kit*). Add devices from the presets, your cables by length, and your fixtures:

- **From the QLC+ fixture library on this computer**: type part of the manufacturer or model; the DMX connector and the power come from the QLC+ definition.
- **From the show in progress**: every model of the show, with how many it has.
- **From the QLC+ library on GitHub**: when the fixture is not installed; this goes on the internet and asks first.
- **By hand**: manufacturer, model, connector and how many. *Ask Claude…* gives the request for Claude Desktop when you are not sure.

**⬇ Export my kit…** saves your kit as a file (`cabling_kit.qsklib.json`, a [[Library|Community-Library]] pack): a copy for another computer, or for a friend with the same gear. **Import a kit…** reads such a file, or a plain kit `.json`, and says what it holds and what you do not have yet; then **Add what I do not have** or **Replace my kit**.

**Your own device**, under the presets, is for anything no preset fits: an interface, a splitter, an Art-Net / sACN node, a wireless transmitter or receiver. Give its name, its input (USB, network, 3-pin, 5-pin, radio), whether it has a thru, how many outputs and of which connector, the range of a transmitter and how it terminates.

**Wishlist**, under My kit, is what you mean to get. On *Check and export*, each line of *To buy* has **+ wishlist**, and **Put it all on my wishlist** adds them all; you can also type a line yourself (gaffer tape, a second splitter). When you have it, **✓ Got it** puts it in your kit, with its sockets and length when the plan knew them (a cable, an adapter, a terminator, a device it proposed). A line you typed comes off the list. You then add the item with a preset or *Your own device*. The wishlist is kept with your kit, not shared when you export it.

**Lengths in** metres or feet: a setting of My kit. Lengths are typed and shown in that unit everywhere: the kit, the plan, the checks, the plot, the labels and the pick list. What to buy is rounded to the lengths cables are sold in (1.5, 3, 5, 10, 15, 20 m… or 3, 5, 10, 15, 25, 35, 50 ft…).

*Tonight's kit* is a copy of your kit for this show, made when the plan was first opened. Something added to My kit while the show is open goes into tonight's kit too. Anything My kit has that tonight's kit does not (added on another day, say) is shown at the top of Tonight's kit and of the checks, with **Add them to tonight**. Until then the plan does not use it. Add what you bring: pick a preset (an interface, a splitter, a node, a wireless pair, an adapter, a terminator) and correct it, and add your cables by connector, length and count. Set a cable as *Microphone* when it is one: it works for a while, then it does not (C010), so the plan only uses it when nothing else fits.

Presets include the Enttec DMX USB Pro, Art-Net / sACN nodes for 1, 2 and 4 universes, wired and battery wireless pairs, network cables (RJ45), the Lixada DMX512 splitter 1 → 8 (3-pin in, thru and eight outputs, no termination switch), generic splitters 1 → 4 and 1 → 8, adapters 5-pin ↔ 3-pin, gender changers and terminators. For a splitter or a fixture, say how it terminates. The last device on each DMX line needs a 120 Ω terminator across its data pins, or the signal echoes and fixtures flicker:

- *No switch: needs a terminator plug*: a terminator goes in its free DMX out when it is last (the Lixada, most LED PARs).
- *Has a termination switch*: set it to ON when it is last.
- *Terminates by itself (built in)*: it can only be last; in the middle of a chain it is reported (C008).
- *Not sure*: the plan assumes it needs a terminator plug.

For a **splitter**, termination is about its input. The line from the computer ends at the splitter, so when nothing is plugged into its thru, the terminator goes there (unless it has a switch or terminates its input inside). Each output is a new, buffered line, terminated at its last fixture; empty outputs need nothing (a terminator on an empty output only makes its driver work for nothing). Not sure whether a splitter terminates its input inside? With it unplugged, measure between pins 2 and 3 of the thru: about 120 Ω means it does (choose *Terminates by itself*), a much higher reading means it does not (*No switch*).

The Lixada DMX512 1 → 8 preset follows its specification: a 3-pin input, a thru ("1 output directly"), eight independent outputs isolated from the input and from each other, DC 9–12 V, no termination switch.

*Keep as my kit* makes tonight's kit your kit for every show (venue items stay out) and says where it is kept. *⟲ Start from my kit* goes back to it.

**Your fixtures** says whose each fixture of the show is. Unless you choose otherwise, it is matched with your kit by manufacturer and model: *Mine (in my kit)*, or *Not in my kit*. Choose *Mine*, *Borrowed* or *Venue* to say otherwise for one fixture.

**Found in the show** lists the fixtures of the show that are not in your kit, by model. Mark them **Venue** (the house rig: cabled and labelled HOUSE, never packed), **Borrowed** (packed, to give back) or **Add to my kit**. *Ask Claude…* opens a window with a request for Claude Desktop, which finds the fixture's connectors, termination and power from its name, a link or a photo of its back panel (see *Claude* below).

### 2 · Places

The stage from above, audience at the bottom. Pick what to place and click on the stage:

- **Computer**: where the laptop or the Raspberry Pi stands. Without a click it stands where the setting on the right says.
- **Device**: where a splitter, a node or a wireless unit stands (pick it in the list next to the button). Without a click, the plan chooses.
- **Power outlet**: for a Raspberry Pi placed by the planner.
- **Walkway**: two corners. A cable across it is reported unless you tick *cable ramp*.
- **+ Fixture found here**: a fixture you find on the day that the show does not have yet. It is cabled like the others and reported (C015) until you patch it in Fixtures.

The red areas are the **band floor**: every mesh of [[Stage & Meshes|Stage-and-Meshes]] (members, riser, backline, monitors) and the space kept round it, each labelled with the mesh's name. Under **The band floor**, on the right, set that space for tonight (50 cm by default; 0 keeps only the mesh itself) and untick a mesh the cables may cross, such as a rug, a low riser or a flat object. Cables go round it where they can. Where the band floor covers a stage edge, the cable may still run along the edge, taped, rather than make a long detour; a fixture standing in the band floor is reached from the nearest edge. More than a metre of band floor crossed is reported (C007), so you know where to tape.

On the right, where the computer is:

- **Where I stand**: a wing, behind or in front of the stage. Stage left is the performers' left, the audience's right.
- **Front of house, with the mixer remote**: when the same laptop runs QLC+ and a digital mixer's remote (a CQ18T, say) where the mix is heard. Give the distance from the stage edge and how the cable goes (along a wall, taped, overhead).
- **Let the planner choose**: the planner tries the wings, behind the stage and under the truss, and keeps the spots that need least cable. Natural for a Raspberry Pi, but it works for a laptop too.

*QLC+ runs on* a laptop, a Raspberry Pi or another computer. A Raspberry Pi or another computer needs a power outlet within 3 m (C016); mark the outlets on the stage.

**The stage**: tonight's width and depth, when the venue's stage is not the one in the show. The plan uses it and keeps it; the show keeps its own size (to change the show, use [[Stage & Meshes|Stage-and-Meshes]]). *Back to the show's size* undoes it.

*Slack* is the cable left at each end (0.5 m by default).

### 3 · Plan

*Propose* gives two or three alternatives and keeps the best one. Each card says how much cable, the longest hop, how many crossings and adapters, and what is missing.

The plot shows the stage's width over its back edge and its depth on one side. The bar over the plot says the stage size too, with a link to [[Stage and Meshes]] to change it there (that changes the show in progress). A stage size set for tonight only is marked *(tonight)*.

| Computer | Alternatives |
|---|---|
| Where I stand | the splitter on stage, the splitter at the computer, one daisy chain, and wireless to the stage when the kit has a pair |
| Front of house | one long DMX feed to a splitter on stage; a node on the network (no DMX cable across the audience); wireless to the stage (a transmitter at the computer, the receiver by the splitter) |
| Planner's choice | the best two or three spots for the computer, the splitter next to it |

**Art-Net / sACN.** A node is fed by a network cable from the computer's network port: the plan shows it as a *Network* chain, takes the cable from your kit (network cables are added like DMX cables, with *Network (RJ45)*), and reports one longer than 100 m (C019). In QLC+, set the universe's output to Art-Net or E1.31 (C014 says when the show and the plan disagree). **Wireless.** The transmitter takes DMX from the interface or a splitter output; the receiver gives DMX out on stage. The hop between them is drawn dashed, needs no cable, and is checked against the transmitter's range (C018). A cable is preferred when both do the same.

A device the kit lacks (a node, a splitter) is still proposed, marked missing, so you see what buying one would give. Each universe needs an output of its own: with one Enttec and two universes, the second universe gets a second interface, marked missing; an Art-Net node gives each universe one of its outputs.

How a plan is made: fixtures hung in a row at one height make a truss and share one chain; the others are grouped by where they stand (left, centre, right, back, front). Each group gets a splitter output. The order inside a chain is the one that needs least cable. A cable keeps to the stage edges, the back wall and the trusses where it can, goes round the band floor, and climbs a stand to a hung fixture. Cables come from tonight's kit, the longest hops first, each taking the shortest cable that is long enough; when none is, two are joined (C011).

On the right, change any chain by hand: move a fixture up or down, to another chain or off the chain, add a chain from a free output. The cables and the checks follow at once.

**Change it by hand.** Click a fixture on the plan, or its name in a chain. A panel says where the fixture gets DMX now. You can change it:

- *after* another fixture;
- *first* on an output of the interface or a splitter;
- *by radio, a receiver of its own*: the fixture gets DMX from a wireless receiver standing next to it.

**Fixtures by radio.** The first time you send a fixture by radio, the wireless transmitter goes on a free output of the splitter (or of the interface when no splitter is fed yet) and stands next to it, as the chain *Radio transmitter*. Each fixture you send by radio then gets a chain *Radio* of its own: the transmitter, a receiver by the fixture (on its truss when the fixture hangs), the fixture. One transmitter reaches every receiver, so two lights on opposite sides of the stage need no cable between them.

- On the plot, such a fixture has a dashed violet ring and the word *radio*. Its chain shows a *radio* tag, and its panel says which receiver feeds it. Receivers are drawn as small *RX* boxes, the transmitter as *TX*.
- The chains the fixture left are walked again: the cables are picked anew and the fixture now last on each chain gets the terminator. The fixture by radio gets its own terminator, at the end of its short chain. A transmitter with no thru ends its line itself and needs none.
- You need one receiver for each fixture by radio. When tonight's kit has fewer, the rest go on the shopping list (C005). The pick list counts them and the load-in order says where each one goes.
- Send another fixture *after* a fixture by radio to share its receiver with a short cable. When the last fixture leaves a radio chain, the chain goes, and the transmitter's chain goes too once nothing is sent by radio.

*Off the chain* takes the fixture off.

**Approve the plan you want.** When the plan is right, press **Approve this plan** over it. Swiss Knife keeps a copy of it, with the date, next to the show. The bar then says *Approved plan*. If you change it later (pick an alternative, move a fixture), the bar says *Changed since you approved it* and offers *Approve the changes* or *Back to the approved plan*. *Remove the approval* forgets it.

**Propose again to check.** Your decisions stay when the planner proposes again: fixtures you sent by radio stay by radio in every alternative, and the planner cables the others round them. With an approved plan, each alternative also says how it compares with it: more or less cable, errors and warnings. Try one, and if it is not better, go back to the approved plan.

The same panel says where **its cable** comes from:

| Mark | What it means | Where it shows |
|---|---|---|
| cable from my kit | The planner picks one from tonight's kit (the default) | *In the bag* |
| cable to buy | You buy it. No cable of your kit is used for that hop | *To buy*, and *to buy* on the plot |
| borrowed cable | Someone lends it | *Borrowed* on the pick list, *(borrowed)* on the plot |
| venue cable | The venue has it | *From the venue* on the pick list, *(venue)* on the plot |

A borrowed or venue cable does not come from your kit. Your own cables stay free for the other hops.

**Your preferred plan.** Press ☆ on an alternative to mark it as preferred (★ and *PREFERRED*). It is kept with the plan. Next time, *Propose* picks it first. Press ★ again to unmark it.

**Show the meshes (band floor)**, on the Places and Plan steps, hides or shows the red band floor. Cables still go round it when it is hidden.

**The terminator** (T) sits inside the last fixture of a chain. It is drawn on top, so a fixture never hides it.

**Describe it to Claude.** Under the plan, write how the fixtures should be wired, in your own words. For example: *the four PARs on the left in a row from splitter output 1, the two moving heads by the wireless receiver, the venue's cable to the bar*. Press *Make the request for Claude* and copy the text into Claude Desktop. Claude reads the fixtures and the outputs, tells you in two lines what it will wire, and keeps the plan next to the show. If the same show is open in the Swiss Knife window, the Cabling page shows the new plan by itself a few seconds later.

### 4 · Check and export

The checks, then what the crew needs. The buttons under **Export** download each one as a new file:

- **Plot** (PDF or SVG): the stage from above, each chain in its colour, every cable's length, the computer, the splitter, the terminators (red when the kit has none left). Each length sits on a small white tag in its chain's colour: on the cable when there is room, otherwise beside it with a thin line and a dot pointing back to the cable. Tags never cover each other, fixture names move above or beside a fixture when something is in the way, and every word has a white outline so it stays readable over lines and the band floor. The same drawing is shown on the Plan step.
- **Pick list** (PDF, CSV or a ticket for a thermal printer): what goes in the bag, one spare of each length used, and what to buy.
- **Labels** (A4 sheets of 3 × 8, or a ticket): one per cable, `#3 · 3 m · OUT 1`, from and to, a stripe in the chain's colour for coloured tape.
- **Load-in order** (text): the computer and the interface, the adapters, the splitter, then each chain from its output outwards, terminators last, and a PANIC RESET to finish.

Each is a download, a new file. [[Show Paperwork]]'s crew checklist also carries the load-in order, the cables and the plot once the plan is kept next to the show. In the guided route *Get ready for the gig*, Cabling is the step before the paperwork.

## The checks

| Code | | What it finds |
|---|---|---|
| C001 | error | A plug that does not fit its socket and no adapter in the kit (a 5-pin output into a 3-pin cable) |
| C002 | error | More chain ends than terminators in the kit |
| C003 | error | More devices on an output than it may drive (32) |
| C004 | error | Two universes on one chain |
| C005 | error | Not enough cables of a length, or a device the plan uses that the kit does not have |
| C006 | error | A fixture on no chain, a chain from an output that is not in the kit, or two chains from one socket |
| C007 | warning | A cable across a walkway without a cable ramp, or across more than a metre of the band floor |
| C008 | warning | A fixture that terminates itself in the middle of a chain |
| C009 | warning | A splitter whose termination is unknown, with its thru unused |
| C010 | warning | A microphone cable used for DMX |
| C011 | warning | Two cables joined on one hop, or more than 300 m on one chain |
| C012 | warning | A long daisy chain with no splitter (more than 8 fixtures or 30 m) |
| C013 | warning | A fixture with no place on the 3D stage (its route is estimated) |
| C014 | warning | The universe's output in the show does not match the device that feeds it |
| C015 | warning | A fixture found on the day, not patched in the show |
| C016 | warning | The interface more than 5 m of USB from the computer, or a Raspberry Pi (or another computer) with no outlet within 3 m |
| C017 | warning | A feed from front of house across the audience by a route not decided |
| C018 | warning | A wireless hop longer than the transmitter's range |
| C019 | error | A network cable longer than 100 m (Ethernet) |
| C101 to C105 | info | A connector or thru assumed, what is left in the bag, house cabling not checked, a value from a photo or a guess still to check |

## Claude

The `cabling` tool lets Claude Desktop do the same (see [[Claude Tools]]): read and keep your kit, add a fixture model to it, propose the alternatives and keep the one you choose, and check the plan and write the files. Two ready requests start it: *Plan the DMX cabling for tonight* and *Add a fixture to my kit*.

For a fixture, Claude reads its name, a link to its manual or a photo of its back panel and proposes its DMX connectors, termination, power and QLC+ definition, each value with where it comes from (manual, photo, QLC+ definition or guess). Nothing is kept before you say it is right. A value from a photo or a guess stays to check (C105) until you have looked at the fixture. Swiss Knife itself never goes on the internet or asks an AI: Claude Desktop does, through the Swiss Knife connection.

Claude can also wire the plan from your words, with `cabling` *action=wire*. First it asks for the fixtures and the outputs. Then it sends the chains in cable order, and the cable marks (to buy, borrowed, venue) if you gave any. When Claude keeps one of the alternatives, that one becomes the preferred plan.

## Not in Cabling

Power (circuits and powerCON chains) is left out for now; the kit model can carry it later. Cables are not drawn in QLC+'s own 3D view.

## If it does not work

- **C001: a plug does not fit its socket.** Your interface has a 5-pin output and the lights have 3-pin sockets. Add a 5-pin to 3-pin adapter to the kit, or buy one.
- **C002: more chain ends than terminators.** Every chain needs a terminator on its last light. Add terminators to the kit or shorten the number of chains.
- **C013: a light has no place on the 3D stage.** Its route is only estimated. Place it in Stage & Meshes and plan again.

## Words used here

New to a word? [[Words used here]] explains each one in a sentence. On this page: DMX, DMX universe, DMX splitter, terminator, truss, plot.
