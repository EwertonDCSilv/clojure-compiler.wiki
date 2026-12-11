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

## At a glance

- **Defines:** 5 fn
- **Used by:** [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) (1)
- **Depends on:** [model.rs](clojure-ir-src-model_rs) (15), [ast.rs](clojure-analyzer-src-ast_rs) (8), [builder.rs](clojure-ir-src-builder_rs) (6), [lib.rs](clojure-diagnostics-src-lib_rs) (4), [passes.rs](clojure-ir-src-passes_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) (3)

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

**Used by** (1): `optimize_program` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter.rs#L43))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`optimize_many`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`optimize_scalar`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (3): `folds_a_nested_checked_scalar_island` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L20)), `preserves_the_runtime_slow_path_when_fixnum_folding_would_overflow` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L27)), `simplifies_only_a_proven_constant_branch` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L39))  

### `optimize_many`

**fn** · `pub(in ::ir_adapter::scalar_lowering)` · [lines 105–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L105-L107)

```rust
fn optimize_many(expressions: Vec<Ast>) -> Result<Vec<Ast>, Diagnostic>
```

*undocumented.*

**Used by** (1): `optimize_ast` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L17))  
**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `optimize_scalar`

**fn** · `pub(in ::ir_adapter::scalar_lowering)` · [lines 109–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L109-L139)

```rust
fn optimize_scalar(ast: Ast) -> Result<Ast, Diagnostic>
```

*undocumented.*

**Used by** (1): `optimize_ast` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L102))  
**Calls** (10): [`Ast`](clojure-analyzer-src-ast_rs), [`lower_scalar`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`FunctionBuilder`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`run_safe_pipeline`](clojure-ir-src-passes_rs)  

### `lower_scalar`

**fn** · `pub(in ::ir_adapter::scalar_lowering)` · [lines 141–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L141-L167)

```rust
fn lower_scalar(ast: &Ast, builder: &mut FunctionBuilder) -> Option<ValueId>
```

*undocumented.*

**Used by** (2): `optimize_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L111)), `lower_primitive` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L184))  
**Calls** (12): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`lower_primitive`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  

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

**Used by** (1): `lower_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L164))  
**Calls** (11): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`lower_scalar`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`BinaryOp`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`UnaryOp`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs)
