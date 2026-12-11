# `src/compiler/clojure-interp/src/pattern/parse.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src/pattern](clojure-interp-src-pattern) · **Source:** [parse.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs) · **Language:** Rust · **Lines:** 337 · **Functions:** 21 (21 documented)

## Overview

Parser of the build-time regex subset into a `Node` tree.

The subset is part of the ADR-0022 dialect: literals and escapes, `.`,
character classes with ranges and `\d \w \s` (and their negations), groups
`(…)` and `(?:…)`, alternation, greedy and lazy `* + ? {n} {n,} {n,m}`, and
the anchors `^ $ \b \B`. Every other construct (flags, lookaround,
backreferences, `\Q…\E`, possessive quantifiers, class intersection,
Unicode properties) is rejected with a message naming it, so build-time
evaluation never guesses a semantics the runtime engine would not give.

## At a glance

- **Defines:** 4 enum, 3 fn, 18 method, 1 struct, 1 type
- **Used by:** [matcher.rs](clojure-interp-src-pattern-matcher_rs) (8), [pattern.rs](clojure-interp-src-pattern_rs) (4)
- **Depends on:** [matcher.rs](clojure-interp-src-pattern-matcher_rs) (2), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-value-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) (11)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L13) | enum | `Perl` | Predefined ASCII class of `\d`, `\w` or `\s`. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L21) | method | `Perl::contains` | Whether `c` belongs to the class (ASCII only, as Java without flags). |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L32) | enum | `ClassItem` | One member of a bracketed class. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L39) | enum | `Node` | A node of the parsed pattern; groups are numbered from 1 in source order. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L61) | struct | `Parser` | Recursive-descent parser over the pattern's code points. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L69) | type | `Parsed` | A parse result with a Portuguese error message. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L72) | fn | `unsupported` | Error for a construct outside the build-time subset. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L78) | method | `Parser::new` | Creates a parser positioned at the start of `source`. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L91) | method | `Parser::parse` | Parses the whole pattern. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L101) | method | `Parser::peek` | The current character, not consumed. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L106) | method | `Parser::next` | Consumes the current character; the end of the pattern is an error. |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L113) | method | `Parser::eat` | Consumes `c` when it is next. |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L120) | method | `Parser::alternation` | `a\|b\|...`; a single branch is returned unwrapped. |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L133) | method | `Parser::sequence` | Quantified atoms up to `\|`, `)` or the end. |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L146) | method | `Parser::atom` | One atom; a quantifier without an operand is an error. |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L161) | method | `Parser::group` | Group after `(`: capturing, numbered in source order, or `(?:…)`; other `(?` forms are unsupported. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L179) | method | `Parser::escape` | Escape after `\`: `\b` or `\B`, else a character or shorthand class. |
| [196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L196) | method | `Parser::class` | Bracketed class after ``, optionally negated. |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L211) | method | `Parser::class_item` | One class member starting with `first`: a shorthand class, a character, or a range `a-z`; a `-` before `]` is literal. |
| [229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L229) | method | `Parser::class_char` | A class character, decoding an escape. |
| [239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L239) | method | `Parser::quantified` | Applies a following `*`, `+`, `?` or `{…}` to `atom`. |
| [252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L252) | method | `Parser::counted` | `{n}`, `{n,}` or `{n,m}` with `m >= n`. |
| [271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L271) | method | `Parser::number` | A decimal repetition bound. |
| [283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L283) | method | `Parser::finish_repeat` | Builds the repetition, lazy with a trailing `?`; a possessive `+` is unsupported. |
| [298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L298) | enum | `Escaped` | The meaning of one escaped character. |
| [304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L304) | fn | `escaped` | Decodes the escape `\c`; `parser` supplies the digits of `\x` and `\u`. |
| [326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L326) | fn | `hex_char` | Character of the `digits` hex digits of `\x` or `\u`; surrogates are unsupported. |

## Items

### `Perl`

**enum** · `pub(in ::pattern)` · [lines 13–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L13-L17)

```rust
pub(super) enum Perl
```

