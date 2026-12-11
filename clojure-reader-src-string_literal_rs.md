# `src/compiler/clojure-reader/src/string_literal.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [string_literal.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs) · **Language:** Rust · **Lines:** 261 · **Functions:** 11 (11 documented)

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
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L23) | enum | `Unit` | One decoded escape or source character of a string literal. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L32) | struct | `StringText` | Accumulates the text of a string literal and pairs surrogate escapes. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L40) | struct | `EscapeDigits` | The digit grammar of a numeric escape. |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L46) | const | `OCTAL` | Octal escape `\ooo`: at most three digits. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L51) | const | `UNICODE` | Unicode escape `\uXXXX`: hex digits, at most four. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L64) | method | `crate::Reader::read_string` | Reads the string literal whose opening quote is at `start`. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L82) | method | `crate::Reader::read_string_escape` | Decodes the escape after a consumed backslash of the string at `string_start`. |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L107) | method | `crate::Reader::read_octal_escape` | Decodes `\N`, `\NN`, or `\NNN` whose first digit `first` is consumed. |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L125) | method | `crate::Reader::read_unicode_escape` | Decodes `\uXXXX` after its consumed `u`. |
| [158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L158) | method | `crate::Reader::read_escape_digits` | Accumulates escape digits after the consumed `first` digit. |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L173) | method | `crate::Reader::invalid_escape_digit` | Reports `bad` as an invalid digit of the escape at `escape_start`. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L179) | method | `crate::Reader::unterminated_string` | Reports a string that reaches the end of the source. |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L188) | method | `crate::Reader::lone_surrogate` | Reports an isolated UTF-16 surrogate escape at `span`. |
| [204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L204) | method | `StringText::push` | Appends `unit`, combining a high surrogate with the low one after it. |
| [226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L226) | method | `StringText::finish` | Returns the text, unless a high surrogate is still unpaired. |
| [236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L236) | fn | `ends_escape_digits` | Reports whether `c` ends the digits of an octal or unicode escape: whitespace, a comma, or a `LispReader` macro character. |

## Items

### `Unit`

**enum** · `pub(in ::string_literal)` · [lines 23–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L23-L28)

```rust
enum Unit
```

One decoded escape or source character of a string literal.

**Used by** (5): `read_string` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L72)), `read_string_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L82)), `read_octal_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L107)), `read_unicode_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L125)), `push` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L204))  
**Calls** (1): [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (3): `vector_body_calls_the_positional_factory_with_quoted_arguments` in [mod.rs](clojure-reader-tests-unit-record_literal-mod_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L43)), `surrogate_pairs_combine_into_one_scalar` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L12)), `isolated_surrogates_report_the_first_unpaired_escape` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L23))  

| Member | Description |
| --- | --- |
| `Scalar` | A Unicode scalar value. |
| `Surrogate` | A UTF-16 surrogate named by `\uXXXX`, with the span of its escape. |

### `StringText`

**struct** · `pub(in ::string_literal)` · [lines 32–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L32-L36)

```rust
struct StringText
```

Accumulates the text of a string literal and pairs surrogate escapes.

**Used by** (2): `read_string` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L66)), `(top level)` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L198))  
**Calls** (1): [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (2): `surrogate_pairs_combine_into_one_scalar` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L11)), `isolated_surrogates_report_the_first_unpaired_escape` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L21))  

| Member | Description |
| --- | --- |
| `text` | — |
| `high` | A high surrogate waiting for its low half, with its escape span. |

### `EscapeDigits`

**struct** · `pub(in ::string_literal)` · [lines 40–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L40-L43)

```rust
struct EscapeDigits
```

The digit grammar of a numeric escape.

**Used by** (3): `OCTAL` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L46)), `UNICODE` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L51)), `read_escape_digits` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L158))  

| Member | Description |
| --- | --- |
| `radix` | — |
| `max_len` | — |

### `OCTAL`

**const** · `pub(in ::string_literal)` · [lines 46–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L46-L49)

```rust
const OCTAL: EscapeDigits
```

Octal escape `\ooo`: at most three digits.

**Used by** (1): `read_octal_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L109))  
**Calls** (1): [`EscapeDigits`](clojure-reader-src-string_literal_rs)  
**Exercised by tests** (1): `escape_digits_accumulate_up_to_the_limit` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L62))  

### `UNICODE`

**const** · `pub(in ::string_literal)` · [lines 51–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L51-L54)

```rust
const UNICODE: EscapeDigits
```

Unicode escape `\uXXXX`: hex digits, at most four.

