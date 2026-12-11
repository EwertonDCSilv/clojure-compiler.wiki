# `src/compiler/clojure-codegen/src/ir_adapter.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [ir_adapter.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter.rs) · **Language:** Rust · **Lines:** 94 · **Functions:** 1 (1 documented)

## Overview

Analyzer-AST adapter for the optional compiler-owned optimization IR.

The first delivered slice lowers pure scalar islands to `clojure-ir`, runs
the verified local profile, and materializes proven constants back into the
analyzer program before the existing Cranelift lowering. Every AST variant is
traversed, while unsupported or effectful regions remain byte-for-byte
equivalent to the direct path. Full function CFG lowering remains tracked by
ADR-0014.

`optimize_program` is the single entry point and orchestrates four
independent passes, split by responsibility and invariant: `scalar_lowering`
(constant-folds pure scalar islands through `clojure-ir`), `escape`
(finds functions taken as a value, for `facts` to treat conservatively),
`facts` (an interprocedural fixed point proving which method parameters
are always called with a fixnum), and `specialization` (rewrites AST
primitive calls proven fixnum-only to their specialized form). Pass order
is fixed: scalar folding first, then fact inference (which depends on
`escape`), then specialization (applied both per-method with its proven
parameter environment, and once more over `main_body` with an empty one).

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter.rs#L39) | fn | `optimize_program` | Clones and conservatively optimizes every expression in a program. |

## Items

### `optimize_program`

**fn** · `pub(crate)` · [lines 39–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter.rs#L39-L89)

```rust
pub(super) fn optimize_program(program: &Program) -> Result<Program, Diagnostic>
```

Clones and conservatively optimizes every expression in a program.
