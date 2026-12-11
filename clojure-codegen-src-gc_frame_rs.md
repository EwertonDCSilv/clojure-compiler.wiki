# `src/compiler/clojure-codegen/src/gc_frame.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [gc_frame.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/gc_frame.rs) · **Language:** Rust · **Lines:** 25 · **Functions:** 2 (2 documented)

## Overview

Pure policy for selecting and emitting generated shadow-stack frames.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/gc_frame.rs#L7) | fn | `needs_gc_frame` | Returns whether generated code must establish a GC frame. |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/gc_frame.rs#L15) | const | `INLINE_FRAME_SLOTS` | Largest frame whose slots are cleared by inline stores (#473). |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/gc_frame.rs#L18) | fn | `inline_frame_entry` | Returns whether a frame of `root_slot_count` slots is entered inline. |

## Items

### `needs_gc_frame`

**fn** · `pub(crate)` · [lines 7–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/gc_frame.rs#L7-L9)

```rust
pub(super) const fn needs_gc_frame(root_slot_count: usize, result_rooted: bool) -> bool
```

Returns whether generated code must establish a GC frame.

GC: fixed local roots always require a frame. A zero-slot function still
requires one when its normal result remains temporarily rooted for its caller.

### `INLINE_FRAME_SLOTS`

**const** · `pub(crate)` · [lines 15–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/gc_frame.rs#L15)

```rust
pub(super) const INLINE_FRAME_SLOTS: usize
```

Largest frame whose slots are cleared by inline stores (#473).

Larger frames call `cljn_gc_enter`, which clears them in a loop, so the
prologue code stays bounded.

### `inline_frame_entry`

**fn** · `pub(crate)` · [lines 18–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/gc_frame.rs#L18-L20)

```rust
pub(super) const fn inline_frame_entry(root_slot_count: usize) -> bool
```

Returns whether a frame of `root_slot_count` slots is entered inline.