**Used by** (1): `read_unicode_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L136))  
**Calls** (1): [`EscapeDigits`](clojure-reader-src-string_literal_rs)  
**Exercised by tests** (1): `escape_digits_accumulate_up_to_the_limit` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L72))  

### `crate::Reader::read_string`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 64–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L64-L78)

```rust
pub(super) fn read_string(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Reads the string literal whose opening quote is at `start`.

#### Errors

E0007 when the source ends before the closing quote; E0008 for an
invalid or isolated-surrogate `\u` escape; E0009 for an unknown or
out-of-range escape.

**Used by** (1): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L275))  
**Calls** (11): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`StringText`](clojure-reader-src-string_literal_rs), [`Unit`](clojure-reader-src-string_literal_rs), [`lone_surrogate`](clojure-reader-src-string_literal_rs), [`read_string_escape`](clojure-reader-src-string_literal_rs), [`unterminated_string`](clojure-reader-src-string_literal_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::read_string_escape`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 82–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L82-L104)

```rust
fn read_string_escape(&mut self, string_start: u32) -> Result<Unit, Diagnostic>
```

Decodes the escape after a consumed backslash of the string at
`string_start`.

**Used by** (1): `read_string` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L71))  
**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`Unit`](clojure-reader-src-string_literal_rs), [`read_octal_escape`](clojure-reader-src-string_literal_rs), [`read_unicode_escape`](clojure-reader-src-string_literal_rs), [`unterminated_string`](clojure-reader-src-string_literal_rs)  

### `crate::Reader::read_octal_escape`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 107–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L107-L122)

```rust
fn read_octal_escape(&mut self, escape_start: u32, first: char) -> Result<Unit, Diagnostic>
```

Decodes `\N`, `\NN`, or `\NNN` whose first digit `first` is consumed.

**Used by** (1): `read_string_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L97))  
**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`OCTAL`](clojure-reader-src-string_literal_rs), [`Unit`](clojure-reader-src-string_literal_rs), [`invalid_escape_digit`](clojure-reader-src-string_literal_rs), [`read_escape_digits`](clojure-reader-src-string_literal_rs)  

### `crate::Reader::read_unicode_escape`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 125–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L125-L147)

```rust
fn read_unicode_escape(&mut self, escape_start: u32) -> Result<Unit, Diagnostic>
```

Decodes `\uXXXX` after its consumed `u`.

**Used by** (1): `read_string_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L96))  
**Calls** (8): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`UNICODE`](clojure-reader-src-string_literal_rs), [`Unit`](clojure-reader-src-string_literal_rs), [`invalid_escape_digit`](clojure-reader-src-string_literal_rs), [`read_escape_digits`](clojure-reader-src-string_literal_rs), [`map`](clojure-span-src-lib_rs)  

### `crate::Reader::read_escape_digits`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 158–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L158-L170)

```rust
fn read_escape_digits(&mut self, first: char, grammar: EscapeDigits) -> Result<u32, char>
```

Accumulates escape digits after the consumed `first` digit.

Stops before whitespace, a comma, a macro character, or the end of the
source, and after `max_len` digits.

#### Errors

Returns the first character that is neither a stop nor a digit of the
radix, after consuming it.

**Used by** (2): `read_octal_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L109)), `read_unicode_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L136))  
**Calls** (3): [`bump`](clojure-reader-src-lib_rs), [`EscapeDigits`](clojure-reader-src-string_literal_rs), [`ends_escape_digits`](clojure-reader-src-string_literal_rs)  
**Exercised by tests** (1): `escape_digits_accumulate_up_to_the_limit` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L62))  

### `crate::Reader::invalid_escape_digit`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 173–176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L173-L176)

```rust
fn invalid_escape_digit(&self, code: &'static str, escape_start: u32, bad: char) -> Diagnostic
```

Reports `bad` as an invalid digit of the escape at `escape_start`.

**Used by** (2): `read_octal_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L110)), `read_unicode_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L137))  
**Calls** (2): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs)  

### `crate::Reader::unterminated_string`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 179–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L179-L185)

```rust
fn unterminated_string(&self, start: u32) -> Diagnostic
```

Reports a string that reaches the end of the source.

**Used by** (2): `read_string` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L69)), `read_string_escape` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L86))  
**Calls** (2): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs)  

### `crate::Reader::lone_surrogate`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 188–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L188-L195)

```rust
fn lone_surrogate(&self, span: Span) -> Diagnostic
```

Reports an isolated UTF-16 surrogate escape at `span`.

**Used by** (1): `read_string` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L74))  
**Calls** (3): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `StringText::push`

**method** · `pub(in ::string_literal)` · in `impl StringText` · [lines 204–223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L204-L223)

```rust
fn push(&mut self, unit: Unit) -> Result<(), Span>
```

Appends `unit`, combining a high surrogate with the low one after it.

#### Errors

The span of an isolated surrogate escape.

**Calls** (2): [`Unit`](clojure-reader-src-string_literal_rs), [`Span`](clojure-span-src-lib_rs)  

### `StringText::finish`

**method** · `pub(in ::string_literal)` · in `impl StringText` · [lines 226–231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L226-L231)

```rust
fn finish(self) -> Result<String, Span>
```

Returns the text, unless a high surrogate is still unpaired.

**Calls** (1): [`Span`](clojure-span-src-lib_rs)  

### `ends_escape_digits`

**fn** · `pub(in ::string_literal)` · [lines 236–256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L236-L256)

```rust
fn ends_escape_digits(c: char) -> bool
```

Reports whether `c` ends the digits of an octal or unicode escape:
whitespace, a comma, or a `LispReader` macro character.

**Used by** (1): `read_escape_digits` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/string_literal.rs#L162))  
**Calls** (1): [`is_separator`](clojure-reader-src-trivia_rs)  
**Exercised by tests** (1): `escape_digits_stop_at_separators_and_macro_characters` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L52))
