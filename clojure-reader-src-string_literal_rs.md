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

### `UNICODE`

**const** · `pub(in ::string_literal)` · [lines 49–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L49-L52)

```rust
const UNICODE: EscapeDigits
```

*undocumented.*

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

### `crate::Reader::read_string_escape`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 80–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L80-L102)

```rust
fn read_string_escape(&mut self, string_start: u32) -> Result<Unit, Diagnostic>
```

Decodes the escape after a consumed backslash of the string at
`string_start`.

### `crate::Reader::read_octal_escape`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 105–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L105-L120)

```rust
fn read_octal_escape(&mut self, escape_start: u32, first: char) -> Result<Unit, Diagnostic>
```

Decodes `\N`, `\NN`, or `\NNN` whose first digit `first` is consumed.

### `crate::Reader::read_unicode_escape`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 123–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L123-L145)

```rust
fn read_unicode_escape(&mut self, escape_start: u32) -> Result<Unit, Diagnostic>
```

Decodes `\uXXXX` after its consumed `u`.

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

### `crate::Reader::invalid_escape_digit`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 171–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L171-L174)

```rust
fn invalid_escape_digit(&self, code: &'static str, escape_start: u32, bad: char) -> Diagnostic
```

Reports `bad` as an invalid digit of the escape at `escape_start`.

### `crate::Reader::unterminated_string`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 177–183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L177-L183)

```rust
fn unterminated_string(&self, start: u32) -> Diagnostic
```

Reports a string that reaches the end of the source.

### `crate::Reader::lone_surrogate`

**method** · `pub(in ::string_literal)` · in `impl crate::Reader` · [lines 186–193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L186-L193)

```rust
fn lone_surrogate(&self, span: Span) -> Diagnostic
```

Reports an isolated UTF-16 surrogate escape at `span`.

### `StringText::push`

**method** · `pub(in ::string_literal)` · in `impl StringText` · [lines 202–221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L202-L221)

```rust
fn push(&mut self, unit: Unit) -> Result<(), Span>
```

Appends `unit`, combining a high surrogate with the low one after it.

#### Errors

The span of an isolated surrogate escape.

### `StringText::finish`

**method** · `pub(in ::string_literal)` · in `impl StringText` · [lines 224–229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L224-L229)

```rust
fn finish(self) -> Result<String, Span>
```

Returns the text, unless a high surrogate is still unpaired.

### `ends_escape_digits`

**fn** · `pub(in ::string_literal)` · [lines 234–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L234-L254)

```rust
fn ends_escape_digits(c: char) -> bool
```

Reports whether `c` ends the digits of an octal or unicode escape:
whitespace, a comma, or a `LispReader` macro character.
