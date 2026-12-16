---
title: Housing Configurator
permalink: /housing-configurator/
---

# noknok Housing Configurator

Design a custom 3D-printed housing for your noknok build — right in your browser.
Pick your modules, arrange them on a grid, and the configurator generates a single
snap-together box, ready to download as an STL and 3D print.

No account, no software to install, and **nothing is uploaded** — the whole tool runs
on your computer, offline once loaded.

<p style="margin:24px 0;">
  <a href="/configurator/"
     style="display:inline-block;background:#59d3a4;color:#04150f;font-weight:700;
            padding:14px 26px;border-radius:10px;text-decoration:none;font-size:17px;">
    ▶ Launch the Configurator
  </a>
</p>

**You'll need:** a desktop browser (Chrome, Edge, Firefox, or Safari) and access to a
3D printer — your own, a friend's, or an online printing service. A mouse or trackpad
makes placing modules easier.

---

## How it works

The configurator lays out your modules on a **5 mm grid** (every cell = 5 mm), then
builds one box with a **front cover** and a **back cover** of the same height. Inside,
each module is held by small **columns** that clamp its circuit board and line its
payload (buzzer grille, knob shaft, button, LED window…) up with an opening in the front.

You do it in five quick steps.

### 1. Add your modules

In the left panel under **Add a module**, click each module you want. It drops onto the
grid. The number next to each name (e.g. `20×20`) is its size in millimetres. Supported
modules today: **buzzer, knob, LED button, USB LEDs, USB LEDs 16x, display, PicoHub, and
PicoHub OLD** (the earlier passive Pico carrier).

Under **Third-party boards** you find sensor boards from other makers that plug into the same
Qwiic / STEMMA QT cable:

| Board | Made for | What the lid gets |
|---|---|---|
| **PIR sensor** | Soldered PIR with easyC V1.1.0 | a round opening; the lens sticks out about 11 mm |
| **MSA311 motion** | Adafruit 5309 | nothing, the board is clamped firmly so it feels bumps |
| **VEML7700 light** | Adafruit 4162, the version with two sockets | a small round opening over the sensor |
| **TMP102 temp.** | SparkFun SEN-16304 | air holes, and a ring inside that keeps the box's warm air away |

These four are **new and not test-printed yet**. They are made for boards without a soldered pin
header, and copies from other makers can differ, so check the size and the holes first. All openings
are in the front, so stand the box up if a PIR sensor should look into the room. Keep the TMP102 at
least 20 mm away from the PicoHub, which runs warm; the tool reminds you. Like the PicoHub, the MSA311,
VEML7700 and TMP102 have their sockets on top: leave about 1 cm free in front of them for the cable.

The tool loads its board list when you open the page, so new boards can appear at any time.

Both LED modules also come as a **+dome** version. Its lid has a screw thread: you print a
dome (clear/translucent, or the honeycomb one in any colour) and screw it in from the top.
The round **USB LEDs 16x** uses a smaller dome (ø44, on a 50×50 tile) than the square
USB LEDs (ø58, on a 70×70 tile). After generating, use **⬇ reference dome lid** or
**⬇ honeycomb dome lid** to download the matching lid.

The **noknok PicoHub** (80×40) is the tall one: a Raspberry Pi Pico 2 W is always plugged
into it, so its housing has to clear the Pico as well as the board. The Pico is shown as a
dotted outline on the tile. Because a box has a single uniform height, adding a PicoHub
raises the height of every module sharing that box — the tool will tell you when that
happens, and you can always give the PicoHub its own box and join the two with a dovetail.
Its lid gets a ventilation grille over the whole board.

