# `src/compiler/clojure-reader/src/string_literal.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [string_literal.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs) · **Language:** Rust · **Lines:** 259 · **Functions:** 11 (11 documented)

## Overview

Reads string literals with the escape grammar of Clojure 1.12.5.

As in `clojure.lang.LispReader$StringReader`, a string may span lines and
accepts the escapes `\t \r \n \\ \" \b \f`, octal `\N`, `\NN`, `\NNN` up to
`\377`, and `\uXXXX` with exactly four hex digits. Digits of an octal or
unicode escape run until the digit limit, whitespace, a comma, a macro
character, or the end of the source; any other character there is an
invalid digit. A diagnostic spans the escape from its backslash through the
character that made it invalid.

Native strings are UTF-8, so a `\uXXXX` escape that names a UTF-16
surrogate must pair a high surrogate with an immediately following low
one; the pair becomes the supplementary code point it encodes, which is
the same text Clojure builds. An isolated surrogate, which the JVM keeps as
a lone UTF-16 unit, is E0008 instead (preserving such units is #73).

## At a glance

- **Defines:** 2 const, 1 enum, 1 fn, 10 method, 2 struct
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (1)
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (10), [lib.rs](clojure-diagnostics-src-lib_rs) (9), [lib.rs](clojure-span-src-lib_rs) (7), [lib.rs](clojure-syntax-src-lib_rs) (2), [trivia.rs](clojure-reader-src-trivia_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) (8), [mod.rs](clojure-reader-tests-unit-record_literal-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L23) | enum | `Unit` | One decoded escape or source character of a string literal. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L32) | struct | `StringText` | Accumulates the text of a string literal and pairs surrogate escapes. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L40) | struct | `EscapeDigits` | The digit grammar of a numeric escape. |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L45) | const | `OCTAL` | *undocumented* |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L49) | const | `UNICODE` | *undocumented* |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L62) | method | `crate::Reader::read_string` | Reads the string literal whose opening quote is at `start`. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L80) | method | `crate::Reader::read_string_escape` | Decodes the escape after a consumed backslash of the string at `string_start`. |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L105) | method | `crate::Reader::read_octal_escape` | Decodes `\N`, `\NN`, or `\NNN` whose first digit `first` is consumed. |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L123) | method | `crate::Reader::read_unicode_escape` | Decodes `\uXXXX` after its consumed `u`. |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L156) | method | `crate::Reader::read_escape_digits` | Accumulates escape digits after the consumed `first` digit. |
| [171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L171) | method | `crate::Reader::invalid_escape_digit` | Reports `bad` as an invalid digit of the escape at `escape_start`. |
| [177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L177) | method | `crate::Reader::unterminated_string` | Reports a string that reaches the end of the source. |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L186) | method | `crate::Reader::lone_surrogate` | Reports an isolated UTF-16 surrogate escape at `span`. |
| [202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L202) | method | `StringText::push` | Appends `unit`, combining a high surrogate with the low one after it. |
| [224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L224) | method | `StringText::finish` | Returns the text, unless a high surrogate is still unpaired. |
| [234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L234) | fn | `ends_escape_digits` | Reports whether `c` ends the digits of an octal or unicode escape: whitespace, a comma, or a `LispReader` macro character. |

## Items

### `Unit`

**enum** · `pub(in ::string_literal)` · [lines 23–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L23-L28)

```rust
enum Unit
```

One decoded escape or source character of a string literal.

**Used by** (5): `read_string` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L70)), `read_string_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L80)), `read_octal_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L105)), `read_unicode_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L123)), `push` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L202))  
**Calls** (1): [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (3): `vector_body_calls_the_positional_factory_with_quoted_arguments` in [mod.rs](clojure-reader-tests-unit-record_literal-mod_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L43)), `surrogate_pairs_combine_into_one_scalar` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L12)), `isolated_surrogates_report_the_first_unpaired_escape` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L23))  

| Member | Description |
| --- | --- |
| `Scalar` | A Unicode scalar value. |
| `Surrogate` | A UTF-16 surrogate named by `\uXXXX`, with the span of its escape. |

### `StringText`

**struct** · `pub(in ::string_literal)` · [lines 32–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L32-L36)

```rust
struct StringText
```

Accumulates the text of a string literal and pairs surrogate escapes.

**Used by** (2): `read_string` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L64)), `(top level)` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L196))  
**Calls** (1): [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (2): `surrogate_pairs_combine_into_one_scalar` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L11)), `isolated_surrogates_report_the_first_unpaired_escape` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L21))  

| Member | Description |
| --- | --- |
| `text` | — |
| `high` | A high surrogate waiting for its low half, with its escape span. |

### `EscapeDigits`

**struct** · `pub(in ::string_literal)` · [lines 40–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L40-L43)

```rust
struct EscapeDigits
```

The digit grammar of a numeric escape.

**Used by** (3): `OCTAL` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L45)), `UNICODE` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L49)), `read_escape_digits` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L156))  

| Member | Description |
| --- | --- |
| `radix` | — |
| `max_len` | — |

### `OCTAL`

**const** · `pub(in ::string_literal)` · [lines 45–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L45-L48)

```rust
const OCTAL: EscapeDigits
```

*undocumented.*

**Used by** (1): `read_octal_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L107))  
**Calls** (1): [`EscapeDigits`](clojure-reader-src-string_literal_rs)  
**Exercised by tests** (1): `escape_digits_accumulate_up_to_the_limit` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L62))  

### `UNICODE`

**const** · `pub(in ::string_literal)` · [lines 49–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L49-L52)

```rust
const UNICODE: EscapeDigits
```

*undocumented.*

