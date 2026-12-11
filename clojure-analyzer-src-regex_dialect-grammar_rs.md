# `src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src/regex_dialect](clojure-analyzer-src-regex_dialect) · **Source:** [grammar.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs) · **Language:** Rust · **Lines:** 491 · **Functions:** 33 (33 documented)

## Overview

The recursive-descent grammar of `Recognizer`, one method per `rxp_*`
function of `clojure-codegen/runtime/99_regex_syntax.c` and
`99_regex_parse.c`.

INVARIANT: each failure is raised at the same byte position, with the same
class and message, as its C counterpart; error positions become the UTF-16
index of the message, so a moved `pos` is a visible divergence.

## At a glance

- **Defines:** 3 enum, 3 fn, 30 method
- **Used by:** [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) (2), [analysis.rs](clojure-analyzer-src-analysis_rs) (1), [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) (1), [conditional.rs](clojure-analyzer-src-conditional_rs) (1), [expand.rs](clojure-analyzer-src-expand_rs) (1), [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) (1), [host_classes.rs](clojure-analyzer-src-host_classes_rs) (1), [interop.rs](clojure-analyzer-src-interop_rs) (1), [reify.rs](clojure-analyzer-src-reify_rs) (1), [type_names.rs](clojure-analyzer-src-type_names_rs) (1), [var_objects.rs](clojure-analyzer-src-var_objects_rs) (1)
- **Depends on:** [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) (37), [lib.rs](clojure-span-src-lib_rs) (2)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L13) | enum | `Escape` | A parsed escape (`RxEscape`). |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L21) | enum | `Prefix` | What follows `(?` (`rxp_group_prefix`). |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L27) | enum | `Bound` | A decimal repetition bound (`rxp_bound`). |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L34) | fn | `line_terminator` | Whether `c` is one of Java's line terminators. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L39) | fn | `control_escape` | The code point of a control escape letter (`rx_control_escape`). |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L53) | method | `super::Recognizer::fail` | Fails at the current position. |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L62) | method | `super::Recognizer::byte_at` | Byte at offset `at`, if any. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L67) | method | `super::Recognizer::at_end` | Whether the whole pattern was consumed. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L72) | method | `super::Recognizer::bump_char` | Consumes and returns the code point at `pos`. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L79) | method | `super::Recognizer::skip_comments` | In comments mode, skips whitespace and `#` comments (`rxp_skip_comments`). |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L93) | method | `super::Recognizer::skip_comment_line` | Skips a `#` comment up to, not including, the next line terminator. |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L103) | method | `super::Recognizer::peek` | The next significant byte, skipping comments (`rxp_peek`). |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L109) | method | `super::Recognizer::hex` | `digits` hexadecimal digits (`rxp_hex`). |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L120) | method | `super::Recognizer::hex_braced` | `\x{h...}` after `x` (`rxp_hex_braced`). |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L142) | method | `super::Recognizer::octal` | `\0ooo` after `0`: up to three octal digits, at most 0377 (`rxp_octal`). |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L163) | method | `super::Recognizer::numeric_escape` | A numeric escape after `x`, `u` or `0` (`rxp_numeric_escape`). |
| [178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L178) | method | `super::Recognizer::letter_escape` | An ASCII letter escape that is not control, numeric or shorthand (`rxp_letter_escape`). |
| [195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L195) | method | `super::Recognizer::escape` | The escape after a backslash (`rxp_escape`). |
| [213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L213) | method | `super::Recognizer::class_endpoint` | One class endpoint: a code point, or None for a shorthand (`rxp_class_endpoint`). |
| [225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L225) | method | `super::Recognizer::class_item` | One class item: an endpoint, a shorthand or a range (`rxp_class_item`). |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L245) | method | `super::Recognizer::class` | A class after ``; a leading `` is literal (`rxp_class`). |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L267) | method | `super::Recognizer::quote` | `\Q...\E` after `Q`: the count of quoted code points (`rxp_quote`). |
| [281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L281) | method | `super::Recognizer::escape_atom` | An escape outside a class (`rxp_escape_atom`). |
| [290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L290) | method | `super::Recognizer::flags` | Inline flags after `(?` up to `)` (true) or `:` (false) (`rxp_flags`). |
| [308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L308) | method | `super::Recognizer::group_prefix` | What follows `(?` (`rxp_group_prefix`). |
| [323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L323) | method | `super::Recognizer::group` | A group after `(`; flags set inside it end with it (`rxp_group`). |
| [343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L343) | method | `super::Recognizer::atom` | One atom (`rxp_atom`). |
| [367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L367) | method | `super::Recognizer::bound` | A decimal bound (`rxp_bound`). |
| [384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L384) | method | `super::Recognizer::bounds` | `{n}`, `{n,}` or `{n,m}` after `{` (`rxp_bounds`); None is unbounded. |
| [409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L409) | method | `super::Recognizer::quantifier` | The quantifier after an atom, if any (`rxp_quantifier`). |
| [425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L425) | method | `super::Recognizer::quantifier_suffix` | The lazy or possessive suffix and the double-quantifier check after a quantifier (the tail of `rxp_repeat`). |
| [438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L438) | method | `super::Recognizer::repeat` | An atom with an optional quantifier (`rxp_repeat`). |
| [455](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L455) | method | `super::Recognizer::cat` | A concatenation up to `\|`, `)` or the end (`rxp_cat`). |
| [464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L464) | method | `super::Recognizer::alt` | Alternatives separated by `\|` (`rxp_alt`). |
| [474](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L474) | method | `super::Recognizer::parse` | The whole pattern (`rxp_parse`). |
| [484](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L484) | fn | `quoted` | The shape of `count` quoted code points. |

