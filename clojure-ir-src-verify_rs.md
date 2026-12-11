# `src/compiler/clojure-ir/src/verify.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [verify.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs) · **Language:** Rust · **Lines:** 361 · **Functions:** 9 (1 documented)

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
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L9) | struct | `VerifyOptions` | Controls stage-specific verification requirements. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L16) | struct | `VerifyError` | Stable verifier failure returned as a compiler diagnostic by callers. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L21) | method | `VerifyError::new` | *undocumented* |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L29) | trait impl method | `VerifyError::fmt` | *trait implementation; see the trait's documentation* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L37) | fn | `verify_function` | Verifies one function without panicking on malformed user-produced IR. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L129) | fn | `require_representation` | *undocumented* |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L147) | fn | `reachable_blocks` | *undocumented* |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L165) | fn | `predecessors` | *undocumented* |
| [187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L187) | fn | `dominators` | *undocumented* |
| [231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L231) | fn | `verify_use` | *undocumented* |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L267) | fn | `verify_edges` | *undocumented* |
| [319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L319) | fn | `verify_roots` | *undocumented* |

## Items

### `VerifyOptions`

**struct** · `pub` · [lines 9–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L9-L12)

```rust
pub struct VerifyOptions
```

Controls stage-specific verification requirements.

| Member | Description |
| --- | --- |
| `require_root_plan` | Require a complete root plan for every safepoint. |

### `VerifyError`

**struct** · `pub` · [lines 16–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L16-L18)

```rust
pub struct VerifyError
```

Stable verifier failure returned as a compiler diagnostic by callers.

