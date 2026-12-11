# `src/compiler/clojure-interp/tests/macro_support.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/tests](clojure-interp-tests) · **Source:** [macro_support.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs) · **Language:** Rust · **Lines:** 175 · **Functions:** 1 (0 documented)

## Overview

Bootstrap support required to evaluate syntax-quote output in user macros.

## At a glance

- **Defines:** 1 fn, 12 test
- **Depends on:** [lib.rs](clojure-interp-src-lib_rs) (21), [lib.rs](clojure-value-src-lib_rs) (5), [gensym.rs](clojure-interp-src-gensym_rs) (2), [to_form.rs](clojure-interp-src-to_form_rs) (2), [lib.rs](clojure-span-src-lib_rs) (2), [namespace.rs](clojure-interp-src-namespace_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L8) | fn | `eval` | *undocumented* |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L14) | test | `seq_and_variadic_concat_follow_clojure_order_and_nil_rules` | *test; its name states the checked behavior* |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L25) | test | `clojure_core_qualified_special_forms_and_macros_evaluate` | *test; its name states the checked behavior* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L39) | test | `value_to_form_reifies_data_with_the_given_span` | *test; its name states the checked behavior* |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L61) | test | `value_to_form_rejects_functions` | *test; its name states the checked behavior* |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L71) | test | `type_hints_in_syntax_quote_evaluate_through_with_meta` | *test; its name states the checked behavior* |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L83) | test | `array_map_builds_maps_from_alternating_keys_and_values` | *test; its name states the checked behavior* |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L95) | test | `gensym_returns_fresh_symbols_with_the_jvm_name_shapes` | *test; its name states the checked behavior* |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L110) | test | `interpreters_sharing_a_gensym_counter_never_repeat_a_name` | *test; its name states the checked behavior* |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L126) | test | `dissoc_removes_keys_from_maps_and_keeps_nil` | *test; its name states the checked behavior* |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L134) | test | `star_ns_names_the_current_or_assigned_namespace` | *test; its name states the checked behavior* |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L146) | test | `build_time_host_configuration_reads_the_environment_only` | *test; its name states the checked behavior* |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L168) | test | `a_def_initialized_from_build_configuration_evaluates` | *test; its name states the checked behavior* |

## Items

### `eval`

**fn** · `private` · [lines 8–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L8-L11)

```rust
fn eval(source: &str) -> String
```

*undocumented.*

**Calls** (4): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs)  

### `seq_and_variadic_concat_follow_clojure_order_and_nil_rules`

**test** · `private` · [lines 14–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L14-L22)

```rust
fn seq_and_variadic_concat_follow_clojure_order_and_nil_rules()
```

*test; its name states the checked behavior.*

### `clojure_core_qualified_special_forms_and_macros_evaluate`

**test** · `private` · [lines 25–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L25-L36)

```rust
fn clojure_core_qualified_special_forms_and_macros_evaluate()
```

*test; its name states the checked behavior.*

### `value_to_form_reifies_data_with_the_given_span`

**test** · `private` · [lines 39–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L39-L58)

```rust
fn value_to_form_reifies_data_with_the_given_span()
```

*test; its name states the checked behavior.*

**Calls** (8): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`value_to_form`](clojure-interp-src-to_form_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `value_to_form_rejects_functions`

**test** · `private` · [lines 61–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L61-L68)

```rust
fn value_to_form_rejects_functions()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`value_to_form`](clojure-interp-src-to_form_rs), [`Span`](clojure-span-src-lib_rs)  

### `type_hints_in_syntax_quote_evaluate_through_with_meta`

**test** · `private` · [lines 71–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L71-L80)

```rust
fn type_hints_in_syntax_quote_evaluate_through_with_meta()
```

*test; its name states the checked behavior.*

### `array_map_builds_maps_from_alternating_keys_and_values`

**test** · `private` · [lines 83–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L83-L92)

```rust
fn array_map_builds_maps_from_alternating_keys_and_values()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs)  

### `gensym_returns_fresh_symbols_with_the_jvm_name_shapes`

**test** · `private` · [lines 95–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L95-L107)

```rust
fn gensym_returns_fresh_symbols_with_the_jvm_name_shapes()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs)  

### `interpreters_sharing_a_gensym_counter_never_repeat_a_name`

**test** · `private` · [lines 110–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L110-L123)

```rust
fn interpreters_sharing_a_gensym_counter_never_repeat_a_name()
```

*test; its name states the checked behavior.*

**Calls** (6): [`GensymCounter`](clojure-interp-src-gensym_rs), [`with_core_and_gensym`](clojure-interp-src-gensym_rs), [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs)  

### `dissoc_removes_keys_from_maps_and_keeps_nil`

**test** · `private` · [lines 126–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L126-L131)

```rust
fn dissoc_removes_keys_from_maps_and_keeps_nil()
```

*test; its name states the checked behavior.*

### `star_ns_names_the_current_or_assigned_namespace`

**test** · `private` · [lines 134–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L134-L143)

```rust
fn star_ns_names_the_current_or_assigned_namespace()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`set_namespace`](clojure-interp-src-namespace_rs), [`pr_str`](clojure-value-src-lib_rs)  

### `build_time_host_configuration_reads_the_environment_only`

**test** · `private` · [lines 146–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L146-L165)

```rust
fn build_time_host_configuration_reads_the_environment_only()
```

*test; its name states the checked behavior.*

### `a_def_initialized_from_build_configuration_evaluates`

**test** · `private` · [lines 168–175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L168-L175)

```rust
fn a_def_initialized_from_build_configuration_evaluates()
```

*test; its name states the checked behavior.*
