# `src/compiler/clojure-syntax/src/double_text.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-syntax/src](clojure-syntax-src) · **Source:** [double_text.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs) · **Language:** Rust · **Lines:** 103 · **Functions:** 5 (5 documented)

## Overview

Renders finite `f64` values as `java.lang.Double.toString` does on JDK 19+.

Clojure prints doubles through `Double.toString`, so printed reader forms
match the JVM only with the same digits and layout. The digits form the
shortest decimal (two digits at least) that rounds back to the value; when
several decimals of that length do, the JDK picks the one closest to the
value, breaking an exact tie toward an even last digit. Values with
magnitude in `[1e-3, 1e7)` use plain
notation (`1234567.0`, `0.001`); the others use computerized scientific
notation (`1.0E10`, `4.9E-324`). Every result has at least one fraction
digit and no other trailing zero.

Non-finite values are the caller's concern: forms print them as `##Inf`,
`##-Inf`, and `##NaN`.

## At a glance

- **Defines:** 5 fn, 1 struct
- **Used by:** [lib.rs](clojure-syntax-src-lib_rs) (1)
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (2)
- **Exercised by tests in:** [mod.rs](clojure-syntax-tests-unit-double_text-mod_rs) (6)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L19) | struct | `Decimal` | Significant decimal digits and the exponent of the first one, so the value is `0.d1d2… × 10^(exponent + 1)`, or `d1.d2… × 10^exponent`. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L29) | fn | `java_double_text` | Returns the `Double.toString` text of the finite value `x`. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L41) | fn | `shortest_decimal` | Finds the decimal `Double.toString` prints for the non-negative finite `x`. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L63) | fn | `parse_exponential` | Splits Rust's `d.ddde±n` text into trimmed digits and exponent. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L78) | fn | `plain_text` | Formats `decimal` without an exponent, for exponents in `-3..7`. |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L94) | fn | `scientific_text` | Formats `decimal` as `d.dddE±n`, with at least one fraction digit. |

## Items

### `Decimal`

**struct** · `pub(in ::double_text)` · [lines 19–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L19-L24)

```rust
struct Decimal
```

Significant decimal digits and the exponent of the first one, so the value
is `0.d1d2… × 10^(exponent + 1)`, or `d1.d2… × 10^exponent`.

**Used by** (4): `shortest_decimal` in [double_text.rs](clojure-syntax-src-double_text_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L41)), `parse_exponential` in [double_text.rs](clojure-syntax-src-double_text_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L63)), `plain_text` in [double_text.rs](clojure-syntax-src-double_text_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L78)), `scientific_text` in [double_text.rs](clojure-syntax-src-double_text_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L94))  
**Exercised by tests** (1): `decimal` in [mod.rs](clojure-syntax-tests-unit-double_text-mod_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L5))  

| Member | Description |
| --- | --- |
| `digits` | Significant digits without leading or trailing zeros (except `"0"`). |
| `exponent` | The power of ten of the first digit. |

### `java_double_text`

**fn** · `pub(crate)` · [lines 29–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L29-L38)

```rust
pub(crate) fn java_double_text(x: f64) -> String
```

Returns the `Double.toString` text of the finite value `x`.

The sign of negative zero is kept: `-0.0` renders as `"-0.0"`.

**Used by** (1): `write_float` in [lib.rs](clojure-syntax-src-lib_rs) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/lib.rs#L239))  
**Calls** (3): [`plain_text`](clojure-syntax-src-double_text_rs), [`scientific_text`](clojure-syntax-src-double_text_rs), [`shortest_decimal`](clojure-syntax-src-double_text_rs)  
**Exercised by tests** (2): `java_double_text_switches_notation_at_1e_minus_3_and_1e7` in [mod.rs](clojure-syntax-tests-unit-double_text-mod_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L41)), `an_exact_tie_between_shortest_decimals_picks_the_even_digit` in [mod.rs](clojure-syntax-tests-unit-double_text-mod_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L54))  

### `shortest_decimal`

**fn** · `pub(in ::double_text)` · [lines 41–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L41-L60)

```rust
fn shortest_decimal(x: f64) -> Decimal
```

Finds the decimal `Double.toString` prints for the non-negative finite `x`.

**Used by** (1): `java_double_text` in [double_text.rs](clojure-syntax-src-double_text_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L31))  
**Calls** (3): [`len`](clojure-span-src-lib_rs), [`Decimal`](clojure-syntax-src-double_text_rs), [`parse_exponential`](clojure-syntax-src-double_text_rs)  
**Exercised by tests** (1): `shortest_decimal_pads_one_digit_results_to_the_closest_two_digits` in [mod.rs](clojure-syntax-tests-unit-double_text-mod_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L14))  

### `parse_exponential`

**fn** · `pub(in ::double_text)` · [lines 63–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L63-L75)

```rust
fn parse_exponential(text: &str) -> Decimal
```

Splits Rust's `d.ddde±n` text into trimmed digits and exponent.

**Used by** (1): `shortest_decimal` in [double_text.rs](clojure-syntax-src-double_text_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L48))  
**Calls** (1): [`Decimal`](clojure-syntax-src-double_text_rs)  

### `plain_text`

**fn** · `pub(in ::double_text)` · [lines 78–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L78-L91)

```rust
fn plain_text(decimal: &Decimal) -> String
```

Formats `decimal` without an exponent, for exponents in `-3..7`.

**Used by** (1): `java_double_text` in [double_text.rs](clojure-syntax-src-double_text_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L33))  
**Calls** (2): [`len`](clojure-span-src-lib_rs), [`Decimal`](clojure-syntax-src-double_text_rs)  
**Exercised by tests** (1): `plain_text_places_the_point_and_keeps_one_fraction_digit` in [mod.rs](clojure-syntax-tests-unit-double_text-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L22))  

### `scientific_text`

**fn** · `pub(in ::double_text)` · [lines 94–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L94-L98)

```rust
fn scientific_text(decimal: &Decimal) -> String
```

Formats `decimal` as `d.dddE±n`, with at least one fraction digit.

**Used by** (1): `java_double_text` in [double_text.rs](clojure-syntax-src-double_text_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/src/double_text.rs#L35))  
**Calls** (1): [`Decimal`](clojure-syntax-src-double_text_rs)  
**Exercised by tests** (1): `scientific_text_uses_an_upper_case_exponent_and_one_fraction_digit` in [mod.rs](clojure-syntax-tests-unit-double_text-mod_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/double_text/mod.rs#L31))
