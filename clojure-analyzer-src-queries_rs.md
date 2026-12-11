# `src/compiler/clojure-analyzer/src/queries.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [queries.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/queries.rs) · **Language:** Rust · **Lines:** 51 · **Functions:** 1 (1 documented)

## Overview

`satisfies?` for native protocols (issue #290).

Protocols are compile-time constructs whose methods have numeric ids. A call
`(satisfies? P x)` resolves `P` to the id of its first method and lowers to the
runtime query `cljn_satisfies(id, x)`, which is true when `x`'s runtime type (or
nil) has an implementation of that method, as `extend-type`, `extend-protocol`
and inline `defrecord` methods register them. Like the JVM, a protocol is
satisfied as a whole: implementing its first method is taken as implementing it.

## At a glance

- **Defines:** 1 method
- **Used by:** [analysis.rs](clojure-analyzer-src-analysis_rs) (1)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (4), [lib.rs](clojure-syntax-src-lib_rs) (3), [lib.rs](clojure-diagnostics-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/queries.rs#L24) | method | `crate::analysis::Analyzer::analyze_satisfies` | Lowers `(satisfies? |

## Items

### `crate::analysis::Analyzer::analyze_satisfies`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 24–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/queries.rs#L24-L49)

```rust
pub(crate) fn analyze_satisfies(
    &mut self,
    args: &[SForm],
    span: Span,
) -> Result<Ast, Diagnostic>
```

Lowers `(satisfies? Protocol x)`.

#### Errors

Returns E0100 for a wrong argument count or a first argument that does not
name a protocol with methods; analysis errors of `x` propagate.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L362))  
**Calls** (9): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`QueryOp`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