**Used by** (10): `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs#L23)), `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L27)), `(top level)` in [verify.rs](clojure-ir-src-verify_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L20)), `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L37)), `require_representation` in [verify.rs](clojure-ir-src-verify_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L133)), `reachable_blocks` in [verify.rs](clojure-ir-src-verify_rs) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L150)), `predecessors` in [verify.rs](clojure-ir-src-verify_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L168)), `verify_use` in [verify.rs](clojure-ir-src-verify_rs) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L237)), `verify_edges` in [verify.rs](clojure-ir-src-verify_rs) ([L272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L272)), `verify_roots` in [verify.rs](clojure-ir-src-verify_rs) ([L319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L319))  

| Member | Description |
| --- | --- |
| `message` | — |

### `VerifyError::new`

**method** · `pub(in ::verify)` · in `impl VerifyError` · [lines 21–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L21-L25)

```rust
fn new(message: impl Into<String>) -> Self
```

*undocumented.*

### `VerifyError::fmt`

**trait impl method** · `private` · in `impl Display for VerifyError` · [lines 29–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L29-L31)

```rust
fn fmt(&self, formatter: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `verify_function`

**fn** · `pub` · [lines 37–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L37-L127)

```rust
pub fn verify_function(function: &Function, options: VerifyOptions) -> Result<(), VerifyError>
```

Verifies one function without panicking on malformed user-produced IR.

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L28))  
**Calls** (15): [`BlockId`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs), [`dominators`](clojure-ir-src-verify_rs), [`predecessors`](clojure-ir-src-verify_rs), [`reachable_blocks`](clojure-ir-src-verify_rs), [`require_representation`](clojure-ir-src-verify_rs), [`verify_edges`](clojure-ir-src-verify_rs), [`verify_roots`](clojure-ir-src-verify_rs), [`verify_use`](clojure-ir-src-verify_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (18): `valid_function_verifies_and_prints_deterministically` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L41)), `verifier_rejects_use_before_definition_without_panicking` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L123)), `verifier_rejects_wrong_block_argument_count` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L143)), `verifier_rejects_an_unboxed_value_at_the_public_abi` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L157)), `root_planner_covers_heap_values_live_at_safepoints` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L263)), `verifier_rejects_a_duplicated_block_id` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L440)), `verifier_rejects_a_missing_entry_block` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L448)), `verifier_rejects_a_value_defined_more_than_once` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L456)), `verifier_rejects_a_result_without_a_representation` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L466)), `verifier_rejects_a_runtime_call_with_an_empty_symbol` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L485)), `verifier_rejects_a_branch_to_a_nonexistent_block` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L496](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L496)), `verifier_rejects_incompatible_representations_across_a_branch_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L522)) and 6 more  

### `require_representation`

**fn** · `pub(in ::verify)` · [lines 129–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L129-L145)

```rust
fn require_representation(
    function: &Function,
    value: ValueId,
    expected: Representation,
) -> Result<(), VerifyError>
```

*undocumented.*

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L59))  
**Calls** (3): [`Representation`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs)  

### `reachable_blocks`

**fn** · `pub(in ::verify)` · [lines 147–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L147-L163)

```rust
fn reachable_blocks(
    function: &Function,
    blocks: &BTreeMap<BlockId, &crate::Block>,
) -> Result<BTreeSet<BlockId>, VerifyError>
```

*undocumented.*

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L97))  
**Calls** (4): [`Block`](clojure-ir-src-model_rs), [`BlockId`](clojure-ir-src-model_rs), [`successors`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs)  

### `predecessors`

**fn** · `pub(in ::verify)` · [lines 165–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L165-L185)

```rust
fn predecessors(
    function: &Function,
    blocks: &BTreeMap<BlockId, &crate::Block>,
) -> Result<BTreeMap<BlockId, BTreeSet<BlockId>>, VerifyError>
```

*undocumented.*

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L98))  
**Calls** (5): [`Block`](clojure-ir-src-model_rs), [`BlockId`](clojure-ir-src-model_rs), [`successors`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs), [`map`](clojure-span-src-lib_rs)  

### `dominators`

**fn** · `pub(in ::verify)` · [lines 187–229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L187-L229)

```rust
fn dominators(
    entry: BlockId,
    reachable: &BTreeSet<BlockId>,
    predecessors: &BTreeMap<BlockId, BTreeSet<BlockId>>,
) -> BTreeMap<BlockId, BTreeSet<BlockId>>
```

*undocumented.*

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L99))  
**Calls** (1): [`BlockId`](clojure-ir-src-model_rs)  

### `verify_use`

**fn** · `pub(in ::verify)` · [lines 231–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L231-L265)

```rust
fn verify_use(
    value: ValueId,
    use_block: BlockId,
    use_index: Option<usize>,
    definitions: &BTreeMap<ValueId, (BlockId, Option<usize>)>,
    dominators: &BTreeMap<BlockId, BTreeSet<BlockId>>,
) -> Result<(), VerifyError>
```

*undocumented.*

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L103))  
**Calls** (3): [`BlockId`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs)  

### `verify_edges`

**fn** · `pub(in ::verify)` · [lines 267–317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L267-L317)

```rust
fn verify_edges(
    function: &Function,
    source: BlockId,
    terminator: &Terminator,
    blocks: &BTreeMap<BlockId, &crate::Block>,
) -> Result<(), VerifyError>
```

*undocumented.*

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L109))  
**Calls** (7): [`Block`](clojure-ir-src-model_rs), [`BlockId`](clojure-ir-src-model_rs), [`Representation`](clojure-ir-src-model_rs), [`Terminator`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs), [`len`](clojure-span-src-lib_rs)  

### `verify_roots`

**fn** · `pub(in ::verify)` · [lines 319–360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L319-L360)

```rust
fn verify_roots(function: &Function) -> Result<(), VerifyError>
```

*undocumented.*

**Used by** (1): `verify_function` in [verify.rs](clojure-ir-src-verify_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L124))  
**Calls** (5): [`compute_liveness`](clojure-ir-src-analysis_rs), [`ValueId`](clojure-ir-src-model_rs), [`is_heap_capable`](clojure-ir-src-model_rs), [`may_safepoint`](clojure-ir-src-model_rs), [`VerifyError`](clojure-ir-src-verify_rs)
