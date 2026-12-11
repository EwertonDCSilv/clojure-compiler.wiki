# `src/compiler/clojure-ir/src/builder.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [builder.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs) · **Language:** Rust · **Lines:** 144 · **Functions:** 10 (10 documented)

## Overview

Deterministic construction helpers for valid-by-construction identifiers.

## At a glance

- **Defines:** 10 method, 1 struct
- **Entry points** (public or exported): `FunctionBuilder::new`, `FunctionBuilder::entry`, `FunctionBuilder::create_block`, `FunctionBuilder::switch_to_block`, `FunctionBuilder::append`, `FunctionBuilder::append_effect`, `FunctionBuilder::terminate`, `FunctionBuilder::finish`
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (39), [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) (7), [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) (2), [extremum.rs](clojure-codegen-src-runtime_calls-extremum_rs) (2), [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) (2), [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) (2), [symbols.rs](clojure-codegen-src-symbols_rs) (2), [lib.rs](clojure-ir-src-lib_rs) (1)
- **Depends on:** [model.rs](clojure-ir-src-model_rs) (26), [lib.rs](clojure-span-src-lib_rs) (3)
- **Exercised by tests in:** [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) (78), [ir_contract.rs](clojure-ir-tests-ir_contract_rs) (26)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L11) | struct | `FunctionBuilder` | Incremental builder for one function CFG. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L23) | method | `FunctionBuilder::new` | Creates a function with an empty entry block ending in `unreachable`. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L42) | method | `FunctionBuilder::entry` | Returns the entry block. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L47) | method | `FunctionBuilder::create_block` | Allocates a new block with the requested parameter representations. |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L70) | method | `FunctionBuilder::switch_to_block` | Selects the block that receives subsequent instructions. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L79) | method | `FunctionBuilder::append` | Appends a value-producing instruction. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L98) | method | `FunctionBuilder::append_effect` | Appends a result-less effectful instruction. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L109) | method | `FunctionBuilder::terminate` | Replaces the current block terminator. |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L114) | method | `FunctionBuilder::finish` | Completes construction. |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L125) | method | `FunctionBuilder::allocate_value` | Allocates the next value id with `representation`. |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L137) | method | `FunctionBuilder::current_block_mut` | The block being filled. |

## Items

### `FunctionBuilder`

**struct** · `pub` · [lines 11–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L11-L19)

```rust
pub struct FunctionBuilder
```

Incremental builder for one function CFG.

**Used by** (9): `(top level)` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L11)), `optimize_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L126)), `lower_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L160)), `lower_primitive` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L194)), `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L46)), `FnGen` in [lib.rs](clojure-codegen-src-lib_rs) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L456)), `new` in [lib.rs](clojure-codegen-src-lib_rs) ([L506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L506)), `(top level)` in [builder.rs](clojure-ir-src-builder_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L21)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/lib.rs#L16))  
**Calls** (4): [`Block`](clojure-ir-src-model_rs), [`BlockId`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs)  
**Exercised by tests** (31): `(top level)` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L5)), `scalar_add` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L11)), `builder_assigns_stable_monotonic_block_and_value_ids` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L73)), `verifier_rejects_wrong_block_argument_count` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L129)), `verifier_rejects_an_unboxed_value_at_the_public_abi` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L149)), `checked_folding_preserves_fixnum_overflow_operation` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L178)), `dce_keeps_unused_io_and_removes_unused_pure_values` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L208)), `root_planner_covers_heap_values_live_at_safepoints` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L240)), `(top level)` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L8)), `entry_returns_and_leaves_a_block_unreachable` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L18)), `diamond_with_runtime_condition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L41)), `value_defined_then_copied_and_used_via_copy` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L89)) and 19 more  

| Member | Description |
| --- | --- |
| `name` | — |
| `entry` | — |
| `blocks` | — |
| `current` | — |
| `next_block` | — |
| `next_value` | — |
| `representations` | — |

### `FunctionBuilder::new`

**method** · `pub` · in `impl FunctionBuilder` · [lines 23–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L23-L39)

