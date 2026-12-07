# The Glyphs of a Bion (draft, 2026-12-07)

A bion is a cube, and **every face of a bion is a glyph**. The glyph is not a decoration: it is the connector. Its shape says what passes
through the face, its strokes are where the contacts lie, and its symmetry says in which rotations it can be plugged. Two bions talk by
laying a face against a face. The goal is that **any human can connect bions just by looking at the glyphs**, with nothing else to learn.

This document explains each glyph of the bion, one by one: what it means in the xerboxion, what it does electrically and logically on a
face, how it is oriented and how it mates, and what is decided or still **(proposed)**. Every glyph face has a 3D model in
[`../models/`](../models/) (GitHub shows `.stl` files in 3D: click any image below).

It follows the physical bion standard of [J0bot/cubion](https://github.com/J0bot/cubion/blob/main/docs/specs/BION-STANDARD.md) and uses the
status words of [`BION-v0.md` § 0](BION-v0.md#0-status-words). Where the two disagree, the cubion standard is the reference for the
hardware. Nothing in this document is frozen.

---

## 0. The rule, in one sentence (decided)

> **Same glyph against same glyph. The glyph says what passes. The corners (the koins) always carry the energy, whatever the face.**

Nothing else is needed to plug two bions: look at the drawing on a face, find the same drawing on the other bion, lay one against the other.
If the drawings are not the same, nothing passes, except the energy of the corners, and only after both bions have announced themselves.

The same rule holds in software: an output of a bion can be wired to an input only if their glyphs match ([`BION-v0.md` § 4.1](BION-v0.md#41-glyphs)).

---

## 1. The glyphs at a glance

| | glyph | shape | what passes | for a human | rotations | status |
|---|---|---|---|---|---|---|
| △ | [**koin**](#3-koin-the-corners-energy) | nested right triangles, in the corners of every face | energy (24 · 12 · 5 · 3.3 V), or the USB lines (-, +, D-, D+) | "it powers it" | follows the face | decided |
| ▣ | [**portion**](#4-portion-data) | nested squares | data: the bus of all bions (GND, DATA+, DATA-) and the ID of each | "they talk" | 0°, 90°, 180°, 270° | decided |
| ◇ | [**ploxion**](#5-ploxion-the-app) | a rhombus in a rhombus | the app of the bion: one shows, starts or gives its app to the other | "it opens the app" | 0°, 90°, 180°, 270° | decided |
| ⧗ | [**tsoin**](#6-tsoin-what-happened) | an hourglass frame with inward-curved sides | the tsoins: what happened; both bions copy and merge them | "it remembers" | 0°, 180° | decided (the tsoin), (proposed) (backup and sync) |
| △ | [**trion**](#7-trion-movement) | nested triangles | movement: a driver moves a motor or a servo | "it moves" | 0°, 120°, 240° | (proposed) |
| ◬ | [**ion**](#8-ion-identity) | a triangular spiral, unique to each owner | identity: both bions belong to the same person | "it is mine" | one only | (proposed) |
| ◎ | [**wormion**](#9-wormion-what-goes-through) | concentric ovals around a point | what goes through: radio, a rotating joint, or (newer proposal) keys and secrets | "it goes through" | any angle | (proposed) |

A cube has six faces and there are six face glyphs: portion, ploxion, tsoin, trion, ion, wormion. The seventh, the koin, is not a face: it
sits in the corners of every face.

### The six glyph faces in 3D

Click an image to open the model in GitHub's 3D viewer.

| [![ion](../images/face-ion.png)](../models/face-ion.stl) | [![trion](../images/face-trion.png)](../models/face-trion.stl) | [![portion](../images/face-portion.png)](../models/face-portion.stl) |
|:---:|:---:|:---:|
| ◬ **ion**: identity | △ **trion**: movement | ▣ **portion**: data |
| [![tsoin](../images/face-tsoin.png)](../models/face-tsoin.stl) | [![wormion](../images/face-wormion.png)](../models/face-wormion.stl) | [![ploxion](../images/face-ploxion.png)](../models/face-ploxion.stl) |
| ⧗ **tsoin**: what happened | ◎ **wormion**: what goes through | ◇ **ploxion**: the app |

### One bion, all six glyphs

| ![top: portion, front: ploxion, right: ion](../images/bion-glyphes-a.png) | ![back: tsoin, left: trion, bottom: wormion](../images/bion-usb-b.png) |
|:---:|:---:|
| top: portion · front: ploxion · right: ion | back: tsoin · left: trion · bottom: wormion |

The whole assembly: [`bion-6-glyphes.step`](../models/bion-6-glyphes.step) (one bion with its six glyph faces and pad koins) and
[`bion-usb.step`](../models/bion-usb.step) (the same bion with corner-block koins, wired as a USB bion; see § 3.3).

---

## 2. Anatomy of a glyph face

Every glyph face follows the same layout. Only the drawing in the middle changes.

| where | what | status |
|---|---|---|
| **the centre** | the glyph. Its strokes are the contacts: copper follows the lines of the drawing | decided (a face is a glyph); the contact layout per glyph is (proposed) except the portion |
| **the 4 corners** | the koins: the energy. On the pad model they are copper squares on the face; on the corner-block model (the six face STLs of this repository) the face corners are cut away and the koin is a block shared by three faces (§ 3.2) | decided |
| **the middle of one edge** | a keying notch: only one way to lay a face on another | (proposed) |
| **the middle of each edge** | 4 magnets, Ø 6 × 3 mm, with alternating poles | (proposed) |

### 2.1 The contacts follow the strokes (decided as a principle)

The shape of a glyph says **how** it connects, and its symmetry says **in which rotations** it works:

- nested squares (portion) touch each other at 0°, 90°, 180° and 270°;
- a rhombus in a rhombus (ploxion) also has a fourfold symmetry;
- a triangle (trion) has a threefold symmetry: 0°, 120°, 240°;
- an hourglass (tsoin) is the same upside down: 0° and 180°;
- circles (wormion) are the same at **any** angle, so a wormion face can even turn while it touches;
- a spiral (ion) has no symmetry at all: it fits in one position only, which is exactly what a key must do.

This is why the rotations column in § 1 is not a choice: it is read from the drawing.

### 2.2 Two different glyphs never touch electrically (decided)

Faces only mate glyph to glyph. A trion face therefore never meets a portion face, and a motor phase can never land on a data line. To plug two
bions, you turn one of them until the right glyph faces the other.

### 2.3 Male and female (proposed)

Spring pins (pogo pins) on the male faces, flat pads on the female faces, on opposite sides of the cube, like a network: +X against -X.

### 2.4 Magnets as a second key (proposed)

The four magnets of a face alternate their poles (north, south, north, south around the face). A bion laid the wrong way is pushed away
instead of pulled in: a magnetic keying on top of the mechanical notch. Alternating poles also cancel part of the field at the centre of the
bion, which matters for a compass inside (§ 11).

### 2.5 The 3D rule: nesting is depth (proposed)

All the glyphs are drawn the same way: thin pale lines, four to six nested contours, never filled. In 3D, **each contour rises one step for
each contour that surrounds it**: a nested koin becomes a stepped pyramid, nested circles a stepped cone, and "digging" sends everything down
(a wormion becomes a well). The rule invents nothing: it only lifts the strokes of the drawing.

On the printed faces of this repository the glyph is **recessed by 0.6 mm**, so that copper tape cut on a vinyl cutter can be laid into the
grooves (§ 12). The groove is the contact.

---

## 3. Koin: the corners, energy

| | |
|---|---|
| **shape** | a right triangle; nested right triangles fill the corners of every face |
| **in the xerboxion** | the lowest layer of the grammar. A single koin is unstable: it looks for other koins and binds with them into a shape (two koins make a square; four make an X, an hourglass or a rhombus). Nesting is depth. |
| **on the face** | the energy |
| **rotations** | follows the face it belongs to |
| **model** | pads: [`bion-6-glyphes.step`](../models/bion-6-glyphes.step); corner block: [`koin-bloc-8.stl`](../models/koin-bloc-8.stl) |
| **status** | decided: koins = energy. The rest of this section is (proposed). |

### 3.1 Four voltages, one per corner

A standard face carries **24 V, 12 V, 5 V and 3.3 V**, one voltage per corner. A base bion makes them from what is already at hand: it takes
24 V, steps it down to 12 V, then 5 V, then 3.3 V, and distributes the four rails through its koins.

A turned face would put 24 V on a 3.3 V pin. This is why the face needs a keying notch (§ 2) as long as the voltages are fixed per corner,
and why the koins are off by default (§ 3.4).

### 3.2 One koin = one corner block shared by three faces (proposed)

In the newer model, a koin is no longer a pad on each face but **one corner block** of the cube, shared by the three faces that meet there.
A bion has 8 corner blocks ([`koin-bloc-8.stl`](../models/koin-bloc-8.stl), 8 mm, metal or printed and copper plated).

The rule that makes it work: **the two corners at the ends of each long diagonal of the cube carry the same signal** (they are linked through
the bion). A cube has 4 long diagonals, so it has **4 signals**. Then:

- **each face sees the 4 signals, once each** (checked on the model: every face has one corner of each colour);
- in an assembly of bions, two corners that touch always carry the same signal: the marking depends only on the corner's place in the grid
  (the parity of its coordinates), so it is the same for every bion;
- **any orientation works**: turning a cube only permutes its 4 diagonals, and the bion finds which is which by measuring (with the ground of
  the portion as the reference).

### 3.3 The type of a bion is what its diagonals carry (proposed)

| type | the 4 diagonals | note |
|---|---|---|
| **energy** | 24 V, 12 V, 5 V, 3.3 V | ground goes through the outer ring of the portion |
| **USB** | -, +, D-, D+ (black, red, white, green on the model) | a USB device is "swallowed" by its bion: its cable cut and soldered inside, or a fixed plug that receives its port; USB 2 passes through short contacts |
| **antenna** | receiver, transmitter | |
| more to come | | |

| ![A USB bion: the four corner signals](../images/bion-usb-a.png) | ![The back of the USB bion](../images/bion-usb-b.png) |
|:---:|:---:|
| a USB bion: - black, + red, D- white, D+ green | the back: the tsoin, the trion and the wormion |

### 3.4 Do no harm (decided principle, proposed mechanism)

- **Koins are off by default.** A bion powers a corner only after the neighbour has announced itself on the portion (its ID and its
  orientation), and only if the two types go together. A USB bion laid against an energy bion would otherwise get 24 V on a data line.
- Each corner block is **isolated** by a switch (a MOSFET) between the block and its diagonal (proposed).
- One **resettable fuse** (polyfuse) per koin (proposed).
- A normal koin carries 2 to 3 A. Above that, several koins or a **power koin** (wide plates) are used. 230 V never reaches a bion: mains is
  the only cable left, from the wall to one power supply bion.

### 3.5 16 mm corners at every size (decided)

Every bion and every cubion, whatever its size, has a **16 mm bion corner at each of its 8 corners**: it is the common connector, so every
size plugs corner to corner. Pieces called **plugions** pass data between bions of different sizes (their detail is (proposed)). The 8 mm
corner block of the model therefore becomes a 16 mm bion (to be redrawn).

---

## 4. Portion: data

[![portion face](../images/face-portion.png)](../models/face-portion.stl)

| | |
|---|---|
| **shape** | a square in a square in a square: nested squares |
| **in the xerboxion** | the machine. In the evolution drawings of the glyphs, an hourglass slowly straightens into a curved rectangle, then a straight one, and ends as nested squares: the portion. Where a wormion and a portion meet, they make a koin. |
| **on the face** | **the data**: the bus shared by all bions, and the identity chip of each |
| **contacts** | 3 square rings and a central pad |
| **rotations** | 0°, 90°, 180°, 270° |
| **mates with** | another portion |
| **for a human** | "they talk" |
| **model** | [`face-portion.stl`](../models/face-portion.stl), and the 64 × 64 connector face [`bion-face-portion-64.stl`](../models/bion-face-portion-64.stl) |
| **status** | decided: portion = data, with GND, DATA+, DATA-, ID |

### 4.1 The four contacts

| contact | signal |
|---|---|
| outer ring | **GND** (also the ground of the energy bion's diagonals) |
| middle ring | **DATA+** |
| inner ring | **DATA-** |
| central pad | **ID**: a 1-Wire chip, the bion says who it is |

Concentric square rings touch each other **whatever the rotation**: data and ground always pass, however the bion is laid.

DATA+ and DATA- form one differential bus. CubionLink v0 uses RS-485 (peer to peer, no master); a CAN bus remains possible (the proposed
heart of a bion has a CAN transceiver). The choice is open in J0bot/cubion.

### 4.2 The ID comes before any energy (decided)

The ID chip (a DS28E07, proposed) draws its power from the data line itself. So the base bion can read **who is laid on it before powering a
single koin**. This is what makes "koins off by default" safe: the order is contact, who are you, then energy, the same order as the
CubionLink docking sequence.

### 4.3 Inside an assembly (proposed)

A 3D assembly of bions is not a line: it branches. A CAN or RS-485 bus wants one line with a 120 Ω termination at each end. At 64 mm per
bion the branches stay short; at 250 to 500 kbit/s about fifty bions should fit on one bus (to be measured). Each bion has a termination it
can switch on, and the base bion picks the two ends.

### 4.4 Why bions send numbers, not voltages

One ampere through a koin contact of about 20 mΩ shifts the ground by 20 mV, about 25 steps of a 12-bit converter. So every bion has its
own heart: it measures on the spot and sends **a number on the portion**, never an analog voltage from one bion to another.

### 4.5 Example

A sensor bion and a brain bion are laid **portion against portion**: the brain reads the sensor. Their corners touch: the brain powers the
sensor (after the handshake).

---

## 5. Ploxion: the app

[![ploxion face](../images/face-ploxion.png)](../models/face-ploxion.stl)

| | |
|---|---|
| **shape** | a rhombus in a rhombus (nested rhombi) |
| **in the xerboxion** | an isolated service: a core and the bions it composes ([J0bot/ploxion](https://github.com/J0bot/ploxion)). Four koins can bind into a rhombus. |
| **on the face** | **the app of the bion**: one bion shows, starts or gives its app to the other |
| **contacts** | the nested rhombi |
| **rotations** | 0°, 90°, 180°, 270° |
| **mates with** | another ploxion |
| **for a human** | "it opens the app" |
| **model** | [`face-ploxion.stl`](../models/face-ploxion.stl) |
| **status** | decided: rhombus in rhombus = ploxion. Which port carries it (USB, a programming UART) is (proposed). |

What passes is the ploxion itself: the face is the port that loads the app into the bion (programming), or the port through which a screen
bion shows the app of its neighbour. This joins the software side: a bion that runs a ploxion and a ploxion made of bions are the same grammar
at two scales ([`../README.md`](../README.md#the-grammar-size-makes-the-type)).

**The work face (proposed).** In the catalogue of workshop bions, the front face (the ploxion) is where most bions carry their working part:
the sensor behind a window, the joystick, the screen flush with the face, the shaft of a servo. The app of the bion is literally on its
ploxion face.

---

## 6. Tsoin: what happened

[![tsoin face](../images/face-tsoin.png)](../models/face-tsoin.stl)

| | |
|---|---|
| **shape** | an hourglass frame whose two sides curve inward; at the top, three nested triangles pointing down; at the centre, two circles nested around a point (a small wormion); at the bottom, three nested triangles pointing up. The two groups of triangles do not touch. Thin lines, nothing filled. |
| **in the xerboxion** | a tsoin is an event: what happened, recorded so it can be replayed. Every tsoin contains tsoins. A person's own glyph is built in four steps (their ion glyph, then a tsoin, then a bion of tsoin, then a xer of tsoin), and that construction is itself their first tsoin. |
| **on the face** | **the tsoins**: the two bions copy and merge their logs |
| **contacts** | the top, the bottom and the neck (proposed) |
| **rotations** | 0°, 180° |
| **mates with** | another tsoin |
| **for a human** | "it remembers, it backs up" |
| **model** | [`face-tsoin.stl`](../models/face-tsoin.stl) |
| **status** | decided: the tsoin face is for a tsoin. Backup and sync as its function is (proposed). |

**Not a plain hourglass.** The text character ⧗ is only the closest sign in a font. The glyph is not two triangles tip to tip: it is the
curved frame with nested triangles and a point in circles at its neck. An earlier model of the face used straight lines (it is still visible in
[`bion-glyphes-b.png`](../images/bion-glyphes-b.png)); the current model ([`face-tsoin.stl`](../models/face-tsoin.stl),
[`bion-usb-b.png`](../images/bion-usb-b.png)) follows the real glyph: curved sides, nested triangles, the point in circles at the neck.

**Merge, never overwrite.** When two tsoin faces touch, each bion copies the other's tsoins, in both directions, and the histories are merged:
nothing is overwritten, the most advanced state wins and both sides keep what they had. Example: a personal bion (a key, a pocket device) laid
**tsoin against tsoin** on a larger cubion: the tsoins copy both ways.

**The memory behind the face (proposed).** Each bion has its own memory (a 16 GB microSD in the heart, § 10): what passes through the tsoin
face is recorded there, as the bion's own journal of tsoins.

---

## 7. Trion: movement

[![trion face](../images/face-trion.png)](../models/face-trion.stl)

| | |
|---|---|
| **shape** | nested triangles |
| **in the xerboxion** | in the original notebook drawings of the project, the trion opens two paths: one towards memory (bion, memories, tsoins, the tsoin machine) and one towards the others (portion, other xerions, other ions, wormion). The small triangles at the ends of the tsoin glyph are trions too. |
| **on the face** | **movement**: a driver moves a motor or a servo |
| **contacts** | 3 pads at the vertices (and their nested copies) |
| **rotations** | 0°, 120°, 240° |
| **mates with** | another trion |
| **for a human** | "it moves" |
| **model** | [`face-trion.stl`](../models/face-trion.stl) |
| **status** | (proposed), read from the shape |

Three vertices give three contacts, which is exactly what movement needs: the three wires of a servo (signal, +, ground) or the three phases
of a brushless motor. Example: a motor driver bion and a stepper bion, **trion against trion**: the driver turns the motor.

Strong currents (a brushless motor and its controller can draw 50 A) do not pass through a normal contact: they need a power koin (§ 3.4).

---

## 8. Ion: identity

[![ion face](../images/face-ion.png)](../models/face-ion.stl)

| | |
|---|---|
| **shape** | a triangular spiral, **unique to each owner** |
| **in the xerboxion** | the ion is where everything starts: every xerion (every person in the xerboxion) has its own ion glyph, and their personal glyph is built from it. In the glyph of a person, the ion spiral sits at the heart. |
| **on the face** | **identity**: the two bions belong to the same person |
| **contacts** | pads along **its** spiral |
| **rotations** | one only |
| **mates with** | an ion face with **the same spiral** |
| **for a human** | "it is mine" |
| **model** | [`face-ion.stl`](../models/face-ion.stl) (a generic spiral) |
| **status** | (proposed), read from the shape |

**The spiral is a physical key.** A spiral has no symmetry, so an ion face fits in one position only. And since each owner's spiral is
different, only the bions of the same xerion fit together through their ion faces. The face in this repository is a **generic** triangular
spiral; a real one is generated from its owner's ion glyph (proposed).

The ion face can also be where two bions announce themselves before their koins are powered, alongside the portion (proposed).

---

## 9. Wormion: what goes through

[![wormion face](../images/face-wormion.png)](../models/face-wormion.stl)

| | |
|---|---|
| **shape** | concentric ovals around a point (circles on the face) |
| **in the xerboxion** | the real, time; the passage to the other side. In the notebook drawings it stands for perception and for the link to the others. More recently the project also called it **the vault**: passwords and keys, what passes to the other side but stays guarded. |
| **on the face** | **what goes through** (see the two proposals below) |
| **contacts** | round rings and the central point |
| **rotations** | **any angle**: it can turn while touching |
| **mates with** | another wormion |
| **for a human** | "it goes through, it turns" |
| **model** | [`face-wormion.stl`](../models/face-wormion.stl) |
| **status** | (proposed); two readings are open |

Two proposals, neither decided:

1. **A rotating link or an antenna.** Round rings stay in contact at any angle: a slip ring, the joint of an arm or a turret. Or the
   radio to the outside: the point at the centre is the antenna, the rings its shield.
2. **Keys and secrets (newer).** Since the wormion is the vault, **wormion against wormion** would pass the keys and secrets, only between
   trusted bions.

**Where the heart sits (proposed).** The bottom face of the model is the wormion, and the heart of the bion (§ 10) is soldered on its inner
side; the other five faces connect to it through the pads on their backs.

**Radio and the copper cage (proposed).** A closed bion whose six faces have copper ground planes is a Faraday cage: 2.4 GHz radio does not
leave it. So a bion that talks without contact needs an antenna window (about 20 × 10 mm without copper on either side) or an antenna drawn
in the face itself. Inner bions talk through their portions; only outer bions (or an antenna bion laid outside) use radio.

---

## 10. The heart behind the faces (proposed)

The glyphs only connect. What reads a sensor and talks on the portion is the heart of each bion:

| the bion must | v0 (parts at hand) | v1 (soldered on the face) |
|---|---|---|
| know how it is laid (which face is down: gravity; that it turns: gyroscope) | MPU-6050 | LSM6DS3TR-C |
| remember (16 GB) | a microSD | the same, push-push holder, SPI |
| think | a small Arduino or an ESP8266 | an ESP32-C3 module (Wi-Fi, Bluetooth, native USB, a CAN controller) |
| talk on the portion | wire | a CAN transceiver on DATA+ / DATA- |
| say who it is | nothing | a 1-Wire ID chip on the portion's central pad |
| power itself | 3.3 V | the 3.3 V koin, once the handshake is done |

About 11 CHF of parts per bion at retail, plus the faces.

Because the bion knows which face is down and which way it is turned, it can tell its neighbours, through the portion, which of its glyphs
faces them.

---

## 11. Glyphs and interference (proposed, partly computed)

| glyph | what to watch |
|---|---|
| magnets of every face | 24 magnets per bion exceed the Earth's field up to about 6 cm. A compass bion has no magnets (it clips on), sits at the end of an assembly, and recalibrates each time its neighbours change (the portion tells it). Reed switches and power inductors stay away from the magnets; screws are stainless or brass. |
| koin | switching supplies (150 kHz to 1.5 MHz) and motors put noise on the rails: a ferrite and two capacitors on each koin that enters a face. |
| portion | differential, so robust; terminations as in § 4.3. |
| koin (USB) | USB 2 at 12 Mbit/s crosses faces without trouble; at 480 Mbit/s one face passes, several do not: a fast USB device touches the brain bion directly, or a hub bion. |
| all faces | koins are exposed to the fingers: a TVS diode per data contact and per koin. |
| wormion | the copper cage (§ 9). |

To be measured first, on a 64 mm bion: the compass bias at the centre and at 64 and 128 mm; Wi-Fi from a closed bion with and without a
window; noise on an analog input next to a loaded boost converter; a USB key through 1, 2, 3 faces; the bus at 500 kbit/s over 10 then 30
bions.

---

## 12. Making the faces

| step | how |
|---|---|
| 1. printed + copper tape | print the face; the glyph and the koins are recessed by 0.6 mm; copper tape cut on a vinyl cutter is laid in and soldered to wires behind |
| 2. spring pins | pogo pins pressed into the male faces |
| 3. double-sided PCB | a 1.6 mm PCB face laid on the printed frame; the folding sizes stay the same |
| 4. rigid-flex PCB | the cross pattern of the cube as one board that folds; each rigid panel can carry a small screen, so unfolded, every face is a screen |

A face can itself be a sensor with no component: the copper of the PCB is enough for a capacitive touch, an antenna, a heating track, a ring
of LEDs.

### The bion of 64 (proposed)

![The 64 mm bion: frame and folding faces](../images/bion-64.png)

The models in this repository are the **bion of 64** (4 × 16 mm): a printed **frame of 56** with 6 mm bars
([`bion-cadre.stl`](../models/bion-cadre.stl), [`bion-cadre-56.stl`](../models/bion-cadre-56.stl)) holds the component, and **six faces of
4 mm** clip or snap onto it. The faces have different sizes so they fold without overlapping: top and bottom 64 × 64, front and back 64 × 56,
left and right 56 × 56. Unfolded it is a cross; folded it is an exact 64 mm cube. A face comes off to open the bion, change its component, or
swap it for another face (another glyph, a screen, a tool).

On the six-glyph model: **top** portion, **bottom** wormion, **front** ploxion, **back** tsoin, **left** trion, **right** ion.

---

## 13. Reading a bion

How to read a bion you have never seen, from its glyphs alone:

1. **Find the corners.** Every face has koins in its four corners: that is where the energy goes. The colours (or the measured voltages) of
   the corners tell the **type** of the bion: an energy bion (24 · 12 · 5 · 3.3 V), a USB bion (-, +, D-, D+), an antenna bion.
2. **Look at each face's drawing.** Each one says what that side does:
   - ▣ nested squares: **it talks** here (data and its ID);
   - ◇ a rhombus in a rhombus: **its app** is here (programming, a screen, its working part);
   - ⧗ the curved hourglass: **it remembers** here (its tsoins);
   - △ nested triangles: **it moves** something here;
   - ◬ a spiral: **whose it is**; only a bion with the same spiral fits;
   - ◎ rings around a point: **something goes through** here (a turning joint, radio, or keys).
3. **Count the symmetry.** It tells you how many ways the face fits: four for squares and rhombi, three for triangles, two for the
   hourglass, any for rings, one for a spiral.
4. **To connect two bions, match the drawings.** Turn one bion until the same glyph faces the same glyph. Different drawings never connect.
5. **Nothing is powered yet.** The two bions first announce themselves on their portions (and possibly their ions); only then do their koins
   switch on, and only if their types go together.
6. **A bion with no matching face cannot be plugged there.** That is the safety: you cannot plug it wrong.

Three examples, read from the glyphs only:

| you see | you lay | what happens |
|---|---|---|
| a sensor bion and a brain bion | portion against portion | the brain reads the sensor; the corners power the sensor |
| a driver bion and a motor bion | trion against trion | the driver turns the motor |
| your personal bion and a larger cubion | tsoin against tsoin | the tsoins copy both ways and merge |

The same reading applies to software bions: the glyph on each input and output says what passes, and only the same glyph connects
([`BION-v0.md` § 4.1](BION-v0.md#41-glyphs)).

---

## 14. The models

The six face STLs are in their place in the assembled cube (they open together as one bion in a CAD tool), with the glyph recessed 0.6 mm
and the corners cut away for the koin blocks.

| file | what |
|---|---|
| [`face-ion.stl`](../models/face-ion.stl) | ion face, 56 × 56 × 4 mm, generic spiral |
| [`face-trion.stl`](../models/face-trion.stl) | trion face, 56 × 56 × 4 mm |
| [`face-portion.stl`](../models/face-portion.stl) | portion face, 64 × 64 × 4 mm |
| [`face-tsoin.stl`](../models/face-tsoin.stl) | tsoin face, 64 × 56 × 4 mm |
| [`face-wormion.stl`](../models/face-wormion.stl) | wormion face, 64 × 64 × 4 mm |
| [`face-ploxion.stl`](../models/face-ploxion.stl) | ploxion face, 64 × 56 × 4 mm |
| [`bion-face-portion-64.stl`](../models/bion-face-portion-64.stl) | the connector face 64 × 64: portion rings, koin pads, notch, magnet holes |
| [`bion-cadre.stl`](../models/bion-cadre.stl), [`bion-cadre-56.stl`](../models/bion-cadre-56.stl) | the printed frame of 56 |
| [`koin-bloc-8.stl`](../models/koin-bloc-8.stl) | one koin corner block, 8 mm |
| [`bion-6-glyphes.step`](../models/bion-6-glyphes.step) / [`.sc`](../models/bion-6-glyphes.sc) | a bion with its six glyph faces |
| [`bion-usb.step`](../models/bion-usb.step) / [`.sc`](../models/bion-usb.sc) | the same bion with corner-block koins, wired as a USB bion |
| [`bion-64.step`](../models/bion-64.step) / [`.sc`](../models/bion-64.sc) | the bion of 64: frame, connector face, folding faces |

`.stl` for printing and for viewing on GitHub, `.step` for any CAD tool, `.sc` for SolidCraft. The face renders in [`../images/`](../images/)
were made from the STL files with OpenSCAD.

---

## 15. Open questions

1. **The meaning of trion, ion and wormion** on a face: the readings above come from the shapes; they wait for a decision.
2. **Wormion:** a rotating link and an antenna, or the vault (keys and secrets between trusted bions)?
3. **Tsoin:** is backup and sync the whole function of the face, or one use among others?
4. **Symmetry or fixed koins:** fixed voltages per corner with a keying notch, or a symmetric face where every voltage is negotiated (as the
   older CFC v0.1 did)? Undecided in J0bot/cubion.
5. **The bus on the portion:** RS-485 (CubionLink v0) or CAN?
6. **More face glyphs:** faces for the xer (the electricity between faces) and the boxion have been mentioned; none is drawn yet.
7. **The ion face generated per owner:** how a spiral is derived from a person's ion glyph, and how a lost or changed key is handled.
8. **Glyph names in software:** mapping the registry's free-text `glyph` field to these names ([`BION-v0.md` § 3.2](BION-v0.md#32-the-registry-entry-implemented)).
