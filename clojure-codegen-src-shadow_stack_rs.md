# `src/compiler/clojure-codegen/src/shadow_stack.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [shadow_stack.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs) · **Language:** Rust · **Lines:** 85 · **Functions:** 4 (4 documented)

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

## At a glance

- **Defines:** 4 method
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (5), [vector_literal.rs](clojure-codegen-src-vector_literal_rs) (1)
- **Depends on:** [lib.rs](clojure-codegen-src-lib_rs) (7), [constants.rs](clojure-codegen-src-constants_rs) (2), [builder.rs](clojure-ir-src-builder_rs) (2), [gc_frame.rs](clojure-codegen-src-gc_frame_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L29) | method | `crate::FnGen::inline_gc_enter` | Enters a frame of `slots` cleared root slots and returns its base index. |
| [59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L59) | method | `crate::FnGen::clear_slots` | Stores `nil` into the `slots` shadow-stack slots starting at `base`. |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L73) | method | `crate::FnGen::inline_gc_leave` | Leaves the current frame by restoring the global `gc_sp` to `base`. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L79) | method | `crate::FnGen::inline_argv` | Returns the address of the top `argc` shadow-stack slots. |

## Items

### `crate::FnGen::inline_gc_enter`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 29–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L29-L56)

```rust
pub(crate) fn inline_gc_enter(&mut self, slots: usize) -> CValue
```

Enters a frame of `slots` cleared root slots and returns its base index.

GC: the cached `gc_sp` must be initialized (entry block) before the call.

**Used by** (1): `enter_planned_frame` in [lib.rs](clojure-codegen-src-lib_rs) ([L1042](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1042))  
**Calls** (8): [`GC_STACK_CAP`](clojure-codegen-src-constants_rs), [`inline_frame_entry`](clojure-codegen-src-gc_frame_rs), [`call1`](clojure-codegen-src-lib_rs), [`read_sp`](clojure-codegen-src-lib_rs), [`write_sp`](clojure-codegen-src-lib_rs), [`clear_slots`](clojure-codegen-src-shadow_stack_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `crate::FnGen::clear_slots`

**method** · `pub(in ::shadow_stack)` · in `impl crate::FnGen` · [lines 59–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L59-L70)

```rust
fn clear_slots(&mut self, base: CValue, slots: usize)
```

Stores `nil` into the `slots` shadow-stack slots starting at `base`.

**Used by** (1): `inline_gc_enter` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L53))  
**Calls** (2): [`NIL`](clojure-codegen-src-constants_rs), [`slot_addr`](clojure-codegen-src-lib_rs)  

### `crate::FnGen::inline_gc_leave`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 73–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L73-L76)

```rust
pub(crate) fn inline_gc_leave(&mut self, base: CValue)
```

Leaves the current frame by restoring the global `gc_sp` to `base`.

**Used by** (1): `leave_frame` in [lib.rs](clojure-codegen-src-lib_rs) ([L1056](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1056))  
**Calls** (1): [`addr_gc_sp`](clojure-codegen-src-lib_rs)  

### `crate::FnGen::inline_argv`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 79–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L79-L83)

```rust
pub(crate) fn inline_argv(&mut self, argc: CValue) -> CValue
```

Returns the address of the top `argc` shadow-stack slots.

**Used by** (4): `gen_call_value` in [lib.rs](clojure-codegen-src-lib_rs) ([L1966](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1966)), `gen_apply` in [lib.rs](clojure-codegen-src-lib_rs) ([L1999](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1999)), `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2232)), `gen_vec_of` in [vector_literal.rs](clojure-codegen-src-vector_literal_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/vector_literal.rs#L37))  
**Calls** (2): [`read_sp`](clojure-codegen-src-lib_rs), [`slot_addr`](clojure-codegen-src-lib_rs)
