# `src/compiler/clojure-codegen/src/gc_frame.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [gc_frame.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/gc_frame.rs) · **Language:** Rust · **Lines:** 31 · **Functions:** 2 (2 documented)

## Overview

Pure policy for selecting and emitting generated shadow-stack frames.

A generated function opens a frame on the runtime shadow stack (`gc_stack`)
to hold the roots of its heap-capable locals. These functions decide whether
a frame is needed at all (ADR-0017 elides zero-slot frames) and whether its
slots are cleared inline or through `cljn_gc_enter` (#473). They depend only
on slot counts, so unit tests cover the policy without generating code.

## At a glance

- **Defines:** 1 const, 2 fn
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (1), [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-codegen-tests-unit-gc_frame-mod_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/gc_frame.rs#L13) | fn | `needs_gc_frame` | Returns whether generated code must establish a GC frame. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/gc_frame.rs#L21) | const | `INLINE_FRAME_SLOTS` | Largest frame whose slots are cleared by inline stores (#473). |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/gc_frame.rs#L24) | fn | `inline_frame_entry` | Returns whether a frame of `root_slot_count` slots is entered inline. |

## Items

### `needs_gc_frame`

**fn** · `pub(crate)` · [lines 13–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/gc_frame.rs#L13-L15)

```rust
pub(super) const fn needs_gc_frame(root_slot_count: usize, result_rooted: bool) -> bool
```

Returns whether generated code must establish a GC frame.

GC: fixed local roots always require a frame. A zero-slot function still
requires one when its normal result remains temporarily rooted for its caller.

**Used by** (1): `enter_planned_frame` in [lib.rs](clojure-codegen-src-lib_rs) ([L1037](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1037))  
**Exercised by tests** (1): `requires_a_frame_only_for_fixed_slots_or_a_rooted_result` in [mod.rs](clojure-codegen-tests-unit-gc_frame-mod_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/gc_frame/mod.rs#L7))  

### `INLINE_FRAME_SLOTS`

**const** · `pub(crate)` · [lines 21–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/gc_frame.rs#L21)

```rust
pub(super) const INLINE_FRAME_SLOTS: usize
```

Largest frame whose slots are cleared by inline stores (#473).

Larger frames call `cljn_gc_enter`, which clears them in a loop, so the
prologue code stays bounded.

**Used by** (1): `inline_frame_entry` in [gc_frame.rs](clojure-codegen-src-gc_frame_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/gc_frame.rs#L25))  
**Exercised by tests** (1): `only_bounded_frames_are_entered_inline` in [mod.rs](clojure-codegen-tests-unit-gc_frame-mod_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/gc_frame/mod.rs#L15))  

### `inline_frame_entry`

**fn** · `pub(crate)` · [lines 24–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/gc_frame.rs#L24-L26)

```rust
pub(super) const fn inline_frame_entry(root_slot_count: usize) -> bool
```

Returns whether a frame of `root_slot_count` slots is entered inline.

**Used by** (1): `inline_gc_enter` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L31))  
**Calls** (1): [`INLINE_FRAME_SLOTS`](clojure-codegen-src-gc_frame_rs)  
**Exercised by tests** (1): `only_bounded_frames_are_entered_inline` in [mod.rs](clojure-codegen-tests-unit-gc_frame-mod_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/gc_frame/mod.rs#L16))
