# `src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src/ir_adapter](clojure-codegen-src-ir_adapter) · **Source:** [scalar_lowering.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs) · **Language:** Rust · **Lines:** 239 · **Functions:** 5 (0 documented)

## Overview

Pure scalar constant folding through `clojure-ir`: lowers a self-contained
scalar expression (fixnum/boolean/nil literals and arithmetic/comparison
primitives over them) into a one-block IR function, runs the verified
local optimization profile, and reads back a proven constant when the
whole expression folded to one. Any expression `lower_scalar` cannot
represent is left untouched by the caller.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L15) | fn | `optimize_ast` | *undocumented* |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L105) | fn | `optimize_many` | *undocumented* |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L109) | fn | `optimize_scalar` | *undocumented* |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L141) | fn | `lower_scalar` | *undocumented* |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L169) | fn | `lower_primitive` | *undocumented* |

## Items

### `optimize_ast`

**fn** · `pub(crate)` · [lines 15–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L15-L103)

```rust
pub(crate) fn optimize_ast(ast: Ast) -> Result<Ast, Diagnostic>
```

*undocumented.*

### `optimize_many`

**fn** · `pub(in ::ir_adapter::scalar_lowering)` · [lines 105–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L105-L107)

```rust
fn optimize_many(expressions: Vec<Ast>) -> Result<Vec<Ast>, Diagnostic>
```

*undocumented.*

### `optimize_scalar`

**fn** · `pub(in ::ir_adapter::scalar_lowering)` · [lines 109–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L109-L139)

```rust
fn optimize_scalar(ast: Ast) -> Result<Ast, Diagnostic>
```

*undocumented.*

### `lower_scalar`

**fn** · `pub(in ::ir_adapter::scalar_lowering)` · [lines 141–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L141-L167)

```rust
fn lower_scalar(ast: &Ast, builder: &mut FunctionBuilder) -> Option<ValueId>
```

*undocumented.*

### `lower_primitive`

**fn** · `pub(in ::ir_adapter::scalar_lowering)` · [lines 169–238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L169-L238)

```rust
fn lower_primitive(
    primitive: Prim,
    arguments: &[Ast],
    builder: &mut FunctionBuilder,
) -> Option<ValueId>
```

*undocumented.*
