# pnpx Exchange Format Specification

> Version 1.3 · Normative · "Must / should / may" follow RFC 2119

## 1. About this document

`pnpx` is the **puzzle storage and exchange format** used by the pnpx (Pen & Paper Xtreme) board platform. This document defines the container byte layout, element encoding, segment semantics, translation conventions and the line-oriented text form, for third-party readers and writers.

**Two forms, one body of information**:

| Form | Carrier | Purpose |
| --- | --- | --- |
| Binary | `.pnpx` (magic `PNPX1`) | The authoritative form. Storage, sharing, puzzle libraries and editors all use it. |
| Line-oriented text | `.pnpx.txt` | The exchange form. For third-party tools, version control, human reading and debugging. |

The two **must be mutually reversible**: `binary → text → binary` is byte-identical, and `text → model → text` is line-identical (both sides normalized to canonical form before comparing).

**Normative terms**: "must / must not" are hard requirements; "should" may be violated with a stated reason, but only when the consequences are understood; "may" is implementation-defined. These three levels follow RFC 2119 MUST / SHOULD / MAY.

Current container version: **1.3** (major 1, minor 3). Segment ids `0x01` through `0x16` are assigned; `0x7F` is reserved for third-party extensions.

## 2. Container layout

```
┌─────────────┬──────────────────────────────────────────────────────────┐
│ magic       │ 5-byte ASCII "PNPX1" (last char = major version) │
│ version     │ u8 major, u8 minor                                       │
│ flags       │ u8 (see the table below)                                 │
│ width       │ uLEB128: world width in cells                            │
│ height      │ uLEB128: world height in cells                           │
│ segCount    │ uLEB128: number of segment-table entries                  │
│ segTable    │ × N: segId u8, flags u8, offset uLEB128, length uLEB128    │
│ stringPool  │ uLEB128 count + per entry "uLEB128 byte length + UTF-8"   │
│ segments    │ in segTable order, each segment self-describing          │
│ trailer     │ optional: whole-file CRC32 / signature                   │
└─────────────┴──────────────────────────────────────────────────────────┘
```

**Container `flags`** (u8):

| Bit | Value | Meaning |
| --- | --- | --- |
| 0 | 0x01 | Whole file gzipped (Bit 0 of the container `flags` means the whole file is gzipped. **The current implementation never produces compressed files**, but a reader must decompress or fail when it sees this bit — never continue as if uncompressed.) |
| 1 | 0x02 | Text-form marker (always 0 in a binary container) |
| 2 | 0x04 | The file ends with a whole-file CRC32 |
| 3 | 0x08 | Reserved. A reader seeing this bit set must refuse the file (signatures live in `AUTH`) |

**Segment table**: four fields per entry. `offset` is **relative to the start of the segment data area** (the first byte of the `segments` region), not an absolute file offset — the table comes before the data and the string pool sits in between, so absolute offsets would need iteration while relative ones can be computed in one pass. Absolute offset = start of segment data area + `offset`.

**Segment flags**: bit 0 (0x01) means the elements of that segment use the per-segment schema layout (§4). A zero bit means the legacy format-1.0 layout. **Segments with either layout may coexist in one file** — the reader looks only at this bit, never at the container minor version.

**String pool**: one global table; segments only carry indices. Index 0 is always the empty string. Repeated strings (colors, fonts, rules text) are stored once.

**Three hard constraints**:

1. **Determinism**: the same input must produce a **byte-identical** file. Element order follows input order; implementations must not sort or reorder.
2. **Table first**: a parser jumps only to the segments it needs and skips unknown ones — that is the extension mechanism.
3. **Self-describing segments**: every element is `typeId + field dictionary`, so a segment can hold element types added later.

## 3. Encoding primitives

| Facility | Rule |
| --- | --- |
| uLEB128 | Unsigned varint: the low 7 bits of each byte are data and the high bit means "more to come". Small values take one byte; 0 is `00`. |
| zigzag | Signed values fold into unsigned before uLEB128: `n ≥ 0 → 2n`, `n < 0 → -2n - 1`. Negative values therefore never blow up in size. |
| SLEB128 | Signed varint: same shape as uLEB128, with the sign in the bit below the continuation bit. Used only by a few legacy fields; use zigzag for new ones. |

**String-pool order**: values are appended in order of first appearance and the writer deduplicates. A reader must not assume the order carries meaning.

**Bit fields**: booleans and small enums pack into one byte. The meaning of each bit is defined by the enclosing segment.

A CRC32 may trail a segment to validate its bytes, and the whole file may end with a CRC32. Both are optional; a mismatch must fail.

## 4. Element encoding: type id + field dictionary

