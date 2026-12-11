# `src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/anon_fn_args](clojure-reader-tests-unit-anon_fn_args) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs) · **Language:** Rust · **Lines:** 112 · **Functions:** 2 (2 documented)

## Overview

Unit tests for anon_fn_args.rs.

## At a glance

- **Defines:** 2 fn, 7 test
- **Depends on:** [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) (4), [lib.rs](clojure-reader-src-lib_rs) (2), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L7) | fn | `printed` | Reads one form from `source` and prints it as `clojure-native read` does. |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L12) | fn | `first_error` | Reads `source` and returns the first diagnostic's code and byte range. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L19) | test | `classifies_placeholder_tokens_like_arg_pat` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L43) | test | `canonical_names_number_bare_percent` | *test; its name states the checked behavior* |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L50) | test | `invalid_placeholders_inside_anonymous_functions_are_e0038` | *test; its name states the checked behavior* |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L70) | test | `percent_tokens_outside_anonymous_functions_stay_symbols` | *test; its name states the checked behavior* |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L77) | test | `nested_anonymous_functions_are_e0037_at_the_inner_opener` | *test; its name states the checked behavior* |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L90) | test | `quoted_placeholders_count_and_are_replaced` | *test; its name states the checked behavior* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L98) | test | `syntax_quoted_placeholders_count_and_become_gensyms` | *test; its name states the checked behavior* |

## Items

### `printed`

**fn** · `private` · [lines 7–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L7-L9)

```rust
fn printed(source: &str) -> String
```

Reads one form from `source` and prints it as `clojure-native read` does.

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `first_error`

**fn** · `private` · [lines 12–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L12-L16)

```rust
fn first_error(source: &str) -> (&'static str, u32, u32)
```

Reads `source` and returns the first diagnostic's code and byte range.

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `classifies_placeholder_tokens_like_arg_pat`

**test** · `private` · [lines 19–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L19-L40)

```rust
fn classifies_placeholder_tokens_like_arg_pat()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Placeholder`](clojure-reader-src-anon_fn_args_rs), [`placeholder`](clojure-reader-src-anon_fn_args_rs)  

### `canonical_names_number_bare_percent`

**test** · `private` · [lines 43–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L43-L47)

```rust
fn canonical_names_number_bare_percent()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Placeholder`](clojure-reader-src-anon_fn_args_rs), [`canonical_name`](clojure-reader-src-anon_fn_args_rs)  

### `invalid_placeholders_inside_anonymous_functions_are_e0038`

**test** · `private` · [lines 50–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L50-L67)

```rust
fn invalid_placeholders_inside_anonymous_functions_are_e0038()
```

*test; its name states the checked behavior.*

### `percent_tokens_outside_anonymous_functions_stay_symbols`

**test** · `private` · [lines 70–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L70-L74)

```rust
fn percent_tokens_outside_anonymous_functions_stay_symbols()
```

*test; its name states the checked behavior.*

### `nested_anonymous_functions_are_e0037_at_the_inner_opener`

**test** · `private` · [lines 77–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L77-L87)

```rust
fn nested_anonymous_functions_are_e0037_at_the_inner_opener()
```

*test; its name states the checked behavior.*

### `quoted_placeholders_count_and_are_replaced`

**test** · `private` · [lines 90–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L90-L95)

```rust
fn quoted_placeholders_count_and_are_replaced()
```

*test; its name states the checked behavior.*

### `syntax_quoted_placeholders_count_and_become_gensyms`

**test** · `private` · [lines 98–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L98-L112)

```rust
fn syntax_quoted_placeholders_count_and_become_gensyms()
```

*test; its name states the checked behavior.*

**Calls** (1): [`len`](clojure-span-src-lib_rs)
