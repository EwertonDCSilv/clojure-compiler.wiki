# `src/compiler/clojure-ir/tests/ir_gaps.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/tests](clojure-ir-tests) · **Source:** [ir_gaps.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs) · **Language:** Rust · **Lines:** 915 · **Functions:** 12 (1 documented)

## Overview

Closes coverage gaps left in `passes.rs`, `verify.rs`, and `print.rs` (issue #117):
a positive/negative matrix per pass, a wider verifier diagnostic matrix, and
printer snapshots for every instruction and terminator kind. This file adds no
new pass, optimization, or output; it only characterizes existing behavior.

## At a glance

- **Defines:** 12 fn, 28 test
- **Depends on:** [model.rs](clojure-ir-src-model_rs) (137), [builder.rs](clojure-ir-src-builder_rs) (77), [verify.rs](clojure-ir-src-verify_rs) (13), [passes.rs](clojure-ir-src-passes_rs) (11), [lib.rs](clojure-span-src-lib_rs) (11), [print.rs](clojure-ir-src-print_rs) (7)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L17) | fn | `entry_returns_and_leaves_a_block_unreachable` | *undocumented* |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L31) | test | `simplify_cfg_removes_a_provably_unreachable_block` | *test; its name states the checked behavior* |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L40) | fn | `diamond_with_runtime_condition` | *undocumented* |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L80) | test | `simplify_cfg_leaves_a_fully_reachable_diamond_untouched` | *test; its name states the checked behavior* |
| [88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L88) | fn | `value_defined_then_copied_and_used_via_copy` | *undocumented* |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L110) | test | `copy_propagation_removes_a_pure_copy_and_rewrites_its_use` | *test; its name states the checked behavior* |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L121) | fn | `two_constants_added` | *undocumented* |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L150) | test | `copy_propagation_is_a_no_op_without_copy_instructions` | *test; its name states the checked behavior* |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L156) | fn | `duplicate_pure_binary_expressions` | *undocumented* |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L211) | test | `local_cse_merges_a_duplicate_pure_binary_expression` | *test; its name states the checked behavior* |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L219) | fn | `duplicate_impure_runtime_calls` | *undocumented* |
| [254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L254) | test | `local_cse_never_merges_impure_instructions_even_when_syntactically_identical` | *test; its name states the checked behavior* |
| [262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L262) | fn | `cond_branch_on_constant` | *undocumented* |
| [299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L299) | test | `branch_simplification_folds_a_true_constant_condition_to_the_then_edge` | *test; its name states the checked behavior* |
| [312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L312) | test | `branch_simplification_folds_a_false_constant_condition_to_the_else_edge` | *test; its name states the checked behavior* |
| [324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L324) | fn | `cond_branch_on_runtime_condition` | *undocumented* |
| [364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L364) | test | `branch_simplification_leaves_a_dynamic_condition_untouched` | *test; its name states the checked behavior* |
| [371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L371) | fn | `chain_of_dead_pure_values` | *undocumented* |
| [402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L402) | test | `effect_aware_dce_iteratively_removes_a_chain_of_dead_pure_values` | *test; its name states the checked behavior* |
| [410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L410) | fn | `no_dead_values_present` | *undocumented* |
| [423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L423) | test | `effect_aware_dce_is_a_no_op_when_every_pure_value_is_used` | *test; its name states the checked behavior* |
| [436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L436) | test | `verifier_rejects_a_duplicated_block_id` | *test; its name states the checked behavior* |
| [445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L445) | test | `verifier_rejects_a_missing_entry_block` | *test; its name states the checked behavior* |
| [453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L453) | test | `verifier_rejects_a_value_defined_more_than_once` | *test; its name states the checked behavior* |
| [463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L463) | test | `verifier_rejects_a_result_without_a_representation` | *test; its name states the checked behavior* |
| [473](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L473) | test | `verifier_rejects_a_runtime_call_with_an_empty_symbol` | *test; its name states the checked behavior* |
| [490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L490) | test | `verifier_rejects_a_branch_to_a_nonexistent_block` | *test; its name states the checked behavior* |
| [501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L501) | test | `verifier_rejects_incompatible_representations_across_a_branch_edge` | *test; its name states the checked behavior* |
| [527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L527) | test | `verifier_rejects_a_duplicated_root_slot` | *test; its name states the checked behavior* |
| [562](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L562) | test | `verifier_rejects_a_root_slot_assigned_to_an_immediate_value` | *test; its name states the checked behavior* |
| [586](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L586) | test | `verifier_rejects_a_missing_root_for_a_value_live_at_a_safepoint` | *test; its name states the checked behavior* |
| [619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L619) | test | `verifier_rejects_a_use_not_dominated_by_its_definition` | *test; its name states the checked behavior* |
| [654](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L654) | fn | `loop_with_join_and_back_edge` | A loop header block receiving a counter through its parameter from two predecessors (the preheader and its own back edge), exercising loops, phi-like joins, an… |
| [710](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L710) | test | `verifier_accepts_a_self_looping_block_with_a_block_parameter` | *test; its name states the checked behavior* |
| [721](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L721) | test | `printer_renders_every_instruction_kind_deterministically` | *test; its name states the checked behavior* |
| [840](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L840) | test | `printer_renders_a_throw_terminator` | *test; its name states the checked behavior* |
| [857](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L857) | test | `printer_renders_an_unreachable_terminator_by_default` | *test; its name states the checked behavior* |
| [867](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L867) | test | `printer_renders_block_parameters_and_a_branch_join` | *test; its name states the checked behavior* |
| [890](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L890) | test | `printer_concatenates_multiple_functions_in_module_order` | *test; its name states the checked behavior* |
| [913](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L913) | fn | `second` | *undocumented* |

