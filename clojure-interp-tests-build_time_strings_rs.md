# `src/compiler/clojure-interp/tests/build_time_strings.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/tests](clojure-interp-tests) · **Source:** [build_time_strings.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs) · **Language:** Rust · **Lines:** 85 · **Functions:** 2 (1 documented)

## Overview

Build-time `clojure.string` and regex matching in the bootstrap interpreter (#429).

Expected values are those of Clojure/JVM 1.12.5 for the same expressions.

## At a glance

- **Defines:** 2 fn, 6 test
- **Depends on:** [lib.rs](clojure-interp-src-lib_rs) (3), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-value-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L9) | fn | `eval` | Evaluates `body` after an `ns` form that aliases `clojure.string` as `str`. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L18) | fn | `check` | *undocumented* |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L23) | test | `ring_codec_detects_no_replacement_bug` | *test; its name states the checked behavior* |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L29) | test | `replace_accepts_string_char_and_regex_patterns` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L43) | test | `regex_matching_follows_java_priority_and_line_rules` | *test; its name states the checked behavior* |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L55) | test | `split_join_and_case_functions_match_the_jvm` | *test; its name states the checked behavior* |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L75) | test | `constructs_outside_the_build_time_subset_are_reported` | *test; its name states the checked behavior* |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L83) | test | `replace_converts_a_non_string_input_with_str` | *test; its name states the checked behavior* |

## Items

### `eval`

**fn** · `private` · [lines 9–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L9-L16)

```rust
fn eval(body: &str) -> Result<String, String>
```

Evaluates `body` after an `ns` form that aliases `clojure.string` as `str`.

**Calls** (5): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs)  

### `check`

**fn** · `private` · [lines 18–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L18-L20)

```rust
fn check(body: &str, expected: &str)
```

*undocumented.*

### `ring_codec_detects_no_replacement_bug`

**test** · `private` · [lines 23–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L23-L26)

```rust
fn ring_codec_detects_no_replacement_bug()
```

*test; its name states the checked behavior.*

### `replace_accepts_string_char_and_regex_patterns`

**test** · `private` · [lines 29–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L29-L40)

```rust
fn replace_accepts_string_char_and_regex_patterns()
```

*test; its name states the checked behavior.*

### `regex_matching_follows_java_priority_and_line_rules`

**test** · `private` · [lines 43–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L43-L52)

```rust
fn regex_matching_follows_java_priority_and_line_rules()
```

*test; its name states the checked behavior.*

### `split_join_and_case_functions_match_the_jvm`

**test** · `private` · [lines 55–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L55-L72)

```rust
fn split_join_and_case_functions_match_the_jvm()
```

*test; its name states the checked behavior.*

### `constructs_outside_the_build_time_subset_are_reported`

**test** · `private` · [lines 75–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L75-L80)

```rust
fn constructs_outside_the_build_time_subset_are_reported()
```

*test; its name states the checked behavior.*

### `replace_converts_a_non_string_input_with_str`

**test** · `private` · [lines 83–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L83-L85)

```rust
fn replace_converts_a_non_string_input_with_str()
```

*test; its name states the checked behavior.*
