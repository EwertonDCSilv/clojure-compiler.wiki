# `src/compiler/clojure-interp/tests/interp_gaps.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/tests](clojure-interp-tests) · **Source:** [interp_gaps.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs) · **Language:** Rust · **Lines:** 144 · **Functions:** 2 (0 documented)

## Overview

Closes characterization gaps in the bootstrap interpreter (issue #116): a
normal/boundary/error case for special forms and paths not yet covered by
`tests/unit/tests/mod.rs` (`var`, `apply`, arity mismatches, unresolved
symbols, and malformed binding forms). No new special form or semantics.

## At a glance

- **Defines:** 2 fn, 19 test
- **Depends on:** [lib.rs](clojure-value-src-lib_rs) (9), [lib.rs](clojure-interp-src-lib_rs) (6)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L9) | fn | `eval_ok` | *undocumented* |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L16) | fn | `eval_err` | *undocumented* |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L25) | test | `var_resolves_a_defined_global` | *test; its name states the checked behavior* |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L30) | test | `var_on_an_undefined_global_is_an_error` | *test; its name states the checked behavior* |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L38) | test | `var_requires_a_symbol_argument` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L43) | test | `apply_spreads_the_trailing_sequence` | *test; its name states the checked behavior* |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L48) | test | `apply_accepts_an_empty_trailing_sequence` | *test; its name states the checked behavior* |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L53) | test | `apply_requires_at_least_a_function_and_one_argument` | *test; its name states the checked behavior* |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L61) | test | `apply_rejects_a_non_sequence_trailing_argument` | *test; its name states the checked behavior* |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L69) | test | `user_function_call_with_too_few_arguments_is_an_arity_error` | *test; its name states the checked behavior* |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L77) | test | `user_function_call_with_too_many_arguments_is_an_arity_error` | *test; its name states the checked behavior* |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L85) | test | `variadic_function_accepts_at_least_its_fixed_parameter_count` | *test; its name states the checked behavior* |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L97) | test | `variadic_function_rejects_fewer_than_its_fixed_parameter_count` | *test; its name states the checked behavior* |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L105) | test | `resolving_an_unbound_symbol_is_an_error` | *test; its name states the checked behavior* |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L112) | test | `let_requires_a_vector_of_bindings` | *test; its name states the checked behavior* |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L117) | test | `let_rejects_an_odd_number_of_binding_forms` | *test; its name states the checked behavior* |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L122) | test | `loop_requires_a_vector_of_bindings` | *test; its name states the checked behavior* |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L127) | test | `def_requires_a_leading_symbol` | *test; its name states the checked behavior* |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L132) | test | `def_without_an_initializer_defaults_to_nil` | *test; its name states the checked behavior* |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L137) | test | `redefining_a_global_replaces_its_previous_value` | *test; its name states the checked behavior* |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L142) | test | `recur_outside_a_loop_or_fn_is_an_error` | *test; its name states the checked behavior* |

## Items

### `eval_ok`

**fn** · `private` · [lines 9–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L9-L14)

```rust
fn eval_ok(source: &str) -> Value
```

*undocumented.*

**Calls** (4): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (6): `var_resolves_a_defined_global` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L26)), `apply_spreads_the_trailing_sequence` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L44)), `apply_accepts_an_empty_trailing_sequence` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L49)), `variadic_function_accepts_at_least_its_fixed_parameter_count` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L87)), `def_without_an_initializer_defaults_to_nil` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L133)), `redefining_a_global_replaces_its_previous_value` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L138))  

### `eval_err`

**fn** · `private` · [lines 16–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L16-L22)

```rust
fn eval_err(source: &str) -> String
```

*undocumented.*

**Calls** (3): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs)  

### `var_resolves_a_defined_global`

**test** · `private` · [lines 25–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L25-L27)

```rust
fn var_resolves_a_defined_global()
```

*test; its name states the checked behavior.*

**Calls** (2): [`eval_ok`](clojure-interp-tests-interp_gaps_rs), [`Value`](clojure-value-src-lib_rs)  

### `var_on_an_undefined_global_is_an_error`

**test** · `private` · [lines 30–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L30-L35)

```rust
fn var_on_an_undefined_global_is_an_error()
```

*test; its name states the checked behavior.*

### `var_requires_a_symbol_argument`

**test** · `private` · [lines 38–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L38-L40)

```rust
fn var_requires_a_symbol_argument()
```

