# `src/compiler/clojure-reader/src/decimal_literal.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [decimal_literal.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/decimal_literal.rs) · **Language:** Rust · **Lines:** 74 · **Functions:** 4 (4 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/decimal_literal.rs#L21) | fn | `is_decimal_integer` | Reports whether `token` is a decimal integer: `[-+]?[0-9]+`. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/decimal_literal.rs#L27) | fn | `is_float_literal` | Reports whether `token` matches `[-+]?[0-9]+(\.[0-9]*)?([eE][-+]?[0-9]+)?`. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/decimal_literal.rs#L40) | fn | `strip_sign` | Removes one leading `+` or `-`. |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/decimal_literal.rs#L52) | method | `crate::Reader::arbitrary_precision_suffix` | Classifies a token ending in `N` or `M`, or returns `None` for any other token. |

## Items

### `is_decimal_integer`

**fn** · `pub(in ::decimal_literal)` · [lines 21–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/decimal_literal.rs#L21-L24)

```rust
fn is_decimal_integer(token: &str) -> bool
```

Reports whether `token` is a decimal integer: `[-+]?[0-9]+`.

Leading zeros are left to the octal rule, which runs first.

### `is_float_literal`

**fn** · `pub(crate)` · [lines 27–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/decimal_literal.rs#L27-L37)

```rust
pub(crate) fn is_float_literal(token: &str) -> bool
```

Reports whether `token` matches `[-+]?[0-9]+(\.[0-9]*)?([eE][-+]?[0-9]+)?`.

### `strip_sign`

**fn** · `pub(in ::decimal_literal)` · [lines 40–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/decimal_literal.rs#L40-L42)

```rust
fn strip_sign(token: &str) -> &str
```

Removes one leading `+` or `-`.

### `crate::Reader::arbitrary_precision_suffix`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 52–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/decimal_literal.rs#L52-L68)

```rust
pub(crate) fn arbitrary_precision_suffix(&self, token: &str, span: Span) -> Option<Diagnostic>
```

Classifies a token ending in `N` or `M`, or returns `None` for any
other token.

#### Errors

The returned diagnostic spans `span`: E0021 when the suffix follows a
number it may extend, otherwise E0022.
