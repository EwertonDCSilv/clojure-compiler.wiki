# `src/compiler/clojure-codegen/src/vector_literal.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [vector_literal.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/vector_literal.rs) · **Language:** Rust · **Lines:** 43 · **Functions:** 1 (1 documented)

## Overview

Batch construction of short dynamic vector literals (#654).

A literal of at most `VEC_TAIL_WIDTH` items fits in the tail node of a
persistent vector, so it lowers to one `cljn_vec_of` call over its spilled
items instead of `cljn_vec_empty` followed by one persistent `conj` per
item. Longer literals keep that `conj` chain in `gen_vec_build`.

INVARIANT: items are evaluated left to right and spilled into consecutive
shadow-stack slots, so the top `n` slots are the items in order.
GC: every item stays rooted in its slot across the call, whose only safepoint
precedes reading them; the result is returned unrooted, like the `conj`
chain. ABI: `vec_of` of `crate::runtime_abi::Runtime`.

## At a glance

- **Defines:** 1 const, 1 method
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (2)
- **Depends on:** [lib.rs](clojure-codegen-src-lib_rs) (3), [ast.rs](clojure-analyzer-src-ast_rs) (1), [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) (1), [lib.rs](clojure-diagnostics-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/vector_literal.rs#L22) | const | `VEC_TAIL_WIDTH` | Items of the tail node of a persistent vector. |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/vector_literal.rs#L31) | method | `crate::FnGen::gen_vec_of` | Builds a vector literal of at most `VEC_TAIL_WIDTH` items with one `cljn_vec_of` call. |

## Items

### `VEC_TAIL_WIDTH`

**const** · `pub(crate)` · [lines 22–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/vector_literal.rs#L22)

```rust
pub(crate) const VEC_TAIL_WIDTH: usize
```

Items of the tail node of a persistent vector.

ABI: matches `VWIDTH` in runtime/00_types.c.

**Used by** (2): `gen_vec_build` in [lib.rs](clojure-codegen-src-lib_rs) ([L1636](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1636)), `gen_vec_of` in [vector_literal.rs](clojure-codegen-src-vector_literal_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/vector_literal.rs#L32))  

### `crate::FnGen::gen_vec_of`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 31–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/vector_literal.rs#L31-L41)

```rust
pub(crate) fn gen_vec_of(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

Builds a vector literal of at most `VEC_TAIL_WIDTH` items with one
`cljn_vec_of` call.

#### Errors

Propagates item lowering failures.

**Used by** (1): `gen_vec_build` in [lib.rs](clojure-codegen-src-lib_rs) ([L1637](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1637))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`inline_argv`](clojure-codegen-src-shadow_stack_rs), [`VEC_TAIL_WIDTH`](clojure-codegen-src-vector_literal_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)