Every element is a type id plus fields. **Two layouts** exist, distinguished explicitly by bit 0 of that segment's `flags` — without that bit you cannot know which layout to read.

### Legacy layout (segment flags bit 0 = 0)

```
[typeId uLEB][flags u8][字段数 uLEB][字段: keyId uLEB + 长度 uLEB + 值字节 …]
```

### Per-segment schema layout (segment flags bit 0 = 1)

The key table is written **once in the segment header**, and each element only records which slots have values:

```
段头： [count uLEB][slotCount uLEB][slotKeyId uLEB × slotCount]
元素： [typeId uLEB][flags u8][presence 位图 ⌈slotCount/8⌉ 字节]
       × 每个 presence=1 的槽（按槽升序）: [长度 uLEB + 值字节]
```

- `slotKeyId` is the keyId from the **global field table**: the field ids used by this segment are sorted ascending and numbered `0..slotCount-1`; elements then carry only those slot numbers (the bitmap). There is deliberately no per-segment key table — copying keyIds into every segment would cost 40~80 extra bytes.
- Slot `i` of the presence bitmap lives in byte `(i >> 3)`, bit `(i & 7)` (LSB first). A zero bit means the field is absent. **Empty strings and empty lists are not in that category**: they really do have the key and still occupy their slot.
- Values still carry a `uLEB` length: that is what lets a reader skip an **unknown field id** (skip by length, preserve verbatim). Values are self-describing, but skipping unknown types depends on the length prefix; dropping it would break "adding a field must not require changing old parsers".
- Unknown element type id: skip the whole element. Unknown field id: skip and preserve. Both layouts follow this rule.

### Value types

| Type | Meaning |
| --- | --- |
| uint | Unsigned varint (uLEB128) |
| int | Signed varint (zigzag followed by uLEB128) |
| bool | One byte, 0 / 1 |
| u8 | Single unsigned byte |
| coord | Fixed-point coordinates in 1/64 cell (reserved, not used) |
| str | String-pool index |
| strs | Array of string-pool indices |
| float | Shortest decimal round-trip of a double, stored in the string pool |
| ints | Array of unsigned integers |
| intRows | Row-wise array of unsigned integers (each row self-describing) |
| cells | Array of cell coordinates: `zigzag(r)` then `zigzag(c)` per cell, **not** `r * width + c` |
| cellsList | Multiple cell runs, each with its own length prefix |
| points | Array of points, two `float` values per point (cell-center coordinates, `[row, col]`) |
| blob | Opaque byte string (length-prefixed) |

**Two "same key, two states" cases** (numeric vs string) each occupy two field ids; which one applies is decided by **whether the field is present**, not by an extra flag bit:

| Meaning | Numeric form | String form |
| --- | --- | --- |
| Cage sum | `valueNum` (float) | `valueText` (str) |
| Line thickness | `thickness` (float) | `thicknessText` (str) |
| Overlay text | `textNum` (float) | `text` (str) |
| Overlay rounding | `roundedNum` (float) | `rounded` (bool) |

### Global field table

`keyId` refers to one table shared across segments. **Published keyIds are only ever added, never changed**; new fields append.

