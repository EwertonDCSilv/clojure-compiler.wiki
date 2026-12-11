# `src/compiler/clojure-syntax/tests/unit/double_text/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-syntax/tests/unit/double_text](clojure-syntax-tests-unit-double_text) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs) · **Language:** Rust · **Lines:** 61 · **Functions:** 1 (0 documented)

## Overview

Unit tests for double_text.rs.

## At a glance

- **Defines:** 1 fn, 5 test
- **Depends on:** [double_text.rs](clojure-syntax-src-double_text_rs) (6)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L5) | fn | `decimal` | *undocumented* |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L13) | test | `shortest_decimal_pads_one_digit_results_to_the_closest_two_digits` | *test; its name states the checked behavior* |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L21) | test | `plain_text_places_the_point_and_keeps_one_fraction_digit` | *test; its name states the checked behavior* |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L30) | test | `scientific_text_uses_an_upper_case_exponent_and_one_fraction_digit` | *test; its name states the checked behavior* |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L40) | test | `java_double_text_switches_notation_at_1e_minus_3_and_1e7` | *test; its name states the checked behavior* |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L50) | test | `an_exact_tie_between_shortest_decimals_picks_the_even_digit` | *test; its name states the checked behavior* |

## Items

### `decimal`

**fn** · `private` · [lines 5–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L5-L10)

```rust
fn decimal(digits: &str, exponent: i32) -> Decimal
```

*undocumented.*

**Calls** (1): [`Decimal`](clojure-syntax-src-double_text_rs)  
**Exercised by tests** (3): `shortest_decimal_pads_one_digit_results_to_the_closest_two_digits` in [mod.rs](clojure-syntax-tests-unit-double_text-mod_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L14)), `plain_text_places_the_point_and_keeps_one_fraction_digit` in [mod.rs](clojure-syntax-tests-unit-double_text-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L22)), `scientific_text_uses_an_upper_case_exponent_and_one_fraction_digit` in [mod.rs](clojure-syntax-tests-unit-double_text-mod_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L31))  

### `shortest_decimal_pads_one_digit_results_to_the_closest_two_digits`

**test** · `private` · [lines 13–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L13-L18)

```rust
fn shortest_decimal_pads_one_digit_results_to_the_closest_two_digits()
```

*test; its name states the checked behavior.*

**Calls** (2): [`shortest_decimal`](clojure-syntax-src-double_text_rs), [`decimal`](clojure-syntax-tests-unit-double_text-mod_rs)  

### `plain_text_places_the_point_and_keeps_one_fraction_digit`

**test** · `private` · [lines 21–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L21-L27)

```rust
fn plain_text_places_the_point_and_keeps_one_fraction_digit()
```

*test; its name states the checked behavior.*

**Calls** (2): [`plain_text`](clojure-syntax-src-double_text_rs), [`decimal`](clojure-syntax-tests-unit-double_text-mod_rs)  

### `scientific_text_uses_an_upper_case_exponent_and_one_fraction_digit`

**test** · `private` · [lines 30–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L30-L37)

```rust
fn scientific_text_uses_an_upper_case_exponent_and_one_fraction_digit()
```

*test; its name states the checked behavior.*

**Calls** (2): [`scientific_text`](clojure-syntax-src-double_text_rs), [`decimal`](clojure-syntax-tests-unit-double_text-mod_rs)  

### `java_double_text_switches_notation_at_1e_minus_3_and_1e7`

**test** · `private` · [lines 40–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L40-L47)

```rust
fn java_double_text_switches_notation_at_1e_minus_3_and_1e7()
```

*test; its name states the checked behavior.*

**Calls** (1): [`java_double_text`](clojure-syntax-src-double_text_rs)  

### `an_exact_tie_between_shortest_decimals_picks_the_even_digit`

**test** · `private` · [lines 50–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L50-L61)

```rust
fn an_exact_tie_between_shortest_decimals_picks_the_even_digit()
```

*test; its name states the checked behavior.*

**Calls** (1): [`java_double_text`](clojure-syntax-src-double_text_rs)
