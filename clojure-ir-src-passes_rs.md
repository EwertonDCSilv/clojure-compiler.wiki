# `src/compiler/clojure-ir/src/passes.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [passes.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs) · **Language:** Rust · **Lines:** 373 · **Functions:** 10 (1 documented)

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
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L9) | const | `FIXNUM_MIN` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L10) | const | `FIXNUM_MAX` | *undocumented* |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L14) | struct | `PassReport` | Structural changes made by the safe local pipeline. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L27) | fn | `run_safe_pipeline` | Runs verified local optimizations and plans roots after transformations. |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L81) | fn | `remove_unreachable_blocks` | *undocumented* |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L116) | fn | `fold_constants` | *undocumented* |
| [153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L153) | fn | `fold_unary` | *undocumented* |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L168) | fn | `fold_binary` | *undocumented* |
| [203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L203) | fn | `propagate_copies` | *undocumented* |
| [234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L234) | fn | `eliminate_common_subexpressions` | *undocumented* |
| [279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L279) | fn | `simplify_constant_branches` | *undocumented* |
| [323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L323) | fn | `eliminate_dead_code` | *undocumented* |
| [365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L365) | fn | `rewrite_uses` | *undocumented* |

## Items

### `FIXNUM_MIN`

**const** · `pub(in ::passes)` · [lines 9–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L9)

```rust
const FIXNUM_MIN: i64
```

*undocumented.*

**Used by** (2): `fold_unary` in [passes.rs](clojure-ir-src-passes_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L158)), `fold_binary` in [passes.rs](clojure-ir-src-passes_rs) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L170))  

### `FIXNUM_MAX`

**const** · `pub(in ::passes)` · [lines 10–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L10)

```rust
const FIXNUM_MAX: i64
```

*undocumented.*

**Used by** (2): `fold_unary` in [passes.rs](clojure-ir-src-passes_rs) ([L155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L155)), `fold_binary` in [passes.rs](clojure-ir-src-passes_rs) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L170))  

### `PassReport`

**struct** · `pub` · [lines 14–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L14-L21)

```rust
pub struct PassReport
```

Structural changes made by the safe local pipeline.

**Used by** (2): `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L21)), `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L27))  

| Member | Description |
| --- | --- |
| `changed_passes` | Names of passes that changed the function, in execution order. |
| `removed_instructions` | Total removed instructions. |
| `removed_blocks` | Total removed unreachable blocks. |

### `run_safe_pipeline`

**fn** · `pub` · [lines 27–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L27-L79)

```rust
pub fn run_safe_pipeline(function: &mut Function) -> Result<PassReport, crate::VerifyError>
```

Runs verified local optimizations and plans roots after transformations.

The initial profile deliberately excludes LICM and guard elimination until
their independent semantic and Cormen gates are available.