Predefined ASCII class of `\d`, `\w` or `\s`.

**Used by** (8): `class_contains` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L178)), `(top level)` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L19)), `contains` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L23)), `ClassItem` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L34)), `escape` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L186)), `class_item` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L213)), `Escaped` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L300)), `escaped` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L306))  
**Exercised by tests** (2): `(top level)` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L3)), `classes_keep_ranges_perl_items_and_a_trailing_dash` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L43))  

| Member | Description |
| --- | --- |
| `Digit` | — |
| `Word` | — |
| `Space` | — |

### `Perl::contains`

**method** · `pub(in ::pattern)` · in `impl Perl` · [lines 21–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L21-L27)

```rust
pub(super) fn contains(self, c: char) -> bool
```

Whether `c` belongs to the class (ASCII only, as Java without flags).

**Calls** (1): [`Perl`](clojure-interp-src-pattern-parse_rs)  

### `ClassItem`

**enum** · `pub(in ::pattern)` · [lines 32–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L32-L35)

```rust
pub(super) enum ClassItem
```

One member of a bracketed class.

**Used by** (5): `(top level)` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L12)), `class_contains` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L175)), `Node` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L44)), `escape` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L188)), `class_item` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L211))  
**Calls** (1): [`Perl`](clojure-interp-src-pattern-parse_rs)  
**Exercised by tests** (2): `(top level)` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L3)), `classes_keep_ranges_perl_items_and_a_trailing_dash` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L42))  

| Member | Description |
| --- | --- |
| `Range` | — |
| `Perl` | — |

### `Node`

**enum** · `pub(in ::pattern)` · [lines 39–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L39-L58)

```rust
pub(super) enum Node
```

A node of the parsed pattern; groups are numbered from 1 in source order.

**Used by** (17): `(top level)` in [pattern.rs](clojure-interp-src-pattern_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern.rs#L17)), `Pattern` in [pattern.rs](clojure-interp-src-pattern_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern.rs#L21)), `(top level)` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L12)), `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L32)), `group` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L99)), `sequence` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L119)), `Repeat` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L168)), `parse` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L91)), `alternation` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L120)), `sequence` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L133)), `atom` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L146)), `group` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L161)) and 5 more  
**Calls** (2): [`Repeat`](clojure-interp-src-pattern-matcher_rs), [`ClassItem`](clojure-interp-src-pattern-parse_rs)  
**Exercised by tests** (4): `(top level)` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L3)), `parse` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L5)), `quantifiers_record_bounds_and_laziness` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L18)), `classes_keep_ranges_perl_items_and_a_trailing_dash` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L34))  

| Member | Description |
| --- | --- |
| `Char` | — |
| `Any` | — |
| `Class` | — |
| `Start` | — |
| `End` | — |
| `WordBoundary` | — |
| `Group` | — |
| `Concat` | — |
| `Alt` | — |
| `Repeat` | — |

### `Parser`

**struct** · `pub(in ::pattern)` · [lines 61–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L61-L66)

```rust
pub(super) struct Parser
```

Recursive-descent parser over the pattern's code points.

**Used by** (6): `(top level)` in [pattern.rs](clojure-interp-src-pattern_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern.rs#L17)), `compile` in [pattern.rs](clojure-interp-src-pattern_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern.rs#L36)), `(top level)` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L76)), `new` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L78)), `escaped` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L304)), `hex_char` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L326))  
**Exercised by tests** (3): `(top level)` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L3)), `parse` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L6)), `groups_are_numbered_in_source_order_and_non_capturing_groups_are_not` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L11))  

| Member | Description |
| --- | --- |
| `chars` | — |
| `pos` | — |
| `groups` | Number of capturing groups opened so far. |

### `Parsed`

**type** · `pub(in ::pattern::parse)` · [lines 69–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L69)

```rust
type Parsed<T> = Result<T, String>;
```

A parse result with a Portuguese error message.