## Items

### `entry_returns_and_leaves_a_block_unreachable`

**fn** · `private` · [lines 17–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L17-L28)

```rust
fn entry_returns_and_leaves_a_block_unreachable() -> Function
```

*undocumented.*

**Calls** (10): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`create_block`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `simplify_cfg_removes_a_provably_unreachable_block` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L32))  

### `simplify_cfg_removes_a_provably_unreachable_block`

**test** · `private` · [lines 31–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L31-L38)

```rust
fn simplify_cfg_removes_a_provably_unreachable_block()
```

*test; its name states the checked behavior.*

**Calls** (3): [`run_safe_pipeline`](clojure-ir-src-passes_rs), [`entry_returns_and_leaves_a_block_unreachable`](clojure-ir-tests-ir_gaps_rs), [`len`](clojure-span-src-lib_rs)  

### `diamond_with_runtime_condition`

**fn** · `private` · [lines 40–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L40-L77)

```rust
fn diamond_with_runtime_condition() -> Function
```

*undocumented.*

**Calls** (11): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `simplify_cfg_leaves_a_fully_reachable_diamond_untouched` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L81))  

### `simplify_cfg_leaves_a_fully_reachable_diamond_untouched`

**test** · `private` · [lines 80–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L80-L86)

```rust
fn simplify_cfg_leaves_a_fully_reachable_diamond_untouched()
```

*test; its name states the checked behavior.*

**Calls** (3): [`run_safe_pipeline`](clojure-ir-src-passes_rs), [`diamond_with_runtime_condition`](clojure-ir-tests-ir_gaps_rs), [`len`](clojure-span-src-lib_rs)  

### `value_defined_then_copied_and_used_via_copy`

**fn** · `private` · [lines 88–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L88-L107)

```rust
fn value_defined_then_copied_and_used_via_copy() -> Function
```

*undocumented.*

**Calls** (8): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `copy_propagation_removes_a_pure_copy_and_rewrites_its_use` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L111))  

### `copy_propagation_removes_a_pure_copy_and_rewrites_its_use`

**test** · `private` · [lines 110–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L110-L119)

```rust
fn copy_propagation_removes_a_pure_copy_and_rewrites_its_use()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Terminator`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`run_safe_pipeline`](clojure-ir-src-passes_rs), [`value_defined_then_copied_and_used_via_copy`](clojure-ir-tests-ir_gaps_rs), [`len`](clojure-span-src-lib_rs)  

### `two_constants_added`

**fn** · `private` · [lines 121–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L121-L147)

```rust
fn two_constants_added() -> Function
```

*undocumented.*

**Calls** (10): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`BinaryOp`](clojure-ir-src-model_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  
**Exercised by tests** (5): `copy_propagation_is_a_no_op_without_copy_instructions` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L151)), `verifier_rejects_a_duplicated_block_id` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L437](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L437)), `verifier_rejects_a_missing_entry_block` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L446)), `verifier_rejects_a_value_defined_more_than_once` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L454)), `verifier_rejects_a_result_without_a_representation` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L464))  

### `copy_propagation_is_a_no_op_without_copy_instructions`

**test** · `private` · [lines 150–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L150-L154)

