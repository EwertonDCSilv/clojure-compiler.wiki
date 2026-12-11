# `src/compiler/clojure-reader/tests/unit/record_literal/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/record_literal](clojure-reader-tests-unit-record_literal) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs) · **Language:** Rust · **Lines:** 94 · **Functions:** 2 (2 documented)

## Overview

Unit tests for record_literal.rs.

## At a glance

- **Defines:** 2 fn, 9 test
- **Depends on:** [record_literal.rs](clojure-reader-src-record_literal_rs) (4), [lib.rs](clojure-reader-src-lib_rs) (3), [lib.rs](clojure-syntax-src-lib_rs) (2), [string_literal.rs](clojure-reader-src-string_literal_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L7) | fn | `printed` | Reads `source` and prints its forms as `clojure-native read` does. |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L17) | fn | `first_error` | Reads `source` and returns the first diagnostic's code and byte range. |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L24) | test | `class_name_maps_to_the_factory_of_its_demunged_namespace` | *test; its name states the checked behavior* |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L32) | test | `class_name_needs_a_package_and_a_simple_name` | *test; its name states the checked behavior* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L39) | test | `vector_body_calls_the_positional_factory_with_quoted_arguments` | *test; its name states the checked behavior* |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L52) | test | `map_body_calls_the_map_factory_with_the_quoted_map` | *test; its name states the checked behavior* |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L58) | test | `literal_spans_the_whole_constructor` | *test; its name states the checked behavior* |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L67) | test | `other_bodies_are_rejected_over_the_tag` | *test; its name states the checked behavior* |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L79) | test | `map_body_keys_must_be_keywords` | *test; its name states the checked behavior* |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L85) | test | `class_name_without_package_or_with_namespace_is_rejected` | *test; its name states the checked behavior* |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L92) | test | `unselected_reader_conditional_branch_keeps_the_literal_unread` | *test; its name states the checked behavior* |

## Items

### `printed`

**fn** · `private` · [lines 7–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L7-L14)

```rust
fn printed(source: &str) -> String
```

Reads `source` and prints its forms as `clojure-native read` does.

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `first_error`

**fn** · `private` · [lines 17–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L17-L21)

```rust
fn first_error(source: &str) -> (&'static str, u32, u32)
```

Reads `source` and returns the first diagnostic's code and byte range.

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `class_name_maps_to_the_factory_of_its_demunged_namespace`

**test** · `private` · [lines 24–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L24-L29)

```rust
fn class_name_maps_to_the_factory_of_its_demunged_namespace()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Body`](clojure-reader-src-record_literal_rs), [`factory_name`](clojure-reader-src-record_literal_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `class_name_needs_a_package_and_a_simple_name`

**test** · `private` · [lines 32–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L32-L36)

```rust
fn class_name_needs_a_package_and_a_simple_name()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Body`](clojure-reader-src-record_literal_rs), [`factory_name`](clojure-reader-src-record_literal_rs)  

### `vector_body_calls_the_positional_factory_with_quoted_arguments`

**test** · `private` · [lines 39–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L39-L49)

```rust
fn vector_body_calls_the_positional_factory_with_quoted_arguments()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Unit`](clojure-reader-src-string_literal_rs)  

### `map_body_calls_the_map_factory_with_the_quoted_map`

**test** · `private` · [lines 52–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L52-L55)

```rust
fn map_body_calls_the_map_factory_with_the_quoted_map()
```

*test; its name states the checked behavior.*

### `literal_spans_the_whole_constructor`

**test** · `private` · [lines 58–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L58-L64)

```rust
fn literal_spans_the_whole_constructor()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `other_bodies_are_rejected_over_the_tag`

**test** · `private` · [lines 67–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L67-L76)

```rust
fn other_bodies_are_rejected_over_the_tag()
```

*test; its name states the checked behavior.*

### `map_body_keys_must_be_keywords`

**test** · `private` · [lines 79–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L79-L82)

```rust
fn map_body_keys_must_be_keywords()
```

*test; its name states the checked behavior.*

### `class_name_without_package_or_with_namespace_is_rejected`

**test** · `private` · [lines 85–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L85-L89)

```rust
fn class_name_without_package_or_with_namespace_is_rejected()
```

*test; its name states the checked behavior.*

### `unselected_reader_conditional_branch_keeps_the_literal_unread`

**test** · `private` · [lines 92–94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L92-L94)

```rust
fn unselected_reader_conditional_branch_keeps_the_literal_unread()
```

*test; its name states the checked behavior.*
