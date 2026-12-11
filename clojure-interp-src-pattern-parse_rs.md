# `src/compiler/clojure-interp/src/pattern/parse.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src/pattern](clojure-interp-src-pattern) · **Source:** [parse.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs) · **Language:** Rust · **Lines:** 316 · **Functions:** 21 (4 documented)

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
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L13) | enum | `Perl` | Predefined ASCII class of `\d`, `\w` or `\s`. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L21) | method | `Perl::contains` | Whether `c` belongs to the class (ASCII only, as Java without flags). |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L32) | enum | `ClassItem` | One member of a bracketed class. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L39) | enum | `Node` | A node of the parsed pattern; groups are numbered from 1 in source order. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L61) | struct | `Parser` | Recursive-descent parser over the pattern's code points. |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L68) | type | `Parsed` | *undocumented* |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L70) | fn | `unsupported` | *undocumented* |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L76) | method | `Parser::new` | Creates a parser positioned at the start of `source`. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L89) | method | `Parser::parse` | Parses the whole pattern. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L98) | method | `Parser::peek` | *undocumented* |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L102) | method | `Parser::next` | *undocumented* |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L108) | method | `Parser::eat` | *undocumented* |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L114) | method | `Parser::alternation` | *undocumented* |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L126) | method | `Parser::sequence` | *undocumented* |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L138) | method | `Parser::atom` | *undocumented* |
| [151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L151) | method | `Parser::group` | *undocumented* |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L168) | method | `Parser::escape` | *undocumented* |
| [183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L183) | method | `Parser::class` | *undocumented* |
| [196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L196) | method | `Parser::class_item` | *undocumented* |
| [213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L213) | method | `Parser::class_char` | *undocumented* |
| [222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L222) | method | `Parser::quantified` | *undocumented* |
| [234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L234) | method | `Parser::counted` | *undocumented* |
| [252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L252) | method | `Parser::number` | *undocumented* |
| [263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L263) | method | `Parser::finish_repeat` | *undocumented* |
| [278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L278) | enum | `Escaped` | The meaning of one escaped character. |
| [284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L284) | fn | `escaped` | Decodes the escape `\c`; `parser` supplies the digits of `\x` and `\u`. |
| [305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L305) | fn | `hex_char` | *undocumented* |

## Items

### `Perl`

**enum** · `pub(in ::pattern)` · [lines 13–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L13-L17)

```rust
pub(super) enum Perl
```

Predefined ASCII class of `\d`, `\w` or `\s`.

**Used by** (8): `class_contains` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L171)), `(top level)` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L19)), `contains` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L23)), `ClassItem` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L34)), `escape` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L175)), `class_item` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L198)), `Escaped` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L280)), `escaped` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L286))  
**Exercised by tests** (2): `(top level)` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L3)), `classes_keep_ranges_perl_items_and_a_trailing_dash` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L43))  

| Member | Description |
| --- | --- |
| `Digit` | — |
| `Word` | — |
| `Space` | — |

### `Perl::contains`

**method** · `pub(in ::pattern)` · in `impl Perl` · [lines 21–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L21-L27)

```rust
pub(super) fn contains(self, c: char) -> bool
```

Whether `c` belongs to the class (ASCII only, as Java without flags).

**Calls** (1): [`Perl`](clojure-interp-src-pattern-parse_rs)  

### `ClassItem`

**enum** · `pub(in ::pattern)` · [lines 32–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L32-L35)

```rust
pub(super) enum ClassItem
```

One member of a bracketed class.

**Used by** (5): `(top level)` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L12)), `class_contains` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L168)), `Node` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L44)), `escape` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L177)), `class_item` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L196))  
**Calls** (1): [`Perl`](clojure-interp-src-pattern-parse_rs)  
**Exercised by tests** (2): `(top level)` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L3)), `classes_keep_ranges_perl_items_and_a_trailing_dash` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L42))  

| Member | Description |
| --- | --- |
| `Range` | — |
| `Perl` | — |

### `Node`

**enum** · `pub(in ::pattern)` · [lines 39–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L39-L58)

```rust
pub(super) enum Node
```

A node of the parsed pattern; groups are numbered from 1 in source order.

