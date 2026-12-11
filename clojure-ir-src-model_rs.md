# `src/compiler/clojure-ir/src/model.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [model.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs) · **Language:** Rust · **Lines:** 421 · **Functions:** 15 (15 documented)

## Overview

Core identifiers, effects, values, instructions, and CFG containers.

## At a glance

- **Defines:** 7 enum, 15 method, 8 struct
- **Entry points** (public or exported): `Representation::is_heap_capable`, `Representation::join`, `Effects::none`, `Effects::union`, `Effects::is_pure`, `Effects::may_safepoint`, `Effects::bits`, `Constant::representation`, `InstructionKind::operands`, `InstructionKind::rewrite_operands`, `Terminator::successors`, `Terminator::operands`, `Terminator::rewrite_operands`, `Function::block`, `Function::block_mut`
- **Used by:** [builder.rs](clojure-ir-src-builder_rs) (35), [passes.rs](clojure-ir-src-passes_rs) (30), [verify.rs](clojure-ir-src-verify_rs) (28), [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) (23), [print.rs](clojure-ir-src-print_rs) (17), [lib.rs](clojure-ir-src-lib_rs) (14), [analysis.rs](clojure-ir-src-analysis_rs) (9), [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) (6), [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) (5), [lib.rs](clojure-codegen-src-lib_rs) (4), [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) (2), [options.rs](clojure-codegen-src-options_rs) (2) and 3 more files
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (1)
- **Exercised by tests in:** [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) (147), [ir_contract.rs](clojure-ir-tests-ir_contract_rs) (69), [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L8) | struct | `BlockId` | Stable function-local basic-block identifier. |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L12) | struct | `ValueId` | Stable function-local single-definition value identifier. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L16) | enum | `Representation` | Conservative runtime representation evidence attached to a value. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L35) | method | `Representation::is_heap_capable` | Returns whether the value may need a shadow-stack root at a safepoint. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L43) | method | `Representation::join` | Computes the conservative representation accepted by a CFG merge. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L58) | struct | `Effects` | Orthogonal instruction-effect flags. |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L75) | method | `Effects::none` | No observable effects. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L80) | method | `Effects::union` | Combines two effect sets. |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L85) | method | `Effects::is_pure` | Returns whether every flag is absent. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L90) | method | `Effects::may_safepoint` | Returns whether this instruction can trigger a GC safepoint. |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L95) | method | `Effects::bits` | Returns the stable raw flag bits for deterministic diagnostics. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L102) | enum | `Constant` | Literal value represented directly in optimization IR. |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L113) | method | `Constant::representation` | Returns the representation implied by this literal. |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L124) | enum | `UnaryOp` | Pure unary scalar operations accepted by the initial optimizer. |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L135) | enum | `BinaryOp` | Pure scalar binary operations accepted by the initial optimizer. |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L156) | enum | `GuardKind` | Runtime guard kinds whose slow path remains observable. |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L165) | enum | `InstructionKind` | Operation payload independent of result, representation, effects, and span. |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L211) | method | `InstructionKind::operands` | Visits every operand in deterministic source order. |
| [223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L223) | method | `InstructionKind::rewrite_operands` | Rewrites operands according to a canonical replacement map. |
| [254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L254) | struct | `Instruction` | One ordered instruction in a basic block. |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L269) | struct | `BlockParam` | Value accepted by a basic block from every predecessor. |
| [278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L278) | enum | `Terminator` | Explicit basic-block terminator. |
| [309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L309) | method | `Terminator::successors` | Returns successor blocks in deterministic edge order. |
| [322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L322) | method | `Terminator::operands` | Returns every value used by this terminator. |
| [342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L342) | method | `Terminator::rewrite_operands` | Rewrites every operand using canonical replacements. |
| [377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L377) | struct | `Block` | One basic block with no implicit fallthrough. |
| [390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L390) | struct | `Function` | One backend-neutral function CFG. |
| [405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L405) | method | `Function::block` | Returns a block by ID. |
| [410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L410) | method | `Function::block_mut` | Returns a mutable block by ID. |
| [417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L417) | struct | `Module` | Complete optimization module. |

