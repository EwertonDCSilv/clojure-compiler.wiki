# `src/compiler/clojure-codegen/src/value.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [value.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs) · **Language:** Rust · **Lines:** 130 · **Functions:** 3 (2 documented)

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
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L8) | enum | `Flow` | *undocumented* |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L19) | enum | `VKind` | Static classification used to elide roots at allocation safepoints. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L26) | method | `VKind::join` | *undocumented* |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L36) | fn | `prim_fixnum_result` | Tests whether every successful path returns a tagged fixnum. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L51) | fn | `prim_imm_result` | Tests whether every path of a primitive returns an immediate Value. |

## Items

### `Flow`

**enum** · `pub(crate)` · [lines 8–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L8-L11)

```rust
pub(crate) enum Flow
```

*undocumented.*

**Used by** (9): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L54)), `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1123)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1210)), `expr_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L1312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1312)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1327)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1838](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1838)), `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L1946](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1946)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2001](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2001)), `gen_recur` in [lib.rs](clojure-codegen-src-lib_rs) ([L2035](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2035))  

| Member | Description |
| --- | --- |
| `Val` | — |
| `Diverged` | — |

### `VKind`

**enum** · `pub(crate)` · [lines 19–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L19-L23)

```rust
pub(crate) enum VKind
```

Static classification used to elide roots at allocation safepoints.

`Imm` proves that a Value cannot be a heap pointer; `Heap` conservatively
retains eager rooting. GC: elision is sound because only proven immediates
omit roots. Unwritten frame slots remain NIL after frame entry.

**Used by** (20): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L54)), `FnGen` in [lib.rs](clojure-codegen-src-lib_rs) ([L418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L418)), `slot_kind` in [lib.rs](clojure-codegen-src-lib_rs) ([L485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L485)), `kind_of` in [lib.rs](clojure-codegen-src-lib_rs) ([L494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L494)), `loop_slot_kinds` in [lib.rs](clojure-codegen-src-lib_rs) ([L556](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L556)), `collect_recur_kinds` in [lib.rs](clojure-codegen-src-lib_rs) ([L595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L595)), `plan_method_roots` in [lib.rs](clojure-codegen-src-lib_rs) ([L631](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L631)), `collect_bound_roots` in [lib.rs](clojure-codegen-src-lib_rs) ([L654](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L654)), `expr_pushes` in [lib.rs](clojure-codegen-src-lib_rs) ([L753](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L753)), `bind_local` in [lib.rs](clojure-codegen-src-lib_rs) ([L931](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L931)), `bind_local_kind` in [lib.rs](clojure-codegen-src-lib_rs) ([L938](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L938)), `bind_raw_fixnum` in [lib.rs](clojure-codegen-src-lib_rs) ([L958](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L958)) and 8 more  

| Member | Description |
| --- | --- |
| `Fixnum` | — |
| `Imm` | — |
| `Heap` | — |

### `VKind::join`

**method** · `pub(crate)` · in `impl VKind` · [lines 26–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L26-L32)

```rust
pub(crate) fn join(self, other: VKind) -> VKind
```

*undocumented.*

**Calls** (1): [`VKind`](clojure-codegen-src-value_rs)  

### `prim_fixnum_result`

**fn** · `pub(crate)` · [lines 36–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L36-L48)

```rust
pub(crate) fn prim_fixnum_result(p: Prim) -> bool
```

Tests whether every successful path returns a tagged fixnum.

**Used by** (1): `kind_of` in [lib.rs](clojure-codegen-src-lib_rs) ([L539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L539))  
**Calls** (1): [`Prim`](clojure-analyzer-src-ast_rs)  

### `prim_imm_result`

**fn** · `pub(crate)` · [lines 51–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L51-L129)

```rust
pub(crate) fn prim_imm_result(p: Prim) -> bool
```

Tests whether every path of a primitive returns an immediate Value.

**Used by** (1): `kind_of` in [lib.rs](clojure-codegen-src-lib_rs) ([L540](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L540))  
**Calls** (4): [`HostObjectOp`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`QueryOp`](clojure-analyzer-src-ast_rs), [`StringOp`](clojure-analyzer-src-ast_rs)