| keyId | Field | Type |
| --- | --- | --- |
| 1 | `id` | str |
| 2 | `title` | str |
| 3 | `author` | str |
| 4 | `rules` | str |
| 5 | `source` | str |
| 6 | `correctMsg` | str |
| 7 | `lang` | str |
| 8 | `settings` | blob |
| 9 | `left` | uint |
| 10 | `top` | uint |
| 11 | `width` | float |
| 12 | `height` | float |
| 13 | `cellsRange` | str |
| 14 | `link` | str |
| 15 | `boxShape` | ints |
| 16 | `regions` | cellsList |
| 17 | `cell` | uint |
| 18 | `value` | uint |
| 19 | `valueNum` | float |
| 20 | `valueText` | str |
| 21 | `text` | str |
| 22 | `textNum` | float |
| 23 | `markMask` | uint |
| 24 | `palette` | strs |
| 25 | `colorPalette` | strs |
| 26 | `colorRows` | intRows |
| 27 | `cells` | cells |
| 28 | `unique` | bool |
| 29 | `hidden` | bool |
| 30 | `type` | str |
| 31 | `style` | str |
| 32 | `color` | str |
| 33 | `textColor` | str |
| 34 | `kind` | str |
| 35 | `wayPoints` | points |
| 36 | `thickness` | float |
| 37 | `thicknessText` | str |
| 38 | `d` | str |
| 39 | `fill` | str |
| 40 | `strokeWidth` | float |
| 41 | `transform` | str |
| 42 | `mask` | str |
| 43 | `name` | str |
| 44 | `headLength` | float |
| 45 | `headStyle` | str |
| 46 | `headAngle` | float |
| 47 | `headIndent` | float |
| 48 | `target` | str |
| 49 | `rule` | str |
| 50 | `at` | points |
| 51 | `center` | points |
| 52 | `size` | float |
| 53 | `stroke` | str |
| 54 | `stroke-width` | float |
| 55 | `stroke-linejoin` | str |
| 56 | `fontSize` | float |
| 57 | `angle` | float |
| 58 | `rounded` | bool |
| 59 | `roundedNum` | float |
| 60 | `backgroundColor` | str |
| 61 | `borderColor` | str |
| 62 | `borderSize` | float |
| 63 | `role` | str |
| 64 | `class` | str |
| 65 | `trigger` | cells |
| 66 | `effect` | cells |
| 67 | `effectType` | str |
| 68 | `extra` | blob |
| 69 | `key` | str |
| 70 | `label` | str |
| 71 | `mode` | str |
| 72 | `unlock` | blob |
| 73 | `cols` | uint |
| 74 | `rows` | uint |
| 75 | `cmarkMask` | uint |
| 76 | `colorMask` | uint |
| 77 | `candColors` | ints |
| 78 | `marks` | intRows |
| 79 | `pen` | intRows |
| 80 | `version` | uint |
| 81 | `openRef` | str |
| 82 | `license` | str |
| 83 | `cut` | str |
| 84 | `view` | str |
| 85 | `alg` | str |
| 86 | `keyId` | str |
| 87 | `pub` | str |
| 88 | `sig` | str |
| 89 | `signedAt` | uint |
| 90 | `translators` | str |
| 91 | `src` | str |
| 92 | `assetName` | str |
| 93 | `assetSeg` | uint |
| 94 | `assetElem` | uint |
| 95 | `assetRef` | uint |
| 96 | `assetAt` | points |
| 97 | `assetCell` | cellsList |
| 98 | `assetMode` | u8 |
| 99 | `relPoints` | points |
| 100 | `relCells` | cellsList |
| 101 | `globals` | strs |
| 102 | `replayVersion` | uint |
| 103 | `replayCount` | uint |
| 104 | `replayDrop` | uint |
| 105 | `replayLog` | blob |
| 106 | `replayGroups` | ints |
| 107 | `replayTimes` | ints |
| 108 | `replayOrigin` | str |
| 109 | `ver` | str |
| 110 | `digest` | str |
| 111 | `puzzleId` | str |
| 112 | `srcUrl` | str |
| 113 | `refId` | strs |
| 114 | `refText` | strs |

### Fidelity rules