## Items

### `Escape`

**enum** · `pub(in ::regex_dialect::grammar)` · [lines 13–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L13-L18)

```rust
enum Escape
```

A parsed escape (`RxEscape`).

**Used by** (5): `numeric_escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L163)), `letter_escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L178)), `escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L195)), `class_endpoint` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L219)), `escape_atom` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L283))  

| Member | Description |
| --- | --- |
| `Char` | — |
| `Class` | — |
| `Assert` | — |
| `Quote` | — |

### `Prefix`

**enum** · `pub(in ::regex_dialect::grammar)` · [lines 21–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L21-L24)

```rust
enum Prefix
```

What follows `(?` (`rxp_group_prefix`).

**Used by** (2): `group_prefix` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L308)), `group` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L328))  

| Member | Description |
| --- | --- |
| `NonCapturing` | — |
| `FlagsOnly` | — |

### `Bound`

**enum** · `pub(in ::regex_dialect::grammar)` · [lines 27–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L27-L31)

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

**fn** · `pub(in ::regex_dialect::grammar)` · [lines 34–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L34-L36)

```rust
fn line_terminator(c: char) -> bool
```

Whether `c` is one of Java's line terminators.

**Used by** (1): `skip_comment_line` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L95))  

### `control_escape`

**fn** · `pub(in ::regex_dialect::grammar)` · [lines 39–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L39-L49)

```rust
fn control_escape(c: char) -> Option<u32>
```

The code point of a control escape letter (`rx_control_escape`).

**Used by** (1): `escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L199))  

### `super::Recognizer::fail`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 53–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L53-L59)

```rust
fn fail<T>(&self, kind: RegexErrorKind, message: &'static str) -> Parse<T>
```

Fails at the current position.

**Used by** (13): `numeric_escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L172)), `letter_escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L184)), `escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L197)), `class_item` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L236)), `class` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L252)), `flags` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L300)), `group_prefix` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L315)), `group` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L335)), `atom` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L346)), `bounds` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L395)), `quantifier_suffix` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L428)), `repeat` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L449)) and 1 more  
**Calls** (3): [`Failure`](clojure-analyzer-src-regex_dialect_rs), [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`RegexErrorKind`](clojure-analyzer-src-regex_dialect_rs)  

### `super::Recognizer::byte_at`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 62–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L62-L64)

```rust
fn byte_at(&self, at: usize) -> Option<u8>
```

Byte at offset `at`, if any.

**Used by** (15): `skip_comments` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L83)), `peek` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L105)), `hex` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L112)), `hex_braced` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L126)), `octal` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L147)), `numeric_escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L165)), `class_endpoint` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L214)), `class_item` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L230)), `class` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L246)), `flags` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L292)), `group_prefix` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L309)), `group` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L326)) and 3 more  

