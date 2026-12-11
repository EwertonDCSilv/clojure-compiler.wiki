# `src/compiler/clojure-codegen/src/symbols.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [symbols.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs) · **Language:** Rust · **Lines:** 115 · **Functions:** 5 (5 documented)

## Overview

Lowering of keyword/symbol constants and the symbol primitives (issue #214).

Keyword and symbol literals are built once, on their first evaluation, from
their static `ns/name` bytes by `cljn_kw`/`cljn_sym`, and kept in a
`cljn_const_cache` slot shared by every literal of the same kind and text
(#472). Later evaluations load the slot without allocating; when the cache is
full the literal is built at each evaluation. `symbol?`, `symbol`, `name` and
`namespace` are direct runtime calls; `symbol` selects the one- or two-argument
runtime entry by arity. ABI: see the symbol fields of `crate::runtime_abi::Runtime`.

## At a glance

- **Defines:** 5 method
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (3), [function_constants.rs](clojure-codegen-src-function_constants_rs) (1)
- **Depends on:** [lib.rs](clojure-codegen-src-lib_rs) (5), [constants.rs](clojure-codegen-src-constants_rs) (4), [ast.rs](clojure-analyzer-src-ast_rs) (2), [builder.rs](clojure-ir-src-builder_rs) (2), [diagnostics.rs](clojure-codegen-src-diagnostics_rs) (1), [lib.rs](clojure-diagnostics-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L23) | method | `crate::FnGen::gen_named_constant` | Loads the keyword or symbol literal `name`, pushing it as a temporary root to keep the stack accounting of every other value-producing form. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L34) | method | `crate::FnGen::named_value` | Loads the cached keyword or symbol `name`, building and registering it on the first evaluation (#472). |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L47) | method | `crate::FnGen::cached_constant` | Loads constant-cache slot `id`, or builds its value with `build`, registers it in the slot and returns it when the slot is still empty. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L77) | method | `crate::FnGen::build_named` | Builds a new keyword or symbol from the static bytes registered for `name`. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L96) | method | `crate::FnGen::gen_symbol_prim` | Lowers `symbol?`, `symbol`, `keyword`, `name` and `namespace` to their runtime entries. |

## Items

### `crate::FnGen::gen_named_constant`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 23–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L23-L27)

```rust
pub(crate) fn gen_named_constant(&mut self, name: &str, kind: NamedKind) -> CValue
```

Loads the keyword or symbol literal `name`, pushing it as a temporary root
to keep the stack accounting of every other value-producing form.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1565))  
**Calls** (3): [`NamedKind`](clojure-codegen-src-constants_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`named_value`](clojure-codegen-src-symbols_rs)  

### `crate::FnGen::named_value`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 34–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L34-L39)

```rust
pub(crate) fn named_value(&mut self, name: &str, kind: NamedKind) -> CValue
```

Loads the cached keyword or symbol `name`, building and registering it on
the first evaluation (#472). Does not push the result.

GC: a registered value is a permanent root of `cljn_const_cache`; only
the first evaluation allocates.

**Used by** (2): `make_kw_value` in [lib.rs](clojure-codegen-src-lib_rs) ([L1909](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1909)), `gen_named_constant` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L24))  
**Calls** (4): [`NamedKind`](clojure-codegen-src-constants_rs), [`named`](clojure-codegen-src-constants_rs), [`build_named`](clojure-codegen-src-symbols_rs), [`cached_constant`](clojure-codegen-src-symbols_rs)  

### `crate::FnGen::cached_constant`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 47–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L47-L74)

```rust
pub(crate) fn cached_constant(
    &mut self,
    id: u32,
    build: impl FnOnce(&mut Self) -> CValue,
) -> CValue
```

Loads constant-cache slot `id`, or builds its value with `build`,
registers it in the slot and returns it when the slot is still empty.
Does not push the result.

GC: `cljn_const_register` makes the built value a permanent root, so it
needs no temporary root after the merge.

**Used by** (2): `function_constant` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/function_constants.rs#L59)), `named_value` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L38))  
**Calls** (3): [`call_void`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `crate::FnGen::build_named`

**method** · `pub(in ::symbols)` · in `impl crate::FnGen` · [lines 77–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L77-L87)

```rust
fn build_named(&mut self, name: &str, kind: NamedKind) -> CValue
```

Builds a new keyword or symbol from the static bytes registered for `name`.

**Used by** (1): `named_value` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L36))  
**Calls** (2): [`NamedKind`](clojure-codegen-src-constants_rs), [`call2`](clojure-codegen-src-lib_rs)  

### `crate::FnGen::gen_symbol_prim`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 96–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L96-L113)

```rust
pub(crate) fn gen_symbol_prim(
    &mut self,
    prim: Prim,
    args: &[Ast],
) -> Result<CValue, Diagnostic>
```

Lowers `symbol?`, `symbol`, `keyword`, `name` and `namespace` to their runtime
entries.

#### Errors

Propagates operand lowering failures. Arity was validated by the analyzer;
a non-symbol primitive is an internal error (E0120).

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L3100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3100))  
**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`single_d`](clojure-codegen-src-diagnostics_rs), [`bin`](clojure-codegen-src-lib_rs), [`una`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)
