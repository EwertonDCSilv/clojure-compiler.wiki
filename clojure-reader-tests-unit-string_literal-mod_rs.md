# `src/compiler/clojure-reader/tests/unit/string_literal/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/string_literal](clojure-reader-tests-unit-string_literal) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs) · **Language:** Rust · **Lines:** 75 · **Functions:** 1 (0 documented)

## Overview

Unit tests for string_literal.rs.

## At a glance

- **Defines:** 1 fn, 4 test
- **Depends on:** [string_literal.rs](clojure-reader-src-string_literal_rs) (8), [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L5) | fn | `span` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L10) | test | `surrogate_pairs_combine_into_one_scalar` | *test; its name states the checked behavior* |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L20) | test | `isolated_surrogates_report_the_first_unpaired_escape` | *test; its name states the checked behavior* |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L50) | test | `escape_digits_stop_at_separators_and_macro_characters` | *test; its name states the checked behavior* |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L60) | test | `escape_digits_accumulate_up_to_the_limit` | *test; its name states the checked behavior* |

## Items

### `span`

**fn** · `private` · [lines 5–7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L5-L7)

```rust
fn span(start: u32, end: u32) -> Span
```

*undocumented.*

**Calls** (1): [`Span`](clojure-span-src-lib_rs)  

### `surrogate_pairs_combine_into_one_scalar`

**test** · `private` · [lines 10–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L10-L17)

```rust
fn surrogate_pairs_combine_into_one_scalar()
```

*test; its name states the checked behavior.*

**Calls** (2): [`StringText`](clojure-reader-src-string_literal_rs), [`Unit`](clojure-reader-src-string_literal_rs)  

### `isolated_surrogates_report_the_first_unpaired_escape`

**test** · `private` · [lines 20–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L20-L47)

```rust
fn isolated_surrogates_report_the_first_unpaired_escape()
```

*test; its name states the checked behavior.*

**Calls** (2): [`StringText`](clojure-reader-src-string_literal_rs), [`Unit`](clojure-reader-src-string_literal_rs)  

### `escape_digits_stop_at_separators_and_macro_characters`

**test** · `private` · [lines 50–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L50-L57)

```rust
fn escape_digits_stop_at_separators_and_macro_characters()
```

*test; its name states the checked behavior.*

**Calls** (1): [`ends_escape_digits`](clojure-reader-src-string_literal_rs)  

### `escape_digits_accumulate_up_to_the_limit`

**test** · `private` · [lines 60–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L60-L75)

```rust
fn escape_digits_accumulate_up_to_the_limit()
```

*test; its name states the checked behavior.*

**Calls** (4): [`Reader`](clojure-reader-src-lib_rs), [`OCTAL`](clojure-reader-src-string_literal_rs), [`UNICODE`](clojure-reader-src-string_literal_rs), [`read_escape_digits`](clojure-reader-src-string_literal_rs)