1. Write only keys the input really has (never invent defaults); read back exactly the same thing.
2. `null` is a value of its own (a line's `target` is `null`, not a missing key).
3. Unrecognized keys on an object go into `extra` (a `blob` holding UTF-8 JSON): preserved exactly, and no new field id is spent.

## 5. Segment reference

Segment ids, element type ids and field ids are all **published interfaces**. The 22 segments below are every id assigned so far; `0x7F` is the third-party extension.

"Optional" means the whole segment may be absent. A reader must then apply that segment's default semantics (for example, a 9×9 board may omit `GRIDS` and the reader supplies one 9×9 grid).

| id | Segment | Element types | What it carries | Optional |
| --- | --- | --- | --- | --- |
| 0x01 | `META` | 1 = Metadata | Puzzle id, title, author, rules text, source, language, republish statement, puzzle-supplied display settings, translator credits and translation-pack versions. | Yes |
| 0x02 | `GRIDS` | 1 = Subgrid | Rectangle, title, rules, box shape and regions of each board inside the world grid. A plain 9×9 board may omit it (the reader supplies a single 9×9 grid). | Yes |
| 0x03 | `GIVENS` | 1 = Given | Digits given by the puzzle, stored sparsely (cell + value). | Yes |
| 0x04 | `SOLUTION` | 1 = Full string, 2 = Sparse entry | The full solution string, or sparse cell/value pairs. | Yes |
| 0x05 | `MARKS` | 1 = Corner mark, 2 = Center mark | Puzzle-supplied candidates (corner / center marks), one element each. | Yes |
| 0x06 | `CELLCOLORS` | 1 = Palette | Palette plus a per-cell list of color indices, and a segment-level palette. | Yes |
| 0x07 | `REGIONS` | 1 = Region | A region as a set of cells, one element each. | Yes |
| 0x08 | `CAGES` | 1 = Cage | Cell set, sum (numeric or text), style, hidden flag and text. | Yes |
| 0x09 | `LINES` | 1 = Line | Polylines, arrows and thermometers: cell path, floating-point waypoints, style, geometry description and target layer. | Yes |
| 0x0A | `SYMBOLS` | 1 = Symbol | Black/white dots, Roman numerals and single-glyph marks drawn between cells. | Yes |
| 0x0B | `OVERLAYS` | 1 = Overlay | Boxes drawn above the board: background, border, text, font, rotation and stroke. | Yes |
| 0x0C | `UNDERLAYS` | 1 = Underlay | Blocks drawn below the puzzle, sharing overlay fields plus class and mask. | Yes |
| 0x0D | `FOG` | 1 = Lamp, 2 = Trigger chain | Fog lamps (element type 1) and trigger chains (element type 2). | Yes |
| 0x0E | `LINKS` | 1 = Link | Cell → jump target (external URL, puzzle id, or another cell in the same file). | Yes |
| 0x0F | `TEXT` | 1 = Entry, 2 = Reuse definition | Message key → language → text, one element per (key, lang) pair. | Yes |
| 0x10 | `UNSUPPORTED` | 1 = Unrecognized entry | Raw keys and hints the reader does not understand but must preserve, one element each. | Yes |
| 0x11 | `SAVE` | 1 = Header, 2 = Cell record, 3 = Marks, 4 = Strokes | User content for a whole board (per-cell records, marks, strokes) with absolute coordinates, a source fingerprint and an optional puzzle reference. | Depends on file type |
| 0x12 | `CLIP` | 1 = Box, 2 = Cell record, 3 = Marks, 4 = Strokes | A block of multi-cell content with coordinates relative to the box top-left, valid wherever it is pasted. | Depends on file type |
| 0x13 | `AUTH` | 1 = Signature info | Signature over puzzle integrity: algorithm, public key, key fingerprint, signature and signing time. Unsigned puzzles omit this segment. | Depends on file type |
| 0x14 | `ASSET` | 1 = Reusable string, 2 = Shape template | Reusable strings and shape templates; elements elsewhere only record which template and where. | Yes |
| 0x15 | `LAYERS` | 1 = Layer mapping | Which render-pipeline layer each element family belongs to. Derived information, not part of the puzzle model. | Yes |
| 0x16 | `REPLAY` | 1 = Header, 2 = Action stream, 3 = Action groups, 4 = Step timestamps | Action stream, action groups, per-step timestamps and an origin. Only `.pnpx-replay` files carry this segment. | Depends on file type |
| 0x7F | `EXT` | (custom) | Self-describing payload in a private namespace. Readers do not interpret it; skip it or preserve it verbatim. | Depends on file type |

**Element type ids are numbered per segment**: the same `1` means different things in `META` and in `GRIDS`.

## 6. Segment details: user content and derived data

The segments below need their field semantics spelled out; for the rest, see the global field table above.

### `CLIP` (0x12) clipboard fragment

The container for "copy a block of cells": **it carries only this segment** and no `META`. The container's `width` / `height` are the **box columns / rows**, not the world-grid size. All coordinates are **relative to the box top-left** (`dr * cols + dc`), so the fragment works wherever it is pasted.

| Element type | Name | Fields | Meaning |
| --- | --- | --- | --- |
| 1 | `CLIP_BOX` | `cols` `rows` | Box columns / rows; **must come first** |
| 2 | `CLIP_CELL` | `cell` `value` `markMask` `cmarkMask` `colorMask` `candColors` | One per cell; `cell` = relative cell index; `markMask` / `cmarkMask` = corner / center mark bitmasks; `colorMask` = cell background bitmask; `candColors` = two u32 words for candidate coloring |
| 3 | `CLIP_MARKS` | `marks` (`intRows`) | Drawing marks, one row `[a, b, arg]`; `a` / `b` are numbered on the **fragment's own lattice** (`2 * cols + 1`) |
| 4 | `CLIP_PEN` | `pen` (`intRows`) | Strokes, one row `[from, to, color]`; both ends are relative cell indices |

Mask bit convention: digit `d` occupies bit `1 << d` (bit 0 unused), and the out-of-range symbol occupies the top bit (bit 31). Fields carrying them are written as **unsigned**; otherwise bit 31 flips negative under signed arithmetic and truncates to 0. All-zero fields are not written.

### `SAVE` (0x11) progress snapshot

The container for "export this game's progress as text and paste it back": **it carries only this segment**, no `META`, and the container width / height equal the board size.

| Element type | Name | Fields | Meaning |
| --- | --- | --- | --- |
| 1 | `SAVE_HEAD` | `version` `key` `puzzleId?` `srcUrl?` `openRef?` `cut?` `view?` | `version` = snapshot semantics version (required); `key` = source fingerprint; `puzzleId` = canonical puzzle id; `srcUrl` = puzzle page; `openRef` = puzzle reference (how to reopen it); `cut` = categories dropped in order when the link got too long; `view` = which part is shown |
| 2 | `SAVE_CELL` | Same fields as `CLIP_CELL` | `cell` = **absolute cell index**; the rest as above |
| 3 | `SAVE_MARKS` | `marks` (`intRows`) | As above, with `a` / `b` numbered on the **board lattice** (`2 * width + 1`) |
| 4 | `SAVE_PEN` | `pen` (`intRows`) | As above, with both ends as absolute cell indices |

Four rules:

1. **Per-cell records are sparse**: cells with no value, marks, background or candidate coloring are omitted (import means "this cell looks like this"; unmentioned cells stay untouched).
2. **Marks and strokes replace the whole set**: import first erases what the new table does not contain — otherwise "import my progress" becomes "merge two progresses".
3. **Check two things before importing**: the source fingerprint (both present and different ⇒ refuse) and the container width / height (mismatch ⇒ refuse, because cell indices are absolute). A snapshot newer than the reader also refuses.
4. **Open the puzzle first when it does not match**: if the string carries `puzzleId` / `srcUrl` and no puzzle is open or the fingerprint differs, open by puzzle id and fall back to the URL. Re-check the fingerprint afterwards; landing on another puzzle is refused the same way.

**Puzzle reference** (`openRef`) is the verbatim string describing "how this game got here": a site puzzle id, a link, the pasted payload itself, or a hand-pasted board string. Opening hands it verbatim to the "pasting text opens a puzzle" path. Only sharing writes it; a plain progress string leaves it empty.

### `AUTH` (0x13) author signature

One element per segment, carrying "is this still the author's puzzle".

| Element type | Name | Fields | Meaning |
| --- | --- | --- | --- |
| 1 | `AUTH_INFO` | `alg` `keyId` `pub` `sig` `signedAt` | `alg` = algorithm (only `ECDSA-P256-SHA256` today); `keyId` = public-key fingerprint (first 8 bytes of SHA-256, hex); `pub` = public key (65-byte uncompressed P-256 point, base64url); `sig` = signature (`r‖s`, 64 bytes, base64url); `signedAt` = seconds since the epoch |

**What the signature covers**: the bytes produced by normalizing the puzzle the way a writer would and **excluding the `AUTH` segment itself**. Three consequences:

- Changing representation does not matter: the binary container and the text form hash to the **same bytes**;
- Signing or not does not matter: the `AUTH` segment never participates;
- Any change to any other segment or field changes the covered bytes.

**Four verdicts**: `ok` (valid), `unsigned` (no signature — do not block), `bad` (fingerprint mismatch or verification failure — refuse to load), and `unsupported` (unknown algorithm — **never** treat as tampered).

The public key travels with the puzzle (`pub` lives here) ⇒ this segment answers "was the puzzle modified", **not** "is this really the author" — swap in another key with a matching self-consistent signature and it still passes.

### `ASSET` (0x14) reference-based reuse

One shape or one string is written once per file: the template or string goes into `ASSET`, and every other place only references it.

| Element type | Name | Fields | Meaning |
| --- | --- | --- | --- |
| 1 | `ASSET_TEXT` | `assetName` `text` | A reusable string; the referencing side writes `{name}` into the **string pool** (see "String references") |
| 2 | `ASSET_SHAPE` | `assetName` `assetSeg` `assetElem` + the target element's own non-geometric fields + `relPoints` / `relCells` | A shape template; geometry is stored **relative to the anchor** |

Four extra fields on the referencing side (elements inside the entity segments):

| Field | Type | Meaning |
| --- | --- | --- |
| `assetRef` | uint | Index of the shape template inside `ASSET` (0-based, counting only `ASSET_SHAPE`) |
| `assetAt` | points | Anchor for point-based geometry (line waypoints / overlay center / symbol position) |
| `assetCell` | cellsList | Anchor for cell-based geometry (one cell per run) |
| `assetMode` | u8 | Which of the eight D4 transforms was applied to the template (0..7, omitted = 0) |

**Segments that can be merged**: `LINES` / `CAGES` / `SYMBOLS` / `OVERLAYS` / `UNDERLAYS` and `FOG` trigger chains. The grouping key is the skeleton (every field except the geometry) plus the D4 canonical form of the geometry.

**Four gates** on the writer; failing any one sends that group back to the expanded form: ① inverse-transform plus anchor must reproduce the original bit-for-bit (`Object.is`); ② it must actually save space (encode both ways; under 8 bytes saved, keep the expanded form); ③ an imprecise group only invalidates itself; ④ geometry is limited to the eight D4 orthogonal transforms plus exact translation — no scaling, no non-90° rotation.

**Reader degradation**: if the whole `ASSET` segment is missing (an old parser, or someone deleted it), referencing elements decode as ordinary elements with no geometry — no throw, no broken model. But an out-of-range `assetRef`, an `assetSeg` / `assetElem` that does not match the enclosing segment, or a template missing `assetSeg` **must all fail** (the file is broken).

### `LAYERS` (0x15) render layers

This segment answers "which render-pipeline layer each element family belongs to". Layer membership depends on the family, so it is not stored per element but as its own segment with one mapping per element.

| Field | Type | Meaning |
| --- | --- | --- |
| `src` | uint | Element source (the ids below, **not** pnpx element type ids) |
| `key` | str | Full layer key (`group-id.sub-layer-id`, for example `under-grid.marks`) |

| `src` | Source | Default layer |
| --- | --- | --- |
| 1 | `lines[]` with `target=underlay` | `under-grid.bg-grids` |
| 2 | `lines[]` with `target=overlay` | `over-grid.items` |
| 3 | `lines[]`, anything else | `under-grid.marks` |
| 4 | `lines[]` with `target=cell-grids` | `grid.frame` |
| 9 | `grids[]` | `under-grid.gen-board` |
| 10 | `givens[]` | `over-grid.givens` |
| 11 | `cages[]` | `under-grid.cages` |
| 12 | `marks[]` | `user.notes` |
| 13 | `fog.lamps` | `fog.static` |

**Compatibility**: files with a minor version below 3 have no such segment ⇒ readers use the defaults in the right column and behave exactly as before the upgrade. Writers **always** write it in full.

### `REPLAY` (0x16) replay

This segment answers "how did this game get here". A replay file is the full puzzle segments + `SAVE` (where the game is now) + this segment (how it got there). Carrying the puzzle along lets a replay run offline — an action stream alone would still require the recipient to have the puzzle.

| Element | Type | Fields | Meaning |
| --- | --- | --- | --- |
| 1 | `REPLAY_HEAD` | `replayVersion` (required) `replayCount` `replayDrop?` `replayOrigin?` | The segment's own semantics version, action count, steps dropped before the origin, and the origin snapshot |
| 2 | `REPLAY_LOG` | `replayLog` (`blob`) | Raw action stream: three varints per step (kind / cell / arg) |
| 3 | `REPLAY_GROUPS` | `replayGroups` (`ints`) | Steps per group; omitting the whole element means one group per step |
| 4 | `REPLAY_TIMES` | `replayTimes` (`ints`) | Interval from the previous step in milliseconds (**always +1 when written**). `0` = this step has no timestamp; omitting the element means the game has no timestamps |

**The container minor version does not move**: segment id `0x16` is not in an old reader's table, so it is **skipped** by the segment-table rules ⇒ a replay file is still a valid ordinary pnpx file, and an old version opens it as "this puzzle plus the current game", merely without the replay.

Action groups and timestamps are separate elements: both are per-step parallel metadata but **may be absent entirely**, and splitting them makes it obvious which one is missing.

## 7. Translations (`TEXT`)

The `TEXT` segment (0x0F) holds the translation table, one element per `(key, lang)` pair.

| Field | Type | Meaning |
| --- | --- | --- |
| `key` | str | Message key |
| `lang` | str | Language tag (short, e.g. `zh` / `en` / `und`) |
| `text` | str | Text in that language (must be a string) |
| `src` | str | Optional: **source fingerprint** this translation was made from (8 lowercase hex digits, CRC-32) |

An element with only `key` and no `lang` means "no text for this key yet" — it keeps an empty table round-trippable instead of turning into "no such key".

**Key presence follows the segment**: segment present ⇒ the table exists (even an empty table writes an empty segment); segment absent ⇒ the key is absent too (inventing an empty one would break field-for-field equality).

### Conventional key names

The key namespace is defined by the importer, but the fixed text fields on the model need one shared set of keys:

| Key | Corresponds to | Notes |
| --- | --- | --- |
| `meta.title` | `meta.title` | Puzzle title |
| `meta.author` | `meta.author` | Author |
| `meta.rules` | `meta.rules` | Whole-board rules text |
| `meta.correctMsg` | `meta.correctMsg` | Completion message |
| `grid.<i>.title` / `grid.<i>.rules` | Title / rules of subgrid `i` | `<i>` is an array index starting at 0 |
| `overlay.<i>.text` / `underlay.<i>.text` | Text drawn on the board | `<i>` is an array index; **never reorder on read** |
| `link.<i>.label` | Link hover text | Kept verbatim alongside `label` on the `LINKS` element |

**Positional keys drift** (delete one element and everything after it shifts) ⇒ the `src` fingerprint rescues them.

### Source fingerprint `src`

`src` records **which source sentence this translation was made from** (8 lowercase hex digits, CRC-32). Two uses:

1. **Translations survive index drift**: the source is unchanged ⇒ the fingerprint is unchanged ⇒ lookup by fingerprint finds the right entry.
2. **Translators translate once**: a sentence repeated dozens of times on the board is stored once; other positions look it up by fingerprint.

Lookup order: **positional key first, then fingerprint** — the positional key is exact, the fingerprint is the fallback. Never reverse it: doing so would make "give this one spot its own wording" impossible to express. If a positional key exists but the fingerprint does not match ⇒ that translation belongs to another element and **must not be used**; keep the source text.

### Language tags and fallback

Negotiation follows BCP 47 prefix order and **only widens, never narrows**: asking for `zh-CN` ⇒ try `zh-CN`, then `zh`. The reverse never feeds `zh` into an exact `zh-CN` key. Normalization: lowercase, `_` as `-`. `und` means the source language is unknown.

| Tier | Order | Used for |
| --- | --- | --- |
| General fields | requested (negotiated) → source language (negotiated) → `und` → **original text** → any entry in the table | Title / author / rules / link text |
| Board text | requested (negotiated) → source language (negotiated) → **original text** (never "any entry") | Text on overlays / underlays |

"Original text" comes before "any entry in the table": the table stores **only translations, never the source**, so asking for the source language necessarily misses — the right answer then is the puzzle's own text, not "whichever entry". Board text is stricter: the wrong language on the board looks more broken than untranslated text.

## 8. Text form (`.pnpx.txt`)

**Line-oriented structure with indentation**: you can see at a glance which subgrid a cage belongs to, but **indentation carries no semantics** and leading whitespace is discarded when parsing.

The text describes only the container and element layer (segment / element / field), **not puzzle semantics**: segments are "id + name", elements are "type id + name", fields are "name = value". Names are decoration for humans and parsing goes by number, so new segments, elements and fields round-trip without touching the parser.

```
PNPX1.1 flags=0x04
size width=50 height=50
strings count=3
  [0] ""
  [1] "killer"
  [2] "9x9 sudoku"
seg id=1 name=META flags=0x01 len=26
  elem type=1 name=META flags=0
    id="6u61fsw0di"
    title="SudokuVania: Digits of Despair"
    lang="und"
seg id=8 name=CAGES flags=0x01 len=28
  elem type=1 name=CAGE flags=0
    cells=[[0,0],[0,1]]
    value=45
    style="killer"
```

**Grammar** (what you write is the canonical form):

- Line 1 is `PNPX<major>.<minor> flags=0xNN`; line 2 is `size width=<w> height=<h>`; line 3 is `strings count=<n>`, followed by `n` lines of `  [index] "<value>"` (values are JSON strings; indices run contiguously from 0 — pool entry 0 is always empty).
- Each segment then gets a block: `seg id=<id> name=<name> flags=0xNN len=<bytes>`; one element per line as `  elem type=<type> [name=<name>] flags=<n>`; one field per line as `    <field>=<value>`.
- **Indentation is 2 spaces per level and purely decorative**: spaces only, never tabs; parsing drops leading and trailing whitespace and derives nesting from the segment / element / field **context**. Blank lines and `#` comments are ignored.
- Field values: `uint` / `int` / `u8` / `coord` / `float` are decimal numbers (floats write the pool text verbatim, never recomputed); `bool` is `true` / `false`; `str` is a JSON string; `strs` / `ints` / `cells` / `cellsList` / `intRows` / `points` are JSON arrays; `blob` is `hex:...`.
- **Unknown field ids** are written verbatim as `    raw keyId=<id> hex=<bytes>`; not a single byte is lost.

**Byte ranges for debugging**: the same text may carry `_off` annotations giving absolute byte ranges on segment and element lines. They are optional and carry no semantics:

```
seg id=8 name=CAGES flags=0x01 len=28 _off=0x0272..0x028e
  elem type=1 name=CAGE flags=0 _off=0x0279..0x028e
```

**Round-trip contract**: `binary → text → binary` and `binary → model → binary` must both be byte-identical; `text → model → text` must be line-identical (apart from `_off` annotations) — meaning the **canonical output**: blank lines, indentation and comment differences in the input do not count.

### Compact form (`TEXT` and `ASSET` segments)

Translation lines are not one-field-per-line but **one translation per line** (language packs are hand-edited; smearing one entry over four lines reads badly):

```
  t <lang> [<fingerprint>] [<key>] [$id="<text>" …] ["<text>"]
```

| Part | Form | Notes |
| --- | --- | --- |
| Language | `<>` / `<zh>` | **Required** (wrapped in angle brackets). `<>` = source language; never write `und` |
| Fingerprint | `15ceb855` | 8 hex digits, the `src` slot; may be omitted |
| Key | `[meta.title]` | Square brackets, not JSON quotes; old files using `"meta.title"` are still accepted |
| Definition | `$s1="text"` | Also defines a reusable string for this entry; several may follow in a row |
| Text | `"…{$s1}…"` | Omitted ⇒ this entry is exactly `{$s1}` |

Hard rules: **a single-language pack omits `<lang>`** (`META.lang` already states the language; without `<lang>` the reader falls back to `META.lang`, not to `und`); **definitions sit on the line of their first use** (no definition-only lines); **definitions are per language** (the same `$s1` in `zh` and `ja` are two different texts). The same applies to `ASSET` string reuse: `a "$s1" "<text>"`.

## 9. `{name}` references inside strings

Strings in the pool **may** contain `{name}` to reference an `ASSET_TEXT`; `{{` / `}}` are literal braces.

- **Only effective from minor version 2**: 1.0 / 1.1 files expand nothing and unescape nothing.
- **Expansion happens at value access**, not at container decode: the container must hand over the pool verbatim, or "text form ⇄ binary is byte-reversible" breaks immediately.
- Names match `[A-Za-z_][A-Za-z0-9_.-]*`. Writers auto-assign `s1..sN` in order of first appearance; in the text form you may hand-write readable names such as `{killer-rule}`.
- **Bad strings must fail**: an unpaired `{` / `}`, a reference to a missing name, a reference cycle, or recursion beyond 8 levels. Never fall back to a literal — that turns "the file is broken" into "half the text in some cell disappeared".
- Expansion applies only to the `str` / `strs` value types; JSON inside `blob` is untouched.

Writer-side extraction (an optional optimization, not a format requirement): only for long strings already deduplicated in the pool (≥ 40 characters). Count occurrences in 32-character windows, extend each hit on both sides until it stops repeating, drop fragments contained in a longer one, and greedily take the best net saving; stop at ≤ 8 bytes saved.

## 10. Versioning and compatibility

The **major version** (last character of the magic `PNPX1`) changes only on **incompatible layouts**: an unknown major version must be refused, never guessed at with an old layout.

The **minor version** only **adds**: new segments, element types, field keyIds and value types. An old reader skips unknown segments via the table, skips unknown elements whole, and skips unknown fields by length while preserving them verbatim.

**Writers always emit the newest minor version they know**; readers accept **at most** their own minor version and fail loudly above it (no best-effort parsing).

### Version matrix

| Minor | Added | Reader requirement |
| --- | --- | --- |
| 1.0 | Initial container, per-element keyId | Must read |
| 1.1 | Per-segment schema layout (segment flags bit 0) | Must read; segment flags choose the layout |
| 1.2 | `ASSET` segment + `{name}` references in the pool | Must read; a missing `ASSET` degrades to "no geometry" |
| 1.3 | `LAYERS` segment (self-describing layer membership) | Must read; use the default layers when absent |

### How unrecognized content stays intact

The `UNSUPPORTED` segment (0x10) keeps migration lossless: unrecognized keys travel verbatim in the pnpx file, so they can be interpreted later without re-fetching from the source site.

**Bounds of layout upgrading**: only segments whose layout this spec defines as an "element segment" may be re-laid-out. Everything else (third-party payloads such as `EXT`, segments that have carried the schema layout since they appeared, and unregistered ids) is **copied whole with segment flags untouched** — an unknown segment is **never guessed at**.

## 11. Conformance checklist

A conforming reader/writer passes at least the following. These decide interoperability, not performance.

| Check | Requirement |
| --- | --- |
| Round-trip | For the same file, `decode → encode` must be **byte-identical**; so must `binary → text → binary`. Encoding is deterministic: element order follows the order written in the file, and implementations must not reorder. |
| Unknown segments | For segment ids the reader does not know: skip the whole segment via `flags / offset / length`; other segments are unaffected. |
| Unknown elements | For elements with an unknown `typeId`: skip the whole element using that segment's layout (the presence bitmap and length prefixes suffice to find the next one). |
| Unknown fields | For fields with an unknown `keyId`: skip via the length prefix and **preserve them verbatim** (never drop them when writing back). |
| Malformed data | Truncation, lying segment lengths, reference cycles, out-of-range coordinates and a minor version above the reader's own must all **fail loudly**, with the segment name and offset in the message. Never silently treat them as empty. |
| References | Decoding a reference-based reuse (`ASSET`) must produce field-for-field the same result as writing the expanded form. Out-of-range references and templates that do not match their segment must fail. |

**Suggested self-test**: build a file containing an unknown segment, an unknown element type and an unknown field; read it and write it back — it must be byte-identical. Then flip a bit in any field: the reader must either fail or carry the change back faithfully, never swallow it.