**Used by** (16): `parse` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L91)), `next` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L106)), `alternation` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L120)), `sequence` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L133)), `atom` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L146)), `group` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L161)), `escape` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L179)), `class` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L196)), `class_item` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L211)), `class_char` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L229)), `quantified` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L239)), `counted` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L252)) and 4 more  

### `unsupported`

**fn** · `pub(in ::pattern::parse)` · [lines 72–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L72-L74)

```rust
fn unsupported(what: &str) -> String
```

Error for a construct outside the build-time subset.

### `Parser::new`

**method** · `pub(in ::pattern)` · in `impl Parser` · [lines 78–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L78-L84)

```rust
pub(super) fn new(source: &str) -> Parser
```

Creates a parser positioned at the start of `source`.

**Calls** (1): [`Parser`](clojure-interp-src-pattern-parse_rs)  

### `Parser::parse`

**method** · `pub(in ::pattern)` · in `impl Parser` · [lines 91–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L91-L98)

```rust
pub(super) fn parse(&mut self) -> Parsed<Node>
```

Parses the whole pattern.

#### Errors

Returns a Portuguese message for an unsupported or malformed construct.

**Calls** (3): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`alternation`](clojure-interp-src-pattern-parse_rs)  

### `Parser::peek`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 101–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L101-L103)

```rust
fn peek(&self) -> Option<char>
```

The current character, not consumed.

### `Parser::next`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 106–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L106-L110)

```rust
fn next(&mut self) -> Parsed<char>
```

Consumes the current character; the end of the pattern is an error.

**Calls** (1): [`Parsed`](clojure-interp-src-pattern-parse_rs)  

### `Parser::eat`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 113–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L113-L117)

```rust
fn eat(&mut self, c: char) -> bool
```

Consumes `c` when it is next.

**Used by** (5): `alternation` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L122)), `group` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L162)), `class` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L197)), `counted` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L255)), `finish_repeat` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L284))  

### `Parser::alternation`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 120–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L120-L130)

```rust
fn alternation(&mut self) -> Parsed<Node>
```

`a|b|...`; a single branch is returned unwrapped.

**Used by** (2): `parse` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L92)), `group` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L171))  
**Calls** (4): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`eat`](clojure-interp-src-pattern-parse_rs), [`len`](clojure-span-src-lib_rs)  

### `Parser::sequence`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 133–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L133-L143)

```rust
fn sequence(&mut self) -> Parsed<Node>
```

Quantified atoms up to `|`, `)` or the end.

**Calls** (3): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`quantified`](clojure-interp-src-pattern-parse_rs)  

### `Parser::atom`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 146–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L146-L157)

```rust
fn atom(&mut self) -> Parsed<Node>
```

One atom; a quantifier without an operand is an error.

**Calls** (2): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs)  

### `Parser::group`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 161–176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L161-L176)

```rust
fn group(&mut self) -> Parsed<Node>
```

Group after `(`: capturing, numbered in source order, or `(?:…)`; other `(?`
forms are unsupported.

**Calls** (4): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`alternation`](clojure-interp-src-pattern-parse_rs), [`eat`](clojure-interp-src-pattern-parse_rs)  

### `Parser::escape`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 179–192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L179-L192)

```rust
fn escape(&mut self) -> Parsed<Node>
```

