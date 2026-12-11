# `src/compiler/clojure-codegen/src/runtime_calls/extremum.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src/runtime_calls](clojure-codegen-src-runtime_calls) · **Source:** [extremum.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/extremum.rs) · **Language:** Rust · **Lines:** 59 · **Functions:** 1 (1 documented)

## Overview

Lowering of binary `max`/`min` calls (#471).

The analyzer turns `(max a b)`/`(min a b)` in call position into
`Prim::Max`/`Prim::Min`. Two fixnums are compared inline and the chosen
tagged operand is selected without a call; any other operand pair calls
`cljn_max2`/`cljn_min2`, which follow JVM `Numbers.max/min(Object, Object)`
(NaN wins, the chosen operand is returned unconverted).

INVARIANT: a fixnum is tagged as `(n << 1) | 1`, so the signed order of two
tagged fixnums is the order of their values and no untagging is needed.
GC: both operands stay rooted by `FnGen::operand` until the result is
chosen; the slow path does not allocate.

## At a glance

- **Defines:** 1 method
- **Used by:** [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) (1)
- **Depends on:** [lib.rs](clojure-codegen-src-lib_rs) (3), [ast.rs](clojure-analyzer-src-ast_rs) (2), [builder.rs](clojure-ir-src-builder_rs) (2), [lib.rs](clojure-diagnostics-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/extremum.rs#L26) | method | `crate::FnGen::gen_extremum` | Lowers a binary `Prim::Max` or `Prim::Min` call. |

## Items

### `crate::FnGen::gen_extremum`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 26–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/extremum.rs#L26-L57)

```rust
pub(crate) fn gen_extremum(&mut self, prim: Prim, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers a binary `Prim::Max` or `Prim::Min` call.

#### Errors

Propagates operand lowering failures.

**Used by** (1): `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L34))  
**Calls** (8): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`call2`](clojure-codegen-src-lib_rs), [`fix_both_guard`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)
