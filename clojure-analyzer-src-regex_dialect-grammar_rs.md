# `src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src/regex_dialect](clojure-analyzer-src-regex_dialect) · **Source:** [grammar.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs) · **Language:** Rust · **Lines:** 489 · **Functions:** 33 (31 documented)

## Overview

The recursive-descent grammar of `Recognizer`, one method per `rxp_*`
function of `clojure-codegen/runtime/99_regex_syntax.c` and
`99_regex_parse.c`.

INVARIANT: each failure is raised at the same byte position, with the same
class and message, as its C counterpart; error positions become the UTF-16
index of the message, so a moved `pos` is a visible divergence.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L13) | enum | `Escape` | A parsed escape (`RxEscape`). |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L21) | enum | `Prefix` | What follows `(?` (`rxp_group_prefix`). |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L27) | enum | `Bound` | A decimal repetition bound (`rxp_bound`). |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L34) | fn | `line_terminator` | Whether `c` is one of Java's line terminators. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L39) | fn | `control_escape` | The code point of a control escape letter (`rx_control_escape`). |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L53) | method | `super::Recognizer::fail` | Fails at the current position. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L61) | method | `super::Recognizer::byte_at` | *undocumented* |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L65) | method | `super::Recognizer::at_end` | *undocumented* |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L70) | method | `super::Recognizer::bump_char` | Consumes and returns the code point at `pos`. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L77) | method | `super::Recognizer::skip_comments` | In comments mode, skips whitespace and `#` comments (`rxp_skip_comments`). |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L91) | method | `super::Recognizer::skip_comment_line` | Skips a `#` comment up to, not including, the next line terminator. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L101) | method | `super::Recognizer::peek` | The next significant byte, skipping comments (`rxp_peek`). |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L107) | method | `super::Recognizer::hex` | `digits` hexadecimal digits (`rxp_hex`). |
| [118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L118) | method | `super::Recognizer::hex_braced` | `\x{h...}` after `x` (`rxp_hex_braced`). |
| [140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L140) | method | `super::Recognizer::octal` | `\0ooo` after `0`: up to three octal digits, at most 0377 (`rxp_octal`). |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L161) | method | `super::Recognizer::numeric_escape` | A numeric escape after `x`, `u` or `0` (`rxp_numeric_escape`). |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L176) | method | `super::Recognizer::letter_escape` | An ASCII letter escape that is not control, numeric or shorthand (`rxp_letter_escape`). |
| [193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L193) | method | `super::Recognizer::escape` | The escape after a backslash (`rxp_escape`). |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L211) | method | `super::Recognizer::class_endpoint` | One class endpoint: a code point, or None for a shorthand (`rxp_class_endpoint`). |
| [223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L223) | method | `super::Recognizer::class_item` | One class item: an endpoint, a shorthand or a range (`rxp_class_item`). |
| [243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L243) | method | `super::Recognizer::class` | A class after ``; a leading `` is literal (`rxp_class`). |
| [265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L265) | method | `super::Recognizer::quote` | `\Q...\E` after `Q`: the count of quoted code points (`rxp_quote`). |
| [279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L279) | method | `super::Recognizer::escape_atom` | An escape outside a class (`rxp_escape_atom`). |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L288) | method | `super::Recognizer::flags` | Inline flags after `(?` up to `)` (true) or `:` (false) (`rxp_flags`). |
| [306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L306) | method | `super::Recognizer::group_prefix` | What follows `(?` (`rxp_group_prefix`). |
| [321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L321) | method | `super::Recognizer::group` | A group after `(`; flags set inside it end with it (`rxp_group`). |
| [341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L341) | method | `super::Recognizer::atom` | One atom (`rxp_atom`). |
| [365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L365) | method | `super::Recognizer::bound` | A decimal bound (`rxp_bound`). |
| [382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L382) | method | `super::Recognizer::bounds` | `{n}`, `{n,}` or `{n,m}` after `{` (`rxp_bounds`); None is unbounded. |
| [407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L407) | method | `super::Recognizer::quantifier` | The quantifier after an atom, if any (`rxp_quantifier`). |
| [423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L423) | method | `super::Recognizer::quantifier_suffix` | The lazy or possessive suffix and the double-quantifier check after a quantifier (the tail of `rxp_repeat`). |
| [436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L436) | method | `super::Recognizer::repeat` | An atom with an optional quantifier (`rxp_repeat`). |
| [453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L453) | method | `super::Recognizer::cat` | A concatenation up to `\|`, `)` or the end (`rxp_cat`). |
| [462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L462) | method | `super::Recognizer::alt` | Alternatives separated by `\|` (`rxp_alt`). |
| [472](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L472) | method | `super::Recognizer::parse` | The whole pattern (`rxp_parse`). |
| [482](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L482) | fn | `quoted` | The shape of `count` quoted code points. |

