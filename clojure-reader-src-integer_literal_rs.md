# `src/compiler/clojure-reader/src/integer_literal.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [integer_literal.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs) · **Language:** Rust · **Lines:** 226 · **Functions:** 10 (10 documented)

## Overview

Reads Clojure integer literals written with a radix: hexadecimal `0x2a`,
octal `052`, and explicit radix `2r101010` through `36rZ`.

The grammar follows Clojure 1.12.5 `LispReader.intPat` after an optional
sign: `0x` or `0X` and hexadecimal digits, `0` and octal digits, or a radix
of one or two digits without a leading zero, `r` or `R`, and digits in that
radix, in either case. Hexadecimal and octal accept the BigInt suffix `N`;
in an explicit radix `N` is a digit, so `36rZN` is 1283. A leading zero
before any other decimal digit, as in `08`, is invalid. Decimal integers
and `0` keep the decimal path of the reader.

Values are `i64`. Clojure reads a larger value as a BigInt; this reader
rejects it instead of approximating it (`literal.bigint`, #14).

## At a glance

- **Defines:** 1 const, 2 enum, 5 fn, 5 method, 1 struct
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (1)
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (6), [lib.rs](clojure-diagnostics-src-lib_rs) (3)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-integer_literal-mod_rs) (11)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L21) | const | `RADIXES` | The radixes an explicit `NrDIGITS` literal may name. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L25) | enum | `RadixError` | Why a token written in a radix form has no `i64` value. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L40) | enum | `Sign` | The sign written before an integer literal. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L47) | method | `Sign::split` | Splits one leading `+` or `-` from `tok`. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L55) | method | `Sign::apply` | Applies the sign to a magnitude. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L65) | struct | `RadixDigits` | The digits of a radix literal, before validation and range checks. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L80) | method | `RadixDigits::value` | Converts the digits to an `i64`, rejecting what Clojure reads as a BigInt. |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L119) | method | `crate::Reader::radix_integer` | Reads `tok` as a hexadecimal, octal, or explicit-radix integer. |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L125) | method | `crate::Reader::radix_error` | Builds the diagnostic for a radix literal without an `i64` value. |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L161) | fn | `parse_radix_integer` | Parses `tok` when it is written in a radix form of `intPat`. |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L168) | fn | `match_radix_digits` | Matches an unsigned token body against the radix alternatives of `intPat`. |
| [180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L180) | fn | `match_octal` | Matches the octal digits after a leading zero, or reports the decimal digit that makes the leading zero invalid. |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L188) | fn | `match_suffixed_digits` | Matches one or more digits of `radix` with an optional BigInt suffix `N`. |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L207) | fn | `match_explicit_radix` | Matches `NrDIGITS`: a radix of one or two digits without a leading zero, `r` or `R`, and ASCII letters or digits. |

## Items

### `RADIXES`

**const** · `pub(in ::integer_literal)` · [lines 21–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L21)

```rust
const RADIXES: RangeInclusive<u32>
```

The radixes an explicit `NrDIGITS` literal may name.

**Used by** (1): `value` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L81))  

### `RadixError`

**enum** · `pub(in ::integer_literal)` · [lines 25–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L25-L36)

```rust
enum RadixError
```

Why a token written in a radix form has no `i64` value.

**Used by** (5): `value` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L80)), `radix_error` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L125)), `parse_radix_integer` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L161)), `match_radix_digits` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L168)), `match_octal` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L180))  
**Exercised by tests** (4): `n_is_a_digit_in_an_explicit_radix_and_a_suffix_otherwise` in [mod.rs](clojure-reader-tests-unit-integer_literal-mod_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L38)), `values_beyond_i64_are_out_of_range` in [mod.rs](clojure-reader-tests-unit-integer_literal-mod_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L79)), `an_invalid_digit_is_reported_before_an_overflow` in [mod.rs](clojure-reader-tests-unit-integer_literal-mod_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L90)), `malformed_radix_literals_are_rejected` in [mod.rs](clojure-reader-tests-unit-integer_literal-mod_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L97))  

