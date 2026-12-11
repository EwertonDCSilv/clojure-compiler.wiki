# `src/compiler/clojure-ir/tests/ir_contract.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/tests](clojure-ir-tests) · **Source:** [ir_contract.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs) · **Language:** Rust · **Lines:** 270 · **Functions:** 1 (0 documented)

## Overview

Public model, verifier, optimizer, printer, and GC-plan contracts.

## At a glance

- **Defines:** 1 fn, 11 test
- **Depends on:** [model.rs](clojure-ir-src-model_rs) (59), [builder.rs](clojure-ir-src-builder_rs) (25), [verify.rs](clojure-ir-src-verify_rs) (5), [passes.rs](clojure-ir-src-passes_rs) (4), [print.rs](clojure-ir-src-print_rs) (2), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L10) | fn | `scalar_add` | *undocumented* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L39) | test | `valid_function_verifies_and_prints_deterministically` | *test; its name states the checked behavior* |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L51) | test | `representations_join_conservatively_and_effects_remain_orthogonal` | *test; its name states the checked behavior* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L72) | test | `builder_assigns_stable_monotonic_block_and_value_ids` | *test; its name states the checked behavior* |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L89) | test | `model_queries_and_operand_rewrites_cover_every_cfg_shape` | *test; its name states the checked behavior* |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L120) | test | `verifier_rejects_use_before_definition_without_panicking` | *test; its name states the checked behavior* |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L128) | test | `verifier_rejects_wrong_block_argument_count` | *test; its name states the checked behavior* |
| [148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L148) | test | `verifier_rejects_an_unboxed_value_at_the_public_abi` | *test; its name states the checked behavior* |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L162) | test | `safe_pipeline_folds_constants_and_is_idempotent` | *test; its name states the checked behavior* |
| [177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L177) | test | `checked_folding_preserves_fixnum_overflow_operation` | *test; its name states the checked behavior* |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L207) | test | `dce_keeps_unused_io_and_removes_unused_pure_values` | *test; its name states the checked behavior* |
| [239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L239) | test | `root_planner_covers_heap_values_live_at_safepoints` | *test; its name states the checked behavior* |

## Items

### `scalar_add`

**fn** · `private` · [lines 10–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L10-L36)

```rust
fn scalar_add() -> clojure_ir::Function
```

*undocumented.*

**Calls** (10): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`BinaryOp`](clojure-ir-src-model_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  
**Exercised by tests** (4): `valid_function_verifies_and_prints_deterministically` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L40)), `model_queries_and_operand_rewrites_cover_every_cfg_shape` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L90)), `verifier_rejects_use_before_definition_without_panicking` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L121)), `safe_pipeline_folds_constants_and_is_idempotent` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L163))  

### `valid_function_verifies_and_prints_deterministically`

**test** · `private` · [lines 39–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L39-L48)

```rust
fn valid_function_verifies_and_prints_deterministically()
```

*test; its name states the checked behavior.*

**Calls** (4): [`Module`](clojure-ir-src-model_rs), [`print_module`](clojure-ir-src-print_rs), [`verify_function`](clojure-ir-src-verify_rs), [`scalar_add`](clojure-ir-tests-ir_contract_rs)  

### `representations_join_conservatively_and_effects_remain_orthogonal`

**test** · `private` · [lines 51–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L51-L69)

```rust
fn representations_join_conservatively_and_effects_remain_orthogonal()
```

*test; its name states the checked behavior.*

**Calls** (6): [`Effects`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`bits`](clojure-ir-src-model_rs), [`is_pure`](clojure-ir-src-model_rs), [`may_safepoint`](clojure-ir-src-model_rs), [`union`](clojure-ir-src-model_rs)  

### `builder_assigns_stable_monotonic_block_and_value_ids`

**test** · `private` · [lines 72–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L72-L86)

```rust
fn builder_assigns_stable_monotonic_block_and_value_ids()
```

*test; its name states the checked behavior.*

**Calls** (9): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`create_block`](clojure-ir-src-builder_rs), [`entry`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs)  

### `model_queries_and_operand_rewrites_cover_every_cfg_shape`

**test** · `private` · [lines 89–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L89-L117)

```rust
fn model_queries_and_operand_rewrites_cover_every_cfg_shape()
```

*test; its name states the checked behavior.*

**Calls** (9): [`BlockId`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`block`](clojure-ir-src-model_rs), [`block_mut`](clojure-ir-src-model_rs), [`successors`](clojure-ir-src-model_rs), [`scalar_add`](clojure-ir-tests-ir_contract_rs), [`map`](clojure-span-src-lib_rs)  

### `verifier_rejects_use_before_definition_without_panicking`

**test** · `private` · [lines 120–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L120-L125)

```rust
fn verifier_rejects_use_before_definition_without_panicking()
```

*test; its name states the checked behavior.*

**Calls** (4): [`InstructionKind`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`verify_function`](clojure-ir-src-verify_rs), [`scalar_add`](clojure-ir-tests-ir_contract_rs)  

### `verifier_rejects_wrong_block_argument_count`

**test** · `private` · [lines 128–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L128-L145)

```rust
fn verifier_rejects_wrong_block_argument_count()
```

*test; its name states the checked behavior.*

**Calls** (12): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs), [`verify_function`](clojure-ir-src-verify_rs)  

### `verifier_rejects_an_unboxed_value_at_the_public_abi`

**test** · `private` · [lines 148–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L148-L159)

```rust
fn verifier_rejects_an_unboxed_value_at_the_public_abi()
```

*test; its name states the checked behavior.*

**Calls** (10): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs), [`verify_function`](clojure-ir-src-verify_rs)  

### `safe_pipeline_folds_constants_and_is_idempotent`

**test** · `private` · [lines 162–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L162-L174)

```rust
fn safe_pipeline_folds_constants_and_is_idempotent()
```

*test; its name states the checked behavior.*

**Calls** (4): [`Module`](clojure-ir-src-model_rs), [`run_safe_pipeline`](clojure-ir-src-passes_rs), [`print_module`](clojure-ir-src-print_rs), [`scalar_add`](clojure-ir-tests-ir_contract_rs)  

### `checked_folding_preserves_fixnum_overflow_operation`

**test** · `private` · [lines 177–204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L177-L204)

```rust
fn checked_folding_preserves_fixnum_overflow_operation()
```

*test; its name states the checked behavior.*

**Calls** (11): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`UnaryOp`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs), [`run_safe_pipeline`](clojure-ir-src-passes_rs)  

### `dce_keeps_unused_io_and_removes_unused_pure_values`

**test** · `private` · [lines 207–236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L207-L236)

```rust
fn dce_keeps_unused_io_and_removes_unused_pure_values()
```

*test; its name states the checked behavior.*

**Calls** (11): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`append_effect`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Constant`](clojure-ir-src-model_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`none`](clojure-ir-src-model_rs), [`run_safe_pipeline`](clojure-ir-src-passes_rs)  

### `root_planner_covers_heap_values_live_at_safepoints`

**test** · `private` · [lines 239–270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L239-L270)

```rust
fn root_planner_covers_heap_values_live_at_safepoints()
```

*test; its name states the checked behavior.*

**Calls** (10): [`FunctionBuilder`](clojure-ir-src-builder_rs), [`append`](clojure-ir-src-builder_rs), [`terminate`](clojure-ir-src-builder_rs), [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`union`](clojure-ir-src-model_rs), [`run_safe_pipeline`](clojure-ir-src-passes_rs), [`verify_function`](clojure-ir-src-verify_rs)