## Items

### `Escape`

**enum** · `pub(in ::regex_dialect::grammar)` · [lines 13–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L13-L18)

```rust
enum Escape
```

A parsed escape (`RxEscape`).

| Member | Description |
| --- | --- |
| `Char` | — |
| `Class` | — |
| `Assert` | — |
| `Quote` | — |

### `Prefix`

**enum** · `pub(in ::regex_dialect::grammar)` · [lines 21–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L21-L24)

```rust
enum Prefix
```

What follows `(?` (`rxp_group_prefix`).

| Member | Description |
| --- | --- |
| `NonCapturing` | — |
| `FlagsOnly` | — |

### `Bound`

**enum** · `pub(in ::regex_dialect::grammar)` · [lines 27–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L27-L31)

```rust
enum Bound
```

A decimal repetition bound (`rxp_bound`).

| Member | Description |
| --- | --- |
| `Missing` | — |
| `Value` | — |
| `TooLarge` | — |

### `line_terminator`

**fn** · `pub(in ::regex_dialect::grammar)` · [lines 34–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L34-L36)

```rust
fn line_terminator(c: char) -> bool
```

Whether `c` is one of Java's line terminators.

### `control_escape`

**fn** · `pub(in ::regex_dialect::grammar)` · [lines 39–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L39-L49)

```rust
fn control_escape(c: char) -> Option<u32>
```

The code point of a control escape letter (`rx_control_escape`).

### `super::Recognizer::fail`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 53–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L53-L59)

```rust
fn fail<T>(&self, kind: RegexErrorKind, message: &'static str) -> Parse<T>
```

Fails at the current position.

### `super::Recognizer::byte_at`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 61–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L61-L63)

```rust
fn byte_at(&self, at: usize) -> Option<u8>
```

*undocumented.*

### `super::Recognizer::at_end`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 65–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L65-L67)

```rust
fn at_end(&self) -> bool
```

*undocumented.*

### `super::Recognizer::bump_char`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 70–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L70-L74)

```rust
fn bump_char(&mut self) -> Option<char>
```

Consumes and returns the code point at `pos`.

### `super::Recognizer::skip_comments`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 77–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L77-L88)

```rust
fn skip_comments(&mut self)
```

In comments mode, skips whitespace and `#` comments (`rxp_skip_comments`).

### `super::Recognizer::skip_comment_line`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 91–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L91-L98)

```rust
fn skip_comment_line(&mut self)
```

Skips a `#` comment up to, not including, the next line terminator.

### `super::Recognizer::peek`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 101–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L101-L104)

```rust
fn peek(&mut self) -> Option<u8>
```

The next significant byte, skipping comments (`rxp_peek`).

### `super::Recognizer::hex`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 107–115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L107-L115)

```rust
fn hex(&mut self, digits: usize) -> Option<u32>
```

`digits` hexadecimal digits (`rxp_hex`).

### `super::Recognizer::hex_braced`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 118–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L118-L137)

```rust
fn hex_braced(&mut self) -> Option<u32>
```

`\x{h...}` after `x` (`rxp_hex_braced`).

### `super::Recognizer::octal`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 140–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L140-L158)

```rust
fn octal(&mut self) -> Option<u32>
```

`\0ooo` after `0`: up to three octal digits, at most 0377 (`rxp_octal`).

### `super::Recognizer::numeric_escape`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 161–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L161-L172)

```rust
fn numeric_escape(&mut self, c: char) -> Parse<Escape>
```

A numeric escape after `x`, `u` or `0` (`rxp_numeric_escape`).

### `super::Recognizer::letter_escape`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 176–190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L176-L190)

