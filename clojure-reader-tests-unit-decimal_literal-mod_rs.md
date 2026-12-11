# `src/compiler/clojure-reader/tests/unit/decimal_literal/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/decimal_literal](clojure-reader-tests-unit-decimal_literal) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/decimal_literal/mod.rs) · **Language:** Rust · **Lines:** 44 · **Functions:** 0 (0 documented)

## Overview

Unit tests for decimal_literal.rs.

## At a glance

- **Defines:** 3 test
- **Depends on:** [decimal_literal.rs](clojure-reader-src-decimal_literal_rs) (3), [lib.rs](clojure-span-src-lib_rs) (2), [lib.rs](clojure-reader-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/decimal_literal/mod.rs#L6) | test | `float_literals_follow_the_lisp_reader_float_pattern` | *test; its name states the checked behavior* |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/decimal_literal/mod.rs#L20) | test | `decimal_integers_allow_one_sign_and_digits_only` | *test; its name states the checked behavior* |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/decimal_literal/mod.rs#L30) | test | `suffix_classification_reports_e0021_or_e0022_over_the_token` | *test; its name states the checked behavior* |

## Items

### `float_literals_follow_the_lisp_reader_float_pattern`

**test** · `private` · [lines 6–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/decimal_literal/mod.rs#L6-L17)

```rust
fn float_literals_follow_the_lisp_reader_float_pattern()
```

*test; its name states the checked behavior.*

**Calls** (1): [`is_float_literal`](clojure-reader-src-decimal_literal_rs)  

### `decimal_integers_allow_one_sign_and_digits_only`

**test** · `private` · [lines 20–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/decimal_literal/mod.rs#L20-L27)

```rust
fn decimal_integers_allow_one_sign_and_digits_only()
```

*test; its name states the checked behavior.*

**Calls** (1): [`is_decimal_integer`](clojure-reader-src-decimal_literal_rs)  

### `suffix_classification_reports_e0021_or_e0022_over_the_token`

**test** · `private` · [lines 30–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/decimal_literal/mod.rs#L30-L44)

```rust
fn suffix_classification_reports_e0021_or_e0022_over_the_token()
```

*test; its name states the checked behavior.*

**Calls** (4): [`arbitrary_precision_suffix`](clojure-reader-src-decimal_literal_rs), [`Reader`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)
