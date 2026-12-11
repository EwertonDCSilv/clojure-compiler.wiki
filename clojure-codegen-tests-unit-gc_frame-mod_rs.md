# `src/compiler/clojure-codegen/tests/unit/gc_frame/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/unit/gc_frame](clojure-codegen-tests-unit-gc_frame) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/gc_frame/mod.rs) · **Language:** Rust · **Lines:** 19 · **Functions:** 0 (0 documented)

## Overview

Unit tests for gc_frame.rs.

## At a glance

- **Defines:** 2 test
- **Depends on:** [gc_frame.rs](clojure-codegen-src-gc_frame_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/gc_frame/mod.rs#L6) | test | `requires_a_frame_only_for_fixed_slots_or_a_rooted_result` | *test; its name states the checked behavior* |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/gc_frame/mod.rs#L14) | test | `only_bounded_frames_are_entered_inline` | *test; its name states the checked behavior* |

## Items

### `requires_a_frame_only_for_fixed_slots_or_a_rooted_result`

**test** · `private` · [lines 6–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/gc_frame/mod.rs#L6-L11)

```rust
fn requires_a_frame_only_for_fixed_slots_or_a_rooted_result()
```

*test; its name states the checked behavior.*

**Calls** (1): [`needs_gc_frame`](clojure-codegen-src-gc_frame_rs)  

### `only_bounded_frames_are_entered_inline`

**test** · `private` · [lines 14–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/gc_frame/mod.rs#L14-L19)

```rust
fn only_bounded_frames_are_entered_inline()
```

*test; its name states the checked behavior.*

**Calls** (2): [`INLINE_FRAME_SLOTS`](clojure-codegen-src-gc_frame_rs), [`inline_frame_entry`](clojure-codegen-src-gc_frame_rs)
