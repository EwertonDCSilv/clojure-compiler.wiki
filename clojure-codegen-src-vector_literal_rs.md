# `src/compiler/clojure-codegen/src/vector_literal.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [vector_literal.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/vector_literal.rs) · **Language:** Rust · **Lines:** 43 · **Functions:** 1 (1 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/vector_literal.rs#L22) | const | `VEC_TAIL_WIDTH` | Items of the tail node of a persistent vector. |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/vector_literal.rs#L31) | method | `crate::FnGen::gen_vec_of` | Builds a vector literal of at most `VEC_TAIL_WIDTH` items with one `cljn_vec_of` call. |

## Items

### `VEC_TAIL_WIDTH`

**const** · `pub(crate)` · [lines 22–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/vector_literal.rs#L22)

```rust
pub(crate) const VEC_TAIL_WIDTH: usize
```

Items of the tail node of a persistent vector.

ABI: matches `VWIDTH` in runtime/00_types.c.

### `crate::FnGen::gen_vec_of`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 31–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/vector_literal.rs#L31-L41)

```rust
pub(crate) fn gen_vec_of(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

Builds a vector literal of at most `VEC_TAIL_WIDTH` items with one
`cljn_vec_of` call.

#### Errors

Propagates item lowering failures.