**Used by** (17): `(top level)` in [pattern.rs](clojure-interp-src-pattern_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L17)), `Pattern` in [pattern.rs](clojure-interp-src-pattern_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L21)), `(top level)` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L12)), `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L31)), `group` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L94)), `sequence` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L113)), `Repeat` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L162)), `parse` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L89)), `alternation` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L114)), `sequence` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L126)), `atom` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L138)), `group` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L151)) and 5 more  
**Calls** (2): [`Repeat`](clojure-interp-src-pattern-matcher_rs), [`ClassItem`](clojure-interp-src-pattern-parse_rs)  
**Exercised by tests** (4): `(top level)` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L3)), `parse` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L5)), `quantifiers_record_bounds_and_laziness` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L18)), `classes_keep_ranges_perl_items_and_a_trailing_dash` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L34))  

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

**struct** · `pub(in ::pattern)` · [lines 61–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L61-L66)

```rust
pub(super) struct Parser
```

Recursive-descent parser over the pattern's code points.

**Used by** (6): `(top level)` in [pattern.rs](clojure-interp-src-pattern_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L17)), `compile` in [pattern.rs](clojure-interp-src-pattern_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L36)), `(top level)` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L74)), `new` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L76)), `escaped` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L284)), `hex_char` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L305))  
**Exercised by tests** (3): `(top level)` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L3)), `parse` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L6)), `groups_are_numbered_in_source_order_and_non_capturing_groups_are_not` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L11))  

| Member | Description |
| --- | --- |
| `chars` | — |
| `pos` | — |
| `groups` | Number of capturing groups opened so far. |

### `Parsed`

**type** · `pub(in ::pattern::parse)` · [lines 68–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L68)

```rust
type Parsed<T> = Result<T, String>;
```

*undocumented.*

**Used by** (16): `parse` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L89)), `next` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L102)), `alternation` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L114)), `sequence` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L126)), `atom` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L138)), `group` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L151)), `escape` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L168)), `class` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L183)), `class_item` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L196)), `class_char` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L213)), `quantified` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L222)), `counted` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L234)) and 4 more  

### `unsupported`

**fn** · `pub(in ::pattern::parse)` · [lines 70–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L70-L72)

```rust
fn unsupported(what: &str) -> String
```

*undocumented.*

### `Parser::new`

**method** · `pub(in ::pattern)` · in `impl Parser` · [lines 76–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L76-L82)

```rust
pub(super) fn new(source: &str) -> Parser
```

Creates a parser positioned at the start of `source`.

**Calls** (1): [`Parser`](clojure-interp-src-pattern-parse_rs)  

### `Parser::parse`

**method** · `pub(in ::pattern)` · in `impl Parser` · [lines 89–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L89-L96)

```rust
pub(super) fn parse(&mut self) -> Parsed<Node>
```

Parses the whole pattern.

#### Errors

Returns a Portuguese message for an unsupported or malformed construct.

**Calls** (3): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`alternation`](clojure-interp-src-pattern-parse_rs)  

### `Parser::peek`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 98–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L98-L100)

```rust
fn peek(&self) -> Option<char>
```

*undocumented.*

### `Parser::next`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 102–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L102-L106)

```rust
fn next(&mut self) -> Parsed<char>
```

*undocumented.*

**Calls** (1): [`Parsed`](clojure-interp-src-pattern-parse_rs)  

### `Parser::eat`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 108–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L108-L112)

```rust
fn eat(&mut self, c: char) -> bool
```

*undocumented.*

**Used by** (5): `alternation` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L116)), `group` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L152)), `class` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L184)), `counted` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L237)), `finish_repeat` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L264))  

### `Parser::alternation`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 114–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L114-L124)

```rust
fn alternation(&mut self) -> Parsed<Node>
```

*undocumented.*

**Used by** (2): `parse` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L90)), `group` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L161))  
**Calls** (4): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`eat`](clojure-interp-src-pattern-parse_rs), [`len`](clojure-span-src-lib_rs)  

### `Parser::sequence`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 126–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L126-L136)

```rust
fn sequence(&mut self) -> Parsed<Node>
```

*undocumented.*

**Calls** (3): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`quantified`](clojure-interp-src-pattern-parse_rs)  

### `Parser::atom`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 138–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L138-L149)

```rust
fn atom(&mut self) -> Parsed<Node>
```

*undocumented.*

**Calls** (2): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs)  

### `Parser::group`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 151–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L151-L166)

```rust
fn group(&mut self) -> Parsed<Node>
```

*undocumented.*

**Calls** (4): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`alternation`](clojure-interp-src-pattern-parse_rs), [`eat`](clojure-interp-src-pattern-parse_rs)  

### `Parser::escape`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 168–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L168-L181)

```rust
fn escape(&mut self) -> Parsed<Node>
```

*undocumented.*

**Calls** (6): [`ClassItem`](clojure-interp-src-pattern-parse_rs), [`Escaped`](clojure-interp-src-pattern-parse_rs), [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`Perl`](clojure-interp-src-pattern-parse_rs), [`escaped`](clojure-interp-src-pattern-parse_rs)  

### `Parser::class`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 183–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L183-L194)

```rust
fn class(&mut self) -> Parsed<Node>
```

*undocumented.*

**Calls** (3): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`eat`](clojure-interp-src-pattern-parse_rs)  

### `Parser::class_item`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 196–211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L196-L211)

```rust
fn class_item(&mut self, first: char) -> Parsed<ClassItem>
```

*undocumented.*

**Calls** (5): [`ClassItem`](clojure-interp-src-pattern-parse_rs), [`Escaped`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`Perl`](clojure-interp-src-pattern-parse_rs), [`class_char`](clojure-interp-src-pattern-parse_rs)  

### `Parser::class_char`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 213–220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L213-L220)

```rust
fn class_char(&mut self, c: char) -> Parsed<Escaped>
```

*undocumented.*

**Used by** (1): `class_item` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L197))  
**Calls** (3): [`Escaped`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`escaped`](clojure-interp-src-pattern-parse_rs)  

### `Parser::quantified`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 222–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L222-L232)

```rust
fn quantified(&mut self, atom: Node) -> Parsed<Node>
```

*undocumented.*

**Used by** (1): `sequence` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L133))  
**Calls** (4): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`counted`](clojure-interp-src-pattern-parse_rs), [`finish_repeat`](clojure-interp-src-pattern-parse_rs)  

### `Parser::counted`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 234–250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L234-L250)

```rust
fn counted(&mut self, atom: Node) -> Parsed<Node>
```

*undocumented.*

**Used by** (1): `quantified` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L227))  
**Calls** (5): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`eat`](clojure-interp-src-pattern-parse_rs), [`finish_repeat`](clojure-interp-src-pattern-parse_rs), [`number`](clojure-interp-src-pattern-parse_rs)  

### `Parser::number`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 252–261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L252-L261)

```rust
fn number(&mut self) -> Parsed<u32>
```

*undocumented.*

**Used by** (1): `counted` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L236))  
**Calls** (2): [`Parsed`](clojure-interp-src-pattern-parse_rs), [`iter`](clojure-value-src-lib_rs)  

### `Parser::finish_repeat`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 263–274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L263-L274)

```rust
fn finish_repeat(&mut self, atom: Node, min: u32, max: Option<u32>) -> Parsed<Node>
```

*undocumented.*

**Used by** (2): `quantified` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L231)), `counted` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L249))  
**Calls** (4): [`Repeat`](clojure-interp-src-pattern-matcher_rs), [`Node`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`eat`](clojure-interp-src-pattern-parse_rs)  

### `Escaped`

**enum** · `pub(in ::pattern::parse)` · [lines 278–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L278-L281)

```rust
enum Escaped
```

The meaning of one escaped character.

**Used by** (4): `escape` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L174)), `class_item` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L198)), `class_char` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L213)), `escaped` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L284))  
**Calls** (1): [`Perl`](clojure-interp-src-pattern-parse_rs)  

| Member | Description |
| --- | --- |
| `Char` | — |
| `Perl` | — |

### `escaped`

**fn** · `pub(in ::pattern::parse)` · [lines 284–303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L284-L303)

```rust
fn escaped(c: char, parser: &mut Parser) -> Parsed<Escaped>
```

Decodes the escape `\c`; `parser` supplies the digits of `\x` and `\u`.

**Used by** (2): `escape` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L173)), `class_char` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L216))  
**Calls** (5): [`Escaped`](clojure-interp-src-pattern-parse_rs), [`Parsed`](clojure-interp-src-pattern-parse_rs), [`Parser`](clojure-interp-src-pattern-parse_rs), [`Perl`](clojure-interp-src-pattern-parse_rs), [`hex_char`](clojure-interp-src-pattern-parse_rs)  

### `hex_char`

**fn** · `pub(in ::pattern::parse)` · [lines 305–315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L305-L315)

```rust
fn hex_char(parser: &mut Parser, digits: usize) -> Parsed<char>
```

*undocumented.*

**Used by** (1): `escaped` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L298))  
**Calls** (2): [`Parsed`](clojure-interp-src-pattern-parse_rs), [`Parser`](clojure-interp-src-pattern-parse_rs)