| Member | Description |
| --- | --- |
| `LeadingZero` | A leading zero before a digit that is not octal, as in `08`. |
| `RadixOutOfRange` | An explicit radix outside 2 through 36, as in `37r1`. |
| `InvalidDigit` | A digit the radix does not allow, as `2` in `2r102`. |
| `OutOfRange` | A value outside `i64`, which Clojure reads as a BigInt. |
| `BigIntSuffix` | The BigInt suffix `N` after hexadecimal or octal digits. |

### `Sign`

**enum** · `pub(in ::integer_literal)` · [lines 40–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L40-L43)

```rust
enum Sign
```

The sign written before an integer literal.

**Used by** (3): `(top level)` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L45)), `value` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L80)), `parse_radix_integer` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L162))  

| Member | Description |
| --- | --- |
| `Positive` | — |
| `Negative` | — |

### `Sign::split`

**method** · `pub(in ::integer_literal)` · in `impl Sign` · [lines 47–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L47-L52)

```rust
fn split(tok: &str) -> (Self, &str)
```

Splits one leading `+` or `-` from `tok`.

### `Sign::apply`

**method** · `pub(in ::integer_literal)` · in `impl Sign` · [lines 55–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L55-L60)

```rust
fn apply(self, magnitude: i128) -> i128
```

Applies the sign to a magnitude.

### `RadixDigits`

**struct** · `pub(in ::integer_literal)` · [lines 65–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L65-L72)

```rust
struct RadixDigits<'a>
```

The digits of a radix literal, before validation and range checks.

**Used by** (5): `(top level)` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L74)), `match_radix_digits` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L168)), `match_octal` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L180)), `match_suffixed_digits` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L188)), `match_explicit_radix` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L207))  

| Member | Description |
| --- | --- |
| `radix` | 16, 8, or the radix written before `r`, which may be out of range. |
| `digits` | The digits after the prefix, without a BigInt suffix. |
| `big_int_suffix` | Whether the BigInt suffix `N` follows hexadecimal or octal digits. |

### `RadixDigits::value`

**method** · `pub(in ::integer_literal)` · in `impl RadixDigits` · [lines 80–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L80-L105)

```rust
fn value(self, sign: Sign) -> Result<i64, RadixError>
```

Converts the digits to an `i64`, rejecting what Clojure reads as a
BigInt.

Every digit is checked before the value is computed, so an invalid
digit is reported before an overflow, as `java.math.BigInteger` does.

**Used by** (1): `parse_radix_integer` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L164))  
**Calls** (4): [`RADIXES`](clojure-reader-src-integer_literal_rs), [`RadixError`](clojure-reader-src-integer_literal_rs), [`Sign`](clojure-reader-src-integer_literal_rs), [`map`](clojure-span-src-lib_rs)  

### `crate::Reader::radix_integer`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 119–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L119-L122)

```rust
pub(super) fn radix_integer(&self, tok: &str, span: Span) -> Option<Result<i64, Diagnostic>>
```

Reads `tok` as a hexadecimal, octal, or explicit-radix integer.

Returns `None` when `tok` is not written in one of those forms, so the
caller reads it as a decimal integer, a float, or an invalid number.

#### Errors

The inner result is E0022 over `span` for a leading zero before a
non-octal digit, a radix outside 2 through 36, or a digit outside the
radix, and E0021 for a value outside `i64` or a BigInt suffix.

**Used by** (1): `parse_number` in [lib.rs](clojure-reader-src-lib_rs) ([L540](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L540))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`parse_radix_integer`](clojure-reader-src-integer_literal_rs), [`radix_error`](clojure-reader-src-integer_literal_rs), [`Span`](clojure-span-src-lib_rs)  

### `crate::Reader::radix_error`

**method** · `pub(in ::integer_literal)` · in `impl crate::Reader` · [lines 125–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L125-L155)

```rust
fn radix_error(&self, tok: &str, error: RadixError, span: Span) -> Diagnostic
```

Builds the diagnostic for a radix literal without an `i64` value.

**Used by** (1): `radix_integer` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L121))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`RadixError`](clojure-reader-src-integer_literal_rs), [`Span`](clojure-span-src-lib_rs)  

### `parse_radix_integer`

**fn** · `pub(in ::integer_literal)` · [lines 161–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L161-L165)

```rust
fn parse_radix_integer(tok: &str) -> Option<Result<i64, RadixError>>
```