## Items

### `BlockId`

**struct** · `pub` · [lines 8–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L8)

```rust
pub struct BlockId(pub u32);
```

Stable function-local basic-block identifier.

**Used by** (23): `(top level)` in [analysis.rs](clojure-ir-src-analysis_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L3)), `Liveness` in [analysis.rs](clojure-ir-src-analysis_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L10)), `compute_liveness` in [analysis.rs](clojure-ir-src-analysis_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L19)), `(top level)` in [builder.rs](clojure-ir-src-builder_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L4)), `FunctionBuilder` in [builder.rs](clojure-ir-src-builder_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L13)), `new` in [builder.rs](clojure-ir-src-builder_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L24)), `entry` in [builder.rs](clojure-ir-src-builder_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L42)), `create_block` in [builder.rs](clojure-ir-src-builder_rs) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L47)), `switch_to_block` in [builder.rs](clojure-ir-src-builder_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L70)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L18)), `Terminator` in [model.rs](clojure-ir-src-model_rs) ([L282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L282)), `successors` in [model.rs](clojure-ir-src-model_rs) ([L309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L309)) and 11 more  
**Exercised by tests** (4): `(top level)` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L4)), `model_queries_and_operand_rewrites_cover_every_cfg_shape` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L92)), `verifier_rejects_a_missing_entry_block` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L447](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L447)), `verifier_rejects_a_branch_to_a_nonexistent_block` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L493))  

| Member | Description |
| --- | --- |
| `0` | — |

### `ValueId`

**struct** · `pub` · [lines 12–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L12)

```rust
pub struct ValueId(pub u32);
```

Stable function-local single-definition value identifier.

**Used by** (29): `(top level)` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L12)), `lower_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L141)), `lower_primitive` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L173)), `(top level)` in [analysis.rs](clojure-ir-src-analysis_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L3)), `Liveness` in [analysis.rs](clojure-ir-src-analysis_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L10)), `compute_liveness` in [analysis.rs](clojure-ir-src-analysis_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L19)), `(top level)` in [builder.rs](clojure-ir-src-builder_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L5)), `FunctionBuilder` in [builder.rs](clojure-ir-src-builder_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L18)), `append` in [builder.rs](clojure-ir-src-builder_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L85)), `allocate_value` in [builder.rs](clojure-ir-src-builder_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L124)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L19)), `InstructionKind` in [model.rs](clojure-ir-src-model_rs) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L169)) and 17 more  
**Exercised by tests** (6): `(top level)` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L5)), `model_queries_and_operand_rewrites_cover_every_cfg_shape` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L97)), `verifier_rejects_use_before_definition_without_panicking` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L122)), `(top level)` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L9)), `copy_propagation_removes_a_pure_copy_and_rewrites_its_use` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L116)), `loop_with_join_and_back_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L665))  

| Member | Description |
| --- | --- |
| `0` | — |

### `Representation`

**enum** · `pub` · [lines 16–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L16-L31)

```rust
pub enum Representation
```

Conservative runtime representation evidence attached to a value.