```rust
fn letter_escape(&self, c: char, in_class: bool) -> Parse<Escape>
```

An ASCII letter escape that is not control, numeric or shorthand
(`rxp_letter_escape`).

### `super::Recognizer::escape`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 193–207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L193-L207)

```rust
fn escape(&mut self, in_class: bool) -> Parse<Escape>
```

The escape after a backslash (`rxp_escape`).

### `super::Recognizer::class_endpoint`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 211–220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L211-L220)

```rust
fn class_endpoint(&mut self) -> Parse<Option<u32>>
```

One class endpoint: a code point, or None for a shorthand
(`rxp_class_endpoint`).

### `super::Recognizer::class_item`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 223–240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L223-L240)

```rust
fn class_item(&mut self) -> Parse<()>
```

One class item: an endpoint, a shorthand or a range (`rxp_class_item`).

### `super::Recognizer::class`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 243–262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L243-L262)

```rust
fn class(&mut self) -> Parse<Shape>
```

A class after ``; a leading `` is literal (`rxp_class`).

### `super::Recognizer::quote`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 265–276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L265-L276)

```rust
fn quote(&mut self) -> Atom
```

`\Q...\E` after `Q`: the count of quoted code points (`rxp_quote`).

### `super::Recognizer::escape_atom`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 279–285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L279-L285)

```rust
fn escape_atom(&mut self) -> Parse<Atom>
```

An escape outside a class (`rxp_escape_atom`).

### `super::Recognizer::flags`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 288–303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L288-L303)

```rust
fn flags(&mut self) -> Parse<bool>
```

Inline flags after `(?` up to `)` (true) or `:` (false) (`rxp_flags`).

### `super::Recognizer::group_prefix`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 306–318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L306-L318)

```rust
fn group_prefix(&mut self) -> Parse<Prefix>
```

What follows `(?` (`rxp_group_prefix`).

### `super::Recognizer::group`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 321–338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L321-L338)

```rust
fn group(&mut self) -> Parse<Shape>
```

A group after `(`; flags set inside it end with it (`rxp_group`).

### `super::Recognizer::atom`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 341–362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L341-L362)

```rust
fn atom(&mut self) -> Parse<Atom>
```

One atom (`rxp_atom`).

### `super::Recognizer::bound`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 365–379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L365-L379)

```rust
fn bound(&mut self) -> Bound
```

A decimal bound (`rxp_bound`).

### `super::Recognizer::bounds`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 382–404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L382-L404)

```rust
fn bounds(&mut self) -> Parse<(u64, Option<u64>)>
```

`{n}`, `{n,}` or `{n,m}` after `{` (`rxp_bounds`); None is unbounded.

### `super::Recognizer::quantifier`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 407–419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L407-L419)

```rust
fn quantifier(&mut self) -> Parse<Option<(u64, Option<u64>)>>
```

The quantifier after an atom, if any (`rxp_quantifier`).

### `super::Recognizer::quantifier_suffix`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 423–433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L423-L433)

```rust
fn quantifier_suffix(&mut self) -> Parse<()>
```

The lazy or possessive suffix and the double-quantifier check after a
quantifier (the tail of `rxp_repeat`).

### `super::Recognizer::repeat`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 436–450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L436-L450)

```rust
fn repeat(&mut self) -> Parse<Shape>
```

An atom with an optional quantifier (`rxp_repeat`).

### `super::Recognizer::cat`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 453–459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L453-L459)

```rust
fn cat(&mut self) -> Parse<Shape>
```

A concatenation up to `|`, `)` or the end (`rxp_cat`).

### `super::Recognizer::alt`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 462–469](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L462-L469)

```rust
fn alt(&mut self) -> Parse<Shape>
```

Alternatives separated by `|` (`rxp_alt`).

### `super::Recognizer::parse`

**method** · `pub(in ::regex_dialect)` · in `impl super::Recognizer` · [lines 472–478](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L472-L478)

```rust
pub(super) fn parse(&mut self) -> Parse<Shape>
```

The whole pattern (`rxp_parse`).

### `quoted`

**fn** · `pub(in ::regex_dialect::grammar)` · [lines 482–488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L482-L488)

```rust
fn quoted(count: u64) -> Shape
```

The shape of `count` quoted code points.
