# `src/compiler/clojure-interp/src/tests.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [tests.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs) · **Language:** Rust · **Lines:** 223 · **Functions:** 3 (3 documented)

## Overview

Behavioral tests for bootstrap evaluation, macro expansion, and primitives.

## At a glance

- **Defines:** 3 fn, 18 test
- **Depends on:** [lib.rs](clojure-interp-src-lib_rs) (17), [lib.rs](clojure-value-src-lib_rs) (16)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L6) | fn | `eval_str` | Evaluates `src` over the bootstrap core and returns the last value. |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L12) | fn | `eval_out` | Evaluates `src` over the bootstrap core and returns the captured output. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L19) | fn | `eval_err` | Evaluates `src` over the bootstrap core and returns its expected failure. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L25) | test | `literals_and_arith` | *test; its name states the checked behavior* |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L34) | test | `overflow_is_error` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L43) | test | `if_let_fn_closures` | *test; its name states the checked behavior* |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L57) | test | `defn_and_recursion` | *test; its name states the checked behavior* |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L63) | test | `loop_recur` | *test; its name states the checked behavior* |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L69) | test | `recur_tail_no_overflow` | *test; its name states the checked behavior* |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L76) | test | `core_higher_order` | *test; its name states the checked behavior* |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L87) | test | `macros_cond_and_or_thread` | *test; its name states the checked behavior* |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L101) | test | `collections` | *test; its name states the checked behavior* |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L111) | test | `hello_world_prints` | *test; its name states the checked behavior* |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L119) | test | `errors_have_span` | *test; its name states the checked behavior* |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L127) | test | `quote_yields_data` | *test; its name states the checked behavior* |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L133) | test | `arithmetic_comparisons_and_numeric_errors` | *test; its name states the checked behavior* |
| [153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L153) | test | `predicates_cover_scalars_collections_and_functions` | *test; its name states the checked behavior* |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L167) | test | `collection_constructors_and_accessors` | *test; its name states the checked behavior* |
| [187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L187) | test | `assoc_supports_maps_vectors_and_reports_bounds` | *test; its name states the checked behavior* |
| [197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L197) | test | `names_ranges_and_sequence_errors` | *test; its name states the checked behavior* |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L211) | test | `print_variants_and_core_sequence_functions` | *test; its name states the checked behavior* |

## Items

### `eval_str`

**fn** · `private` · [lines 6–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L6-L9)

```rust
fn eval_str(src: &str) -> Value
```

Evaluates `src` over the bootstrap core and returns the last value.

**Calls** (4): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `eval_out`

**fn** · `private` · [lines 12–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L12-L16)

```rust
fn eval_out(src: &str) -> String
```

Evaluates `src` over the bootstrap core and returns the captured output.

**Calls** (4): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`take_output`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs)  

### `eval_err`

**fn** · `private` · [lines 19–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L19-L22)

```rust
fn eval_err(src: &str) -> EvalError
```

Evaluates `src` over the bootstrap core and returns its expected failure.

**Calls** (4): [`EvalError`](clojure-interp-src-lib_rs), [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs)  

### `literals_and_arith`

**test** · `private` · [lines 25–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L25-L31)

```rust
fn literals_and_arith()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `overflow_is_error`

**test** · `private` · [lines 34–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L34-L40)

```rust
fn overflow_is_error()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs)  

### `if_let_fn_closures`

**test** · `private` · [lines 43–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L43-L54)

```rust
fn if_let_fn_closures()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `defn_and_recursion`

**test** · `private` · [lines 57–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L57-L60)

```rust
fn defn_and_recursion()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `loop_recur`

**test** · `private` · [lines 63–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L63-L66)

```rust
fn loop_recur()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `recur_tail_no_overflow`

**test** · `private` · [lines 69–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L69-L73)

```rust
fn recur_tail_no_overflow()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `core_higher_order`

**test** · `private` · [lines 76–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L76-L84)

```rust
fn core_higher_order()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `macros_cond_and_or_thread`

**test** · `private` · [lines 87–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L87-L98)

```rust
fn macros_cond_and_or_thread()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `collections`

**test** · `private` · [lines 101–108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L101-L108)

```rust
fn collections()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `hello_world_prints`

**test** · `private` · [lines 111–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L111-L116)

```rust
fn hello_world_prints()
```

*test; its name states the checked behavior.*

### `errors_have_span`

**test** · `private` · [lines 119–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L119-L124)

```rust
fn errors_have_span()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs)  

### `quote_yields_data`

**test** · `private` · [lines 127–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L127-L130)

```rust
fn quote_yields_data()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `arithmetic_comparisons_and_numeric_errors`

**test** · `private` · [lines 133–150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L133-L150)

```rust
fn arithmetic_comparisons_and_numeric_errors()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `predicates_cover_scalars_collections_and_functions`

**test** · `private` · [lines 153–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L153-L164)

```rust
fn predicates_cover_scalars_collections_and_functions()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `collection_constructors_and_accessors`

**test** · `private` · [lines 167–184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L167-L184)

```rust
fn collection_constructors_and_accessors()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `assoc_supports_maps_vectors_and_reports_bounds`

**test** · `private` · [lines 187–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L187-L194)

```rust
fn assoc_supports_maps_vectors_and_reports_bounds()
```

*test; its name states the checked behavior.*

### `names_ranges_and_sequence_errors`

**test** · `private` · [lines 197–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L197-L208)

```rust
fn names_ranges_and_sequence_errors()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `print_variants_and_core_sequence_functions`

**test** · `private` · [lines 211–223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L211-L223)

```rust
fn print_variants_and_core_sequence_functions()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)