**Used by** (35): `(top level)` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter.rs#L23)), `optimize_program` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter.rs#L66)), `(top level)` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L12)), `IncomingFacts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L19)), `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L25)), `method_environment` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L134)), `collect_incoming_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L167)), `join_arguments` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L411)), `(top level)` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L12)), `lower_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L145)), `lower_primitive` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L186)), `(top level)` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L9)) and 23 more  
**Exercised by tests** (30): `(top level)` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L5)), `scalar_add` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L14)), `representations_join_conservatively_and_effects_remain_orthogonal` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L53)), `builder_assigns_stable_monotonic_block_and_value_ids` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L76)), `verifier_rejects_wrong_block_argument_count` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L130)), `verifier_rejects_an_unboxed_value_at_the_public_abi` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L152)), `checked_folding_preserves_fixnum_overflow_operation` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L181)), `dce_keeps_unused_io_and_removes_unused_pure_values` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L211)), `root_planner_covers_heap_values_live_at_safepoints` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L246)), `(top level)` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L8)), `entry_returns_and_leaves_a_block_unreachable` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L21)), `diamond_with_runtime_condition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L47)) and 18 more  

| Member | Description |
| --- | --- |
| `UnknownTagged` | A tagged value whose more precise representation is unknown. |
| `FixnumTagged` | A tagged fixnum. |
| `FixnumUnboxed` | An unboxed signed fixnum payload, legal only inside a function. |
| `BooleanImmediate` | One of the immediate tagged booleans. |
| `NilImmediate` | The immediate tagged `nil` value. |
| `HeapReference` | A managed heap reference. |
| `CallableTagged` | A tagged callable value. |

### `Representation::is_heap_capable`

**method** · `pub` · in `impl Representation` · [lines 35–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L35-L40)

```rust
pub fn is_heap_capable(self) -> bool
```

Returns whether the value may need a shadow-stack root at a safepoint.

**Used by** (2): `plan_roots` in [analysis.rs](clojure-ir-src-analysis_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L117)), `verify_roots` in [verify.rs](clojure-ir-src-verify_rs) ([L332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L332))  

### `Representation::join`

**method** · `pub` · in `impl Representation` · [lines 43–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L43-L53)

```rust
pub fn join(self, other: Self) -> Self
```

Computes the conservative representation accepted by a CFG merge.

### `Effects`

**struct** · `pub` · [lines 58–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L58)

```rust
pub struct Effects(u8);
```

Orthogonal instruction-effect flags.

**Used by** (10): `(top level)` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L11)), `lower_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L146)), `lower_primitive` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L196)), `(top level)` in [builder.rs](clojure-ir-src-builder_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L4)), `append` in [builder.rs](clojure-ir-src-builder_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L83)), `append_effect` in [builder.rs](clojure-ir-src-builder_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L98)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L18)), `(top level)` in [model.rs](clojure-ir-src-model_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L60)), `Instruction` in [model.rs](clojure-ir-src-model_rs) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L262)), `fold_constants` in [passes.rs](clojure-ir-src-passes_rs) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L141))  
**Exercised by tests** (30): `(top level)` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L4)), `scalar_add` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L15)), `representations_join_conservatively_and_effects_remain_orthogonal` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L60)), `builder_assigns_stable_monotonic_block_and_value_ids` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L77)), `verifier_rejects_wrong_block_argument_count` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L139)), `verifier_rejects_an_unboxed_value_at_the_public_abi` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L153)), `checked_folding_preserves_fixnum_overflow_operation` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L182)), `dce_keeps_unused_io_and_removes_unused_pure_values` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L212)), `root_planner_covers_heap_values_live_at_safepoints` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L247)), `(top level)` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L7)), `entry_returns_and_leaves_a_block_unreachable` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L22)), `diamond_with_runtime_condition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L48)) and 18 more  

| Member | Description |
| --- | --- |
| `0` | — |

### `Effects::none`

**method** · `pub` · in `impl Effects` · [lines 75–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L75-L77)

```rust
pub const fn none() -> Self
```

No observable effects.

**Used by** (5): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L73)), `lower_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L146)), `cranelift_value` in [options.rs](clojure-codegen-src-options_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L22)), `from_str` in [options.rs](clojure-codegen-src-options_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L34)), `fold_constants` in [passes.rs](clojure-ir-src-passes_rs) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L141))  
**Exercised by tests** (25): `parses_public_optimization_level_names` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L121)), `scalar_add` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L15)), `builder_assigns_stable_monotonic_block_and_value_ids` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L77)), `verifier_rejects_wrong_block_argument_count` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L139)), `verifier_rejects_an_unboxed_value_at_the_public_abi` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L153)), `checked_folding_preserves_fixnum_overflow_operation` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L182)), `dce_keeps_unused_io_and_removes_unused_pure_values` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L212)), `entry_returns_and_leaves_a_block_unreachable` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L22)), `diamond_with_runtime_condition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L48)), `value_defined_then_copied_and_used_via_copy` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L96)), `two_constants_added` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L126)), `duplicate_pure_binary_expressions` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L164)) and 13 more  

### `Effects::union`

**method** · `pub` · in `impl Effects` · [lines 80–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L80-L82)

```rust
pub const fn union(self, other: Self) -> Self
```

Combines two effect sets.

**Exercised by tests** (5): `representations_join_conservatively_and_effects_remain_orthogonal` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L61)), `root_planner_covers_heap_values_live_at_safepoints` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L247)), `verifier_rejects_a_duplicated_root_slot` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L535](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L535)), `verifier_rejects_a_missing_root_for_a_value_live_at_a_safepoint` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L594](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L594)), `printer_renders_every_instruction_kind_deterministically` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L799](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L799))  

### `Effects::is_pure`

**method** · `pub` · in `impl Effects` · [lines 85–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L85-L87)

```rust
pub const fn is_pure(self) -> bool
```

Returns whether every flag is absent.

**Used by** (4): `propagate_copies` in [passes.rs](clojure-ir-src-passes_rs) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L222)), `eliminate_common_subexpressions` in [passes.rs](clojure-ir-src-passes_rs) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L242)), `eliminate_dead_code` in [passes.rs](clojure-ir-src-passes_rs) ([L336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L336)), `print_function` in [print.rs](clojure-ir-src-print_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L44))  
**Exercised by tests** (1): `representations_join_conservatively_and_effects_remain_orthogonal` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L64))  

### `Effects::may_safepoint`

**method** · `pub` · in `impl Effects` · [lines 90–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L90-L92)

```rust
pub const fn may_safepoint(self) -> bool
```

Returns whether this instruction can trigger a GC safepoint.

**Used by** (2): `plan_roots` in [analysis.rs](clojure-ir-src-analysis_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L104)), `verify_roots` in [verify.rs](clojure-ir-src-verify_rs) ([L342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L342))  
**Exercised by tests** (1): `representations_join_conservatively_and_effects_remain_orthogonal` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L63))  

### `Effects::bits`

**method** · `pub` · in `impl Effects` · [lines 95–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L95-L97)

```rust
pub const fn bits(self) -> u8
```

Returns the stable raw flag bits for deterministic diagnostics.

**Used by** (1): `print_function` in [print.rs](clojure-ir-src-print_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L45))  
**Exercised by tests** (1): `representations_join_conservatively_and_effects_remain_orthogonal` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L66))  

### `Constant`

**enum** · `pub` · [lines 102–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L102-L109)

```rust
pub enum Constant
```

Literal value represented directly in optimization IR.

**Used by** (16): `(top level)` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L11)), `optimize_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L127)), `lower_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L144)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L18)), `(top level)` in [model.rs](clojure-ir-src-model_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L111)), `InstructionKind` in [model.rs](clojure-ir-src-model_rs) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L167)), `operands` in [model.rs](clojure-ir-src-model_rs) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L213)), `rewrite_operands` in [model.rs](clojure-ir-src-model_rs) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L234)), `(top level)` in [passes.rs](clojure-ir-src-passes_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L4)), `fold_constants` in [passes.rs](clojure-ir-src-passes_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L117)), `fold_unary` in [passes.rs](clojure-ir-src-passes_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L153)), `fold_binary` in [passes.rs](clojure-ir-src-passes_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L168)) and 4 more  
**Exercised by tests** (22): `(top level)` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L4)), `scalar_add` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L13)), `builder_assigns_stable_monotonic_block_and_value_ids` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L75)), `verifier_rejects_wrong_block_argument_count` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L137)), `verifier_rejects_an_unboxed_value_at_the_public_abi` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L151)), `checked_folding_preserves_fixnum_overflow_operation` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L180)), `dce_keeps_unused_io_and_removes_unused_pure_values` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L210)), `(top level)` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L7)), `entry_returns_and_leaves_a_block_unreachable` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L20)), `diamond_with_runtime_condition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L62)), `two_constants_added` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L124)), `cond_branch_on_constant` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L265)) and 10 more  