```rust
fn copy_propagation_is_a_no_op_without_copy_instructions()
```

*test; its name states the checked behavior.*

**Calls** (2): [`run_safe_pipeline`](clojure-ir-src-passes_rs), [`two_constants_added`](clojure-ir-tests-ir_gaps_rs)  

### `duplicate_pure_binary_expressions`

**fn** · `private` · [lines 156–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L156-L208)

```rust
fn duplicate_pure_binary_expressions() -> Function
```

*undocumented.*

**Calls** (9): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`BinaryOp`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `local_cse_merges_a_duplicate_pure_binary_expression` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L212))  

### `local_cse_merges_a_duplicate_pure_binary_expression`

**test** · `private` · [lines 211–217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L211-L217)

```rust
fn local_cse_merges_a_duplicate_pure_binary_expression()
```

*test; its name states the checked behavior.*

**Calls** (3): [`run_safe_pipeline`](clojure-ir-src-passes_rs), [`duplicate_pure_binary_expressions`](clojure-ir-tests-ir_gaps_rs), [`len`](clojure-span-src-lib_rs)  

### `duplicate_impure_runtime_calls`

**fn** · `private` · [lines 219–251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L219-L251)

```rust
fn duplicate_impure_runtime_calls() -> Function
```

*undocumented.*

**Calls** (9): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`BinaryOp`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `local_cse_never_merges_impure_instructions_even_when_syntactically_identical` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L255))  

### `local_cse_never_merges_impure_instructions_even_when_syntactically_identical`

**test** · `private` · [lines 254–260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L254-L260)

```rust
fn local_cse_never_merges_impure_instructions_even_when_syntactically_identical()
```

*test; its name states the checked behavior.*

**Calls** (3): [`run_safe_pipeline`](clojure-ir-src-passes_rs), [`duplicate_impure_runtime_calls`](clojure-ir-tests-ir_gaps_rs), [`len`](clojure-span-src-lib_rs)  

### `cond_branch_on_constant`

**fn** · `private` · [lines 262–296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L262-L296)

```rust
fn cond_branch_on_constant(condition_value: bool) -> Function
```

*undocumented.*

**Calls** (11): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  
**Exercised by tests** (2): `branch_simplification_folds_a_true_constant_condition_to_the_then_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L300)), `branch_simplification_folds_a_false_constant_condition_to_the_else_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L313))  

### `branch_simplification_folds_a_true_constant_condition_to_the_then_edge`

**test** · `private` · [lines 299–309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L299-L309)

```rust
fn branch_simplification_folds_a_true_constant_condition_to_the_then_edge()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Module`](clojure-ir-src-model_rs), [`run_safe_pipeline`](clojure-ir-src-passes_rs), [`print_module`](clojure-ir-src-print_rs), [`cond_branch_on_constant`](clojure-ir-tests-ir_gaps_rs), [`len`](clojure-span-src-lib_rs)  

### `branch_simplification_folds_a_false_constant_condition_to_the_else_edge`

**test** · `private` · [lines 312–322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L312-L322)

```rust
fn branch_simplification_folds_a_false_constant_condition_to_the_else_edge()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Module`](clojure-ir-src-model_rs), [`run_safe_pipeline`](clojure-ir-src-passes_rs), [`print_module`](clojure-ir-src-print_rs), [`cond_branch_on_constant`](clojure-ir-tests-ir_gaps_rs), [`len`](clojure-span-src-lib_rs)  

### `cond_branch_on_runtime_condition`

**fn** · `private` · [lines 324–361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L324-L361)

```rust
fn cond_branch_on_runtime_condition() -> Function
```

*undocumented.*

**Calls** (11): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `branch_simplification_leaves_a_dynamic_condition_untouched` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L365))  

### `branch_simplification_leaves_a_dynamic_condition_untouched`

**test** · `private` · [lines 364–369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L364-L369)

```rust
fn branch_simplification_leaves_a_dynamic_condition_untouched()
```

*test; its name states the checked behavior.*

**Calls** (3): [`run_safe_pipeline`](clojure-ir-src-passes_rs), [`cond_branch_on_runtime_condition`](clojure-ir-tests-ir_gaps_rs), [`len`](clojure-span-src-lib_rs)  

### `chain_of_dead_pure_values`

**fn** · `private` · [lines 371–399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L371-L399)

```rust
fn chain_of_dead_pure_values() -> Function
```

*undocumented.*

