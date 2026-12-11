# `src/compiler/clojure-codegen/src/ir_adapter/escape.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src/ir_adapter](clojure-codegen-src-ir_adapter) · **Source:** [escape.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/escape.rs) · **Language:** Rust · **Lines:** 101 · **Functions:** 2 (0 documented)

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
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/escape.rs#L10) | fn | `escaped_functions` | *undocumented* |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/escape.rs#L23) | fn | `collect_escaped_functions` | *undocumented* |

## Items

### `escaped_functions`

**fn** · `pub(crate)` · [lines 10–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/escape.rs#L10-L21)

```rust
pub(crate) fn escaped_functions(program: &Program) -> HashSet<String>
```

*undocumented.*

**Used by** (1): `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L26))  
**Calls** (2): [`Program`](clojure-analyzer-src-ast_rs), [`collect_escaped_functions`](clojure-codegen-src-ir_adapter-escape_rs)  

### `collect_escaped_functions`

**fn** · `pub(in ::ir_adapter::escape)` · [lines 23–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/escape.rs#L23-L100)

```rust
fn collect_escaped_functions(ast: &Ast, escaped: &mut HashSet<String>)
```

*undocumented.*

**Used by** (1): `escaped_functions` in [escape.rs](clojure-codegen-src-ir_adapter-escape_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/escape.rs#L14))  
**Calls** (1): [`Ast`](clojure-analyzer-src-ast_rs)