| Member | Description |
| --- | --- |
| `Fixnum` | Signed untagged fixnum payload. |
| `Boolean` | Boolean immediate. |
| `Nil` | Nil immediate. |

### `Constant::representation`

**method** · `pub` · in `impl Constant` · [lines 113–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L113-L119)

```rust
pub fn representation(&self) -> Representation
```

Returns the representation implied by this literal.

**Calls** (1): [`Representation`](clojure-ir-src-model_rs)  

### `UnaryOp`

**enum** · `pub` · [lines 124–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L124-L131)

```rust
pub enum UnaryOp
```

Pure unary scalar operations accepted by the initial optimizer.

**Used by** (8): `(top level)` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L12)), `lower_primitive` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L175)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L19)), `InstructionKind` in [model.rs](clojure-ir-src-model_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L173)), `(top level)` in [passes.rs](clojure-ir-src-passes_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L5)), `fold_unary` in [passes.rs](clojure-ir-src-passes_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L153)), `(top level)` in [print.rs](clojure-ir-src-print_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L4)), `unary_name` in [print.rs](clojure-ir-src-print_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L154))  
**Exercised by tests** (6): `(top level)` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L5)), `checked_folding_preserves_fixnum_overflow_operation` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L187)), `(top level)` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L8)), `chain_of_dead_pure_values` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L384)), `loop_with_join_and_back_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L683](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L683)), `printer_renders_every_instruction_kind_deterministically` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L749](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L749))  

| Member | Description |
| --- | --- |
| `Inc` | Checked fixnum increment. |
| `Dec` | Checked fixnum decrement. |
| `Not` | Clojure truthiness negation. |

### `BinaryOp`

**enum** · `pub` · [lines 135–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L135-L152)

```rust
pub enum BinaryOp
```

Pure scalar binary operations accepted by the initial optimizer.

**Used by** (8): `(top level)` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L11)), `lower_primitive` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L201)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L18)), `InstructionKind` in [model.rs](clojure-ir-src-model_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L180)), `(top level)` in [passes.rs](clojure-ir-src-passes_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L4)), `fold_binary` in [passes.rs](clojure-ir-src-passes_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L168)), `(top level)` in [print.rs](clojure-ir-src-print_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L4)), `binary_name` in [print.rs](clojure-ir-src-print_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L162))  
**Exercised by tests** (8): `(top level)` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L4)), `scalar_add` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L26)), `(top level)` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L7)), `two_constants_added` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L137)), `duplicate_pure_binary_expressions` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L178)), `duplicate_impure_runtime_calls` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L241)), `loop_with_join_and_back_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L673](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L673)), `printer_renders_every_instruction_kind_deterministically` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L776](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L776))  

