# `src/compiler/clojure-ir/src/passes.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [passes.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs) · **Language:** Rust · **Lines:** 393 · **Functions:** 10 (10 documented)

## Overview

Deterministic conservative passes admitted to the initial local profile.

## At a glance

- **Defines:** 2 const, 10 fn, 1 struct
- **Entry points** (public or exported): `run_safe_pipeline`
- **Used by:** [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) (1), [lib.rs](clojure-ir-src-lib_rs) (1)
- **Depends on:** [model.rs](clojure-ir-src-model_rs) (23), [verify.rs](clojure-ir-src-verify_rs) (2), [lib.rs](clojure-span-src-lib_rs) (2), [analysis.rs](clojure-ir-src-analysis_rs) (1)
- **Exercised by tests in:** [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) (11), [ir_contract.rs](clojure-ir-tests-ir_contract_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L10) | const | `FIXNUM_MIN` | Smallest fixnum; folding never leaves the fixnum range. |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L12) | const | `FIXNUM_MAX` | Largest fixnum. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L16) | struct | `PassReport` | Structural changes made by the safe local pipeline. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L29) | fn | `run_safe_pipeline` | Runs verified local optimizations and plans roots after transformations. |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L84) | fn | `remove_unreachable_blocks` | Removes the blocks unreachable from the entry and returns how many. |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L121) | fn | `fold_constants` | Replaces copies and unary or binary operations of known constants with constants, in block order; returns whether anything changed. |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L160) | fn | `fold_unary` | Folds `inc` and `dec` that stay in the fixnum range, and `not` of a boolean or nil. |
| [177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L177) | fn | `fold_binary` | Folds checked arithmetic and ordering of two fixnums, and `=` of any two constants; a result outside the fixnum range is left unfolded. |
| [214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L214) | fn | `propagate_copies` | Replaces each use of a pure `Copy` result with its source and removes the copies; returns how many were removed. |
| [248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L248) | fn | `eliminate_common_subexpressions` | Within each block, replaces a pure instruction equal to an earlier one (same kind and representation) with the earlier result; constants and root stores are ke… |
| [295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L295) | fn | `simplify_constant_branches` | Turns a conditional branch on a constant into a jump: nil and false take the else edge, true and fixnums the then edge. |
| [341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L341) | fn | `eliminate_dead_code` | Removes pure instructions whose result is unused, repeating until none is left; returns how many were removed. |
| [385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L385) | fn | `rewrite_uses` | Renames the operands of every instruction and terminator through `replacements`. |

## Items

### `FIXNUM_MIN`

**const** · `pub(in ::passes)` · [lines 10–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L10)

```rust
const FIXNUM_MIN: i64
```

Smallest fixnum; folding never leaves the fixnum range.

**Used by** (2): `fold_unary` in [passes.rs](clojure-ir-src-passes_rs) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L165)), `fold_binary` in [passes.rs](clojure-ir-src-passes_rs) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L179))  

### `FIXNUM_MAX`

**const** · `pub(in ::passes)` · [lines 12–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L12)

```rust
const FIXNUM_MAX: i64
```

Largest fixnum. ABI: matches FIXNUM_MAX in runtime/00_types.c.

**Used by** (2): `fold_unary` in [passes.rs](clojure-ir-src-passes_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L162)), `fold_binary` in [passes.rs](clojure-ir-src-passes_rs) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L179))  

### `PassReport`

**struct** · `pub` · [lines 16–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L16-L23)

```rust
pub struct PassReport
```

Structural changes made by the safe local pipeline.

**Used by** (2): `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/lib.rs#L21)), `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L29))  

| Member | Description |
| --- | --- |
| `changed_passes` | Names of passes that changed the function, in execution order. |
| `removed_instructions` | Total removed instructions. |
| `removed_blocks` | Total removed unreachable blocks. |

### `run_safe_pipeline`

**fn** · `pub` · [lines 29–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L29-L81)

```rust
pub fn run_safe_pipeline(function: &mut Function) -> Result<PassReport, crate::VerifyError>
```

Runs verified local optimizations and plans roots after transformations.

The initial profile deliberately excludes LICM and guard elimination until
their independent semantic and Cormen gates are available.

