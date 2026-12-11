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

## At a glance

- **Defines:** 2 method
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (1)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (9), [lib.rs](clojure-codegen-src-lib_rs) (6), [lib.rs](clojure-diagnostics-src-lib_rs) (2), [diagnostics.rs](clojure-codegen-src-diagnostics_rs) (1), [extremum.rs](clojure-codegen-src-runtime_calls-extremum_rs) (1), [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) (1)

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

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2964](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2964))  
**Calls** (16): [`Ast`](clojure-analyzer-src-ast_rs), [`HostObjectOp`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`PrintOp`](clojure-analyzer-src-ast_rs), [`QueryOp`](clojure-analyzer-src-ast_rs), [`RefOp`](clojure-analyzer-src-ast_rs), [`RegexOp`](clojure-analyzer-src-ast_rs), [`single_d`](clojure-codegen-src-diagnostics_rs), [`bin`](clojure-codegen-src-lib_rs), [`call0`](clojure-codegen-src-lib_rs), [`tern`](clojure-codegen-src-lib_rs), [`una`](clojure-codegen-src-lib_rs), [`gen_builder_call`](clojure-codegen-src-runtime_calls_rs), [`gen_extremum`](clojure-codegen-src-runtime_calls-extremum_rs), [`gen_type_test`](clojure-codegen-src-runtime_calls-type_tests_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `crate::FnGen::gen_builder_call`

**method** · `pub(in ::runtime_calls)` · in `impl crate::FnGen` · [lines 94–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L94-L103)

```rust
fn gen_builder_call(&mut self, op: BuilderOp, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers one string-builder operation to its runtime entry (#324).

#### Errors

Propagates operand lowering failures.

**Used by** (1): `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L51))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`BuilderOp`](clojure-analyzer-src-ast_rs), [`bin`](clojure-codegen-src-lib_rs), [`una`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)
