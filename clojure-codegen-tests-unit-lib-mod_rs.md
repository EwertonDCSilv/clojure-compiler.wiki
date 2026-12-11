# `src/compiler/clojure-codegen/tests/unit/lib/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/unit/lib](clojure-codegen-tests-unit-lib) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs) · **Language:** Rust · **Lines:** 594 · **Functions:** 5 (2 documented)

## Overview

Unit tests for lib.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L6) | test | `embedded_runtime_is_the_ordered_concatenation_of_unique_modules` | *test; its name states the checked behavior* |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L18) | test | `collects_strings_from_every_nested_ast_container` | *test; its name states the checked behavior* |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L80) | test | `compiles_minimal_program_to_nonempty_object` | *test; its name states the checked behavior* |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L93) | test | `compiles_with_every_supported_optimization_level` | *test; its name states the checked behavior* |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L119) | test | `parses_public_optimization_level_names` | *test; its name states the checked behavior* |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L138) | test | `adr15_reports_a_specialized_call_without_generic_argv_spills` | *test; its name states the checked behavior* |
| [185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L185) | test | `adr15_compacts_fixnum_locals_but_keeps_an_escaped_generic_boundary` | *test; its name states the checked behavior* |
| [231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L231) | test | `adr15_compiles_every_raw_fixnum_operation_and_loop_slot` | *test; its name states the checked behavior* |
| [306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L306) | test | `default_optimization_remains_unoptimized_until_the_speed_gate_passes` | *test; its name states the checked behavior* |
| [315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L315) | test | `adr18_d1_gc_sp_flushed_once_per_call_not_per_push` | *test; its name states the checked behavior* |
| [365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L365) | test | `codegen_diagnostics_use_stable_code` | *test; its name states the checked behavior* |
| [374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L374) | fn | `runtime_calls_for_unary_body` | Runtime calls emitted for a program whose only function has one parameter and `body`. |
| [397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L397) | fn | `char_of` | *undocumented* |
| [405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L405) | test | `char_literal_is_an_immediate_without_a_runtime_call` | *test; its name states the checked behavior* |
| [428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L428) | test | `persistent_vector_test_is_inline` | *test; its name states the checked behavior* |
| [443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L443) | test | `map_test_is_inline` | *test; its name states the checked behavior* |
| [454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L454) | test | `host_object_test_is_inline` | *test; its name states the checked behavior* |
| [466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L466) | fn | `runtime_calls_for_call_with` | Runtime calls emitted for a program whose main body calls `callee` with `function` and two immediates; `__lambda_0` is a capture-free binary lambda. |
| [509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L509) | fn | `lambda_with` | *undocumented* |
| [518](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L518) | test | `function_values_become_constants_where_identity_is_unobservable` | *test; its name states the checked behavior* |
| [545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L545) | fn | `equality` | *undocumented* |
| [553](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L553) | test | `equality_with_a_fixnum_literal_is_inline` | *test; its name states the checked behavior* |
| [584](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L584) | test | `dynamic_vector_literal_up_to_one_tail_is_built_by_one_call` | *test; its name states the checked behavior* |

## Items

### `embedded_runtime_is_the_ordered_concatenation_of_unique_modules`

**test** · `private` · [lines 6–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L6-L15)

```rust
fn embedded_runtime_is_the_ordered_concatenation_of_unique_modules()
```

*test; its name states the checked behavior.*

### `collects_strings_from_every_nested_ast_container`

**test** · `private` · [lines 18–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L18-L77)

```rust
fn collects_strings_from_every_nested_ast_container()
```

*test; its name states the checked behavior.*

### `compiles_minimal_program_to_nonempty_object`

**test** · `private` · [lines 80–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L80-L90)

```rust
fn compiles_minimal_program_to_nonempty_object()
```

*test; its name states the checked behavior.*

### `compiles_with_every_supported_optimization_level`

**test** · `private` · [lines 93–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L93-L116)

```rust
fn compiles_with_every_supported_optimization_level()
```

*test; its name states the checked behavior.*

### `parses_public_optimization_level_names`

**test** · `private` · [lines 119–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L119-L135)

```rust
fn parses_public_optimization_level_names()
```

*test; its name states the checked behavior.*

