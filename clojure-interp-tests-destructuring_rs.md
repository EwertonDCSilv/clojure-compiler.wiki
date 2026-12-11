# `src/compiler/clojure-interp/tests/destructuring.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/tests](clojure-interp-tests) · **Source:** [destructuring.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs) · **Language:** Rust · **Lines:** 84 · **Functions:** 2 (0 documented)

## Overview

Parameter and `let` destructuring in the bootstrap interpreter (#245).

Build-time user macros run in this interpreter, so macros such as Pedestal's
`deprecated` (`[label & {:keys [in noun]}]`) and `with-split-path`
(`[path [path-term remaining-path] & body]`) need it. Expected values were
produced by Clojure/JVM 1.12.5 from the same forms.

## At a glance

- **Defines:** 2 fn, 5 test
- **Depends on:** [lib.rs](clojure-interp-src-lib_rs) (6), [lib.rs](clojure-value-src-lib_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L11) | fn | `eval` | *undocumented* |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L16) | fn | `eval_error` | *undocumented* |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L25) | test | `vector_parameters_bind_positions_rest_and_whole_value` | *test; its name states the checked behavior* |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L41) | test | `map_patterns_read_keys_strings_symbols_and_defaults` | *test; its name states the checked behavior* |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L61) | test | `map_rest_parameter_binds_keyword_arguments` | *test; its name states the checked behavior* |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L71) | test | `recur_rebinds_a_destructured_parameter` | *test; its name states the checked behavior* |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L79) | test | `malformed_patterns_and_odd_keyword_arguments_are_rejected` | *test; its name states the checked behavior* |

## Items

### `eval`

**fn** · `private` · [lines 11–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L11-L14)

```rust
fn eval(source: &str) -> String
```

*undocumented.*

**Calls** (4): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs)  

### `eval_error`

**fn** · `private` · [lines 16–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L16-L22)

```rust
fn eval_error(source: &str) -> String
```

*undocumented.*

**Calls** (4): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `malformed_patterns_and_odd_keyword_arguments_are_rejected` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L80))  

### `vector_parameters_bind_positions_rest_and_whole_value`

**test** · `private` · [lines 25–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L25-L38)

```rust
fn vector_parameters_bind_positions_rest_and_whole_value()
```

*test; its name states the checked behavior.*

### `map_patterns_read_keys_strings_symbols_and_defaults`

**test** · `private` · [lines 41–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L41-L58)

```rust
fn map_patterns_read_keys_strings_symbols_and_defaults()
```

*test; its name states the checked behavior.*

### `map_rest_parameter_binds_keyword_arguments`

**test** · `private` · [lines 61–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L61-L68)

```rust
fn map_rest_parameter_binds_keyword_arguments()
```

*test; its name states the checked behavior.*

### `recur_rebinds_a_destructured_parameter`

**test** · `private` · [lines 71–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L71-L76)

```rust
fn recur_rebinds_a_destructured_parameter()
```

*test; its name states the checked behavior.*

### `malformed_patterns_and_odd_keyword_arguments_are_rejected`

**test** · `private` · [lines 79–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L79-L84)

```rust
fn malformed_patterns_and_odd_keyword_arguments_are_rejected()
```

*test; its name states the checked behavior.*

**Calls** (1): [`eval_error`](clojure-interp-tests-destructuring_rs)
