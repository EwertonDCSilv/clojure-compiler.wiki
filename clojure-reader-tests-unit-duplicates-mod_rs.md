# `src/compiler/clojure-reader/tests/unit/duplicates/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/duplicates](clojure-reader-tests-unit-duplicates) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs) · **Language:** Rust · **Lines:** 58 · **Functions:** 1 (0 documented)

## Overview

Unit tests for duplicates.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L6) | fn | `key` | *undocumented* |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L12) | test | `equal_values_share_a_key` | *test; its name states the checked behavior* |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L22) | test | `distinct_values_have_distinct_keys` | *test; its name states the checked behavior* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L35) | test | `regexes_and_collections_holding_them_have_no_key` | *test; its name states the checked behavior* |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L42) | test | `first_duplicate_returns_the_earliest_repeat` | *test; its name states the checked behavior* |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L51) | test | `line_column_counts_characters_after_the_last_newline` | *test; its name states the checked behavior* |

## Items

### `key`

**fn** · `private` · [lines 6–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L6-L9)

```rust
fn key(source: &str) -> Option<String>
```

*undocumented.*

### `equal_values_share_a_key`

**test** · `private` · [lines 12–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L12-L19)

```rust
fn equal_values_share_a_key()
```

*test; its name states the checked behavior.*

### `distinct_values_have_distinct_keys`

**test** · `private` · [lines 22–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L22-L32)

```rust
fn distinct_values_have_distinct_keys()
```

*test; its name states the checked behavior.*

### `regexes_and_collections_holding_them_have_no_key`

**test** · `private` · [lines 35–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L35-L39)

```rust
fn regexes_and_collections_holding_them_have_no_key()
```

*test; its name states the checked behavior.*

### `first_duplicate_returns_the_earliest_repeat`

**test** · `private` · [lines 42–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L42-L48)

```rust
fn first_duplicate_returns_the_earliest_repeat()
```

*test; its name states the checked behavior.*

### `line_column_counts_characters_after_the_last_newline`

**test** · `private` · [lines 51–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L51-L58)

```rust
fn line_column_counts_characters_after_the_last_newline()
```

*test; its name states the checked behavior.*