| Member | Description |
| --- | --- |
| `Add` | Checked fixnum addition. |
| `Sub` | Checked fixnum subtraction. |
| `Mul` | Checked fixnum multiplication. |
| `Equal` | Structural equality for immediate constants. |
| `LessThan` | Signed fixnum comparison. |
| `LessThanOrEqual` | Signed fixnum comparison. |
| `GreaterThan` | Signed fixnum comparison. |
| `GreaterThanOrEqual` | Signed fixnum comparison. |

### `GuardKind`

**enum** · `pub` · [lines 156–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L156-L161)

```rust
pub enum GuardKind
```

Runtime guard kinds whose slow path remains observable.

**Used by** (2): `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L18)), `InstructionKind` in [model.rs](clojure-ir-src-model_rs) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L189))  
**Exercised by tests** (2): `(top level)` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L8)), `printer_renders_every_instruction_kind_deterministically` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L786](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L786))  

| Member | Description |
| --- | --- |
| `IsFixnum` | Require a tagged fixnum. |
| `IsCallable` | Require a callable tagged value. |

### `InstructionKind`

**enum** · `pub` · [lines 165–207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L165-L207)

```rust
pub enum InstructionKind
```

Operation payload independent of result, representation, effects, and span.

**Used by** (18): `(top level)` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L11)), `optimize_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L127)), `lower_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L144)), `lower_primitive` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L191)), `(top level)` in [builder.rs](clojure-ir-src-builder_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L4)), `append` in [builder.rs](clojure-ir-src-builder_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L81)), `append_effect` in [builder.rs](clojure-ir-src-builder_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L98)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L19)), `(top level)` in [model.rs](clojure-ir-src-model_rs) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L209)), `Instruction` in [model.rs](clojure-ir-src-model_rs) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L258)), `(top level)` in [passes.rs](clojure-ir-src-passes_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L4)), `fold_constants` in [passes.rs](clojure-ir-src-passes_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L122)) and 6 more  
**Calls** (5): [`BinaryOp`](clojure-ir-src-model_rs), [`Constant`](clojure-ir-src-model_rs), [`GuardKind`](clojure-ir-src-model_rs), [`UnaryOp`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs)  
**Exercised by tests** (31): `(top level)` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L5)), `scalar_add` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L13)), `builder_assigns_stable_monotonic_block_and_value_ids` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L75)), `model_queries_and_operand_rewrites_cover_every_cfg_shape` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L98)), `verifier_rejects_use_before_definition_without_panicking` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L122)), `verifier_rejects_wrong_block_argument_count` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L137)), `verifier_rejects_an_unboxed_value_at_the_public_abi` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L151)), `checked_folding_preserves_fixnum_overflow_operation` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L180)), `dce_keeps_unused_io_and_removes_unused_pure_values` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L210)), `root_planner_covers_heap_values_live_at_safepoints` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L242)), `(top level)` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L8)), `entry_returns_and_leaves_a_block_unreachable` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L20)) and 19 more  

| Member | Description |
| --- | --- |
| `Constant` | Produce a literal. |
| `Copy` | Copy a value. |
| `Unary` | Apply a unary scalar operation. |
| `Binary` | Apply a binary scalar operation. |
| `Guard` | Check a runtime representation before a preserved slow path. |
| `RuntimeCall` | Call a runtime ABI symbol with explicitly declared effects. |
| `RootStore` | Store a heap-capable live value in an assigned root slot. |

### `InstructionKind::operands`

**method** · `pub` · in `impl InstructionKind` · [lines 211–220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L211-L220)

```rust
pub fn operands(&self) -> Vec<ValueId>
```

Visits every operand in deterministic source order.

**Calls** (2): [`Constant`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs)  

### `InstructionKind::rewrite_operands`

**method** · `pub` · in `impl InstructionKind` · [lines 223–249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L223-L249)

```rust
pub fn rewrite_operands(&mut self, replacements: &BTreeMap<ValueId, ValueId>)
```

Rewrites operands according to a canonical replacement map.

**Calls** (2): [`Constant`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs)  

### `Instruction`

**struct** · `pub` · [lines 254–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L254-L265)

```rust
pub struct Instruction
```

One ordered instruction in a basic block.

**Used by** (5): `(top level)` in [builder.rs](clojure-ir-src-builder_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L4)), `append` in [builder.rs](clojure-ir-src-builder_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L87)), `append_effect` in [builder.rs](clojure-ir-src-builder_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L99)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L18)), `Block` in [model.rs](clojure-ir-src-model_rs) ([L383](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L383))  
**Calls** (5): [`Effects`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`Span`](clojure-span-src-lib_rs)  

| Member | Description |
| --- | --- |
| `result` | Optional produced SSA value. |
| `kind` | Operation payload. |
| `representation` | Result representation, or `None` for result-less operations. |
| `effects` | Explicit orthogonal effects. |
| `span` | Source span when failure or result is source-observable. |

### `BlockParam`

**struct** · `pub` · [lines 269–274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L269-L274)

```rust
pub struct BlockParam
```

Value accepted by a basic block from every predecessor.

**Used by** (4): `(top level)` in [builder.rs](clojure-ir-src-builder_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L4)), `create_block` in [builder.rs](clojure-ir-src-builder_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L54)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L18)), `Block` in [model.rs](clojure-ir-src-model_rs) ([L381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L381))  
**Calls** (2): [`Representation`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs)  

| Member | Description |
| --- | --- |
| `value` | SSA value defined at block entry. |
| `representation` | Required merged representation. |

### `Terminator`

**enum** · `pub` · [lines 278–305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L278-L305)

```rust
pub enum Terminator
```

Explicit basic-block terminator.

**Used by** (16): `(top level)` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L12)), `optimize_scalar` in [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/scalar_lowering.rs#L114)), `(top level)` in [builder.rs](clojure-ir-src-builder_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L5)), `new` in [builder.rs](clojure-ir-src-builder_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L32)), `create_block` in [builder.rs](clojure-ir-src-builder_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L64)), `terminate` in [builder.rs](clojure-ir-src-builder_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L109)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L19)), `(top level)` in [model.rs](clojure-ir-src-model_rs) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L307)), `Block` in [model.rs](clojure-ir-src-model_rs) ([L385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L385)), `(top level)` in [passes.rs](clojure-ir-src-passes_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L5)), `simplify_constant_branches` in [passes.rs](clojure-ir-src-passes_rs) ([L296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L296)), `(top level)` in [print.rs](clojure-ir-src-print_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L4)) and 4 more  
**Calls** (2): [`BlockId`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs)  
**Exercised by tests** (31): `(top level)` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L5)), `scalar_add` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L34)), `model_queries_and_operand_rewrites_cover_every_cfg_shape` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L106)), `verifier_rejects_wrong_block_argument_count` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L131)), `verifier_rejects_an_unboxed_value_at_the_public_abi` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L156)), `checked_folding_preserves_fixnum_overflow_operation` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L194)), `dce_keeps_unused_io_and_removes_unused_pure_values` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L229)), `root_planner_covers_heap_values_live_at_safepoints` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L259)), `(top level)` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L8)), `entry_returns_and_leaves_a_block_unreachable` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L25)), `diamond_with_runtime_condition` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L53)), `value_defined_then_copied_and_used_via_copy` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L105)) and 19 more  

| Member | Description |
| --- | --- |
| `Branch` | Transfer to one successor with block arguments. |
| `CondBranch` | Conditional transfer with explicit arguments on both edges. |
| `Return` | Return a tagged ABI value. |
| `Throw` | Throw a tagged value through the native exception mechanism. |
| `Unreachable` | Mark a path that cannot continue. |

### `Terminator::successors`

**method** · `pub` · in `impl Terminator` · [lines 309–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L309-L319)

```rust
pub fn successors(&self) -> Vec<BlockId>
```

Returns successor blocks in deterministic edge order.

**Used by** (4): `compute_liveness` in [analysis.rs](clojure-ir-src-analysis_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L54)), `remove_unreachable_blocks` in [passes.rs](clojure-ir-src-passes_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L89)), `reachable_blocks` in [verify.rs](clojure-ir-src-verify_rs) ([L160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L160)), `predecessors` in [verify.rs](clojure-ir-src-verify_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L174))  
**Calls** (1): [`BlockId`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `model_queries_and_operand_rewrites_cover_every_cfg_shape` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L113))  

### `Terminator::operands`

**method** · `pub` · in `impl Terminator` · [lines 322–339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L322-L339)

```rust
pub fn operands(&self) -> Vec<ValueId>
```

Returns every value used by this terminator.

### `Terminator::rewrite_operands`

**method** · `pub` · in `impl Terminator` · [lines 342–372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L342-L372)

```rust
pub fn rewrite_operands(&mut self, replacements: &BTreeMap<ValueId, ValueId>)
```

Rewrites every operand using canonical replacements.

### `Block`

**struct** · `pub` · [lines 377–386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L377-L386)

```rust
pub struct Block
```

One basic block with no implicit fallthrough.

**Used by** (15): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L18)), `RecurTarget` in [lib.rs](clojure-codegen-src-lib_rs) ([L404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L404)), `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L1959](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1959)), `(top level)` in [builder.rs](clojure-ir-src-builder_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L4)), `FunctionBuilder` in [builder.rs](clojure-ir-src-builder_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L14)), `new` in [builder.rs](clojure-ir-src-builder_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L28)), `create_block` in [builder.rs](clojure-ir-src-builder_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L60)), `current_block_mut` in [builder.rs](clojure-ir-src-builder_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L131)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L18)), `Function` in [model.rs](clojure-ir-src-model_rs) ([L396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L396)), `block` in [model.rs](clojure-ir-src-model_rs) ([L405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L405)), `block_mut` in [model.rs](clojure-ir-src-model_rs) ([L410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L410)) and 3 more  
**Calls** (4): [`BlockId`](clojure-ir-src-model_rs), [`BlockParam`](clojure-ir-src-model_rs), [`Instruction`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs)  