```rust
pub fn new(name: impl Into<String>) -> Self
```

Creates a function with an empty entry block ending in `unreachable`.

**Calls** (3): [`Block`](clojure-ir-src-model_rs), [`BlockId`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs)  

### `FunctionBuilder::entry`

**method** · `pub` · in `impl FunctionBuilder` · [lines 42–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L42-L44)

```rust
pub fn entry(&self) -> BlockId
```

Returns the entry block.

**Used by** (2): `pair_samples` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L259)), `chapter_pairs` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L466))  
**Calls** (1): [`BlockId`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `builder_assigns_stable_monotonic_block_and_value_ids` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L81))  

### `FunctionBuilder::create_block`

**method** · `pub` · in `impl FunctionBuilder` · [lines 47–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L47-L67)

```rust
pub fn create_block(&mut self, parameters: &[Representation]) -> BlockId
```

Allocates a new block with the requested parameter representations.

**Used by** (22): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1075](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1075)), `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1158)), `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1216)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1271)), `build_main` in [lib.rs](clojure-codegen-src-lib_rs) ([L1300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1300)), `gen_const_vec` in [lib.rs](clojure-codegen-src-lib_rs) ([L1613](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1613)), `gen_nth_fast` in [lib.rs](clojure-codegen-src-lib_rs) ([L1735](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1735)), `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L2059](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2059)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2130)), `gen_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2284)), `gen_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2324)), `gen_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2361)) and 10 more  
**Calls** (7): [`allocate_value`](clojure-ir-src-builder_rs), [`Block`](clojure-ir-src-model_rs), [`BlockId`](clojure-ir-src-model_rs), [`BlockParam`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (9): `builder_assigns_stable_monotonic_block_and_value_ids` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L80)), `verifier_rejects_wrong_block_argument_count` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L130)), `entry_returns_and_leaves_a_block_unreachable` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L26)), `diamond_with_runtime_condition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L51)), `cond_branch_on_constant` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L270)), `cond_branch_on_runtime_condition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L335)), `verifier_rejects_incompatible_representations_across_a_branch_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L503)), `verifier_rejects_a_use_not_dominated_by_its_definition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L627)), `loop_with_join_and_back_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L662))  

### `FunctionBuilder::switch_to_block`

**method** · `pub` · in `impl FunctionBuilder` · [lines 70–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L70-L76)

```rust
pub fn switch_to_block(&mut self, block: BlockId)
```

Selects the block that receives subsequent instructions.

**Used by** (22): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1077](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1077)), `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1160)), `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1220)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1273)), `build_main` in [lib.rs](clojure-codegen-src-lib_rs) ([L1302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1302)), `gen_const_vec` in [lib.rs](clojure-codegen-src-lib_rs) ([L1620](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1620)), `gen_nth_fast` in [lib.rs](clojure-codegen-src-lib_rs) ([L1760](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1760)), `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L2066](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2066)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2132)), `gen_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2291)), `gen_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2331)), `gen_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2368)) and 10 more  
**Calls** (1): [`BlockId`](clojure-ir-src-model_rs)  
**Exercised by tests** (7): `verifier_rejects_wrong_block_argument_count` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L135)), `diamond_with_runtime_condition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L60)), `cond_branch_on_constant` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L279)), `cond_branch_on_runtime_condition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L344)), `verifier_rejects_incompatible_representations_across_a_branch_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L514)), `verifier_rejects_a_use_not_dominated_by_its_definition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L636](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L636)), `loop_with_join_and_back_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L670](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L670))  

### `FunctionBuilder::append`

**method** · `pub` · in `impl FunctionBuilder` · [lines 79–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L79-L95)

```rust
pub fn append(
    &mut self,
    kind: InstructionKind,
    representation: Representation,
    effects: Effects,
    span: Option<Span>,
) -> ValueId
```

Appends a value-producing instruction.