**Used by** (1): `read_unicode_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L134))  
**Calls** (1): [`EscapeDigits`](clojure-reader-src-string_literal_rs)  
**Exercised by tests** (1): `escape_digits_accumulate_up_to_the_limit` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L72))  

### `crate::Reader::read_string`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 62–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L62-L76)

```rust
pub(super) fn read_string(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Reads the string literal whose opening quote is at `start`.

#### Errors

E0007 when the source ends before the closing quote; E0008 for an
invalid or isolated-surrogate `\u` escape; E0009 for an unknown or
out-of-range escape.

**Used by** (1): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L262))  
**Calls** (11): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`StringText`](clojure-reader-src-string_literal_rs), [`Unit`](clojure-reader-src-string_literal_rs), [`lone_surrogate`](clojure-reader-src-string_literal_rs), [`read_string_escape`](clojure-reader-src-string_literal_rs), [`unterminated_string`](clojure-reader-src-string_literal_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::read_string_escape`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 80–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L80-L102)

```rust
fn read_string_escape(&mut self, string_start: u32) -> Result<Unit, Diagnostic>
```

Decodes the escape after a consumed backslash of the string at
`string_start`.

**Used by** (1): `read_string` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L69))  
**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`Unit`](clojure-reader-src-string_literal_rs), [`read_octal_escape`](clojure-reader-src-string_literal_rs), [`read_unicode_escape`](clojure-reader-src-string_literal_rs), [`unterminated_string`](clojure-reader-src-string_literal_rs)  

### `crate::Reader::read_octal_escape`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 105–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L105-L120)

```rust
fn read_octal_escape(&mut self, escape_start: u32, first: char) -> Result<Unit, Diagnostic>
```

Decodes `\N`, `\NN`, or `\NNN` whose first digit `first` is consumed.

**Used by** (1): `read_string_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L95))  
**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`OCTAL`](clojure-reader-src-string_literal_rs), [`Unit`](clojure-reader-src-string_literal_rs), [`invalid_escape_digit`](clojure-reader-src-string_literal_rs), [`read_escape_digits`](clojure-reader-src-string_literal_rs)  

### `crate::Reader::read_unicode_escape`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 123–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L123-L145)

```rust
fn read_unicode_escape(&mut self, escape_start: u32) -> Result<Unit, Diagnostic>
```

Decodes `\uXXXX` after its consumed `u`.

**Used by** (1): `read_string_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L94))  
**Calls** (8): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`UNICODE`](clojure-reader-src-string_literal_rs), [`Unit`](clojure-reader-src-string_literal_rs), [`invalid_escape_digit`](clojure-reader-src-string_literal_rs), [`read_escape_digits`](clojure-reader-src-string_literal_rs), [`map`](clojure-span-src-lib_rs)  

### `crate::Reader::read_escape_digits`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 156–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L156-L168)

```rust
fn read_escape_digits(&mut self, first: char, grammar: EscapeDigits) -> Result<u32, char>
```

Accumulates escape digits after the consumed `first` digit.

Stops before whitespace, a comma, a macro character, or the end of the
source, and after `max_len` digits.

#### Errors

Returns the first character that is neither a stop nor a digit of the
radix, after consuming it.

**Used by** (2): `read_octal_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L107)), `read_unicode_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L134))  
**Calls** (3): [`bump`](clojure-reader-src-lib_rs), [`EscapeDigits`](clojure-reader-src-string_literal_rs), [`ends_escape_digits`](clojure-reader-src-string_literal_rs)  
**Exercised by tests** (1): `escape_digits_accumulate_up_to_the_limit` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L62))  

### `crate::Reader::invalid_escape_digit`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 171–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L171-L174)

```rust
fn invalid_escape_digit(&self, code: &'static str, escape_start: u32, bad: char) -> Diagnostic
```

Reports `bad` as an invalid digit of the escape at `escape_start`.

**Used by** (2): `read_octal_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L108)), `read_unicode_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L135))  
**Calls** (2): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs)  

### `crate::Reader::unterminated_string`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 177–183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L177-L183)

```rust
fn unterminated_string(&self, start: u32) -> Diagnostic
```

Reports a string that reaches the end of the source.

**Used by** (2): `read_string` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L67)), `read_string_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L84))  
**Calls** (2): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs)  

### `crate::Reader::lone_surrogate`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 186–193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L186-L193)

```rust
fn lone_surrogate(&self, span: Span) -> Diagnostic
```

Reports an isolated UTF-16 surrogate escape at `span`.

**Used by** (1): `read_string` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L72))  
**Calls** (3): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `StringText::push`

**method** · `pub(in ::string_literal)` · in `impl StringText` · [lines 202–221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L202-L221)

```rust
fn push(&mut self, unit: Unit) -> Result<(), Span>
```

Appends `unit`, combining a high surrogate with the low one after it.

#### Errors

The span of an isolated surrogate escape.

**Calls** (2): [`Unit`](clojure-reader-src-string_literal_rs), [`Span`](clojure-span-src-lib_rs)  

### `StringText::finish`

**method** · `pub(in ::string_literal)` · in `impl StringText` · [lines 224–229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L224-L229)

```rust
fn finish(self) -> Result<String, Span>
```

Returns the text, unless a high surrogate is still unpaired.

**Calls** (1): [`Span`](clojure-span-src-lib_rs)  

### `ends_escape_digits`

**fn** · `pub(in ::string_literal)` · [lines 234–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L234-L254)

```rust
fn ends_escape_digits(c: char) -> bool
```

Reports whether `c` ends the digits of an octal or unicode escape:
whitespace, a comma, or a `LispReader` macro character.

**Used by** (1): `read_escape_digits` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L160))  
**Calls** (1): [`is_separator`](clojure-reader-src-trivia_rs)  
**Exercised by tests** (1): `escape_digits_stop_at_separators_and_macro_characters` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L52))
