# `src/compiler/clojure-codegen/src/shadow_stack.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [shadow_stack.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs) · **Language:** Rust · **Lines:** 85 · **Functions:** 4 (4 documented)

## Overview

Inline shadow-stack frame entry, exit and `argv` addressing (#473).

Generated functions used to call `cljn_gc_enter`, `cljn_gc_leave` and
`cljn_argv` for operations of a few instructions. These helpers emit the
same effects inline on the cached `gc_sp` (D1, ADR-0018):

- entry checks capacity, clears the new slots to `nil` and advances the
  cached `gc_sp`; overflow branches to a cold call of `cljn_gc_enter`, which
  reports the same fatal diagnostic;
- exit stores the frame base to the global `gc_sp`, as `cljn_gc_leave` did;
- `argv` is `&gc_stack[gc_sp - argc]` computed from the cached `gc_sp`.

GC: the shadow-stack layout, the zeroed-slot invariant and the rule that the
global `gc_sp` is current before any runtime call or generated callee are
unchanged. Every caller of `FnGen::inline_argv` flushes `gc_sp` before the
call that consumes `argv`. Frames above `crate::gc_frame::INLINE_FRAME_SLOTS`
still call `cljn_gc_enter`.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L29) | method | `crate::FnGen::inline_gc_enter` | Enters a frame of `slots` cleared root slots and returns its base index. |
| [59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L59) | method | `crate::FnGen::clear_slots` | Stores `nil` into the `slots` shadow-stack slots starting at `base`. |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L73) | method | `crate::FnGen::inline_gc_leave` | Leaves the current frame by restoring the global `gc_sp` to `base`. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L79) | method | `crate::FnGen::inline_argv` | Returns the address of the top `argc` shadow-stack slots. |

## Items

### `crate::FnGen::inline_gc_enter`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 29–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L29-L56)

```rust
pub(crate) fn inline_gc_enter(&mut self, slots: usize) -> CValue
```

Enters a frame of `slots` cleared root slots and returns its base index.

GC: the cached `gc_sp` must be initialized (entry block) before the call.

### `crate::FnGen::clear_slots`

**method** · `pub(in ::shadow_stack)` · in `impl crate::FnGen` · [lines 59–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L59-L70)

```rust
fn clear_slots(&mut self, base: CValue, slots: usize)
```

Stores `nil` into the `slots` shadow-stack slots starting at `base`.

### `crate::FnGen::inline_gc_leave`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 73–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L73-L76)

```rust
pub(crate) fn inline_gc_leave(&mut self, base: CValue)
```

Leaves the current frame by restoring the global `gc_sp` to `base`.

### `crate::FnGen::inline_argv`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 79–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L79-L83)

```rust
pub(crate) fn inline_argv(&mut self, argc: CValue) -> CValue
```

Returns the address of the top `argc` shadow-stack slots.
