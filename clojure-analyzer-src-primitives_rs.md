# `src/compiler/clojure-analyzer/src/primitives.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [primitives.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs) · **Language:** Rust · **Lines:** 518 · **Functions:** 6 (6 documented)

## Overview

Primitive name table and arity checks for the fixed set of backend
primitives recognized directly by the analyzer.

## At a glance

- **Defines:** 6 fn
- **Used by:** [analysis.rs](clojure-analyzer-src-analysis_rs) (6)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (13), [lib.rs](clojure-diagnostics-src-lib_rs) (8), [lib.rs](clojure-syntax-src-lib_rs) (5), [lib.rs](clojure-span-src-lib_rs) (3), [comprehension.rs](clojure-analyzer-src-comprehension_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L9) | fn | `prim_of` | The primitive that implements the `clojure.core` function `name`, if any. |
| [212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L212) | fn | `binary_extremum` | Returns the primitive for a binary `max`/`min` call (#471). |
| [223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L223) | fn | `prim_value_arity` | Returns the canonical arity when a primitive is used as a first-class value. |
| [374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L374) | fn | `check_prim_arity` | E0105 unless `prim` accepts `n` arguments. |
| [505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L505) | fn | `unsupported` | E0100 for a construct outside the compilable subset, with a help line that points to the scope specifications. |
| [512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L512) | fn | `unsupported_literal` | Rejects a structural literal without a native representation or engine. |

## Items

### `prim_of`

**fn** · `pub(crate)` · [lines 9–204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L9-L204)

```rust
pub(crate) fn prim_of(name: &str) -> Option<Prim>
```

The primitive that implements the `clojure.core` function `name`, if any.

**Used by** (2): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L234)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L482](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L482))  
**Calls** (10): [`BuilderOp`](clojure-analyzer-src-ast_rs), [`HostObjectOp`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`PrintOp`](clojure-analyzer-src-ast_rs), [`QueryOp`](clojure-analyzer-src-ast_rs), [`RefOp`](clojure-analyzer-src-ast_rs), [`RegexOp`](clojure-analyzer-src-ast_rs), [`StringOp`](clojure-analyzer-src-ast_rs), [`Kind`](clojure-analyzer-src-comprehension_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `binary_extremum`

**fn** · `pub(crate)` · [lines 212–218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L212-L218)

```rust
pub(crate) fn binary_extremum(name: &str, argc: usize) -> Option<Prim>
```

Returns the primitive for a binary `max`/`min` call (#471).

Only the two-argument call is a primitive: the one-argument and variadic
arities, and `max`/`min` as values, stay calls of the compiled core
functions. The caller must still rule out a local or a non-core global of
the same name.

**Used by** (1): `core_extremum_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L452))  
**Calls** (1): [`Prim`](clojure-analyzer-src-ast_rs)  

### `prim_value_arity`

**fn** · `pub(crate)` · [lines 223–371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L223-L371)

```rust
pub(crate) fn prim_value_arity(prim: Prim) -> Option<usize>
```

Returns the canonical arity when a primitive is used as a first-class value.

Variadic and synthesized primitives return `None`.

**Used by** (1): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L246))  
**Calls** (3): [`Prim`](clojure-analyzer-src-ast_rs), [`StringOp`](clojure-analyzer-src-ast_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `check_prim_arity`

**fn** · `pub(crate)` · [lines 374–501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L374-L501)

```rust
pub(crate) fn check_prim_arity(prim: Prim, n: usize, span: Span) -> Result<(), Diagnostic>
```

E0105 unless `prim` accepts `n` arguments.

**Used by** (1): `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L490))  
**Calls** (7): [`Prim`](clojure-analyzer-src-ast_rs), [`StringOp`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `unsupported`

**fn** · `pub(crate)` · [lines 505–509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L505-L509)

```rust
pub(crate) fn unsupported(msg: impl Into<String>, span: Span) -> Diagnostic
```

E0100 for a construct outside the compilable subset, with a help line that
points to the scope specifications.

**Calls** (5): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `unsupported_literal`

**fn** · `pub(crate)` · [lines 512–517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L512-L517)

```rust
pub(crate) fn unsupported_literal(form: &clojure_syntax::Form, span: Span) -> Diagnostic
```

Rejects a structural literal without a native representation or engine.

**Used by** (1): `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L193))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`kind`](clojure-syntax-src-lib_rs)