**Used by** (1): `optimize_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L116))  
**Calls** (10): [`plan_roots`](clojure-ir-src-analysis_rs), [`PassReport`](clojure-ir-src-passes_rs), [`eliminate_common_subexpressions`](clojure-ir-src-passes_rs), [`eliminate_dead_code`](clojure-ir-src-passes_rs), [`fold_constants`](clojure-ir-src-passes_rs), [`propagate_copies`](clojure-ir-src-passes_rs), [`remove_unreachable_blocks`](clojure-ir-src-passes_rs), [`simplify_constant_branches`](clojure-ir-src-passes_rs), [`VerifyError`](clojure-ir-src-verify_rs), [`verify_function`](clojure-ir-src-verify_rs)  
**Exercised by tests** (15): `safe_pipeline_folds_constants_and_is_idempotent` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L164)), `checked_folding_preserves_fixnum_overflow_operation` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L196)), `dce_keeps_unused_io_and_removes_unused_pure_values` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L231)), `root_planner_covers_heap_values_live_at_safepoints` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L261)), `simplify_cfg_removes_a_provably_unreachable_block` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L34)), `simplify_cfg_leaves_a_fully_reachable_diamond_untouched` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L83)), `copy_propagation_removes_a_pure_copy_and_rewrites_its_use` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L112)), `copy_propagation_is_a_no_op_without_copy_instructions` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L152)), `local_cse_merges_a_duplicate_pure_binary_expression` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L214)), `local_cse_never_merges_impure_instructions_even_when_syntactically_identical` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L257)), `branch_simplification_folds_a_true_constant_condition_to_the_then_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L301)), `branch_simplification_folds_a_false_constant_condition_to_the_else_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L314)) and 3 more  

### `remove_unreachable_blocks`

**fn** · `pub(in ::passes)` · [lines 81–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L81-L114)

```rust
fn remove_unreachable_blocks(function: &mut Function) -> usize
```

*undocumented.*

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L31))  
**Calls** (4): [`block`](clojure-ir-src-model_rs), [`successors`](clojure-ir-src-model_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `fold_constants`

**fn** · `pub(in ::passes)` · [lines 116–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L116-L151)

```rust
fn fold_constants(function: &mut Function) -> bool
```

*undocumented.*

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L38))  
**Calls** (7): [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs), [`fold_binary`](clojure-ir-src-passes_rs), [`fold_unary`](clojure-ir-src-passes_rs)  

### `fold_unary`

**fn** · `pub(in ::passes)` · [lines 153–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L153-L166)

```rust
fn fold_unary(operation: UnaryOp, value: &Constant) -> Option<Constant>
```

*undocumented.*

**Used by** (1): `fold_constants` in [passes.rs](clojure-ir-src-passes_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L131))  
**Calls** (4): [`Constant`](clojure-ir-src-model_rs), [`UnaryOp`](clojure-ir-src-model_rs), [`FIXNUM_MAX`](clojure-ir-src-passes_rs), [`FIXNUM_MIN`](clojure-ir-src-passes_rs)  

### `fold_binary`

**fn** · `pub(in ::passes)` · [lines 168–201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L168-L201)

```rust
fn fold_binary(operation: BinaryOp, left: &Constant, right: &Constant) -> Option<Constant>
```

*undocumented.*

**Used by** (1): `fold_constants` in [passes.rs](clojure-ir-src-passes_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L135))  
**Calls** (4): [`BinaryOp`](clojure-ir-src-model_rs), [`Constant`](clojure-ir-src-model_rs), [`FIXNUM_MAX`](clojure-ir-src-passes_rs), [`FIXNUM_MIN`](clojure-ir-src-passes_rs)  

### `propagate_copies`

**fn** · `pub(in ::passes)` · [lines 203–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L203-L232)

```rust
fn propagate_copies(function: &mut Function) -> usize
```

*undocumented.*

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L43))  
**Calls** (3): [`InstructionKind`](clojure-ir-src-model_rs), [`is_pure`](clojure-ir-src-model_rs), [`rewrite_uses`](clojure-ir-src-passes_rs)  

### `eliminate_common_subexpressions`

**fn** · `pub(in ::passes)` · [lines 234–277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L234-L277)

```rust
fn eliminate_common_subexpressions(function: &mut Function) -> usize
```

*undocumented.*

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L50))  
**Calls** (6): [`Constant`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`is_pure`](clojure-ir-src-model_rs), [`rewrite_uses`](clojure-ir-src-passes_rs)  

### `simplify_constant_branches`

**fn** · `pub(in ::passes)` · [lines 279–321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L279-L321)

```rust
fn simplify_constant_branches(function: &mut Function) -> bool
```

*undocumented.*

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L57))  
**Calls** (3): [`Constant`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs)  

### `eliminate_dead_code`

**fn** · `pub(in ::passes)` · [lines 323–363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L323-L363)

```rust
fn eliminate_dead_code(function: &mut Function) -> usize
```

*undocumented.*

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L64))  
**Calls** (1): [`is_pure`](clojure-ir-src-model_rs)  

### `rewrite_uses`

**fn** · `pub(in ::passes)` · [lines 365–372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L365-L372)

```rust
fn rewrite_uses(function: &mut Function, replacements: &BTreeMap<ValueId, ValueId>)
```

*undocumented.*

**Used by** (2): `propagate_copies` in [passes.rs](clojure-ir-src-passes_rs) ([L217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L217)), `eliminate_common_subexpressions` in [passes.rs](clojure-ir-src-passes_rs) ([L261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L261))  
**Calls** (1): [`ValueId`](clojure-ir-src-model_rs)
