# Bion v0 Specification (draft, 2026-12-07)

The bion is the smallest block of a xerboxion: one function. This document is for engineers who write, find, port or compose bions. It
states what is implemented today in the core (not yet public), and marks with **(proposed)** everything that is not decided or not
implemented yet. Rule of evolution: backward compatible, always.

## 0. Status words

| status | meaning |
|---|---|
| **implemented** | exists and runs in the core today; new work must follow it |
| **decided** | settled by the project; not yet ratified, but new work must follow it |
| **(proposed)** | an idea written down to be discussed; not a rule yet |
| **frozen** | ratified (v1.0 and up); only additive, backward compatible changes are allowed, forever |

Nothing in this document is frozen yet.

---

## 1. Definition

A **bion** is one function with:

- a **name**, unique in the registry;
- a **role**, one line that says what it does;
- an **api**, the signatures it exposes;
- **inputs** and **outputs**, each with a type, a unit when it has one, and the **glyph** of what passes (proposed: § 4);
- a **reference version in Rust**, and optionally versions in other languages (§ 7).

A bion is **pure** by default: no hidden state, no I/O, the same inputs give the same outputs. A bion that must touch the world (a clock,
a sensor, the network) says so in its manifest (`pure: false`, proposed) and receives that power from whoever composes it: it never takes
it by itself.

### 1.1 The grammar (decided)

Size makes the type. The same grammar repeats at every scale:

```
bion        one function, a pure block
 └ cubion   a wiring of bions: one object
   └ ploxion  an isolated service: its core and the bions it composes
     └ xer      an interface that composes ploxions
       └ xerboxion  the whole
```

