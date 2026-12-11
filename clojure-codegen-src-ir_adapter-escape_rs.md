# `src/compiler/clojure-codegen/src/ir_adapter/escape.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src/ir_adapter](clojure-codegen-src-ir_adapter) · **Source:** [escape.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/escape.rs) · **Language:** Rust · **Lines:** 107 · **Functions:** 2 (2 documented)

## Overview

Escape analysis: collects the set of top-level function names that are
ever taken as a value (referenced as `FnRef` or captured by a closure)
rather than only called directly by name. `facts` treats an escaped
function's parameter representations as unknown, since indirect callers
are not visible to the interprocedural fact-collection walk.

## At a glance

- **Defines:** 2 fn
- **Used by:** [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) (1)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/escape.rs#L15) | fn | `escaped_functions` | Returns the names of top-level functions that are used as values anywhere in `program`: referenced by `FnRef` or created as a closure by `MakeFn`. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/escape.rs#L29) | fn | `collect_escaped_functions` | Walks `ast` recursively and adds every function taken as a value to `escaped`. |

## Items

### `escaped_functions`

**fn** · `pub(crate)` · [lines 15–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/escape.rs#L15-L26)

```rust
pub(crate) fn escaped_functions(program: &Program) -> HashSet<String>
```

Returns the names of top-level functions that are used as values anywhere in
`program`: referenced by `FnRef` or created as a closure by `MakeFn`.

An escaped function can be called indirectly with arguments the fact analysis
cannot see, so its parameters are never specialized.

**Used by** (1): `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L42))  
**Calls** (2): [`Program`](clojure-analyzer-src-ast_rs), [`collect_escaped_functions`](clojure-codegen-src-ir_adapter-escape_rs)  

### `collect_escaped_functions`

**fn** · `pub(in ::ir_adapter::escape)` · [lines 29–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/escape.rs#L29-L106)

```rust
fn collect_escaped_functions(ast: &Ast, escaped: &mut HashSet<String>)
```

Walks `ast` recursively and adds every function taken as a value to `escaped`.

**Used by** (1): `escaped_functions` in [escape.rs](clojure-codegen-src-ir_adapter-escape_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/escape.rs#L19))  
**Calls** (1): [`Ast`](clojure-analyzer-src-ast_rs)