**Calls** (10): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`UnaryOp`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `effect_aware_dce_iteratively_removes_a_chain_of_dead_pure_values` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L403))  

### `effect_aware_dce_iteratively_removes_a_chain_of_dead_pure_values`

**test** · `private` · [lines 402–408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L402-L408)

```rust
fn effect_aware_dce_iteratively_removes_a_chain_of_dead_pure_values()
```

*test; its name states the checked behavior.*

**Calls** (3): [`run_safe_pipeline`](clojure-ir-src-passes_rs), [`chain_of_dead_pure_values`](clojure-ir-tests-ir_gaps_rs), [`len`](clojure-span-src-lib_rs)  

### `no_dead_values_present`

**fn** · `private` · [lines 410–420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L410-L420)

```rust
fn no_dead_values_present() -> Function
```

*undocumented.*

**Calls** (9): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `effect_aware_dce_is_a_no_op_when_every_pure_value_is_used` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L424))  

### `effect_aware_dce_is_a_no_op_when_every_pure_value_is_used`

**test** · `private` · [lines 423–428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L423-L428)

```rust
fn effect_aware_dce_is_a_no_op_when_every_pure_value_is_used()
```

*test; its name states the checked behavior.*

**Calls** (3): [`run_safe_pipeline`](clojure-ir-src-passes_rs), [`no_dead_values_present`](clojure-ir-tests-ir_gaps_rs), [`len`](clojure-span-src-lib_rs)  

### `verifier_rejects_a_duplicated_block_id`

**test** · `private` · [lines 436–442](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L436-L442)

```rust
fn verifier_rejects_a_duplicated_block_id()
```

*test; its name states the checked behavior.*

**Calls** (2): [`verify_function`](clojure-ir-src-verify_rs), [`two_constants_added`](clojure-ir-tests-ir_gaps_rs)  

### `verifier_rejects_a_missing_entry_block`

**test** · `private` · [lines 445–450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L445-L450)

```rust
fn verifier_rejects_a_missing_entry_block()
```

*test; its name states the checked behavior.*

**Calls** (3): [`BlockId`](clojure-ir-src-model_rs), [`verify_function`](clojure-ir-src-verify_rs), [`two_constants_added`](clojure-ir-tests-ir_gaps_rs)  

### `verifier_rejects_a_value_defined_more_than_once`

**test** · `private` · [lines 453–460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L453-L460)

```rust
fn verifier_rejects_a_value_defined_more_than_once()
```

*test; its name states the checked behavior.*

**Calls** (2): [`verify_function`](clojure-ir-src-verify_rs), [`two_constants_added`](clojure-ir-tests-ir_gaps_rs)  

### `verifier_rejects_a_result_without_a_representation`

**test** · `private` · [lines 463–470](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L463-L470)

```rust
fn verifier_rejects_a_result_without_a_representation()
```

*test; its name states the checked behavior.*

**Calls** (2): [`verify_function`](clojure-ir-src-verify_rs), [`two_constants_added`](clojure-ir-tests-ir_gaps_rs)  

### `verifier_rejects_a_runtime_call_with_an_empty_symbol`

**test** · `private` · [lines 473–487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L473-L487)

```rust
fn verifier_rejects_a_runtime_call_with_an_empty_symbol()
```

*test; its name states the checked behavior.*

**Calls** (9): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs), [`verify_function`](clojure-ir-src-verify_rs)  

### `verifier_rejects_a_branch_to_a_nonexistent_block`

**test** · `private` · [lines 490–498](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L490-L498)

```rust
fn verifier_rejects_a_branch_to_a_nonexistent_block()
```

*test; its name states the checked behavior.*

**Calls** (5): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`BlockId`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`verify_function`](clojure-ir-src-verify_rs)  

### `verifier_rejects_incompatible_representations_across_a_branch_edge`

**test** · `private` · [lines 501–524](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L501-L524)

```rust
fn verifier_rejects_incompatible_representations_across_a_branch_edge()
```

*test; its name states the checked behavior.*

**Calls** (12): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs), [`verify_function`](clojure-ir-src-verify_rs)  

### `verifier_rejects_a_duplicated_root_slot`

**test** · `private` · [lines 527–559](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L527-L559)

```rust
fn verifier_rejects_a_duplicated_root_slot()
```

*test; its name states the checked behavior.*

**Calls** (9): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`union`](clojure-ir-src-model_rs), [`verify_function`](clojure-ir-src-verify_rs)  