| Member | Description |
| --- | --- |
| `id` | Stable block identifier. |
| `parameters` | Values defined at block entry. |
| `instructions` | Ordered operations. |
| `terminator` | Required explicit terminator. |

### `Function`

**struct** · `pub` · [lines 390–401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L390-L401)

```rust
pub struct Function
```

One backend-neutral function CFG.

**Calls** (4): [`Block`](clojure-ir-src-model_rs), [`BlockId`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs)  

| Member | Description |
| --- | --- |
| `name` | Stable linkage/debug name. |
| `entry` | Function entry block. |
| `blocks` | Blocks in deterministic creation order. |
| `representations` | Representation of every defined value. |
| `root_slots` | Fixed root slot assigned to heap-capable values live across safepoints. |

### `Function::block`

**method** · `pub` · in `impl Function` · [lines 405–407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L405-L407)

```rust
pub fn block(&self, id: BlockId) -> Option<&Block>
```

Returns a block by ID.

**Used by** (1): `remove_unreachable_blocks` in [passes.rs](clojure-ir-src-passes_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L88))  
**Calls** (2): [`Block`](clojure-ir-src-model_rs), [`BlockId`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `model_queries_and_operand_rewrites_cover_every_cfg_shape` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L92))  

### `Function::block_mut`

**method** · `pub` · in `impl Function` · [lines 410–412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L410-L412)