**Used by** (2): `lower_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L162)), `lower_primitive` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L212))  
**Calls** (8): [`allocate_value`](clojure-ir-src-builder_rs), [`current_block_mut`](clojure-ir-src-builder_rs), [`Effects`](clojure-ir-src-model_rs), [`Instruction`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (27): `scalar_add` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L12)), `builder_assigns_stable_monotonic_block_and_value_ids` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L74)), `verifier_rejects_wrong_block_argument_count` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L136)), `verifier_rejects_an_unboxed_value_at_the_public_abi` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L150)), `checked_folding_preserves_fixnum_overflow_operation` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L179)), `dce_keeps_unused_io_and_removes_unused_pure_values` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L209)), `root_planner_covers_heap_values_live_at_safepoints` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L241)), `entry_returns_and_leaves_a_block_unreachable` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L19)), `diamond_with_runtime_condition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L42)), `value_defined_then_copied_and_used_via_copy` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L90)), `two_constants_added` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L123)), `duplicate_pure_binary_expressions` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L158)) and 15 more  

### `FunctionBuilder::append_effect`

**method** · `pub` · in `impl FunctionBuilder` · [lines 98–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L98-L106)

```rust
pub fn append_effect(&mut self, kind: InstructionKind, effects: Effects, span: Option<Span>)
```

Appends a result-less effectful instruction.

**Calls** (5): [`current_block_mut`](clojure-ir-src-builder_rs), [`Effects`](clojure-ir-src-model_rs), [`Instruction`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (2): `dce_keeps_unused_io_and_removes_unused_pure_values` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L215)), `printer_renders_every_instruction_kind_deterministically` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L802](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L802))  

### `FunctionBuilder::terminate`

**method** · `pub` · in `impl FunctionBuilder` · [lines 109–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L109-L111)

```rust
pub fn terminate(&mut self, terminator: Terminator)
```

Replaces the current block terminator.

**Used by** (1): `optimize_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L130))  
**Calls** (2): [`current_block_mut`](clojure-ir-src-builder_rs), [`Terminator`](clojure-ir-src-model_rs)  
**Exercised by tests** (27): `scalar_add` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L34)), `verifier_rejects_wrong_block_argument_count` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L131)), `verifier_rejects_an_unboxed_value_at_the_public_abi` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L156)), `checked_folding_preserves_fixnum_overflow_operation` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L194)), `dce_keeps_unused_io_and_removes_unused_pure_values` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L229)), `root_planner_covers_heap_values_live_at_safepoints` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L259)), `entry_returns_and_leaves_a_block_unreachable` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L25)), `diamond_with_runtime_condition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L53)), `value_defined_then_copied_and_used_via_copy` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L105)), `two_constants_added` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L145)), `duplicate_pure_binary_expressions` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L206)), `duplicate_impure_runtime_calls` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L249)) and 15 more  

### `FunctionBuilder::finish`

**method** · `pub` · in `impl FunctionBuilder` · [lines 114–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L114-L122)

```rust
pub fn finish(self) -> Function
```

Completes construction.

### `FunctionBuilder::allocate_value`

**method** · `pub(in ::builder)` · in `impl FunctionBuilder` · [lines 125–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L125-L130)

```rust
fn allocate_value(&mut self, representation: Representation) -> ValueId
```

Allocates the next value id with `representation`.

**Used by** (2): `create_block` in [builder.rs](clojure-ir-src-builder_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L53)), `append` in [builder.rs](clojure-ir-src-builder_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L86))  
**Calls** (2): [`Representation`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs)  

### `FunctionBuilder::current_block_mut`

**method** · `pub(in ::builder)` · in `impl FunctionBuilder` · [lines 137–142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L137-L142)

```rust
fn current_block_mut(&mut self) -> &mut Block
```

The block being filled.

#### Panics

Panics if the current block no longer exists.

**Used by** (3): `append` in [builder.rs](clojure-ir-src-builder_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L87)), `append_effect` in [builder.rs](clojure-ir-src-builder_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L99)), `terminate` in [builder.rs](clojure-ir-src-builder_rs) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/builder.rs#L110))  
**Calls** (1): [`Block`](clojure-ir-src-model_rs)
