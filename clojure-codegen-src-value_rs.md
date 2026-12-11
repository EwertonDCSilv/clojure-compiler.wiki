# `src/compiler/clojure-codegen/src/value.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [value.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs) · **Language:** Rust · **Lines:** 135 · **Functions:** 3 (3 documented)

## Overview

Static value classification used by `FnGen` to elide GC roots at
allocation safepoints and to fast-path primitives whose result never
needs boxing.

## At a glance

- **Defines:** 2 enum, 2 fn, 1 method
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (29)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (5)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L11) | enum | `Flow` | Result of lowering an expression: a produced Cranelift value, or `Diverged` when control does not fall through (a `recur` jump, or an `if` whose branches both… |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L22) | enum | `VKind` | Static classification used to elide roots at allocation safepoints. |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L31) | method | `VKind::join` | Least upper bound of two kinds for a control-flow merge: `Heap` if either side may be a heap pointer, `Fixnum` only if both are fixnums, otherwise `Imm`. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L41) | fn | `prim_fixnum_result` | Tests whether every successful path returns a tagged fixnum. |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L56) | fn | `prim_imm_result` | Tests whether every path of a primitive returns an immediate Value. |

## Items

### `Flow`

**enum** · `pub(crate)` · [lines 11–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L11-L14)

```rust
pub(crate) enum Flow
```

Result of lowering an expression: a produced Cranelift value, or `Diverged`
when control does not fall through (a `recur` jump, or an `if` whose branches
both diverge), so no value flows to the continuation.

**Used by** (9): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L79)), `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1196)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1283)), `expr_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L1402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1402)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1417)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1937](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1937)), `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L2051](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2051)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2110)), `gen_recur` in [lib.rs](clojure-codegen-src-lib_rs) ([L2151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2151))  

| Member | Description |
| --- | --- |
| `Val` | — |
| `Diverged` | — |

### `VKind`

**enum** · `pub(crate)` · [lines 22–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L22-L26)

```rust
pub(crate) enum VKind
```

Static classification used to elide roots at allocation safepoints.

`Imm` proves that a Value cannot be a heap pointer; `Heap` conservatively
retains eager rooting. GC: elision is sound because only proven immediates
omit roots. Unwritten frame slots remain NIL after frame entry.

**Used by** (20): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L79)), `FnGen` in [lib.rs](clojure-codegen-src-lib_rs) ([L464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L464)), `slot_kind` in [lib.rs](clojure-codegen-src-lib_rs) ([L536](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L536)), `kind_of` in [lib.rs](clojure-codegen-src-lib_rs) ([L545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L545)), `loop_slot_kinds` in [lib.rs](clojure-codegen-src-lib_rs) ([L607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L607)), `collect_recur_kinds` in [lib.rs](clojure-codegen-src-lib_rs) ([L646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L646)), `plan_method_roots` in [lib.rs](clojure-codegen-src-lib_rs) ([L682](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L682)), `collect_bound_roots` in [lib.rs](clojure-codegen-src-lib_rs) ([L708](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L708)), `expr_pushes` in [lib.rs](clojure-codegen-src-lib_rs) ([L807](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L807)), `bind_local` in [lib.rs](clojure-codegen-src-lib_rs) ([L992](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L992)), `bind_local_kind` in [lib.rs](clojure-codegen-src-lib_rs) ([L999](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L999)), `bind_raw_fixnum` in [lib.rs](clojure-codegen-src-lib_rs) ([L1019](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1019)) and 8 more  

| Member | Description |
| --- | --- |
| `Fixnum` | — |
| `Imm` | — |
| `Heap` | — |

### `VKind::join`

**method** · `pub(crate)` · in `impl VKind` · [lines 31–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L31-L37)

```rust
pub(crate) fn join(self, other: VKind) -> VKind
```

Least upper bound of two kinds for a control-flow merge: `Heap` if either side
may be a heap pointer, `Fixnum` only if both are fixnums, otherwise `Imm`.

**Calls** (1): [`VKind`](clojure-codegen-src-value_rs)  

### `prim_fixnum_result`

**fn** · `pub(crate)` · [lines 41–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L41-L53)

```rust
pub(crate) fn prim_fixnum_result(p: Prim) -> bool
```

Tests whether every successful path returns a tagged fixnum.

**Used by** (1): `kind_of` in [lib.rs](clojure-codegen-src-lib_rs) ([L590](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L590))  
**Calls** (1): [`Prim`](clojure-analyzer-src-ast_rs)  

### `prim_imm_result`

**fn** · `pub(crate)` · [lines 56–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L56-L134)

```rust
pub(crate) fn prim_imm_result(p: Prim) -> bool
```

Tests whether every path of a primitive returns an immediate Value.

**Used by** (1): `kind_of` in [lib.rs](clojure-codegen-src-lib_rs) ([L591](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L591))  
**Calls** (4): [`HostObjectOp`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`QueryOp`](clojure-analyzer-src-ast_rs), [`StringOp`](clojure-analyzer-src-ast_rs)