```rust
pub fn block_mut(&mut self, id: BlockId) -> Option<&mut Block>
```

Returns a mutable block by ID.

**Calls** (2): [`Block`](clojure-ir-src-model_rs), [`BlockId`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `model_queries_and_operand_rewrites_cover_every_cfg_shape` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L95))  

### `Module`

**struct** · `pub` · [lines 417–420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L417-L420)

```rust
pub struct Module
```

Complete optimization module.

**Used by** (6): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L22)), `(top level)` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L7)), `(top level)` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L18)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L19)), `(top level)` in [print.rs](clojure-ir-src-print_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L4)), `print_module` in [print.rs](clojure-ir-src-print_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L9))  
**Exercised by tests** (11): `(top level)` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L5)), `valid_function_verifies_and_prints_deterministically` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L42)), `safe_pipeline_folds_constants_and_is_idempotent` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L166)), `(top level)` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L8)), `branch_simplification_folds_a_true_constant_condition_to_the_then_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L304)), `branch_simplification_folds_a_false_constant_condition_to_the_else_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L317)), `printer_renders_every_instruction_kind_deterministically` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L831](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L831)), `printer_renders_a_throw_terminator` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L849](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L849)), `printer_renders_an_unreachable_terminator_by_default` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L859](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L859)), `printer_renders_block_parameters_and_a_branch_join` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L882](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L882)), `printer_concatenates_multiple_functions_in_module_order` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L909](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L909))  

| Member | Description |
| --- | --- |
| `functions` | Functions in deterministic analyzer order. |
