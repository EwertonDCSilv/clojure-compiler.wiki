# `src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/integer_literal](clojure-reader-tests-unit-integer_literal) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs) · **Language:** Rust · **Lines:** 119 · **Functions:** 0 (0 documented)

## Overview

Unit tests for integer_literal.rs.

## At a glance

- **Defines:** 7 test
- **Depends on:** [integer_literal.rs](clojure-reader-src-integer_literal_rs) (11)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L6) | test | `reads_hexadecimal_octal_and_explicit_radix_values` | *test; its name states the checked behavior* |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L33) | test | `n_is_a_digit_in_an_explicit_radix_and_a_suffix_otherwise` | *test; its name states the checked behavior* |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L49) | test | `values_reach_both_i64_limits` | *test; its name states the checked behavior* |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L66) | test | `values_beyond_i64_are_out_of_range` | *test; its name states the checked behavior* |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L86) | test | `an_invalid_digit_is_reported_before_an_overflow` | *test; its name states the checked behavior* |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L95) | test | `malformed_radix_literals_are_rejected` | *test; its name states the checked behavior* |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L112) | test | `other_tokens_are_left_to_the_decimal_path` | *test; its name states the checked behavior* |

## Items

### `reads_hexadecimal_octal_and_explicit_radix_values`

**test** · `private` · [lines 6–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L6-L30)

```rust
fn reads_hexadecimal_octal_and_explicit_radix_values()
```

*test; its name states the checked behavior.*

**Calls** (1): [`parse_radix_integer`](clojure-reader-src-integer_literal_rs)  

### `n_is_a_digit_in_an_explicit_radix_and_a_suffix_otherwise`

**test** · `private` · [lines 33–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L33-L46)

```rust
fn n_is_a_digit_in_an_explicit_radix_and_a_suffix_otherwise()
```

*test; its name states the checked behavior.*

**Calls** (2): [`RadixError`](clojure-reader-src-integer_literal_rs), [`parse_radix_integer`](clojure-reader-src-integer_literal_rs)  

### `values_reach_both_i64_limits`

**test** · `private` · [lines 49–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L49-L63)

```rust
fn values_reach_both_i64_limits()
```

*test; its name states the checked behavior.*

**Calls** (1): [`parse_radix_integer`](clojure-reader-src-integer_literal_rs)  

### `values_beyond_i64_are_out_of_range`

**test** · `private` · [lines 66–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L66-L83)

```rust
fn values_beyond_i64_are_out_of_range()
```

*test; its name states the checked behavior.*

**Calls** (2): [`RadixError`](clojure-reader-src-integer_literal_rs), [`parse_radix_integer`](clojure-reader-src-integer_literal_rs)  

### `an_invalid_digit_is_reported_before_an_overflow`

**test** · `private` · [lines 86–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L86-L92)

```rust
fn an_invalid_digit_is_reported_before_an_overflow()
```

*test; its name states the checked behavior.*

**Calls** (2): [`RadixError`](clojure-reader-src-integer_literal_rs), [`parse_radix_integer`](clojure-reader-src-integer_literal_rs)  

### `malformed_radix_literals_are_rejected`

**test** · `private` · [lines 95–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L95-L109)

```rust
fn malformed_radix_literals_are_rejected()
```

*test; its name states the checked behavior.*

**Calls** (2): [`RadixError`](clojure-reader-src-integer_literal_rs), [`parse_radix_integer`](clojure-reader-src-integer_literal_rs)  

### `other_tokens_are_left_to_the_decimal_path`

**test** · `private` · [lines 112–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L112-L119)

```rust
fn other_tokens_are_left_to_the_decimal_path()
```

*test; its name states the checked behavior.*

**Calls** (1): [`parse_radix_integer`](clojure-reader-src-integer_literal_rs)
