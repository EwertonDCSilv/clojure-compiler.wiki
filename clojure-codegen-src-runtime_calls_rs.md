# `src/compiler/clojure-codegen/src/runtime_calls.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [runtime_calls.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs) · **Language:** Rust · **Lines:** 105 · **Functions:** 2 (2 documented)

## Overview

Direct runtime calls for HTTP, transient, string-split, runtime-query,
mutable-reference, string-builder, host-object, regex and print-hook primitives,
binary `=` and `max`/`min` (inline fixnum paths in `equality` and
`extremum`) and inline type tests
(`type_tests`).

These primitives lower to one call into the runtime with net-zero root-stack
effect (`una`/`bin`/`tern`), so their dispatch lives here instead of the main
primitive `match` in `lib.rs` (tidy for #290). Arities were validated by the
analyzer. ABI: see the matching fields of `crate::runtime_abi::Runtime`.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L28) | method | `crate::FnGen::gen_runtime_call` | Lowers a primitive that is a single direct runtime call. |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L94) | method | `crate::FnGen::gen_builder_call` | Lowers one string-builder operation to its runtime entry (#324). |

## Items

### `crate::FnGen::gen_runtime_call`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 28–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L28-L87)

```rust
pub(crate) fn gen_runtime_call(
    &mut self,
    prim: Prim,
    args: &[Ast],
) -> Result<CValue, Diagnostic>
```

Lowers a primitive that is a single direct runtime call.

#### Errors

Propagates operand lowering failures; a primitive not handled here is an
internal compiler error (E0120).

### `crate::FnGen::gen_builder_call`

**method** · `pub(in ::runtime_calls)` · in `impl crate::FnGen` · [lines 94–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L94-L103)

```rust
fn gen_builder_call(&mut self, op: BuilderOp, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers one string-builder operation to its runtime entry (#324).

#### Errors

Propagates operand lowering failures.
