# `src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src/ir_adapter](clojure-codegen-src-ir_adapter) · **Source:** [scalar_lowering.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs) · **Language:** Rust · **Lines:** 261 · **Functions:** 5 (5 documented)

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
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L26) | fn | `optimize_ast` | Constant-folds every pure scalar sub-expression of `ast` and returns the rewritten tree. |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L117) | fn | `optimize_many` | Applies `optimize_ast` to each expression, stopping at the first error. |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L125) | fn | `optimize_scalar` | Lowers one scalar expression into a single-block IR function, runs the verified safe pipeline, and replaces the expression with a literal when the returned val… |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L160) | fn | `lower_scalar` | Appends IR for a fixnum, boolean or `nil` literal, or for a supported primitive over such operands, and returns its value; `None` if any part cannot be represe… |
| [191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L191) | fn | `lower_primitive` | Lowers `inc`, `dec`, `not` and the binary arithmetic and comparison primitives to IR unary or binary instructions with their result representation. |

## Items

### `optimize_ast`

**fn** · `pub(crate)` · [lines 26–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L26-L114)

```rust
pub(crate) fn optimize_ast(ast: Ast) -> Result<Ast, Diagnostic>
```

Constant-folds every pure scalar sub-expression of `ast` and returns the
rewritten tree.

The traversal visits every variant. A sub-expression that `lower_scalar` can
represent is folded with `optimize_scalar`; everything else is rebuilt
unchanged around its optimized children.

#### Errors

Returns `E0120` if the optimization IR fails verification, which indicates a
compiler bug.

**Used by** (1): `optimize_program` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter.rs#L43))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`optimize_many`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`optimize_scalar`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (3): `folds_a_nested_checked_scalar_island` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L20)), `preserves_the_runtime_slow_path_when_fixnum_folding_would_overflow` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L27)), `simplifies_only_a_proven_constant_branch` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L39))  

### `optimize_many`

**fn** · `pub(in ::ir_adapter::scalar_lowering)` · [lines 117–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L117-L119)

```rust
fn optimize_many(expressions: Vec<Ast>) -> Result<Vec<Ast>, Diagnostic>
```

Applies `optimize_ast` to each expression, stopping at the first error.

**Used by** (1): `optimize_ast` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L28))  
**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `optimize_scalar`

**fn** · `pub(in ::ir_adapter::scalar_lowering)` · [lines 125–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L125-L155)

```rust
fn optimize_scalar(ast: Ast) -> Result<Ast, Diagnostic>
```

Lowers one scalar expression into a single-block IR function, runs the
verified safe pipeline, and replaces the expression with a literal when the
returned value folded to a constant. Otherwise the original expression is
kept.

**Used by** (1): `optimize_ast` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L113))  
**Calls** (10): [`Ast`](clojure-analyzer-src-ast_rs), [`lower_scalar`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`FunctionBuilder`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`run_safe_pipeline`](clojure-ir-src-passes_rs)  

### `lower_scalar`

**fn** · `pub(in ::ir_adapter::scalar_lowering)` · [lines 160–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L160-L186)

```rust
fn lower_scalar(ast: &Ast, builder: &mut FunctionBuilder) -> Option<ValueId>
```

Appends IR for a fixnum, boolean or `nil` literal, or for a supported
primitive over such operands, and returns its value; `None` if any part cannot
be represented.

**Used by** (2): `optimize_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L127)), `lower_primitive` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L206))  
**Calls** (12): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`lower_primitive`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  

### `lower_primitive`

**fn** · `pub(in ::ir_adapter::scalar_lowering)` · [lines 191–260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L191-L260)

```rust
fn lower_primitive(
    primitive: Prim,
    arguments: &[Ast],
    builder: &mut FunctionBuilder,
) -> Option<ValueId>
```

Lowers `inc`, `dec`, `not` and the binary arithmetic and comparison
primitives to IR unary or binary instructions with their result
representation. Returns `None` for other primitives or arities.

**Used by** (1): `lower_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L183))  
**Calls** (11): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`lower_scalar`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`BinaryOp`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`UnaryOp`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs)
