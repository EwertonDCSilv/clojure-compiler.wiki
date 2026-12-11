# `src/compiler/clojure-codegen/src/function_constants.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [function_constants.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs) · **Language:** Rust · **Lines:** 73 · **Functions:** 4 (4 documented)

## Overview

Function values kept in the constant cache (#480).

A function reference used as a value (`Ast::FnRef`) and a capture-free `fn`
literal passed directly to a compiled-core function that only calls it (see
`crate::constants::hides_function_argument`) are built once by
`cljn_make_fn` and kept in a `cljn_const_cache` slot. Later evaluations load
the slot instead of allocating a `Fn` object. A function reference therefore
keeps one identity, as on the JVM, where `(identical? f f)` is true. A `fn`
literal anywhere else, or one with captures, still builds a new object at
each evaluation. GC: a cached value is a permanent root of the cache.

## At a glance

- **Defines:** 4 method
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (2)
- **Depends on:** [lib.rs](clojure-codegen-src-lib_rs) (5), [ast.rs](clojure-analyzer-src-ast_rs) (1), [constants.rs](clojure-codegen-src-constants_rs) (1), [symbols.rs](clojure-codegen-src-symbols_rs) (1), [lib.rs](clojure-diagnostics-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L21) | method | `crate::FnGen::gen_fn_ref` | Loads the cached value of top-level function `name` used as a value and pushes it as a temporary root, like every value-producing form. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L37) | method | `crate::FnGen::spill_call_arg` | Evaluates argument `arg` of a direct call to `callee` into one root slot. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L55) | method | `crate::FnGen::function_constant` | Loads, or builds and caches, the capture-free value of generated function `function` with callable `arity`. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L63) | method | `crate::FnGen::build_function` | Builds a new zero-capture `Fn` object for `function`. |

## Items

### `crate::FnGen::gen_fn_ref`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 21–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L21-L28)

```rust
pub(crate) fn gen_fn_ref(&mut self, name: &str) -> CValue
```

Loads the cached value of top-level function `name` used as a value and
pushes it as a temporary root, like every value-producing form.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1469](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1469))  
**Calls** (2): [`function_constant`](clojure-codegen-src-function_constants_rs), [`gc_push_val`](clojure-codegen-src-lib_rs)  

### `crate::FnGen::spill_call_arg`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 37–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L37-L50)

```rust
pub(crate) fn spill_call_arg(&mut self, callee: &str, arg: &Ast) -> Result<CValue, Diagnostic>
```

Evaluates argument `arg` of a direct call to `callee` into one root slot.
A capture-free `fn` literal becomes a cached constant when `callee` never
exposes its function argument.

#### Errors

Propagates operand lowering failures.

**Used by** (1): `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2113))  
**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`hides_function_argument`](clojure-codegen-src-constants_rs), [`function_constant`](clojure-codegen-src-function_constants_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `crate::FnGen::function_constant`

**method** · `pub(in ::function_constants)` · in `impl crate::FnGen` · [lines 55–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L55-L60)

```rust
fn function_constant(&mut self, function: &str, arity: usize) -> CValue
```

Loads, or builds and caches, the capture-free value of generated
function `function` with callable `arity`. Builds a fresh value at each
evaluation once the cache is full. Does not push the result.

**Used by** (2): `gen_fn_ref` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L25)), `spill_call_arg` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L44))  
**Calls** (2): [`build_function`](clojure-codegen-src-function_constants_rs), [`cached_constant`](clojure-codegen-src-symbols_rs)  

### `crate::FnGen::build_function`

**method** · `pub(in ::function_constants)` · in `impl crate::FnGen` · [lines 63–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L63-L71)

```rust
fn build_function(&mut self, function: &str, arity: usize) -> CValue
```

Builds a new zero-capture `Fn` object for `function`.

**Used by** (1): `function_constant` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L57))  
**Calls** (2): [`call3`](clojure-codegen-src-lib_rs), [`func_addr`](clojure-codegen-src-lib_rs)