Escape after `\`: `\b` or `\B`, else a character or shorthand class.

**Calls** (6): [`ClassItem`](clojure-interp-src-pattern-parse_rs), [`Escaped`](clojure-interp-src-pattern-parse_rs), [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`Perl`](clojure-interp-src-pattern-parse_rs), [`escaped`](clojure-interp-src-pattern-parse_rs)  

### `Parser::class`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 196–207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L196-L207)

```rust
fn class(&mut self) -> Parsed<Node>
```

Bracketed class after ``, optionally negated. A leading `` is literal; nested
classes and `&&` are unsupported.

**Calls** (3): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`eat`](clojure-interp-src-pattern-parse_rs)  

### `Parser::class_item`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 211–226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L211-L226)

```rust
fn class_item(&mut self, first: char) -> Parsed<ClassItem>
```

One class member starting with `first`: a shorthand class, a character, or a
range `a-z`; a `-` before `]` is literal.

**Calls** (5): [`ClassItem`](clojure-interp-src-pattern-parse_rs), [`Escaped`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`Perl`](clojure-interp-src-pattern-parse_rs), [`class_char`](clojure-interp-src-pattern-parse_rs)  

### `Parser::class_char`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 229–236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L229-L236)

```rust
fn class_char(&mut self, c: char) -> Parsed<Escaped>
```

A class character, decoding an escape.

**Used by** (1): `class_item` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L212))  
**Calls** (3): [`Escaped`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`escaped`](clojure-interp-src-pattern-parse_rs)  

### `Parser::quantified`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 239–249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L239-L249)

```rust
fn quantified(&mut self, atom: Node) -> Parsed<Node>
```

Applies a following `*`, `+`, `?` or `{…}` to `atom`.

**Used by** (1): `sequence` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L140))  
**Calls** (4): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`counted`](clojure-interp-src-pattern-parse_rs), [`finish_repeat`](clojure-interp-src-pattern-parse_rs)  

### `Parser::counted`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 252–268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L252-L268)

```rust
fn counted(&mut self, atom: Node) -> Parsed<Node>
```

`{n}`, `{n,}` or `{n,m}` with `m >= n`.

**Used by** (1): `quantified` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L244))  
**Calls** (5): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`eat`](clojure-interp-src-pattern-parse_rs), [`finish_repeat`](clojure-interp-src-pattern-parse_rs), [`number`](clojure-interp-src-pattern-parse_rs)  

### `Parser::number`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 271–280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L271-L280)

```rust
fn number(&mut self) -> Parsed<u32>
```

A decimal repetition bound.

**Used by** (1): `counted` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L254))  
**Calls** (2): [`Parsed`](clojure-interp-src-pattern-parse_rs), [`iter`](clojure-value-src-lib_rs)  

### `Parser::finish_repeat`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 283–294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L283-L294)

```rust
fn finish_repeat(&mut self, atom: Node, min: u32, max: Option<u32>) -> Parsed<Node>
```

Builds the repetition, lazy with a trailing `?`; a possessive `+` is unsupported.

**Used by** (2): `quantified` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L248)), `counted` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L267))  
**Calls** (4): [`Repeat`](clojure-interp-src-pattern-matcher_rs), [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`eat`](clojure-interp-src-pattern-parse_rs)  

### `Escaped`

**enum** · `pub(in ::pattern::parse)` · [lines 298–301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L298-L301)

```rust
enum Escaped
```

The meaning of one escaped character.

**Used by** (4): `escape` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L185)), `class_item` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L213)), `class_char` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L229)), `escaped` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L304))  
**Calls** (1): [`Perl`](clojure-interp-src-pattern-parse_rs)  

| Member | Description |
| --- | --- |
| `Char` | — |
| `Perl` | — |

### `escaped`

**fn** · `pub(in ::pattern::parse)` · [lines 304–323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L304-L323)

```rust
fn escaped(c: char, parser: &mut Parser) -> Parsed<Escaped>
```

Decodes the escape `\c`; `parser` supplies the digits of `\x` and `\u`.

**Used by** (2): `escape` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L184)), `class_char` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L232))  
**Calls** (5): [`Escaped`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`Parser`](clojure-interp-src-pattern-parse_rs), [`Perl`](clojure-interp-src-pattern-parse_rs), [`hex_char`](clojure-interp-src-pattern-parse_rs)  

### `hex_char`

**fn** · `pub(in ::pattern::parse)` · [lines 326–336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L326-L336)

```rust
fn hex_char(parser: &mut Parser, digits: usize) -> Parsed<char>
```

Character of the `digits` hex digits of `\x` or `\u`; surrogates are unsupported.

**Used by** (1): `escaped` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L318))  
**Calls** (2): [`Parsed`](clojure-interp-src-pattern-parse_rs), [`Parser`](clojure-interp-src-pattern-parse_rs)