Parses `tok` when it is written in a radix form of `intPat`.

Returns `None` for every other token, including decimal integers and `0`.

**Used by** (1): `radix_integer` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L120))  
**Calls** (4): [`RadixError`](clojure-reader-src-integer_literal_rs), [`Sign`](clojure-reader-src-integer_literal_rs), [`match_radix_digits`](clojure-reader-src-integer_literal_rs), [`value`](clojure-reader-src-integer_literal_rs)  
**Exercised by tests** (7): `reads_hexadecimal_octal_and_explicit_radix_values` in [mod.rs](clojure-reader-tests-unit-integer_literal-mod_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L28)), `n_is_a_digit_in_an_explicit_radix_and_a_suffix_otherwise` in [mod.rs](clojure-reader-tests-unit-integer_literal-mod_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L34)), `values_reach_both_i64_limits` in [mod.rs](clojure-reader-tests-unit-integer_literal-mod_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L61)), `values_beyond_i64_are_out_of_range` in [mod.rs](clojure-reader-tests-unit-integer_literal-mod_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L78)), `an_invalid_digit_is_reported_before_an_overflow` in [mod.rs](clojure-reader-tests-unit-integer_literal-mod_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L89)), `malformed_radix_literals_are_rejected` in [mod.rs](clojure-reader-tests-unit-integer_literal-mod_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L107)), `other_tokens_are_left_to_the_decimal_path` in [mod.rs](clojure-reader-tests-unit-integer_literal-mod_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/integer_literal/mod.rs#L117))  

### `match_radix_digits`

**fn** · `pub(in ::integer_literal)` · [lines 168–176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L168-L176)

```rust
fn match_radix_digits(body: &str) -> Option<Result<RadixDigits<'_>, RadixError>>
```

Matches an unsigned token body against the radix alternatives of `intPat`.

**Used by** (1): `parse_radix_integer` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L163))  
**Calls** (6): [`RadixDigits`](clojure-reader-src-integer_literal_rs), [`RadixError`](clojure-reader-src-integer_literal_rs), [`match_explicit_radix`](clojure-reader-src-integer_literal_rs), [`match_octal`](clojure-reader-src-integer_literal_rs), [`match_suffixed_digits`](clojure-reader-src-integer_literal_rs), [`map`](clojure-span-src-lib_rs)  

### `match_octal`

**fn** · `pub(in ::integer_literal)` · [lines 180–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L180-L185)

```rust
fn match_octal(after_zero: &str) -> Option<Result<RadixDigits<'_>, RadixError>>
```

Matches the octal digits after a leading zero, or reports the decimal
digit that makes the leading zero invalid.

**Used by** (1): `match_radix_digits` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L173))  
**Calls** (4): [`RadixDigits`](clojure-reader-src-integer_literal_rs), [`RadixError`](clojure-reader-src-integer_literal_rs), [`match_suffixed_digits`](clojure-reader-src-integer_literal_rs), [`map`](clojure-span-src-lib_rs)  

### `match_suffixed_digits`

**fn** · `pub(in ::integer_literal)` · [lines 188–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L188-L199)

```rust
fn match_suffixed_digits(text: &str, radix: u32) -> Option<RadixDigits<'_>>
```

Matches one or more digits of `radix` with an optional BigInt suffix `N`.

**Used by** (2): `match_radix_digits` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L170)), `match_octal` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L181))  
**Calls** (1): [`RadixDigits`](clojure-reader-src-integer_literal_rs)  

### `match_explicit_radix`

**fn** · `pub(in ::integer_literal)` · [lines 207–221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L207-L221)

```rust
fn match_explicit_radix(body: &str) -> Option<RadixDigits<'_>>
```

Matches `NrDIGITS`: a radix of one or two digits without a leading zero,
`r` or `R`, and ASCII letters or digits.

`N` stays a digit: the digit group of `intPat` is greedy, so `36rZN` is
1283 and `2r101N` has an invalid digit. The radix is not range-checked
here, so `37r1` is matched and later rejected.

**Used by** (1): `match_radix_digits` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L175))  
**Calls** (2): [`RadixDigits`](clojure-reader-src-integer_literal_rs), [`len`](clojure-span-src-lib_rs)