### `super::Recognizer::at_end`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 67–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L67-L69)

```rust
fn at_end(&self) -> bool
```

Whether the whole pattern was consumed.

**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `super::Recognizer::bump_char`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 72–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L72-L76)

```rust
fn bump_char(&mut self) -> Option<char>
```

Consumes and returns the code point at `pos`.

**Used by** (4): `escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L196)), `class_endpoint` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L215)), `quote` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L274)), `atom` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L358))  

### `super::Recognizer::skip_comments`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 79–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L79-L90)

```rust
fn skip_comments(&mut self)
```

In comments mode, skips whitespace and `#` comments (`rxp_skip_comments`).

**Used by** (2): `peek` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L104)), `class_item` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L234))  
**Calls** (3): [`COMMENTS`](clojure-analyzer-src-regex_dialect_rs), [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs), [`skip_comment_line`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::skip_comment_line`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 93–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L93-L100)

```rust
fn skip_comment_line(&mut self)
```

Skips a `#` comment up to, not including, the next line terminator.

**Used by** (1): `skip_comments` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L85))  
**Calls** (1): [`line_terminator`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::peek`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 103–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L103-L106)

```rust
fn peek(&mut self) -> Option<u8>
```

The next significant byte, skipping comments (`rxp_peek`).

**Calls** (2): [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs), [`skip_comments`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::hex`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 109–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L109-L117)

```rust
fn hex(&mut self, digits: usize) -> Option<u32>
```

`digits` hexadecimal digits (`rxp_hex`).

**Used by** (1): `numeric_escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L166))  
**Calls** (1): [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::hex_braced`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 120–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L120-L139)

```rust
fn hex_braced(&mut self) -> Option<u32>
```

`\x{h...}` after `x` (`rxp_hex_braced`).

**Used by** (1): `numeric_escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L165))  
**Calls** (1): [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::octal`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 142–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L142-L160)

```rust
fn octal(&mut self) -> Option<u32>
```

`\0ooo` after `0`: up to three octal digits, at most 0377 (`rxp_octal`).

**Used by** (1): `numeric_escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L168))  
**Calls** (1): [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::numeric_escape`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 163–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L163-L174)

```rust
fn numeric_escape(&mut self, c: char) -> Parse<Escape>
```

A numeric escape after `x`, `u` or `0` (`rxp_numeric_escape`).

**Used by** (1): `escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L203))  
**Calls** (7): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`Escape`](clojure-analyzer-src-regex_dialect-grammar_rs), [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs), [`fail`](clojure-analyzer-src-regex_dialect-grammar_rs), [`hex`](clojure-analyzer-src-regex_dialect-grammar_rs), [`hex_braced`](clojure-analyzer-src-regex_dialect-grammar_rs), [`octal`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::letter_escape`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 178–192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L178-L192)

```rust
fn letter_escape(&self, c: char, in_class: bool) -> Parse<Escape>
```

An ASCII letter escape that is not control, numeric or shorthand
(`rxp_letter_escape`).

**Used by** (1): `escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L206))  
**Calls** (3): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`Escape`](clojure-analyzer-src-regex_dialect-grammar_rs), [`fail`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::escape`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 195–209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L195-L209)

```rust
fn escape(&mut self, in_class: bool) -> Parse<Escape>
```

The escape after a backslash (`rxp_escape`).

