# `src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/reader_conditional](clojure-reader-tests-unit-reader_conditional) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs) · **Language:** Rust · **Lines:** 146 · **Functions:** 2 (2 documented)

## Overview

Unit tests for reader_conditional.rs.

## At a glance

- **Defines:** 2 fn, 10 test
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (3), [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L7) | fn | `printed` | Reads `source` and prints its forms as `clojure-native read` does. |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L17) | fn | `first_error` | Reads `source` and returns the first diagnostic's code and byte range. |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L24) | test | `native_features_and_default_match_in_source_order` | *test; its name states the checked behavior* |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L45) | test | `no_matching_branch_reads_as_nothing` | *test; its name states the checked behavior* |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L61) | test | `splicing_inserts_the_forms_into_the_enclosing_collection` | *test; its name states the checked behavior* |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L77) | test | `separators_but_not_comments_may_precede_the_list` | *test; its name states the checked behavior* |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L87) | test | `unselected_branches_are_read_under_suppression` | *test; its name states the checked behavior* |
| [104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L104) | test | `placeholders_of_unselected_branches_count_toward_the_arity` | *test; its name states the checked behavior* |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L109) | test | `malformed_conditionals_are_e0041` | *test; its name states the checked behavior* |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L126) | test | `invalid_splicing_is_e0042` | *test; its name states the checked behavior* |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L134) | test | `unclosed_or_mismatched_conditionals_keep_the_collection_codes` | *test; its name states the checked behavior* |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L143) | test | `a_selected_form_keeps_its_span` | *test; its name states the checked behavior* |

## Items

### `printed`

**fn** · `private` · [lines 7–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L7-L14)

```rust
fn printed(source: &str) -> String
```

Reads `source` and prints its forms as `clojure-native read` does.

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `first_error`

**fn** · `private` · [lines 17–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L17-L21)

```rust
fn first_error(source: &str) -> (&'static str, u32, u32)
```

Reads `source` and returns the first diagnostic's code and byte range.

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `native_features_and_default_match_in_source_order`

**test** · `private` · [lines 24–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L24-L42)

```rust
fn native_features_and_default_match_in_source_order()
```

*test; its name states the checked behavior.*

**Calls** (1): [`is_native_feature`](clojure-reader-src-reader_conditional_rs)  

### `no_matching_branch_reads_as_nothing`

**test** · `private` · [lines 45–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L45-L58)

```rust
fn no_matching_branch_reads_as_nothing()
```

*test; its name states the checked behavior.*

### `splicing_inserts_the_forms_into_the_enclosing_collection`

**test** · `private` · [lines 61–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L61-L74)

```rust
fn splicing_inserts_the_forms_into_the_enclosing_collection()
```

*test; its name states the checked behavior.*

### `separators_but_not_comments_may_precede_the_list`

**test** · `private` · [lines 77–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L77-L84)

```rust
fn separators_but_not_comments_may_precede_the_list()
```

*test; its name states the checked behavior.*

### `unselected_branches_are_read_under_suppression`

**test** · `private` · [lines 87–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L87-L101)

```rust
fn unselected_branches_are_read_under_suppression()
```

*test; its name states the checked behavior.*

### `placeholders_of_unselected_branches_count_toward_the_arity`

**test** · `private` · [lines 104–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L104-L106)

```rust
fn placeholders_of_unselected_branches_count_toward_the_arity()
```

*test; its name states the checked behavior.*

### `malformed_conditionals_are_e0041`

**test** · `private` · [lines 109–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L109-L123)

```rust
fn malformed_conditionals_are_e0041()
```

*test; its name states the checked behavior.*

### `invalid_splicing_is_e0042`

**test** · `private` · [lines 126–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L126-L131)

```rust
fn invalid_splicing_is_e0042()
```

*test; its name states the checked behavior.*

### `unclosed_or_mismatched_conditionals_keep_the_collection_codes`

**test** · `private` · [lines 134–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L134-L140)

```rust
fn unclosed_or_mismatched_conditionals_keep_the_collection_codes()
```

*test; its name states the checked behavior.*

### `a_selected_form_keeps_its_span`

**test** · `private` · [lines 143–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L143-L146)

```rust
fn a_selected_form_keeps_its_span()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)