**Used by** (1): `optimize_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L132))  
**Calls** (10): [`plan_roots`](clojure-ir-src-analysis_rs), [`PassReport`](clojure-ir-src-passes_rs), [`eliminate_common_subexpressions`](clojure-ir-src-passes_rs), [`eliminate_dead_code`](clojure-ir-src-passes_rs), [`fold_constants`](clojure-ir-src-passes_rs), [`propagate_copies`](clojure-ir-src-passes_rs), [`remove_unreachable_blocks`](clojure-ir-src-passes_rs), [`simplify_constant_branches`](clojure-ir-src-passes_rs), [`VerifyError`](clojure-ir-src-verify_rs), [`verify_function`](clojure-ir-src-verify_rs)  
**Exercised by tests** (15): `safe_pipeline_folds_constants_and_is_idempotent` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L164)), `checked_folding_preserves_fixnum_overflow_operation` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L196)), `dce_keeps_unused_io_and_removes_unused_pure_values` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L231)), `root_planner_covers_heap_values_live_at_safepoints` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L261)), `simplify_cfg_removes_a_provably_unreachable_block` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L34)), `simplify_cfg_leaves_a_fully_reachable_diamond_untouched` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L83)), `copy_propagation_removes_a_pure_copy_and_rewrites_its_use` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L112)), `copy_propagation_is_a_no_op_without_copy_instructions` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L152)), `local_cse_merges_a_duplicate_pure_binary_expression` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L214)), `local_cse_never_merges_impure_instructions_even_when_syntactically_identical` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L257)), `branch_simplification_folds_a_true_constant_condition_to_the_then_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L301)), `branch_simplification_folds_a_false_constant_condition_to_the_else_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L314)) and 3 more  

### `remove_unreachable_blocks`

**fn** · `pub(in ::passes)` · [lines 84–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L84-L117)

```rust
fn remove_unreachable_blocks(function: &mut Function) -> usize
```

Removes the blocks unreachable from the entry and returns how many.

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L33))  
**Calls** (4): [`block`](clojure-ir-src-model_rs), [`successors`](clojure-ir-src-model_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `fold_constants`

**fn** · `pub(in ::passes)` · [lines 121–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L121-L156)

```rust
fn fold_constants(function: &mut Function) -> bool
```

Replaces copies and unary or binary operations of known constants with
constants, in block order; returns whether anything changed.

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L40))  
**Calls** (7): [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs), [`fold_binary`](clojure-ir-src-passes_rs), [`fold_unary`](clojure-ir-src-passes_rs)  

### `fold_unary`

**fn** · `pub(in ::passes)` · [lines 160–173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L160-L173)

```rust
fn fold_unary(operation: UnaryOp, value: &Constant) -> Option<Constant>
```

Folds `inc` and `dec` that stay in the fixnum range, and `not` of a boolean
or nil.

**Used by** (1): `fold_constants` in [passes.rs](clojure-ir-src-passes_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L136))  
**Calls** (4): [`Constant`](clojure-ir-src-model_rs), [`UnaryOp`](clojure-ir-src-model_rs), [`FIXNUM_MAX`](clojure-ir-src-passes_rs), [`FIXNUM_MIN`](clojure-ir-src-passes_rs)  

### `fold_binary`

**fn** · `pub(in ::passes)` · [lines 177–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L177-L210)

```rust
fn fold_binary(operation: BinaryOp, left: &Constant, right: &Constant) -> Option<Constant>
```

Folds checked arithmetic and ordering of two fixnums, and `=` of any two
constants; a result outside the fixnum range is left unfolded.

**Used by** (1): `fold_constants` in [passes.rs](clojure-ir-src-passes_rs) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L140))  
**Calls** (4): [`BinaryOp`](clojure-ir-src-model_rs), [`Constant`](clojure-ir-src-model_rs), [`FIXNUM_MAX`](clojure-ir-src-passes_rs), [`FIXNUM_MIN`](clojure-ir-src-passes_rs)  

### `propagate_copies`

**fn** · `pub(in ::passes)` · [lines 214–243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L214-L243)

```rust
fn propagate_copies(function: &mut Function) -> usize
```

Replaces each use of a pure `Copy` result with its source and removes the
copies; returns how many were removed.

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L45))  
**Calls** (3): [`InstructionKind`](clojure-ir-src-model_rs), [`is_pure`](clojure-ir-src-model_rs), [`rewrite_uses`](clojure-ir-src-passes_rs)  

### `eliminate_common_subexpressions`

**fn** · `pub(in ::passes)` · [lines 248–291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L248-L291)

```rust
fn eliminate_common_subexpressions(function: &mut Function) -> usize
```

Within each block, replaces a pure instruction equal to an earlier one (same
kind and representation) with the earlier result; constants and root stores
are kept. Returns how many instructions were removed.

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L52))  
**Calls** (6): [`Constant`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`is_pure`](clojure-ir-src-model_rs), [`rewrite_uses`](clojure-ir-src-passes_rs)  

### `simplify_constant_branches`

**fn** · `pub(in ::passes)` · [lines 295–337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L295-L337)

```rust
fn simplify_constant_branches(function: &mut Function) -> bool
```

Turns a conditional branch on a constant into a jump: nil and false take the
else edge, true and fixnums the then edge.

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L59))  
**Calls** (3): [`Constant`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs)  

### `eliminate_dead_code`

**fn** · `pub(in ::passes)` · [lines 341–381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L341-L381)

```rust
fn eliminate_dead_code(function: &mut Function) -> usize
```

Removes pure instructions whose result is unused, repeating until none is
left; returns how many were removed.

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L66))  
**Calls** (1): [`is_pure`](clojure-ir-src-model_rs)  

### `rewrite_uses`

**fn** · `pub(in ::passes)` · [lines 385–392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L385-L392)

```rust
fn rewrite_uses(function: &mut Function, replacements: &BTreeMap<ValueId, ValueId>)
```

Renames the operands of every instruction and terminator through
`replacements`.

**Used by** (2): `propagate_copies` in [passes.rs](clojure-ir-src-passes_rs) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L228)), `eliminate_common_subexpressions` in [passes.rs](clojure-ir-src-passes_rs) ([L275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L275))  
**Calls** (1): [`ValueId`](clojure-ir-src-model_rs)
