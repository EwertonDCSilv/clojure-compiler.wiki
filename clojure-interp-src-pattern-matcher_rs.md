# `src/compiler/clojure-interp/src/pattern/matcher.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src/pattern](clojure-interp-src-pattern) · **Source:** [matcher.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs) · **Language:** Rust · **Lines:** 181 · **Functions:** 9 (9 documented)

## Overview

Backtracking matcher over a parsed `Node` tree.

Alternatives and repetitions are tried in priority order and the first
successful path wins, which gives Java's leftmost-first semantics (ADR-0022:
`a|ab` on `ab` matches `a`). Matching works on code points.

INVARIANT: a repetition whose body matched the empty string does not iterate
again, so every recursion consumes input or ends; this bounds the search for
nullable loops such as `(a*)*`. Backtracking is exponential in the worst case;
build-time inputs are the short strings of macro helpers.

## At a glance

- **Defines:** 1 enum, 2 fn, 7 method, 2 struct, 2 type
- **Used by:** [pattern.rs](clojure-interp-src-pattern_rs) (6), [parse.rs](clojure-interp-src-pattern-parse_rs) (2)
- **Depends on:** [parse.rs](clojure-interp-src-pattern-parse_rs) (6), [lib.rs](clojure-value-src-lib_rs) (2)
- **Exercised by tests in:** [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L15) | type | `Captures` | Capture spans in code-point offsets; index 0 is the whole match. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L18) | type | `Next` | Continuation called with the position reached and the captures so far. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L21) | struct | `Matcher` | Matching state over one input text. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L26) | fn | `is_line_terminator` | Java's line terminators, which `.` does not match and `$` may precede. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L32) | method | `Matcher::node` | Tries `node` at `pos`, calling `next` on each way it can match. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L63) | method | `Matcher::single` | Consumes one character that satisfies `ok`, then continues. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L74) | method | `Matcher::at_end` | `$` without MULTILINE: the end, or before one final line terminator. |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L85) | method | `Matcher::at_boundary` | Whether `pos` separates a word and a non-word character (ASCII word class). |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L97) | method | `Matcher::group` | Matches `inner`; a capturing group records its span for the continuation and restores the previous span when the continuation fails. |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L119) | method | `Matcher::sequence` | Matches `items` in order through nested continuations. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L129) | method | `Matcher::repeat` | Matches iteration `count` onward of `rule`; see the module invariant. |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L161) | enum | `Step` | The two choices of a repetition, in the order its greediness tries them. |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L167) | struct | `Repeat` | One quantified node and its bounds. |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L175) | fn | `class_contains` | Whether `c` is in any member of a bracketed class. |

## Items

### `Captures`

**type** · `pub(in ::pattern)` · [lines 15–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L15)

```rust
pub(super) type Captures = Vec<Option<(usize, usize)>>;
```

Capture spans in code-point offsets; index 0 is the whole match.

**Used by** (9): `(top level)` in [pattern.rs](clojure-interp-src-pattern_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern.rs#L16)), `Match` in [pattern.rs](clojure-interp-src-pattern_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern.rs#L27)), `find` in [pattern.rs](clojure-interp-src-pattern_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern.rs#L48)), `Next` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L18)), `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L32)), `single` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L67)), `group` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L102)), `sequence` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L119)), `repeat` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L134))  

### `Next`

**type** · `pub(in ::pattern::matcher)` · [lines 18–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L18)

```rust
type Next<'k> = &'k mut dyn FnMut(usize, &mut Captures) -> bool;
```

Continuation called with the position reached and the captures so far.

**Used by** (5): `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L32)), `single` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L68)), `group` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L103)), `sequence` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L119)), `repeat` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L135))  
**Calls** (1): [`Captures`](clojure-interp-src-pattern-matcher_rs)  

### `Matcher`

**struct** · `pub(in ::pattern)` · [lines 21–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L21-L23)

```rust
pub(super) struct Matcher<'t>
```

Matching state over one input text.

**Used by** (3): `(top level)` in [pattern.rs](clojure-interp-src-pattern_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern.rs#L16)), `find` in [pattern.rs](clojure-interp-src-pattern_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern.rs#L46)), `(top level)` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L30))  

| Member | Description |
| --- | --- |
| `text` | — |

### `is_line_terminator`

**fn** · `pub(in ::pattern::matcher)` · [lines 26–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L26-L28)

```rust
fn is_line_terminator(c: char) -> bool
```

Java's line terminators, which `.` does not match and `$` may precede.

**Used by** (2): `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L35)), `at_end` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L79))  

### `Matcher::node`

**method** · `pub(in ::pattern)` · in `impl Matcher` · [lines 32–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L32-L60)

```rust
pub(super) fn node(&self, node: &Node, pos: usize, caps: &mut Captures, next: Next) -> bool
```

Tries `node` at `pos`, calling `next` on each way it can match.