- A **cubion** is bions wired together. In hardware ([J0bot/cubion](https://github.com/J0bot/cubion)) it is a cube of N × 16 mm; in
  software it is a composition of bions that behaves as one object. Seen from outside, a cubion announces itself as one block whose
  catalogue is the sum of its bions: zoomed out, it is a bion of the scale above.
- A **ploxion** is defined by its core and the bions it composes, **not by its user interface**
  ([J0bot/ploxion](https://github.com/J0bot/ploxion)).
- A **xer** is one more interface over the same ploxions; the data stays the same.

Everything must be **divisible** (mitosis: a block that does two things becomes two bions) and **fusable** (craft: two blocks that do
the same thing become one). See § 5.

### 1.2 Hardware bion and software bion

In [J0bot/cubion](https://github.com/J0bot/cubion) (`docs/specs/BION-STANDARD.md`), a bion is one component in its own cube, and each
face is a glyph that says what passes through it. A software bion uses the same glyphs for its inputs and outputs. The goal is that one
manifest (§ 3.3) describes a physical bion, a software bion, and a physical bion that runs a software bion, so that a catalogue sent over
CubionLink (docking step 4, CubionLink v1, proposed) and a software registry entry are the same thing (proposed).

---

## 2. Names

- **implemented:** a bion name is a token without spaces; the registry does not validate names further today. Names used in the core include plain
  names (`fnv1a64`), module paths for the Rust SDK (`sdk::math`), and `<ploxion>/<bion>` for a bion that belongs to one ploxion family.
- **(proposed):** names match `[a-z0-9_]+(::[a-z0-9_]+)*` or `<ploxion-id>/<name>`; a name, once published, never changes meaning (a new
  meaning takes a new name, § 9).

---

## 3. The manifest

A bion is described at three levels. The first two exist; the third is proposed.

### 3.1 The header line (implemented)

The first lines of the file that holds a bion carry one self-describing line:

```
@bion <name> <SEP> <role in one line> | api: <sig1>, <sig2>, ...
```

- It may sit in any comment syntax (`//!`, `//`, `/* */`, `#`); it must appear in the **first 40 lines** of the file.
- `<name>`: the bion name (no space, no `|`).
- `<SEP>`: in v0, the registry tool reads **U+2014 (EM DASH)** only. This document writes `--` in its examples; accepting `--` as an
  ASCII separator is **(proposed)** and must be added to the tool before a file uses it.
- `<role>`: one line, what it does and when to reuse it.
- `api:` (optional): a comma-separated list of signatures, written in the bion's own language.

The header is the source of truth. A deterministic tool (no language model) reads the headers and rebuilds the registry.

### 3.2 The registry entry (implemented)

The registry tool scans the source tree and writes `registry.json`. Each bion becomes one entry:

| field | type | meaning |
|---|---|---|
| `name` | string | the bion name |
| `kind` | string | where it lives: `sdk-bion` (Rust, in the ploxion SDK), `ploxion-bion` (shared by one family of ploxions), `client-bion` (in a page), `chrome-bion` (shared page chrome) |
| `glyph` | string | a sign for humans (free text today) |
| `file` | string | the path of its source file, relative to the source tree |
| `use` | string | how to import it (`use ...`, `<script src=...>`, `import ...`) |
| `role` | string | from the header line, or a seed file maintained by hand |
| `api` | string[] | from the header line, or the seed, or the exported symbols found in the file |
| `composes` | string[] | the bions and services it builds on (from the seed only, today) |
| `documented` | bool | true if a role came from a header or the seed |

The registry also lists the ploxion cores and the ploxions; see [J0bot/ploxion](https://github.com/J0bot/ploxion).

### 3.3 The manifest: `bion.json` (proposed)

The full manifest, next to the source or generated from it. It reuses the entry of the CubionLink v1 catalogue (name, direction, type and
unit, rate, glyph; proposed in [J0bot/cubion `docs/SPECS.md` § 6](https://github.com/J0bot/cubion/blob/main/docs/SPECS.md)), so that a
hardware bion and a software bion describe their inputs and outputs the same way.

| field | type | required | meaning |
|---|---|---|---|
| `bion` | integer | yes | version of this specification the manifest follows (`0`) |
| `name` | string | yes | § 2 |
| `version` | string | yes | semantic version of the bion |
| `role` | string | yes | one line, same as the header |
| `pure` | bool | no, default `true` | `false` if the bion touches the world (§ 1) |
| `inputs` | port[] | no | what it takes |
| `outputs` | port[] | no | what it gives |
| `api` | string[] | no | signatures, per language if needed |
| `impl` | impl[] | yes, at least the Rust one | where each language version lives |
| `targets` | string[] | no | `native`, `wasm32`, `no_std` (§ 7.2) |
| `composes` | string[] | no | the bions it is wired from (a cubion lists its bions here) |
| `replaces` | string[] | no | names of bions it absorbed in a craft (§ 5) |

A **port**:

| field | type | meaning |
|---|---|---|
| `name` | string | the port name |
| `dir` | `"in"` \| `"out"` \| `"both"` | direction |
| `type` | string | § 4.2 |
| `unit` | string | SI unit or `""` (`"rad/s"`, `"lx"`, `"V"`) |
| `rate` | string | expected rate for a stream (`"200Hz"`), `""` for a call |
| `glyph` | string | § 4.1 |

An **impl**:

| field | type | meaning |
|---|---|---|
| `lang` | string | `rust`, `js`, `c`, `python`, ... |
| `path` | string | relative path of the source |
| `reference` | bool | `true` for exactly one impl, the Rust one |

Unknown fields are ignored by readers (§ 9).

---

## 4. The interface

### 4.1 Glyphs

Each input and output carries the glyph of what passes, taken from the bion standard of
[J0bot/cubion](https://github.com/J0bot/cubion/blob/main/docs/specs/BION-STANDARD.md). The rule is the same as on a face: **same glyph
against same glyph**. An output can be wired to an input only if their glyphs match (the type and unit must match too).

Each glyph, its shape, its meaning, its contacts on a face, its rotations, how it mates, and how to read a bion from its glyphs:
[`GLYPHS.md`](GLYPHS.md), with a 3D model of every glyph face.

| glyph | what passes | typical software port | status in the bion standard |
|---|---|---|---|
| `portion` | data | a value, a message, a stream of samples | decided |
| `koin` | energy | a power budget, a voltage, a current | decided |
| `ploxion` | an app | a page, a view, a service handle | decided |
| `tsoin` | what happened | a log, a history, a recording to merge | decided |
| `trion` | movement | a motor or servo command | (proposed) |
| `ion` | identity | an owner, a key, a signature | (proposed) |
| `wormion` | what goes through | radio to the outside, a rotating joint; or keys and secrets ([`GLYPHS.md` § 9](GLYPHS.md#9-wormion-what-goes-through)) | (proposed) |

Using these glyphs in software ports is itself **(proposed)**. Most software bions only use `portion`.

Glyphs are written by name in manifests. The registry's `glyph` field (§ 3.2) is free text today; mapping it to these names is (proposed).

### 4.2 Types (proposed)

The type vocabulary follows the field types already used by ploxion cores (see [J0bot/ploxion](https://github.com/J0bot/ploxion)), so a
bion's ports and a ploxion's stored fields read the same way:

`bool`, `int` (i64), `uint` (u64), `float` (f64), `string` (UTF-8), `bytes`, `json`, `ts` (a timestamp), `enum:a|b|c`, `ref:<name>`,
`T[]` (a list), `T?` (optional). Fixed-width types for microcontrollers: `i8` to `i64`, `u8` to `u64`, `f32`.

### 4.3 Calling convention

- **Rust:** a plain function (`pub fn`). No trait to implement, no macro required.
- **Inside a WebAssembly ploxion:** the bion is linked into the module; it is not a module of its own. Bytes cross the module boundary
  only through the ploxion ABI ([J0bot/ploxion `spec/PLOXION-v0.md` § 5](https://github.com/J0bot/ploxion/blob/main/spec/PLOXION-v0.md)).
- **A bion as its own WebAssembly module:** (proposed); its ABI would reuse the ploxion memory ABI (`alloc` plus `(ptr, len)` pairs)
  rather than invent a second one.

---

## 5. Lifecycle

| step | what happens | status |
|---|---|---|
| **find** | the funnel: does it exist in the registry? in a Rust crate? does that crate build for `wasm32`? for `no_std`? (§ 6) | decided (as the method) |
| **write** | the Rust version first, pure, with tests | decided |
| **describe** | the header line (§ 3.1); later `bion.json` (§ 3.3) | implemented / (proposed) |
| **register** | the deterministic registry tool rebuilds `registry.json` | implemented |
| **compose** | other bions, cubions and ploxions import it instead of copying it | implemented (the core's ploxions share the SDK bions) |
| **mitosis** | a bion that does two things is split in two; the old name stays as a thin composition of the two | principle decided, procedure (proposed) |
| **craft** | two bions that do the same thing become one; the absorbed names stay as aliases (`replaces`) | principle decided, procedure (proposed) |
| **port** | another language version is added; it must give the same outputs as the Rust one (§ 7.3) | (proposed) |
| **retire** | a bion is never deleted from the registry; it is marked deprecated and points to its successor | (proposed) |

Mitosis and craft never break callers: a split keeps the old entry point, a merge keeps the old names (§ 9).

---

## 6. The funnel: before writing a bion

Before any new block, in this order (decided, as the project's method):

1. **Does it exist?** Search the registry. If a bion does the job, compose it.
2. **Is there a crate?** If a maintained Rust crate does it, the bion is a thin wrapper around that crate (or the crate itself is listed
   as the bion's implementation).
3. **Does it run in WebAssembly?** Check that it builds for `wasm32-unknown-unknown`.
4. **Does it run on a microcontroller?** Check that it builds without `std` (and with what allocator, flash and RAM).

Only a block that fails step 1 and step 2 is written from scratch.

---

## 7. Languages and targets

### 7.1 Rust is the reference (decided)

Every bion has a Rust version. Porting a ploxion to Rust means porting **all of its bions** to Rust, then packaging the ploxion as a
**plugion** (plug + ion: a ploxion in the form the core hot-plugs; see [J0bot/ploxion](https://github.com/J0bot/ploxion)). In
[J0bot/cubion](https://github.com/J0bot/cubion), the same word names the physical piece that joins two cube sizes: the same idea, one scale
down.

### 7.2 Targets

| target | what | status |
|---|---|---|
| `native` | an `rlib` linked into a host or a tool (Linux, macOS, Windows) | implemented |
| `wasm32` | linked into a `wasm32-unknown-unknown` ploxion module | implemented (the SDK bions are linked into every WebAssembly ploxion of the core) |
| `no_std` | builds with `#![no_std]` (with or without `alloc`) for a microcontroller (ESP32-C3, RP2040, SAMD21) | (proposed): the current SDK bions use `std` (`String`, `Vec`); moving the pure ones to `core` + `alloc` is (proposed) |

A bion declares only the targets it is tested on.

### 7.3 Other languages

Versions in other languages stay valid and usable: a JavaScript bion in a page, a Python bion in a script. Today many bions of the core
exist only in JavaScript (in pages); they are listed in the registry with the kinds `client-bion` and `ploxion-bion`.

(proposed) A **parity test** for each non-Rust version: a list of inputs and the outputs the Rust version gives; the other version must
give the same. A non-Rust version that fails parity is marked `reference: false, parity: false` and is not used where the Rust one is
available.

---

## 8. What must never break, what can evolve

Nothing is frozen yet. The candidates for the frozen part, at ratification:

- **Must never break (candidates):**
  - a published bion name keeps its meaning;
  - a bion's existing api keeps its signature and its outputs for the same inputs;
  - the header line format: `@bion`, the name, the separator, the role, `| api:`;
  - the glyph rule: same glyph against same glyph; the meaning of each decided glyph (portion, koin, ploxion, tsoin);
  - the Rust version is the reference.
- **Can evolve:**
  - new optional fields in `bion.json` and in `registry.json`;
  - new glyphs (with the bion standard of J0bot/cubion);
  - new types, new targets, new languages;
  - the registry tool itself (it must still read every existing header).

## 9. Backward compatibility rules

1. **Ignore what you do not know.** A reader of `registry.json` or `bion.json` ignores unknown fields and unknown `kind` values.
2. **Add, never change.** A new behaviour is a new bion or a new optional field; never a new meaning for an old name or field.
3. **Mitosis keeps the old entry.** When a bion is split, the old name remains, composed of the two new ones.
4. **Craft keeps the old names.** When bions are merged, every absorbed name remains as an alias (`replaces`).
5. **Never delete.** A retired bion stays in the registry, marked deprecated (proposed), with a pointer to its successor.
6. **Versions:** a bion follows semantic versioning; a change of outputs for the same inputs is a major version, and a major version is a
   new name until ratification rules say otherwise (proposed).

---

## 10. A complete example

A bion that turns an ambient light reading into a screen brightness. It is pure, it runs everywhere, and it has a JavaScript twin for a
page.

**`src/lib.rs`** (the reference version):

```rust
//! @bion lux_to_brightness -- map an ambient light level (lx) to a screen brightness 0..=255 | api: lux_to_brightness(lux:f32)->u8

#![no_std]

/// Below 1 lx the screen stays at its floor; above 10 000 lx it is at full brightness.
/// Between the two, brightness follows log10(lux), because the eye sees light on a log scale.
pub fn lux_to_brightness(lux: f32) -> u8 {
    const FLOOR: f32 = 8.0;
    if !(lux > 1.0) {
        return FLOOR as u8; // also catches NaN
    }
    let t = libm::log10f(lux) / 4.0; // 1 lx -> 0.0, 10 000 lx -> 1.0 (clamped above)
    let t = if t > 1.0 { 1.0 } else { t };
    (FLOOR + t * (255.0 - FLOOR)) as u8
}

#[cfg(test)]
mod tests {
    use super::*;
    #[test]
    fn parity_vectors() {
        assert_eq!(lux_to_brightness(0.0), 8);
        assert_eq!(lux_to_brightness(f32::NAN), 8);
        assert_eq!(lux_to_brightness(10.0), 69);
        assert_eq!(lux_to_brightness(100_000.0), 255);
        assert_eq!(lux_to_brightness(1e9), 255);
    }
}
```

**`Cargo.toml`**:

```toml
[package]
name = "bion-lux-to-brightness"
version = "1.0.0"
edition = "2021"
license = "MIT"

[dependencies]
libm = "0.2"
```

It builds as `native` (`cargo build`), `wasm32` (`cargo build --target wasm32-unknown-unknown`) and `no_std` (it is `#![no_std]`;
`libm` gives `log10f` without `std`).

**`bion.json`** (proposed format, § 3.3):

```json
{
  "bion": 0,
  "name": "lux_to_brightness",
  "version": "1.0.0",
  "role": "map an ambient light level (lx) to a screen brightness 0..=255",
  "pure": true,
  "inputs":  [{ "name": "lux",        "dir": "in",  "type": "f32", "unit": "lx", "rate": "", "glyph": "portion" }],
  "outputs": [{ "name": "brightness", "dir": "out", "type": "u8",  "unit": "",   "rate": "", "glyph": "portion" }],
  "api": ["lux_to_brightness(lux:f32)->u8"],
  "impl": [
    { "lang": "rust", "path": "src/lib.rs", "reference": true },
    { "lang": "js",   "path": "js/lux.js",  "reference": false }
  ],
  "targets": ["native", "wasm32", "no_std"],
  "composes": [],
  "replaces": []
}
```

**`js/lux.js`** (a version for a page; it must pass the same parity vectors):

```js
/* @bion lux_to_brightness -- map an ambient light level (lx) to a screen brightness 0..=255 | api: luxToBrightness(lux)->int */
export function luxToBrightness(lux) {
  const FLOOR = 8;
  if (!(lux > 1)) return FLOOR;
  const t = Math.min(Math.log10(lux) / 4, 1);
  return Math.floor(FLOOR + t * (255 - FLOOR));
}
```

**Composed into a cubion:** a light sensor bion (its output: `lux`, `f32`, `lx`, `10Hz`, `portion`) wired to this bion, wired to a
screen bion (its input: `brightness`, `u8`, `portion`). Same glyph against same glyph, same type, same unit: the wiring is valid. From
outside, the three announce themselves as one cubion with no input and one screen.

**The registry entry** for this bion, in the shape of § 3.2. (The registry tool scans the core's source tree today; scanning a standalone bion crate like this one is (proposed).)

```json
{
  "name": "lux_to_brightness",
  "kind": "sdk-bion",
  "glyph": "",
  "file": "src/lib.rs",
  "use": "use bion_lux_to_brightness::*",
  "role": "map an ambient light level (lx) to a screen brightness 0..=255",
  "api": ["lux_to_brightness(lux:f32)->u8"],
  "composes": [],
  "documented": true
}
```

---

## 11. Open questions

1. **The separator:** keep U+2014 only, or accept `--` (ASCII, easier to type)? (Proposed: accept both, write `--`.)
2. **One manifest for hardware and software:** can the CubionLink v1 catalogue entry and `bion.json` be the same record?
3. **A bion as its own WebAssembly module:** useful for hot-swapping one function, or always linked into its ploxion?
4. **Impure bions:** how a bion receives a power (a clock, a sensor) from whoever composes it, without a capability system of its own.
5. **`no_std` by default:** should every pure bion be required to build without `std`?