**Calls** (7): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`Escape`](clojure-analyzer-src-regex_dialect-grammar_rs), [`bump_char`](clojure-analyzer-src-regex_dialect-grammar_rs), [`control_escape`](clojure-analyzer-src-regex_dialect-grammar_rs), [`fail`](clojure-analyzer-src-regex_dialect-grammar_rs), [`letter_escape`](clojure-analyzer-src-regex_dialect-grammar_rs), [`numeric_escape`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::class_endpoint`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 213–222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L213-L222)

```rust
fn class_endpoint(&mut self) -> Parse<Option<u32>>
```

One class endpoint: a code point, or None for a shorthand
(`rxp_class_endpoint`).

**Used by** (1): `class_item` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L226))  
**Calls** (5): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`Escape`](clojure-analyzer-src-regex_dialect-grammar_rs), [`bump_char`](clojure-analyzer-src-regex_dialect-grammar_rs), [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs), [`map`](clojure-span-src-lib_rs)  

### `super::Recognizer::class_item`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 225–242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L225-L242)

```rust
fn class_item(&mut self) -> Parse<()>
```

One class item: an endpoint, a shorthand or a range (`rxp_class_item`).

**Calls** (5): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs), [`class_endpoint`](clojure-analyzer-src-regex_dialect-grammar_rs), [`fail`](clojure-analyzer-src-regex_dialect-grammar_rs), [`skip_comments`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::class`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 245–264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L245-L264)

```rust
fn class(&mut self) -> Parse<Shape>
```

A class after ``; a leading `` is literal (`rxp_class`).

**Calls** (4): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`Shape`](clojure-analyzer-src-regex_dialect_rs), [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs), [`fail`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::quote`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 267–278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L267-L278)

```rust
fn quote(&mut self) -> Atom
```

`\Q...\E` after `Q`: the count of quoted code points (`rxp_quote`).

**Used by** (13): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L381)), `dispatch` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/catch_clauses.rs#L233)), `case_test` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L230)), `expand` in [expand.rs](clojure-analyzer-src-expand_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L129)), `walk` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L188)), `contains_go` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L212)), `needs` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L69)), `PATTERN` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L411)), `quoted_class` in [interop.rs](clojure-analyzer-src-interop_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L211)), `escape_atom` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L283)), `expand` in [reify.rs](clojure-analyzer-src-reify_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L105)), `test_form` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/type_names.rs#L274)) and 1 more  
**Calls** (2): [`Atom`](clojure-analyzer-src-regex_dialect_rs), [`bump_char`](clojure-analyzer-src-regex_dialect-grammar_rs)  
**Exercised by tests** (1): `pattern_registers_the_adr_0022_members_and_its_exception` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L213))  

### `super::Recognizer::escape_atom`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 281–287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L281-L287)

```rust
fn escape_atom(&mut self) -> Parse<Atom>
```

An escape outside a class (`rxp_escape_atom`).

**Used by** (1): `atom` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L355))  
**Calls** (5): [`Atom`](clojure-analyzer-src-regex_dialect_rs), [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`Shape`](clojure-analyzer-src-regex_dialect_rs), [`Escape`](clojure-analyzer-src-regex_dialect-grammar_rs), [`quote`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::flags`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 290–305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L290-L305)

```rust
fn flags(&mut self) -> Parse<bool>
```

Inline flags after `(?` up to `)` (true) or `:` (false) (`rxp_flags`).

**Used by** (1): `group_prefix` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L317))  
**Calls** (4): [`COMMENTS`](clojure-analyzer-src-regex_dialect_rs), [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs), [`fail`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::group_prefix`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 308–320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L308-L320)

```rust
fn group_prefix(&mut self) -> Parse<Prefix>
```

What follows `(?` (`rxp_group_prefix`).

**Used by** (1): `group` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L328))  
**Calls** (5): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`Prefix`](clojure-analyzer-src-regex_dialect-grammar_rs), [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs), [`fail`](clojure-analyzer-src-regex_dialect-grammar_rs), [`flags`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::group`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 323–340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L323-L340)

```rust
fn group(&mut self) -> Parse<Shape>
```

A group after `(`; flags set inside it end with it (`rxp_group`).

**Calls** (6): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`Shape`](clojure-analyzer-src-regex_dialect_rs), [`Prefix`](clojure-analyzer-src-regex_dialect-grammar_rs), [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs), [`fail`](clojure-analyzer-src-regex_dialect-grammar_rs), [`group_prefix`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::atom`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 343–364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L343-L364)

```rust
fn atom(&mut self) -> Parse<Atom>
```

One atom (`rxp_atom`).

**Calls** (6): [`Atom`](clojure-analyzer-src-regex_dialect_rs), [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`Shape`](clojure-analyzer-src-regex_dialect_rs), [`bump_char`](clojure-analyzer-src-regex_dialect-grammar_rs), [`escape_atom`](clojure-analyzer-src-regex_dialect-grammar_rs), [`fail`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::bound`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 367–381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L367-L381)

