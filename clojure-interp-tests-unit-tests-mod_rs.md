# `src/compiler/clojure-interp/tests/unit/tests/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/tests/unit/tests](clojure-interp-tests-unit-tests) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs) · **Language:** Rust · **Lines:** 220 · **Functions:** 3 (0 documented)

## Overview

Behavioral tests for bootstrap evaluation, macro expansion, and primitives.

## At a glance

- **Defines:** 3 fn, 18 test
- **Depends on:** [lib.rs](clojure-interp-src-lib_rs) (17), [lib.rs](clojure-value-src-lib_rs) (16)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L5) | fn | `eval_str` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L10) | fn | `eval_out` | *undocumented* |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L16) | fn | `eval_err` | *undocumented* |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L22) | test | `literals_and_arith` | *test; its name states the checked behavior* |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L31) | test | `overflow_is_error` | *test; its name states the checked behavior* |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L40) | test | `if_let_fn_closures` | *test; its name states the checked behavior* |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L54) | test | `defn_and_recursion` | *test; its name states the checked behavior* |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L60) | test | `loop_recur` | *test; its name states the checked behavior* |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L66) | test | `recur_tail_no_overflow` | *test; its name states the checked behavior* |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L73) | test | `core_higher_order` | *test; its name states the checked behavior* |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L84) | test | `macros_cond_and_or_thread` | *test; its name states the checked behavior* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L98) | test | `collections` | *test; its name states the checked behavior* |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L108) | test | `hello_world_prints` | *test; its name states the checked behavior* |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L116) | test | `errors_have_span` | *test; its name states the checked behavior* |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L124) | test | `quote_yields_data` | *test; its name states the checked behavior* |
| [130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L130) | test | `arithmetic_comparisons_and_numeric_errors` | *test; its name states the checked behavior* |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L150) | test | `predicates_cover_scalars_collections_and_functions` | *test; its name states the checked behavior* |
| [164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L164) | test | `collection_constructors_and_accessors` | *test; its name states the checked behavior* |
| [184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L184) | test | `assoc_supports_maps_vectors_and_reports_bounds` | *test; its name states the checked behavior* |
| [194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L194) | test | `names_ranges_and_sequence_errors` | *test; its name states the checked behavior* |
| [208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L208) | test | `print_variants_and_core_sequence_functions` | *test; its name states the checked behavior* |

## Items

### `eval_str`

**fn** · `private` · [lines 5–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L5-L8)

```rust
fn eval_str(src: &str) -> Value
```

*undocumented.*

**Calls** (4): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `eval_out`

**fn** · `private` · [lines 10–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L10-L14)

```rust
fn eval_out(src: &str) -> String
```

*undocumented.*

**Calls** (4): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`take_output`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs)  

### `eval_err`

**fn** · `private` · [lines 16–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L16-L19)

```rust
fn eval_err(src: &str) -> EvalError
```

*undocumented.*

**Calls** (4): [`EvalError`](clojure-interp-src-lib_rs), [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs)  

### `literals_and_arith`

**test** · `private` · [lines 22–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L22-L28)

```rust
fn literals_and_arith()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `overflow_is_error`

**test** · `private` · [lines 31–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L31-L37)

```rust
fn overflow_is_error()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs)  

### `if_let_fn_closures`

**test** · `private` · [lines 40–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L40-L51)

```rust
fn if_let_fn_closures()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `defn_and_recursion`

**test** · `private` · [lines 54–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L54-L57)

```rust
fn defn_and_recursion()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `loop_recur`

**test** · `private` · [lines 60–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L60-L63)

```rust
fn loop_recur()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `recur_tail_no_overflow`

**test** · `private` · [lines 66–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L66-L70)

```rust
fn recur_tail_no_overflow()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `core_higher_order`

**test** · `private` · [lines 73–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L73-L81)

```rust
fn core_higher_order()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `macros_cond_and_or_thread`

**test** · `private` · [lines 84–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L84-L95)

```rust
fn macros_cond_and_or_thread()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `collections`

**test** · `private` · [lines 98–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L98-L105)

```rust
fn collections()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `hello_world_prints`

**test** · `private` · [lines 108–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L108-L113)

```rust
fn hello_world_prints()
```

*test; its name states the checked behavior.*

### `errors_have_span`

**test** · `private` · [lines 116–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L116-L121)

```rust
fn errors_have_span()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs)  

### `quote_yields_data`

**test** · `private` · [lines 124–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L124-L127)

```rust
fn quote_yields_data()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `arithmetic_comparisons_and_numeric_errors`

**test** · `private` · [lines 130–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L130-L147)

```rust
fn arithmetic_comparisons_and_numeric_errors()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `predicates_cover_scalars_collections_and_functions`

**test** · `private` · [lines 150–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L150-L161)

```rust
fn predicates_cover_scalars_collections_and_functions()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `collection_constructors_and_accessors`

**test** · `private` · [lines 164–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L164-L181)

```rust
fn collection_constructors_and_accessors()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `assoc_supports_maps_vectors_and_reports_bounds`

**test** · `private` · [lines 184–191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L184-L191)

```rust
fn assoc_supports_maps_vectors_and_reports_bounds()
```

*test; its name states the checked behavior.*

### `names_ranges_and_sequence_errors`

**test** · `private` · [lines 194–205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L194-L205)

```rust
fn names_ranges_and_sequence_errors()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `print_variants_and_core_sequence_functions`

**test** · `private` · [lines 208–220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L208-L220)

```rust
fn print_variants_and_core_sequence_functions()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)
