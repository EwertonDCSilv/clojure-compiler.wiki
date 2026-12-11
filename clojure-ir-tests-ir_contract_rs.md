# `src/compiler/clojure-ir/tests/ir_contract.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/tests](clojure-ir-tests) · **Source:** [ir_contract.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs) · **Language:** Rust · **Lines:** 270 · **Functions:** 1 (0 documented)

## Overview

Public model, verifier, optimizer, printer, and GC-plan contracts.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L10) | fn | `scalar_add` | *undocumented* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L39) | test | `valid_function_verifies_and_prints_deterministically` | *test; its name states the checked behavior* |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L51) | test | `representations_join_conservatively_and_effects_remain_orthogonal` | *test; its name states the checked behavior* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L72) | test | `builder_assigns_stable_monotonic_block_and_value_ids` | *test; its name states the checked behavior* |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L89) | test | `model_queries_and_operand_rewrites_cover_every_cfg_shape` | *test; its name states the checked behavior* |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L120) | test | `verifier_rejects_use_before_definition_without_panicking` | *test; its name states the checked behavior* |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L128) | test | `verifier_rejects_wrong_block_argument_count` | *test; its name states the checked behavior* |
| [148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L148) | test | `verifier_rejects_an_unboxed_value_at_the_public_abi` | *test; its name states the checked behavior* |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L162) | test | `safe_pipeline_folds_constants_and_is_idempotent` | *test; its name states the checked behavior* |
| [177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L177) | test | `checked_folding_preserves_fixnum_overflow_operation` | *test; its name states the checked behavior* |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L207) | test | `dce_keeps_unused_io_and_removes_unused_pure_values` | *test; its name states the checked behavior* |
| [239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L239) | test | `root_planner_covers_heap_values_live_at_safepoints` | *test; its name states the checked behavior* |

## Items

### `scalar_add`

**fn** · `private` · [lines 10–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L10-L36)

```rust
fn scalar_add() -> clojure_ir::Function
```

*undocumented.*

### `valid_function_verifies_and_prints_deterministically`

**test** · `private` · [lines 39–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L39-L48)

```rust
fn valid_function_verifies_and_prints_deterministically()
```

*test; its name states the checked behavior.*

### `representations_join_conservatively_and_effects_remain_orthogonal`

**test** · `private` · [lines 51–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L51-L69)

```rust
fn representations_join_conservatively_and_effects_remain_orthogonal()
```

*test; its name states the checked behavior.*

### `builder_assigns_stable_monotonic_block_and_value_ids`

**test** · `private` · [lines 72–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L72-L86)

```rust
fn builder_assigns_stable_monotonic_block_and_value_ids()
```

*test; its name states the checked behavior.*

### `model_queries_and_operand_rewrites_cover_every_cfg_shape`

**test** · `private` · [lines 89–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L89-L117)

```rust
fn model_queries_and_operand_rewrites_cover_every_cfg_shape()
```

*test; its name states the checked behavior.*

### `verifier_rejects_use_before_definition_without_panicking`

**test** · `private` · [lines 120–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L120-L125)

```rust
fn verifier_rejects_use_before_definition_without_panicking()
```

*test; its name states the checked behavior.*

### `verifier_rejects_wrong_block_argument_count`

**test** · `private` · [lines 128–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L128-L145)

```rust
fn verifier_rejects_wrong_block_argument_count()
```

*test; its name states the checked behavior.*

### `verifier_rejects_an_unboxed_value_at_the_public_abi`

**test** · `private` · [lines 148–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L148-L159)

```rust
fn verifier_rejects_an_unboxed_value_at_the_public_abi()
```

*test; its name states the checked behavior.*

### `safe_pipeline_folds_constants_and_is_idempotent`

**test** · `private` · [lines 162–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L162-L174)

```rust
fn safe_pipeline_folds_constants_and_is_idempotent()
```

*test; its name states the checked behavior.*

### `checked_folding_preserves_fixnum_overflow_operation`

**test** · `private` · [lines 177–204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L177-L204)

```rust
fn checked_folding_preserves_fixnum_overflow_operation()
```

*test; its name states the checked behavior.*

### `dce_keeps_unused_io_and_removes_unused_pure_values`

**test** · `private` · [lines 207–236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L207-L236)

```rust
fn dce_keeps_unused_io_and_removes_unused_pure_values()
```

*test; its name states the checked behavior.*

### `root_planner_covers_heap_values_live_at_safepoints`

**test** · `private` · [lines 239–270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L239-L270)

```rust
fn root_planner_covers_heap_values_live_at_safepoints()
```

*test; its name states the checked behavior.*
