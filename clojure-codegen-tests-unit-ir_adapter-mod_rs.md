# `src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/unit/ir_adapter](clojure-codegen-tests-unit-ir_adapter) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs) · **Language:** Rust · **Lines:** 255 · **Functions:** 1 (0 documented)

## Overview

Unit tests for ir_adapter.rs.

## At a glance

- **Defines:** 1 fn, 9 test
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (36), [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) (5), [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) (3), [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L6) | fn | `binary` | *undocumented* |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L14) | test | `folds_a_nested_checked_scalar_island` | *test; its name states the checked behavior* |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L25) | test | `preserves_the_runtime_slow_path_when_fixnum_folding_would_overflow` | *test; its name states the checked behavior* |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L38) | test | `simplifies_only_a_proven_constant_branch` | *test; its name states the checked behavior* |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L49) | test | `marks_fixnum_operations_closed_over_a_loop_fixed_point` | *test; its name states the checked behavior* |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L94) | test | `leaves_unknown_function_parameters_on_the_guarded_path` | *test; its name states the checked behavior* |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L112) | test | `propagates_fixnum_facts_through_a_direct_function_call` | *test; its name states the checked behavior* |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L160) | test | `does_not_specialize_parameters_of_an_escaped_function` | *test; its name states the checked behavior* |
| [200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L200) | test | `joins_every_direct_call_before_specializing_a_parameter` | *test; its name states the checked behavior* |
| [238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L238) | test | `uses_intrinsic_fixnum_results_to_remove_downstream_guards` | *test; its name states the checked behavior* |

## Items

### `binary`

**fn** · `private` · [lines 6–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L6-L11)

```rust
fn binary(primitive: Prim, left: Ast, right: Ast) -> Ast
```

*undocumented.*

**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs)  
**Exercised by tests** (9): `folds_a_nested_checked_scalar_island` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L15)), `preserves_the_runtime_slow_path_when_fixnum_folding_would_overflow` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L26)), `simplifies_only_a_proven_constant_branch` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L42)), `marks_fixnum_operations_closed_over_a_loop_fixed_point` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L53)), `leaves_unknown_function_parameters_on_the_guarded_path` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L97)), `propagates_fixnum_facts_through_a_direct_function_call` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L119)), `does_not_specialize_parameters_of_an_escaped_function` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L167)), `joins_every_direct_call_before_specializing_a_parameter` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L207)), `uses_intrinsic_fixnum_results_to_remove_downstream_guards` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L239))  

### `folds_a_nested_checked_scalar_island`

**test** · `private` · [lines 14–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L14-L22)

```rust
fn folds_a_nested_checked_scalar_island()
```

*test; its name states the checked behavior.*

**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`optimize_ast`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`binary`](clojure-codegen-tests-unit-ir_adapter-mod_rs)  

### `preserves_the_runtime_slow_path_when_fixnum_folding_would_overflow`

**test** · `private` · [lines 25–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L25-L35)

```rust
fn preserves_the_runtime_slow_path_when_fixnum_folding_would_overflow()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`optimize_ast`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`binary`](clojure-codegen-tests-unit-ir_adapter-mod_rs)  

### `simplifies_only_a_proven_constant_branch`

**test** · `private` · [lines 38–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L38-L46)

```rust
fn simplifies_only_a_proven_constant_branch()
```

*test; its name states the checked behavior.*

**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`optimize_ast`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`binary`](clojure-codegen-tests-unit-ir_adapter-mod_rs)  

### `marks_fixnum_operations_closed_over_a_loop_fixed_point`

**test** · `private` · [lines 49–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L49-L91)

```rust
fn marks_fixnum_operations_closed_over_a_loop_fixed_point()
```

*test; its name states the checked behavior.*

**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs), [`optimize_program`](clojure-codegen-src-ir_adapter_rs), [`binary`](clojure-codegen-tests-unit-ir_adapter-mod_rs)  

### `leaves_unknown_function_parameters_on_the_guarded_path`

**test** · `private` · [lines 94–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L94-L109)

```rust
fn leaves_unknown_function_parameters_on_the_guarded_path()
```

*test; its name states the checked behavior.*

**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs), [`optimize_program`](clojure-codegen-src-ir_adapter_rs), [`binary`](clojure-codegen-tests-unit-ir_adapter-mod_rs)  

### `propagates_fixnum_facts_through_a_direct_function_call`

**test** · `private` · [lines 112–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L112-L157)

```rust
fn propagates_fixnum_facts_through_a_direct_function_call()
```

*test; its name states the checked behavior.*

**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Dispatch`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs), [`optimize_program`](clojure-codegen-src-ir_adapter_rs), [`binary`](clojure-codegen-tests-unit-ir_adapter-mod_rs)  

### `does_not_specialize_parameters_of_an_escaped_function`

**test** · `private` · [lines 160–197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L160-L197)

```rust
fn does_not_specialize_parameters_of_an_escaped_function()
```

*test; its name states the checked behavior.*

**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Dispatch`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs), [`optimize_program`](clojure-codegen-src-ir_adapter_rs), [`binary`](clojure-codegen-tests-unit-ir_adapter-mod_rs)  

### `joins_every_direct_call_before_specializing_a_parameter`

**test** · `private` · [lines 200–235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L200-L235)

```rust
fn joins_every_direct_call_before_specializing_a_parameter()
```

*test; its name states the checked behavior.*

**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Dispatch`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs), [`optimize_program`](clojure-codegen-src-ir_adapter_rs), [`binary`](clojure-codegen-tests-unit-ir_adapter-mod_rs)  

### `uses_intrinsic_fixnum_results_to_remove_downstream_guards`

**test** · `private` · [lines 238–255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L238-L255)

```rust
fn uses_intrinsic_fixnum_results_to_remove_downstream_guards()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`specialize_fixnums`](clojure-codegen-src-ir_adapter-specialization_rs), [`binary`](clojure-codegen-tests-unit-ir_adapter-mod_rs)
