# Bion

> **One function. Every scale. Every language.**

A **bion** is the smallest block of a xerboxion: one function, pure, with named inputs and outputs, each marked with the glyph of what
passes through it. Bions are wired into objects (cubions), objects into services (ploxions), services into interfaces (xers): nothing is
written twice, everything is composed. Every bion is written in Rust first, and the same bion compiles for a PC, for WebAssembly and, as
the goal, for a microcontroller.

MIT License. Open standard, open implementation.

---

## The grammar: size makes the type

The xerboxion is one grammar, repeated at every scale. Each level is made of the level below, and each level can be split (mitosis) or
merged (craft) without rewriting what is inside.

| level | what it is | repository |
|---|---|---|
| **bion** | one function, a pure block | this repository |
| **cubion** | a wiring of bions: one object (in hardware, one cube of N × 16 mm) | [J0bot/cubion](https://github.com/J0bot/cubion) |
| **ploxion** | an isolated service: its core and the bions it composes | [J0bot/ploxion](https://github.com/J0bot/ploxion) |
| **xer** | an interface that composes ploxions | no public repository yet |
| **xerboxion** | the whole | [J0bot/xerboxion](https://github.com/J0bot/xerboxion) (the paper) |

Around the grammar: [J0bot/xion](https://github.com/J0bot/xion) carries the communication between devices, and
[J0bot/boxion](https://github.com/J0bot/boxion) keeps and replicates everything.

The word is the same in hardware and in software on purpose. In [J0bot/cubion](https://github.com/J0bot/cubion), a bion is one component
in its own cube, whose faces are glyphs that say what passes. Here, a bion is one function whose inputs and outputs carry the same glyphs.
One manifest describes both (proposed).

---

## The glyphs, in 3D

Every face of a bion is a glyph, and the glyph is the connector: **same glyph against same glyph; the glyph says what passes; the corners
(the koins) carry the energy.** Each glyph, its meaning, its contacts, how it mates and what is decided: [`spec/GLYPHS.md`](spec/GLYPHS.md).
Click an image to open the face in GitHub's 3D viewer.

| [![ion](images/face-ion.png)](models/face-ion.stl) | [![trion](images/face-trion.png)](models/face-trion.stl) | [![portion](images/face-portion.png)](models/face-portion.stl) |
|:---:|:---:|:---:|
| ◬ **ion**: identity (proposed) | △ **trion**: movement (proposed) | ▣ **portion**: data (decided) |
| [![tsoin](images/face-tsoin.png)](models/face-tsoin.stl) | [![wormion](images/face-wormion.png)](models/face-wormion.stl) | [![ploxion](images/face-ploxion.png)](models/face-ploxion.stl) |
| ⧗ **tsoin**: what happened (decided) | ◎ **wormion**: what goes through (proposed) | ◇ **ploxion**: the app (decided) |
| [![the bion of 64](images/bion-64.png)](models/bion-cadre.stl) | [![a bion with its glyphs](images/bion-glyphes-a.png)](models/bion-6-glyphes.step) | [![a USB bion](images/bion-usb-a.png)](models/koin-bloc-8.stl) |
| the bion of 64: frame and folding faces | one bion, six glyph faces | the koins: one corner block, 4 diagonals |

---

## Two rules

1. **Compose, never rebuild.** Before writing a block, look for it: in the registry of bions, then in existing Rust crates. Write new
   code only for a bion that does not exist anywhere.
2. **Rust is the reference.** Each bion has a Rust version. Versions in other languages (JavaScript in a page, for example) stay valid
   and usable; they follow the Rust one.

---

## A minimal bion

A bion describes itself in one line at the top of its file, so a deterministic tool (no model, no guessing) can find it and list it:

```rust
//! @bion fnv1a64 -- 64-bit FNV-1a hash of a byte string | api: fnv1a64(bytes:&[u8])->u64

#![no_std]

/// One function, no state, no I/O: the same input always gives the same output.
pub fn fnv1a64(bytes: &[u8]) -> u64 {
    let mut h: u64 = 0xcbf2_9ce4_8422_2325;
    for b in bytes {
        h ^= *b as u64;
        h = h.wrapping_mul(0x0000_0100_0000_01b3);
    }
    h
}
```

The same file builds as a native library, as a `wasm32-unknown-unknown` module, and without `std` for a microcontroller.

(The separator between the name and the role is written `--` in this repository; the registry tool of the core reads only U+2014 today.
See [`spec/BION-v0.md` § 3.1](spec/BION-v0.md#31-the-header-line-implemented).)

---

## Status

| part | status | where |
|---|---|---|
| The header line `@bion <name> <sep> <role> \| api: ...` | implemented in the core (not yet public) | [§ 3.1](spec/BION-v0.md#31-the-header-line-implemented) |
| The registry (`registry.json`) built from the header lines, deterministically | implemented in the core | [§ 3.2](spec/BION-v0.md#32-the-registry-entry-implemented) |
| Shared Rust bions used by every WebAssembly ploxion (JSON parsing, escaping, hashing, arithmetic) | implemented in the core's ploxion SDK | [§ 7](spec/BION-v0.md#7-languages-and-targets) |
| `bion.json`: the full manifest with typed inputs and outputs and their glyphs | (proposed) | [§ 3.3](spec/BION-v0.md#33-the-manifest-bionjson-proposed) |
| The `no_std` / microcontroller target as a rule | (proposed) | [§ 7](spec/BION-v0.md#7-languages-and-targets) |
| Parity tests between the Rust version and the other languages | (proposed) | [§ 7.3](spec/BION-v0.md#73-other-languages) |
| Mitosis and craft as named operations | decided as a principle, procedure (proposed) | [§ 5](spec/BION-v0.md#5-lifecycle) |

Nothing is frozen yet. Everything marked (proposed) is open for discussion; everything else already has to respect the backward
compatibility rules.

---

## Repository

```
bion/
├── README.md
├── LICENSE           MIT
├── spec/
│   ├── BION-v0.md    the bion specification: manifest, lifecycle, interface, glyphs, targets, compatibility
│   └── GLYPHS.md     each glyph of the bion: meaning, contacts, orientation, mating, reading a bion
├── models/           the glyph faces, the frame and the koin block (.stl), the assemblies (.step, .sc)
└── images/           renders of the faces and of the assembled bion
```

## Contributing

Open an issue tagged `[BION]`. Say which section it touches and **what an existing bion sees**: is the change additive (a new optional
field, a new glyph, a new target) or does it change what an existing bion means? Breaking changes are possible only before ratification.

## License

[MIT](LICENSE), because the goal is maximum spread: a bion written once should be usable by everyone, everywhere.

---

*Bion is the smallest layer of the [Xerboxion](https://github.com/J0bot/xerboxion) ecosystem: one function, the same at every scale.*