*test; its name states the checked behavior.*

### `apply_spreads_the_trailing_sequence`

**test** · `private` · [lines 43–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L43-L45)

```rust
fn apply_spreads_the_trailing_sequence()
```

*test; its name states the checked behavior.*

**Calls** (2): [`eval_ok`](clojure-interp-tests-interp_gaps_rs), [`Value`](clojure-value-src-lib_rs)  

### `apply_accepts_an_empty_trailing_sequence`

**test** · `private` · [lines 48–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L48-L50)

```rust
fn apply_accepts_an_empty_trailing_sequence()
```

*test; its name states the checked behavior.*

**Calls** (2): [`eval_ok`](clojure-interp-tests-interp_gaps_rs), [`Value`](clojure-value-src-lib_rs)  

### `apply_requires_at_least_a_function_and_one_argument`

**test** · `private` · [lines 53–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L53-L58)

```rust
fn apply_requires_at_least_a_function_and_one_argument()
```

*test; its name states the checked behavior.*

### `apply_rejects_a_non_sequence_trailing_argument`

**test** · `private` · [lines 61–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L61-L66)

```rust
fn apply_rejects_a_non_sequence_trailing_argument()
```

*test; its name states the checked behavior.*

### `user_function_call_with_too_few_arguments_is_an_arity_error`

**test** · `private` · [lines 69–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L69-L74)

```rust
fn user_function_call_with_too_few_arguments_is_an_arity_error()
```

*test; its name states the checked behavior.*

### `user_function_call_with_too_many_arguments_is_an_arity_error`

**test** · `private` · [lines 77–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L77-L82)

```rust
fn user_function_call_with_too_many_arguments_is_an_arity_error()
```

*test; its name states the checked behavior.*

### `variadic_function_accepts_at_least_its_fixed_parameter_count`

**test** · `private` · [lines 85–94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L85-L94)

```rust
fn variadic_function_accepts_at_least_its_fixed_parameter_count()
```

*test; its name states the checked behavior.*

**Calls** (4): [`eval_ok`](clojure-interp-tests-interp_gaps_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs)  

### `variadic_function_rejects_fewer_than_its_fixed_parameter_count`

**test** · `private` · [lines 97–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L97-L102)

```rust
fn variadic_function_rejects_fewer_than_its_fixed_parameter_count()
```

*test; its name states the checked behavior.*

### `resolving_an_unbound_symbol_is_an_error`

**test** · `private` · [lines 105–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L105-L109)

```rust
fn resolving_an_unbound_symbol_is_an_error()
```

*test; its name states the checked behavior.*

### `let_requires_a_vector_of_bindings`

**test** · `private` · [lines 112–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L112-L114)

```rust
fn let_requires_a_vector_of_bindings()
```

*test; its name states the checked behavior.*

### `let_rejects_an_odd_number_of_binding_forms`

**test** · `private` · [lines 117–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L117-L119)

```rust
fn let_rejects_an_odd_number_of_binding_forms()
```

*test; its name states the checked behavior.*

### `loop_requires_a_vector_of_bindings`

**test** · `private` · [lines 122–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L122-L124)

```rust
fn loop_requires_a_vector_of_bindings()
```

*test; its name states the checked behavior.*

### `def_requires_a_leading_symbol`

**test** · `private` · [lines 127–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L127-L129)

```rust
fn def_requires_a_leading_symbol()
```

*test; its name states the checked behavior.*

### `def_without_an_initializer_defaults_to_nil`

**test** · `private` · [lines 132–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L132-L134)

```rust
fn def_without_an_initializer_defaults_to_nil()
```

*test; its name states the checked behavior.*

**Calls** (2): [`eval_ok`](clojure-interp-tests-interp_gaps_rs), [`Value`](clojure-value-src-lib_rs)  

### `redefining_a_global_replaces_its_previous_value`

**test** · `private` · [lines 137–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L137-L139)

```rust
fn redefining_a_global_replaces_its_previous_value()
```

*test; its name states the checked behavior.*

**Calls** (2): [`eval_ok`](clojure-interp-tests-interp_gaps_rs), [`Value`](clojure-value-src-lib_rs)  

### `recur_outside_a_loop_or_fn_is_an_error`

**test** · `private` · [lines 142–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L142-L144)

```rust
fn recur_outside_a_loop_or_fn_is_an_error()
```

*test; its name states the checked behavior.*
