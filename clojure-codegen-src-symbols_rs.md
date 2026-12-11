# `src/compiler/clojure-codegen/src/symbols.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [symbols.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs) · **Language:** Rust · **Lines:** 115 · **Functions:** 5 (5 documented)

## Overview

Lowering of keyword/symbol constants and the symbol primitives (issue #214).

Keyword and symbol literals are built once, on their first evaluation, from
their static `ns/name` bytes by `cljn_kw`/`cljn_sym`, and kept in a
`cljn_const_cache` slot shared by every literal of the same kind and text
(#472). Later evaluations load the slot without allocating; when the cache is
full the literal is built at each evaluation. `symbol?`, `symbol`, `name` and
`namespace` are direct runtime calls; `symbol` selects the one- or two-argument
runtime entry by arity. ABI: see the symbol fields of `crate::runtime_abi::Runtime`.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L23) | method | `crate::FnGen::gen_named_constant` | Loads the keyword or symbol literal `name`, pushing it as a temporary root to keep the stack accounting of every other value-producing form. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L34) | method | `crate::FnGen::named_value` | Loads the cached keyword or symbol `name`, building and registering it on the first evaluation (#472). |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L47) | method | `crate::FnGen::cached_constant` | Loads constant-cache slot `id`, or builds its value with `build`, registers it in the slot and returns it when the slot is still empty. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L77) | method | `crate::FnGen::build_named` | Builds a new keyword or symbol from the static bytes registered for `name`. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L96) | method | `crate::FnGen::gen_symbol_prim` | Lowers `symbol?`, `symbol`, `keyword`, `name` and `namespace` to their runtime entries. |

## Items

### `crate::FnGen::gen_named_constant`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 23–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L23-L27)

```rust
pub(crate) fn gen_named_constant(&mut self, name: &str, kind: NamedKind) -> CValue
```

Loads the keyword or symbol literal `name`, pushing it as a temporary root
to keep the stack accounting of every other value-producing form.

### `crate::FnGen::named_value`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 34–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L34-L39)

```rust
pub(crate) fn named_value(&mut self, name: &str, kind: NamedKind) -> CValue
```

Loads the cached keyword or symbol `name`, building and registering it on
the first evaluation (#472). Does not push the result.

GC: a registered value is a permanent root of `cljn_const_cache`; only
the first evaluation allocates.

### `crate::FnGen::cached_constant`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 47–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L47-L74)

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

### `crate::FnGen::build_named`

**method** · `pub(in ::symbols)` · in `impl crate::FnGen` · [lines 77–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L77-L87)

```rust
fn build_named(&mut self, name: &str, kind: NamedKind) -> CValue
```

Builds a new keyword or symbol from the static bytes registered for `name`.

### `crate::FnGen::gen_symbol_prim`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 96–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L96-L113)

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