**Used by** (4): `find` in [pattern.rs](clojure-interp-src-pattern_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern.rs#L50)), `group` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L106)), `sequence` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L122)), `repeat` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L141))  
**Calls** (8): [`Captures`](clojure-interp-src-pattern-matcher_rs), [`Next`](clojure-interp-src-pattern-matcher_rs), [`Repeat`](clojure-interp-src-pattern-matcher_rs), [`at_boundary`](clojure-interp-src-pattern-matcher_rs), [`class_contains`](clojure-interp-src-pattern-matcher_rs), [`is_line_terminator`](clojure-interp-src-pattern-matcher_rs), [`Node`](clojure-interp-src-pattern-parse_rs), [`iter`](clojure-value-src-lib_rs)  

### `Matcher::single`

**method** · `pub(in ::pattern::matcher)` · in `impl Matcher` · [lines 63–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L63-L71)

```rust
fn single(
    &self,
    pos: usize,
    ok: impl Fn(char) -> bool,
    caps: &mut Captures,
    next: Next,
) -> bool
```

Consumes one character that satisfies `ok`, then continues.

**Calls** (2): [`Captures`](clojure-interp-src-pattern-matcher_rs), [`Next`](clojure-interp-src-pattern-matcher_rs)  

### `Matcher::at_end`

**method** · `pub(in ::pattern::matcher)` · in `impl Matcher` · [lines 74–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L74-L82)

```rust
fn at_end(&self, pos: usize) -> bool
```

`$` without MULTILINE: the end, or before one final line terminator.

**Calls** (1): [`is_line_terminator`](clojure-interp-src-pattern-matcher_rs)  

### `Matcher::at_boundary`

**method** · `pub(in ::pattern::matcher)` · in `impl Matcher` · [lines 85–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L85-L93)

```rust
fn at_boundary(&self, pos: usize) -> bool
```

Whether `pos` separates a word and a non-word character (ASCII word class).

**Used by** (1): `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L41))  

### `Matcher::group`

**method** · `pub(in ::pattern::matcher)` · in `impl Matcher` · [lines 97–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L97-L116)

```rust
fn group(
    &self,
    inner: &Node,
    index: Option<usize>,
    pos: usize,
    caps: &mut Captures,
    next: Next,
) -> bool
```

Matches `inner`; a capturing group records its span for the continuation and
restores the previous span when the continuation fails.

**Calls** (4): [`Captures`](clojure-interp-src-pattern-matcher_rs), [`Next`](clojure-interp-src-pattern-matcher_rs), [`node`](clojure-interp-src-pattern-matcher_rs), [`Node`](clojure-interp-src-pattern-parse_rs)  

### `Matcher::sequence`

**method** · `pub(in ::pattern::matcher)` · in `impl Matcher` · [lines 119–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L119-L126)

```rust
fn sequence(&self, items: &[Node], pos: usize, caps: &mut Captures, next: Next) -> bool
```

Matches `items` in order through nested continuations.

**Calls** (4): [`Captures`](clojure-interp-src-pattern-matcher_rs), [`Next`](clojure-interp-src-pattern-matcher_rs), [`node`](clojure-interp-src-pattern-matcher_rs), [`Node`](clojure-interp-src-pattern-parse_rs)  

### `Matcher::repeat`

**method** · `pub(in ::pattern::matcher)` · in `impl Matcher` · [lines 129–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L129-L156)

```rust
fn repeat(
    &self,
    rule: &Repeat,
    count: u32,
    pos: usize,
    caps: &mut Captures,
    next: Next,
) -> bool
```

Matches iteration `count` onward of `rule`; see the module invariant.

**Calls** (5): [`Captures`](clojure-interp-src-pattern-matcher_rs), [`Next`](clojure-interp-src-pattern-matcher_rs), [`Repeat`](clojure-interp-src-pattern-matcher_rs), [`Step`](clojure-interp-src-pattern-matcher_rs), [`node`](clojure-interp-src-pattern-matcher_rs)  

### `Step`

**enum** · `pub(in ::pattern::matcher)` · [lines 161–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L161-L164)

```rust
enum Step
```

The two choices of a repetition, in the order its greediness tries them.

**Used by** (1): `repeat` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L148))  

| Member | Description |
| --- | --- |
| `Iterate` | — |
| `Stop` | — |

### `Repeat`

**struct** · `pub(in ::pattern::matcher)` · [lines 167–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L167-L172)

```rust
struct Repeat<'n>
```

One quantified node and its bounds.

**Used by** (4): `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L45)), `repeat` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L131)), `Node` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L52)), `finish_repeat` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/parse.rs#L288))  
**Calls** (1): [`Node`](clojure-interp-src-pattern-parse_rs)  
**Exercised by tests** (1): `quantifiers_record_bounds_and_laziness` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L23))  

| Member | Description |
| --- | --- |
| `node` | — |
| `min` | — |
| `max` | — |
| `greedy` | — |

### `class_contains`

**fn** · `pub(in ::pattern::matcher)` · [lines 175–180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L175-L180)

```rust
fn class_contains(items: &[ClassItem], c: char) -> bool
```

Whether `c` is in any member of a bracketed class.

**Used by** (1): `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/pattern/matcher.rs#L37))  
**Calls** (3): [`ClassItem`](clojure-interp-src-pattern-parse_rs), [`Perl`](clojure-interp-src-pattern-parse_rs), [`iter`](clojure-value-src-lib_rs)
