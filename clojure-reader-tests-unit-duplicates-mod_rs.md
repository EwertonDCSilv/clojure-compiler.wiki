# `src/compiler/clojure-reader/tests/unit/duplicates/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/duplicates](clojure-reader-tests-unit-duplicates) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs) · **Language:** Rust · **Lines:** 58 · **Functions:** 1 (0 documented)

## Overview

Unit tests for duplicates.rs.

## At a glance

- **Defines:** 1 fn, 5 test
- **Depends on:** [duplicates.rs](clojure-reader-src-duplicates_rs) (3), [lib.rs](clojure-reader-src-lib_rs) (2), [lib.rs](clojure-span-src-lib_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L6) | fn | `key` | *undocumented* |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L12) | test | `equal_values_share_a_key` | *test; its name states the checked behavior* |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L22) | test | `distinct_values_have_distinct_keys` | *test; its name states the checked behavior* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L35) | test | `regexes_and_collections_holding_them_have_no_key` | *test; its name states the checked behavior* |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L42) | test | `first_duplicate_returns_the_earliest_repeat` | *test; its name states the checked behavior* |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L51) | test | `line_column_counts_characters_after_the_last_newline` | *test; its name states the checked behavior* |

## Items

### `key`

**fn** · `private` · [lines 6–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L6-L9)

```rust
fn key(source: &str) -> Option<String>
```

*undocumented.*

**Calls** (2): [`value_key`](clojure-reader-src-duplicates_rs), [`read_all`](clojure-reader-src-lib_rs)  
**Exercised by tests** (3): `equal_values_share_a_key` in [mod.rs](clojure-reader-tests-unit-duplicates-mod_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L13)), `distinct_values_have_distinct_keys` in [mod.rs](clojure-reader-tests-unit-duplicates-mod_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L30)), `regexes_and_collections_holding_them_have_no_key` in [mod.rs](clojure-reader-tests-unit-duplicates-mod_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L36))  

### `equal_values_share_a_key`

**test** · `private` · [lines 12–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L12-L19)

```rust
fn equal_values_share_a_key()
```

*test; its name states the checked behavior.*

**Calls** (1): [`key`](clojure-reader-tests-unit-duplicates-mod_rs)  

### `distinct_values_have_distinct_keys`

**test** · `private` · [lines 22–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L22-L32)

```rust
fn distinct_values_have_distinct_keys()
```

*test; its name states the checked behavior.*

**Calls** (3): [`key`](clojure-reader-tests-unit-duplicates-mod_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `regexes_and_collections_holding_them_have_no_key`

**test** · `private` · [lines 35–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L35-L39)

```rust
fn regexes_and_collections_holding_them_have_no_key()
```

*test; its name states the checked behavior.*

**Calls** (1): [`key`](clojure-reader-tests-unit-duplicates-mod_rs)  

### `first_duplicate_returns_the_earliest_repeat`

**test** · `private` · [lines 42–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L42-L48)

```rust
fn first_duplicate_returns_the_earliest_repeat()
```

*test; its name states the checked behavior.*

**Calls** (2): [`first_duplicate`](clojure-reader-src-duplicates_rs), [`read_all`](clojure-reader-src-lib_rs)  

### `line_column_counts_characters_after_the_last_newline`

**test** · `private` · [lines 51–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L51-L58)

```rust
fn line_column_counts_characters_after_the_last_newline()
```

*test; its name states the checked behavior.*

**Calls** (1): [`line_column`](clojure-reader-src-duplicates_rs)
