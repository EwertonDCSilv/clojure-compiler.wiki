# `src/compiler/clojure-ir/src/verify.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [verify.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs) · **Language:** Rust · **Lines:** 373 · **Functions:** 9 (9 documented)

## Overview

Structural, dominance, representation, and GC-root verification.

## At a glance

- **Defines:** 8 fn, 1 method, 2 struct, 1 trait impl method
- **Entry points** (public or exported): `verify_function`
- **Used by:** [passes.rs](clojure-ir-src-passes_rs) (2), [lib.rs](clojure-ir-src-lib_rs) (1)
- **Depends on:** [model.rs](clojure-ir-src-model_rs) (24), [lib.rs](clojure-span-src-lib_rs) (4), [analysis.rs](clojure-ir-src-analysis_rs) (1)
- **Exercised by tests in:** [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) (13), [ir_contract.rs](clojure-ir-tests-ir_contract_rs) (5)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L9) | struct | `VerifyOptions` | Controls stage-specific verification requirements. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L16) | struct | `VerifyError` | Stable verifier failure returned as a compiler diagnostic by callers. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L22) | method | `VerifyError::new` | A verification error with `message`. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L30) | trait impl method | `VerifyError::fmt` | *trait implementation; see the trait's documentation* |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L38) | fn | `verify_function` | Verifies one function without panicking on malformed user-produced IR. |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L131) | fn | `require_representation` | Error unless `value` has the `expected` representation. |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L150) | fn | `reachable_blocks` | Blocks reachable from the entry; an edge to a missing block is an error. |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L169) | fn | `predecessors` | Predecessors of every block; an edge to a missing block is an error. |
| [192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L192) | fn | `dominators` | Dominator sets of the reachable blocks, by iterative data flow. |
| [238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L238) | fn | `verify_use` | Checks that the definition of `value` precedes its use in the same block or dominates the using block. |
| [277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L277) | fn | `verify_edges` | Checks that each edge of `terminator` targets an existing block and passes one compatible value per parameter; an unknown-tagged parameter accepts any value ex… |
| [331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L331) | fn | `verify_roots` | Checks the root plan: slots are distinct and hold heap-capable values, and every heap-capable value live across a possible safepoint has a slot. |

## Items

### `VerifyOptions`

**struct** · `pub` · [lines 9–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L9-L12)

```rust
pub struct VerifyOptions
```

Controls stage-specific verification requirements.

| Member | Description |
| --- | --- |
| `require_root_plan` | Require a complete root plan for every safepoint. |

### `VerifyError`

**struct** · `pub` · [lines 16–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L16-L18)

```rust
pub struct VerifyError
```

Stable verifier failure returned as a compiler diagnostic by callers.