```rust
fn bound(&mut self) -> Bound
```

A decimal bound (`rxp_bound`).

**Used by** (1): `bounds` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L385))  
**Calls** (2): [`MAX_REPEAT`](clojure-analyzer-src-regex_dialect_rs), [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::bounds`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 384–406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L384-L406)

```rust
fn bounds(&mut self) -> Parse<(u64, Option<u64>)>
```

`{n}`, `{n,}` or `{n,m}` after `{` (`rxp_bounds`); None is unbounded.

**Used by** (1): `quantifier` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L416))  
**Calls** (4): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`bound`](clojure-analyzer-src-regex_dialect-grammar_rs), [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs), [`fail`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::quantifier`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 409–421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L409-L421)

```rust
fn quantifier(&mut self) -> Parse<Option<(u64, Option<u64>)>>
```

The quantifier after an atom, if any (`rxp_quantifier`).

**Used by** (1): `repeat` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L440))  
**Calls** (2): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`bounds`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::quantifier_suffix`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 425–435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L425-L435)

```rust
fn quantifier_suffix(&mut self) -> Parse<()>
```

The lazy or possessive suffix and the double-quantifier check after a
quantifier (the tail of `rxp_repeat`).

**Used by** (1): `repeat` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L446))  
**Calls** (3): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`byte_at`](clojure-analyzer-src-regex_dialect-grammar_rs), [`fail`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::repeat`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 438–452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L438-L452)

```rust
fn repeat(&mut self) -> Parse<Shape>
```

An atom with an optional quantifier (`rxp_repeat`).

**Calls** (6): [`Atom`](clojure-analyzer-src-regex_dialect_rs), [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`Shape`](clojure-analyzer-src-regex_dialect_rs), [`fail`](clojure-analyzer-src-regex_dialect-grammar_rs), [`quantifier`](clojure-analyzer-src-regex_dialect-grammar_rs), [`quantifier_suffix`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `super::Recognizer::cat`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 455–461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L455-L461)

```rust
fn cat(&mut self) -> Parse<Shape>
```

A concatenation up to `|`, `)` or the end (`rxp_cat`).

**Calls** (2): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`Shape`](clojure-analyzer-src-regex_dialect_rs)  

### `super::Recognizer::alt`

**method** · `pub(in ::regex_dialect::grammar)` · in `impl super::Recognizer` · [lines 464–471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L464-L471)

```rust
fn alt(&mut self) -> Parse<Shape>
```

Alternatives separated by `|` (`rxp_alt`).

**Calls** (2): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`Shape`](clojure-analyzer-src-regex_dialect_rs)  

### `super::Recognizer::parse`

**method** · `pub(in ::regex_dialect)` · in `impl super::Recognizer` · [lines 474–480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L474-L480)

```rust
pub(super) fn parse(&mut self) -> Parse<Shape>
```

The whole pattern (`rxp_parse`).

**Calls** (3): [`Parse`](clojure-analyzer-src-regex_dialect_rs), [`Shape`](clojure-analyzer-src-regex_dialect_rs), [`fail`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `quoted`

**fn** · `pub(in ::regex_dialect::grammar)` · [lines 484–490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L484-L490)

```rust
fn quoted(count: u64) -> Shape
```

The shape of `count` quoted code points.

**Calls** (1): [`Shape`](clojure-analyzer-src-regex_dialect_rs)
