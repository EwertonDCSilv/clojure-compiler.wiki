# `src/compiler/clojure-reader/src/decimal_literal.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [decimal_literal.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs) · **Language:** Rust · **Lines:** 74 · **Functions:** 4 (4 documented)

## Overview

Matches decimal number tokens against Clojure 1.12.5's number grammar.

`clojure.lang.LispReader` accepts a decimal integer as
`[-+]?(0|[1-9][0-9]*)N?` and a float as
`[-+]?[0-9]+(\.[0-9]*)?([eE][-+]?[0-9]+)?M?`. Radix and octal integers are
matched earlier by `integer_literal`. A float token is converted only after
it matches the grammar, so the conversion never accepts syntax that only
Rust's `f64` parser knows.

The `N` (BigInt) and `M` (BigDecimal) suffixes are E0021 while those types
are unsupported (#14, #15), but only after a token they may follow: `1.5N`
or `1e1.5M` is an invalid number, E0022, as on the JVM.

## At a glance

- **Defines:** 3 fn, 1 method
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (2)
- **Depends on:** [lib.rs](clojure-diagnostics-src-lib_rs) (2), [lib.rs](clojure-span-src-lib_rs) (2)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-decimal_literal-mod_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs#L21) | fn | `is_decimal_integer` | Reports whether `token` is a decimal integer: `[-+]?[0-9]+`. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs#L27) | fn | `is_float_literal` | Reports whether `token` matches `[-+]?[0-9]+(\.[0-9]*)?([eE][-+]?[0-9]+)?`. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs#L40) | fn | `strip_sign` | Removes one leading `+` or `-`. |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs#L52) | method | `crate::Reader::arbitrary_precision_suffix` | Classifies a token ending in `N` or `M`, or returns `None` for any other token. |

## Items

### `is_decimal_integer`

**fn** · `pub(in ::decimal_literal)` · [lines 21–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs#L21-L24)

```rust
fn is_decimal_integer(token: &str) -> bool
```

Reports whether `token` is a decimal integer: `[-+]?[0-9]+`.

Leading zeros are left to the octal rule, which runs first.

**Used by** (1): `arbitrary_precision_suffix` in [decimal_literal.rs](clojure-reader-src-decimal_literal_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs#L54))  
**Calls** (1): [`strip_sign`](clojure-reader-src-decimal_literal_rs)  
**Exercised by tests** (1): `decimal_integers_allow_one_sign_and_digits_only` in [mod.rs](clojure-reader-tests-unit-decimal_literal-mod_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/decimal_literal/mod.rs#L21))  

### `is_float_literal`

**fn** · `pub(crate)` · [lines 27–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs#L27-L37)

```rust
pub(crate) fn is_float_literal(token: &str) -> bool
```

Reports whether `token` matches `[-+]?[0-9]+(\.[0-9]*)?([eE][-+]?[0-9]+)?`.

**Used by** (2): `arbitrary_precision_suffix` in [decimal_literal.rs](clojure-reader-src-decimal_literal_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs#L55)), `parse_number` in [lib.rs](clojure-reader-src-lib_rs) ([L571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L571))  
**Calls** (1): [`strip_sign`](clojure-reader-src-decimal_literal_rs)  
**Exercised by tests** (1): `float_literals_follow_the_lisp_reader_float_pattern` in [mod.rs](clojure-reader-tests-unit-decimal_literal-mod_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/decimal_literal/mod.rs#L10))  

### `strip_sign`

**fn** · `pub(in ::decimal_literal)` · [lines 40–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs#L40-L42)

```rust
fn strip_sign(token: &str) -> &str
```

Removes one leading `+` or `-`.

**Used by** (2): `is_decimal_integer` in [decimal_literal.rs](clojure-reader-src-decimal_literal_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs#L22)), `is_float_literal` in [decimal_literal.rs](clojure-reader-src-decimal_literal_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs#L28))  

### `crate::Reader::arbitrary_precision_suffix`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 52–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs#L52-L68)

```rust
pub(crate) fn arbitrary_precision_suffix(&self, token: &str, span: Span) -> Option<Diagnostic>
```

Classifies a token ending in `N` or `M`, or returns `None` for any
other token.

#### Errors

The returned diagnostic spans `span`: E0021 when the suffix follows a
number it may extend, otherwise E0022.

**Used by** (1): `parse_number` in [lib.rs](clojure-reader-src-lib_rs) ([L565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L565))  
**Calls** (6): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`is_decimal_integer`](clojure-reader-src-decimal_literal_rs), [`is_float_literal`](clojure-reader-src-decimal_literal_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `suffix_classification_reports_e0021_or_e0022_over_the_token` in [mod.rs](clojure-reader-tests-unit-decimal_literal-mod_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/decimal_literal/mod.rs#L35))