**Sunk LED button.** Select an LED button and move the **sink** slider (0 = normal, 2 to 8 mm). The
button then sits deeper in the box and the keycap grows out of a neat square well instead of floating
above the switch: at 5 mm the keycap edge is level with the lid, at 7 mm the switch is hidden. A sunk
LED button needs a 25×25 tile, so leave 5 mm more room around it. Any keycap whose skirt stays within
18.8 × 18.8 mm fits: see the [keycap envelope](https://github.com/buildwithnoknok/Ecosystem/blob/main/mechanical/keycap-envelope.md)
and the default noknok keycaps in [Ecosystem/mechanical/keycaps](https://github.com/buildwithnoknok/Ecosystem/tree/main/mechanical/keycaps).

The PicoHub has two USB-C ports that look the same, so the tile names them: **POWER** (the
power input, bottom edge) and **HOST** (the USB host port, top edge). Click a **power slot**
on the wall a USB-C arrow points at, and the tool cuts an opening at the port's height that a
USB-C plug fits through from outside. The PicoHub's Qwiic sockets also sit on top of the board,
and a plugged-in Qwiic cable needs about 1 cm in front of the board edge. If your design uses
them, add an empty cell there with **Reshape box**. The Pico's own micro-USB port gets no opening.

Each mounting post has a small peg with thin ribs. Press a module firmly onto its posts and it
stays in place while you wire up the next one. Want the
port names on the print too? Use **Label the selected module**.

### 2. Arrange them

- **Click** a placed module to select it, then **drag** to move it.
- **⟳ rotate 90°** turns the selected module.
- **🗑 remove** deletes it.

Each module shows little markers you should keep an eye on:

| Marker | Meaning |
|--------|---------|
| ○ open circle | an **M2.5 screw hole** — a holding column will grow here |
| ▪ dark square | a **JST-SH connector** (the small I²C cable socket) |
| ▪ blue square | a **USB-C connector** |

Leave a bit of room next to the connector squares so cables can reach them, and try not
to let modules sit right on top of each other.

### Label a module (optional)

Select a module, type a label (e.g. "Volume"), pick an edge, and set the size — the text is
**engraved into the top cover** in the tiles next to that edge. Those tiles become part of the
box and no module can be placed on them, so leave room for the label when you arrange things.

### noknok branding

The **noknok logo** is debossed on the top cover so your build proudly shows it's part of the ecosystem.
A small one is added automatically in a spare tile. Switch **Click an empty cell to…** to **✳ logo** to add
more, and pick a size first: the square "nok/nok" mark at **1×1** or **2×2 cm**, or the one-line "noknok"
wordmark at **2×1** or **3×1 cm**. Click an empty tile and the logo field grows up and to the right from it.
**Drag** a logo to move it. **Click** it to select it, then use **⟳ rotate** or **🗑 remove** under
*Selected module or logo*. Totally up to you.

### 3. Shape the box

The box starts as a rectangle hugging your modules (shaded green). To change its shape,
**click empty cells** to add or remove them — round off a corner, notch out a gap, or
bridge two separated modules into one enclosure. **↺ reset to rectangle** starts over.

> The status bar at the top warns you if a module is poking outside the box — just extend
> the box (or move the module) until everything is covered.

### 4. Add a power slot and latches

Your box needs two things on its walls, and the tool won't let you generate until both
are placed. **Click directly on a wall** of the box to add whichever is selected:

- 🔌 **Power slot** (blue) — a U-shaped notch, open at the top, that your USB-C power
  cable drops into. You plug the cable into the module first, then lay the cable into the
  notch before closing the covers — so only the thin cable needs to fit, not the whole plug.
  Add at least one, on the wall nearest where the cable should exit.
- 🔒 **Latch** (orange) — switch the toggle to *latch*, then click walls to add clips
  that hold the two covers shut. Add a couple around the box.

Every wall feature (power slot, latch, dovetail, cable opening, vents, feet, ears) is 10 mm long, so it
takes **two 5 mm wall cells**: click the left or right half of a cell to choose which neighbour it shares.
A wall only 5 mm long is too short and the tool tells you so. Keep power slots and latches apart so they
don't clash; a new feature replaces one it overlaps.

### Extras (optional)

Under **Extras on a wall**, click a wall to add:

- **≡ Vents** (green) — three upright slots to let warm air out.
- **▬ Foot** (grey) — a little rail on the outside with a round pocket for an **8 mm felt glider**. Put feet
  on one side and the box can stand on that side.
- **⊙ Ear** (yellow) — a screw tab on the bottom cover, to mount the box on a wall from the outside
  (3.5 mm countersunk screws).
- **┃ Inner wall** — click a dashed grid line **inside** the box to split it into chambers, for example to
  keep a temperature sensor away from the warm PicoHub. An inner wall can't run through a board. It can
  carry vents, a power slot (a cable notch) or a cable opening, so cables can still pass.

To hide the screws completely, switch **Click an empty cell to…** to **🔩 wall screw** and click anywhere
in the box, even under a module, to add a countersunk screw hole in the bottom cover. It can't go under a
column or a cable hook (it turns red). Screw the empty bottom cover to the wall, press the boards on, then
click the top cover on.

### 5. Generate and download

Click **Generate 3D box**. The tool switches to a 3D preview you can spin around
(drag to orbit, scroll to zoom). Use the toggle at the top to compare:

- **Assembled** — how the finished box looks.
- **Print layout** — the two covers laid flat and ready for the print bed.

Click **Boards + cables** (top left) to see your modules inside the box: the boards in green, every
connector at its real height in grey, and in orange the room each plugged-in cable needs. The box turns
see-through so you can look in.

- A connector that touches the box or another module turns **red**: move or rotate that module.
- A cable lane that runs into something turns **amber**: check whether your cable fits there (plugs and
  cables differ, so that is your call). The line at the bottom of the view lists all of them.

The boards are only shown on screen; they are never part of the downloaded STL.

Happy with it? Click **Download STL (both covers)** for the whole box, or grab each cover on
its own with **top cover** / **bottom cover** — handy for printing one at a time or in two
colours. (In the combined file the two covers are separate bodies, so your slicer's "Split to
objects/parts" also splits them.)

---

## Save your design

Not finished, or want to reuse a layout? Up in the left panel under **Design file**, click **💾 save** to
download your current 2D layout as a small `.json` file, and **📂 load** to open it again later — it
restores everything (modules, box shape, power slots, latches, joins, labels, cable mushrooms, logos,
extras) so you can
keep editing. It's also an easy way to share a design with someone else. (Loading only accepts noknok
design files and quietly ignores anything it doesn't recognise.) Design files saved before the 5 mm grid
(December 2026) do not open any more; the old 10 mm version is kept in the Ecosystem repo
(`mechanical/housing-configurator/V8/`) if you need one.

---

## Joining two boxes (optional)

Want to split a build across **two separate enclosures** — say a control box next to a lamp —
and still run a cable between them? The **Join to another box** tools add a tool-free dovetail
joint and a cable pass-through. You design and print each box on its own, then slide them together.

Like power slots and latches, you add these by **clicking a wall**:

| Tool | What it adds |
|------|--------------|
| ◤ **Male** | a dovetail *rail* on the outside of the wall |
| ◣ **Female** | a dovetail *groove* the rail slides into. It fills the tile just inside that wall, so no module can go there — add an empty cell with **Reshape box** if none is free |
| ▭ **Cable** | an opening in the wall for a cable to pass between the two boxes. It always ends 11 mm above the table, so a tall box and a low box get matching openings |

### Line them up

Because you design each box separately, *you* place the joint — and the two boxes have to match.
The 5 mm grid makes this easy: put a **male** rail on one box, and a **female** groove at the
**mirror position** on the wall of the other box that will face it. Do the same with a **cable
opening** on each box if you want to route wiring across.

> **Tip:** design both boxes at the same time and count grid cells from a shared corner, so the
> male on box A lands exactly opposite the female on box B.

Keep the joint tools on **different walls** from your power slots and latches.

### Put them together

Print both boxes, then **lower the second box straight down** so its rails slide into the first
box's grooves from the top. The dovetails lock the boxes together side-to-side; to take them apart
again, just **lift straight up** — no tools, nothing to break.

> The groove has two thin **crush ribs** inside. They squeeze the rail as it slides in, so the boxes
> hold together even if your printer runs slightly over- or undersized. The first push needs a little
> force. If your pair still prints too tight or too loose, [tell us](https://noknok.odoo.com/support#Contact-us)
> and we'll fine-tune it.

---

## Printing and assembly

- **Orientation:** print from the **Print layout** — the top cover sits face-down and the
  bottom cover is placed beside it. They're arranged like an open book: fold the top cover
  over onto the bottom and every column lines up. What you print matches your 2D layout.
- **Material:** PLA or PETG both work well. See the
  [3D Printing Guidelines](https://github.com/buildwithnoknok/Ecosystem/blob/main/mechanical/3D_printed.md)
  for layer height, infill, and material notes.
- **Assembly:** set each module onto the columns of the back cover, plug in the cables and
  lay the power cable into its slot, then press the front cover on until the latches click.
  To open it again later, push a latch in through its window from the outside — the box is
  fully repairable, nothing is glued or trapped.

---

## Good to know

- This is an **early tool** and we're improving it quickly. It currently covers the
  buzzer, knob, LED button, USB LEDs, USB LEDs 16x, display, PicoHub, and PicoHub OLD
  modules.
- The configurator is **open source** (MIT). The code lives in the
  [Ecosystem repo](https://github.com/buildwithnoknok/Ecosystem/tree/main/mechanical/housing-configurator).
- Housings you export are yours to print, remix, and share — see our
  [License, Safety &amp; Liability](/safety-and-license/) page.

Built something great, or hit a snag? **[Tell the noknok team](https://noknok.odoo.com/support#Contact-us)** — we want to see it.

---

📄 [License, Safety &amp; Liability](/safety-and-license/) · Made with ❤️ in Switzerland.