### `verifier_rejects_a_root_slot_assigned_to_an_immediate_value`

**test** · `private` · [lines 562–583](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L562-L583)

```rust
fn verifier_rejects_a_root_slot_assigned_to_an_immediate_value()
```

*test; its name states the checked behavior.*

**Calls** (10): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs), [`verify_function`](clojure-ir-src-verify_rs)  

### `verifier_rejects_a_missing_root_for_a_value_live_at_a_safepoint`

**test** · `private` · [lines 586–616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L586-L616)

```rust
fn verifier_rejects_a_missing_root_for_a_value_live_at_a_safepoint()
```

*test; its name states the checked behavior.*

**Calls** (9): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`union`](clojure-ir-src-model_rs), [`verify_function`](clojure-ir-src-verify_rs)  

### `verifier_rejects_a_use_not_dominated_by_its_definition`

**test** · `private` · [lines 619–649](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L619-L649)

```rust
fn verifier_rejects_a_use_not_dominated_by_its_definition()
```

*test; its name states the checked behavior.*

**Calls** (12): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs), [`verify_function`](clojure-ir-src-verify_rs)  

### `loop_with_join_and_back_edge`

**fn** · `private` · [lines 654–707](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L654-L707)

```rust
fn loop_with_join_and_back_edge() -> Function
```

A loop header block receiving a counter through its parameter from two
predecessors (the preheader and its own back edge), exercising loops,
phi-like joins, and dominance of a back edge in one shape.

**Calls** (14): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`BinaryOp`](clojure-ir-src-model_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`UnaryOp`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  
**Exercised by tests** (2): `verifier_accepts_a_self_looping_block_with_a_block_parameter` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L711](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L711)), `printer_renders_block_parameters_and_a_branch_join` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L868](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L868))  

### `verifier_accepts_a_self_looping_block_with_a_block_parameter`

**test** · `private` · [lines 710–713](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L710-L713)

```rust
fn verifier_accepts_a_self_looping_block_with_a_block_parameter()
```

*test; its name states the checked behavior.*

**Calls** (2): [`verify_function`](clojure-ir-src-verify_rs), [`loop_with_join_and_back_edge`](clojure-ir-tests-ir_gaps_rs)  

### `printer_renders_every_instruction_kind_deterministically`

**test** · `private` · [lines 721–837](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L721-L837)

```rust
fn printer_renders_every_instruction_kind_deterministically()
```

*test; its name states the checked behavior.*

**Calls** (18): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`append_effect`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`BinaryOp`](clojure-ir-src-model_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`GuardKind`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Module`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`UnaryOp`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs), [`union`](clojure-ir-src-model_rs), [`print_module`](clojure-ir-src-print_rs), [`verify_function`](clojure-ir-src-verify_rs), [`Span`](clojure-span-src-lib_rs)  

### `printer_renders_a_throw_terminator`

**test** · `private` · [lines 840–854](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L840-L854)

```rust
fn printer_renders_a_throw_terminator()
```

*test; its name states the checked behavior.*

**Calls** (11): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Module`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs), [`print_module`](clojure-ir-src-print_rs)  

### `printer_renders_an_unreachable_terminator_by_default`

**test** · `private` · [lines 857–864](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L857-L864)

```rust
fn printer_renders_an_unreachable_terminator_by_default()
```

*test; its name states the checked behavior.*

**Calls** (3): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`Module`](clojure-ir-src-model_rs), [`print_module`](clojure-ir-src-print_rs)  

### `printer_renders_block_parameters_and_a_branch_join`

**test** · `private` · [lines 867–887](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L867-L887)

```rust
fn printer_renders_block_parameters_and_a_branch_join()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Module`](clojure-ir-src-model_rs), [`print_module`](clojure-ir-src-print_rs), [`loop_with_join_and_back_edge`](clojure-ir-tests-ir_gaps_rs)  

### `printer_concatenates_multiple_functions_in_module_order`

**test** · `private` · [lines 890–915](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L890-L915)

```rust
fn printer_concatenates_multiple_functions_in_module_order()
```

*test; its name states the checked behavior.*

**Calls** (12): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Module`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs), [`print_module`](clojure-ir-src-print_rs), [`second`](clojure-ir-tests-ir_gaps_rs)  

### `second`

**fn** · `private` · [lines 913–913](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L913)

```rust
fn second
```

*undocumented.*

**Exercised by tests** (1): `printer_concatenates_multiple_functions_in_module_order` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L900](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L900))
