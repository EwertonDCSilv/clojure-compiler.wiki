# `src/compiler/clojure-analyzer/src/primitives.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [primitives.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs) · **Language:** Rust · **Lines:** 514 · **Functions:** 6 (3 documented)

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
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L8) | fn | `prim_of` | *undocumented* |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L211) | fn | `binary_extremum` | Returns the primitive for a binary `max`/`min` call (#471). |
| [222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L222) | fn | `prim_value_arity` | Returns the canonical arity when a primitive is used as a first-class value. |
| [372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L372) | fn | `check_prim_arity` | *undocumented* |
| [501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L501) | fn | `unsupported` | *undocumented* |
| [508](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L508) | fn | `unsupported_literal` | Rejects a structural literal without a native representation or engine. |

## Items

### `prim_of`

**fn** · `pub(crate)` · [lines 8–203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L8-L203)

```rust
pub(crate) fn prim_of(name: &str) -> Option<Prim>
```

*undocumented.*

**Used by** (2): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L217)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L462))  
**Calls** (10): [`BuilderOp`](clojure-analyzer-src-ast_rs), [`HostObjectOp`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`PrintOp`](clojure-analyzer-src-ast_rs), [`QueryOp`](clojure-analyzer-src-ast_rs), [`RefOp`](clojure-analyzer-src-ast_rs), [`RegexOp`](clojure-analyzer-src-ast_rs), [`StringOp`](clojure-analyzer-src-ast_rs), [`Kind`](clojure-analyzer-src-comprehension_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `binary_extremum`

**fn** · `pub(crate)` · [lines 211–217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L211-L217)

```rust
pub(crate) fn binary_extremum(name: &str, argc: usize) -> Option<Prim>
```

Returns the primitive for a binary `max`/`min` call (#471).

Only the two-argument call is a primitive: the one-argument and variadic
arities, and `max`/`min` as values, stay calls of the compiled core
functions. The caller must still rule out a local or a non-core global of
the same name.

**Used by** (1): `core_extremum_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L432))  
**Calls** (1): [`Prim`](clojure-analyzer-src-ast_rs)  

### `prim_value_arity`

**fn** · `pub(crate)` · [lines 222–370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L222-L370)

```rust
pub(crate) fn prim_value_arity(prim: Prim) -> Option<usize>
```

Returns the canonical arity when a primitive is used as a first-class value.

Variadic and synthesized primitives return `None`.

**Used by** (1): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L229))  
**Calls** (3): [`Prim`](clojure-analyzer-src-ast_rs), [`StringOp`](clojure-analyzer-src-ast_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `check_prim_arity`

**fn** · `pub(crate)` · [lines 372–499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L372-L499)

```rust
pub(crate) fn check_prim_arity(prim: Prim, n: usize, span: Span) -> Result<(), Diagnostic>
```

*undocumented.*

**Used by** (1): `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L470](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L470))  
**Calls** (7): [`Prim`](clojure-analyzer-src-ast_rs), [`StringOp`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `unsupported`

**fn** · `pub(crate)` · [lines 501–505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L501-L505)

```rust
pub(crate) fn unsupported(msg: impl Into<String>, span: Span) -> Diagnostic
```

*undocumented.*

**Calls** (5): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `unsupported_literal`

**fn** · `pub(crate)` · [lines 508–513](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L508-L513)

```rust
pub(crate) fn unsupported_literal(form: &clojure_syntax::Form, span: Span) -> Diagnostic
```

Rejects a structural literal without a native representation or engine.

**Used by** (1): `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L176))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`kind`](clojure-syntax-src-lib_rs)