**Used by** (10): `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/lib.rs#L23)), `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L29)), `(top level)` in [verify.rs](clojure-ir-src-verify_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L20)), `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L38)), `require_representation` in [verify.rs](clojure-ir-src-verify_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L135)), `reachable_blocks` in [verify.rs](clojure-ir-src-verify_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L153)), `predecessors` in [verify.rs](clojure-ir-src-verify_rs) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L172)), `verify_use` in [verify.rs](clojure-ir-src-verify_rs) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L244)), `verify_edges` in [verify.rs](clojure-ir-src-verify_rs) ([L282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L282)), `verify_roots` in [verify.rs](clojure-ir-src-verify_rs) ([L331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L331))  

| Member | Description |
| --- | --- |
| `message` | — |

### `VerifyError::new`

**method** · `pub(in ::verify)` · in `impl VerifyError` · [lines 22–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L22-L26)

```rust
fn new(message: impl Into<String>) -> Self
```

A verification error with `message`.

### `VerifyError::fmt`

**trait impl method** · `private` · in `impl Display for VerifyError` · [lines 30–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L30-L32)

```rust
fn fmt(&self, formatter: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `verify_function`

**fn** · `pub` · [lines 38–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L38-L128)

```rust
pub fn verify_function(function: &Function, options: VerifyOptions) -> Result<(), VerifyError>
```

Verifies one function without panicking on malformed user-produced IR.

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L30))  
**Calls** (15): [`BlockId`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs), [`dominators`](clojure-ir-src-verify_rs), [`predecessors`](clojure-ir-src-verify_rs), [`reachable_blocks`](clojure-ir-src-verify_rs), [`require_representation`](clojure-ir-src-verify_rs), [`verify_edges`](clojure-ir-src-verify_rs), [`verify_roots`](clojure-ir-src-verify_rs), [`verify_use`](clojure-ir-src-verify_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (18): `valid_function_verifies_and_prints_deterministically` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L41)), `verifier_rejects_use_before_definition_without_panicking` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L123)), `verifier_rejects_wrong_block_argument_count` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L143)), `verifier_rejects_an_unboxed_value_at_the_public_abi` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L157)), `root_planner_covers_heap_values_live_at_safepoints` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L263)), `verifier_rejects_a_duplicated_block_id` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L440)), `verifier_rejects_a_missing_entry_block` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L448)), `verifier_rejects_a_value_defined_more_than_once` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L456)), `verifier_rejects_a_result_without_a_representation` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L466)), `verifier_rejects_a_runtime_call_with_an_empty_symbol` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L485)), `verifier_rejects_a_branch_to_a_nonexistent_block` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L496](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L496)), `verifier_rejects_incompatible_representations_across_a_branch_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L522)) and 6 more  

### `require_representation`

**fn** · `pub(in ::verify)` · [lines 131–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L131-L147)

```rust
fn require_representation(
    function: &Function,
    value: ValueId,
    expected: Representation,
) -> Result<(), VerifyError>
```

Error unless `value` has the `expected` representation.

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L60))  
**Calls** (3): [`Representation`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs)  

### `reachable_blocks`

**fn** · `pub(in ::verify)` · [lines 150–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L150-L166)

```rust
fn reachable_blocks(
    function: &Function,
    blocks: &BTreeMap<BlockId, &crate::Block>,
) -> Result<BTreeSet<BlockId>, VerifyError>
```

Blocks reachable from the entry; an edge to a missing block is an error.

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L98))  
**Calls** (4): [`Block`](clojure-ir-src-model_rs), [`BlockId`](clojure-ir-src-model_rs), [`successors`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs)  

### `predecessors`

**fn** · `pub(in ::verify)` · [lines 169–189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L169-L189)

```rust
fn predecessors(
    function: &Function,
    blocks: &BTreeMap<BlockId, &crate::Block>,
) -> Result<BTreeMap<BlockId, BTreeSet<BlockId>>, VerifyError>
```

Predecessors of every block; an edge to a missing block is an error.

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L99))  
**Calls** (5): [`Block`](clojure-ir-src-model_rs), [`BlockId`](clojure-ir-src-model_rs), [`successors`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs), [`map`](clojure-span-src-lib_rs)  

### `dominators`

**fn** · `pub(in ::verify)` · [lines 192–234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L192-L234)

```rust
fn dominators(
    entry: BlockId,
    reachable: &BTreeSet<BlockId>,
    predecessors: &BTreeMap<BlockId, BTreeSet<BlockId>>,
) -> BTreeMap<BlockId, BTreeSet<BlockId>>
```

Dominator sets of the reachable blocks, by iterative data flow.

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L100))  
**Calls** (1): [`BlockId`](clojure-ir-src-model_rs)  

### `verify_use`

**fn** · `pub(in ::verify)` · [lines 238–272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L238-L272)

```rust
fn verify_use(
    value: ValueId,
    use_block: BlockId,
    use_index: Option<usize>,
    definitions: &BTreeMap<ValueId, (BlockId, Option<usize>)>,
    dominators: &BTreeMap<BlockId, BTreeSet<BlockId>>,
) -> Result<(), VerifyError>
```

Checks that the definition of `value` precedes its use in the same block or
dominates the using block.

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L104))  
**Calls** (3): [`BlockId`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs)  

### `verify_edges`

**fn** · `pub(in ::verify)` · [lines 277–327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L277-L327)

```rust
fn verify_edges(
    function: &Function,
    source: BlockId,
    terminator: &Terminator,
    blocks: &BTreeMap<BlockId, &crate::Block>,
) -> Result<(), VerifyError>
```

Checks that each edge of `terminator` targets an existing block and passes
one compatible value per parameter; an unknown-tagged parameter accepts any
value except an unboxed fixnum.

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L110))  
**Calls** (7): [`Block`](clojure-ir-src-model_rs), [`BlockId`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs), [`len`](clojure-span-src-lib_rs)  

### `verify_roots`

**fn** · `pub(in ::verify)` · [lines 331–372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L331-L372)

```rust
fn verify_roots(function: &Function) -> Result<(), VerifyError>
```

Checks the root plan: slots are distinct and hold heap-capable values, and
every heap-capable value live across a possible safepoint has a slot.

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L125))  
**Calls** (5): [`compute_liveness`](clojure-ir-src-analysis_rs), [`ValueId`](clojure-ir-src-model_rs), [`is_heap_capable`](clojure-ir-src-model_rs), [`may_safepoint`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs)