### `adr15_reports_a_specialized_call_without_generic_argv_spills`

**test** · `private` · [lines 138–182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L138-L182)

```rust
fn adr15_reports_a_specialized_call_without_generic_argv_spills()
```

*test; its name states the checked behavior.*

### `adr15_compacts_fixnum_locals_but_keeps_an_escaped_generic_boundary`

**test** · `private` · [lines 185–228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L185-L228)

```rust
fn adr15_compacts_fixnum_locals_but_keeps_an_escaped_generic_boundary()
```

*test; its name states the checked behavior.*

### `adr15_compiles_every_raw_fixnum_operation_and_loop_slot`

**test** · `private` · [lines 231–303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L231-L303)

```rust
fn adr15_compiles_every_raw_fixnum_operation_and_loop_slot()
```

*test; its name states the checked behavior.*

### `default_optimization_remains_unoptimized_until_the_speed_gate_passes`

**test** · `private` · [lines 306–312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L306-L312)

```rust
fn default_optimization_remains_unoptimized_until_the_speed_gate_passes()
```

*test; its name states the checked behavior.*

### `adr18_d1_gc_sp_flushed_once_per_call_not_per_push`

**test** · `private` · [lines 315–362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L315-L362)

```rust
fn adr18_d1_gc_sp_flushed_once_per_call_not_per_push()
```

*test; its name states the checked behavior.*

### `codegen_diagnostics_use_stable_code`

**test** · `private` · [lines 365–370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L365-L370)

```rust
fn codegen_diagnostics_use_stable_code()
```

*test; its name states the checked behavior.*

### `runtime_calls_for_unary_body`

**fn** · `private` · [lines 374–395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L374-L395)

```rust
fn runtime_calls_for_unary_body(body: Ast) -> u64
```

Runtime calls emitted for a program whose only function has one parameter
and `body`.

### `char_of`

**fn** · `private` · [lines 397–402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L397-L402)

```rust
fn char_of(arg: Ast) -> Ast
```

*undocumented.*

### `char_literal_is_an_immediate_without_a_runtime_call`

**test** · `private` · [lines 405–425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L405-L425)

```rust
fn char_literal_is_an_immediate_without_a_runtime_call()
```

*test; its name states the checked behavior.*

### `persistent_vector_test_is_inline`

**test** · `private` · [lines 428–440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L428-L440)

```rust
fn persistent_vector_test_is_inline()
```

*test; its name states the checked behavior.*

### `map_test_is_inline`

**test** · `private` · [lines 443–451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L443-L451)

```rust
fn map_test_is_inline()
```

*test; its name states the checked behavior.*

### `host_object_test_is_inline`

**test** · `private` · [lines 454–462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L454-L462)

```rust
fn host_object_test_is_inline()
```

*test; its name states the checked behavior.*

### `runtime_calls_for_call_with`

**fn** · `private` · [lines 466–507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L466-L507)

```rust
fn runtime_calls_for_call_with(callee: &str, function: Ast) -> u64
```

Runtime calls emitted for a program whose main body calls `callee` with
`function` and two immediates; `__lambda_0` is a capture-free binary lambda.

### `lambda_with`

**fn** · `private` · [lines 509–515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L509-L515)

```rust
fn lambda_with(captures: Vec<Ast>) -> Ast
```

*undocumented.*

### `function_values_become_constants_where_identity_is_unobservable`

**test** · `private` · [lines 518–543](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L518-L543)

```rust
fn function_values_become_constants_where_identity_is_unobservable()
```

*test; its name states the checked behavior.*

### `equality`

**fn** · `private` · [lines 545–550](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L545-L550)

```rust
fn equality(left: Ast, right: Ast) -> Ast
```

*undocumented.*

### `equality_with_a_fixnum_literal_is_inline`

**test** · `private` · [lines 553–581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L553-L581)

```rust
fn equality_with_a_fixnum_literal_is_inline()
```

*test; its name states the checked behavior.*

### `dynamic_vector_literal_up_to_one_tail_is_built_by_one_call`

**test** · `private` · [lines 584–594](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L584-L594)

```rust
fn dynamic_vector_literal_up_to_one_tail_is_built_by_one_call()
```

*test; its name states the checked behavior.*
