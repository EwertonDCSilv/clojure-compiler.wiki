# `src/compiler/clojure-interp/src/pattern/matcher.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src/pattern](clojure-interp-src-pattern) · **Source:** [matcher.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs) · **Language:** Rust · **Lines:** 174 · **Functions:** 9 (3 documented)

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
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L15) | type | `Captures` | Capture spans in code-point offsets; index 0 is the whole match. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L18) | type | `Next` | Continuation called with the position reached and the captures so far. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L21) | struct | `Matcher` | Matching state over one input text. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L25) | fn | `is_line_terminator` | *undocumented* |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L31) | method | `Matcher::node` | Tries `node` at `pos`, calling `next` on each way it can match. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L61) | method | `Matcher::single` | *undocumented* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L72) | method | `Matcher::at_end` | `$` without MULTILINE: the end, or before one final line terminator. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L82) | method | `Matcher::at_boundary` | *undocumented* |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L92) | method | `Matcher::group` | *undocumented* |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L113) | method | `Matcher::sequence` | *undocumented* |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L123) | method | `Matcher::repeat` | Matches iteration `count` onward of `rule`; see the module invariant. |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L155) | enum | `Step` | The two choices of a repetition, in the order its greediness tries them. |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L161) | struct | `Repeat` | One quantified node and its bounds. |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L168) | fn | `class_contains` | *undocumented* |

## Items

### `Captures`

**type** · `pub(in ::pattern)` · [lines 15–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L15)

```rust
pub(super) type Captures = Vec<Option<(usize, usize)>>;
```

Capture spans in code-point offsets; index 0 is the whole match.

**Used by** (9): `(top level)` in [pattern.rs](clojure-interp-src-pattern_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L16)), `Match` in [pattern.rs](clojure-interp-src-pattern_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L27)), `find` in [pattern.rs](clojure-interp-src-pattern_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L48)), `Next` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L18)), `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L31)), `single` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L65)), `group` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L97)), `sequence` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L113)), `repeat` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L128))  

### `Next`

**type** · `pub(in ::pattern::matcher)` · [lines 18–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L18)

```rust
type Next<'k> = &'k mut dyn FnMut(usize, &mut Captures) -> bool;
```

Continuation called with the position reached and the captures so far.

**Used by** (5): `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L31)), `single` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L66)), `group` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L98)), `sequence` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L113)), `repeat` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L129))  
**Calls** (1): [`Captures`](clojure-interp-src-pattern-matcher_rs)  

### `Matcher`

**struct** · `pub(in ::pattern)` · [lines 21–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L21-L23)

```rust
pub(super) struct Matcher<'t>
```

Matching state over one input text.

**Used by** (3): `(top level)` in [pattern.rs](clojure-interp-src-pattern_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L16)), `find` in [pattern.rs](clojure-interp-src-pattern_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L46)), `(top level)` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L29))  

| Member | Description |
| --- | --- |
| `text` | — |

### `is_line_terminator`

**fn** · `pub(in ::pattern::matcher)` · [lines 25–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L25-L27)

```rust
fn is_line_terminator(c: char) -> bool
```

*undocumented.*

**Used by** (2): `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L34)), `at_end` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L77))  

### `Matcher::node`

**method** · `pub(in ::pattern)` · in `impl Matcher` · [lines 31–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L31-L59)

```rust
pub(super) fn node(&self, node: &Node, pos: usize, caps: &mut Captures, next: Next) -> bool
```

Tries `node` at `pos`, calling `next` on each way it can match.

**Used by** (4): `find` in [pattern.rs](clojure-interp-src-pattern_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L50)), `group` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L101)), `sequence` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L116)), `repeat` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L135))  
**Calls** (8): [`Captures`](clojure-interp-src-pattern-matcher_rs), [`Next`](clojure-interp-src-pattern-matcher_rs), [`Repeat`](clojure-interp-src-pattern-matcher_rs), [`at_boundary`](clojure-interp-src-pattern-matcher_rs), [`class_contains`](clojure-interp-src-pattern-matcher_rs), [`is_line_terminator`](clojure-interp-src-pattern-matcher_rs), [`Node`](clojure-interp-src-pattern-parse_rs), [`iter`](clojure-value-src-lib_rs)  

### `Matcher::single`

**method** · `pub(in ::pattern::matcher)` · in `impl Matcher` · [lines 61–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L61-L69)

```rust
fn single(
    &self,
    pos: usize,
    ok: impl Fn(char) -> bool,
    caps: &mut Captures,
    next: Next,
) -> bool
```

*undocumented.*

**Calls** (2): [`Captures`](clojure-interp-src-pattern-matcher_rs), [`Next`](clojure-interp-src-pattern-matcher_rs)  

### `Matcher::at_end`

**method** · `pub(in ::pattern::matcher)` · in `impl Matcher` · [lines 72–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L72-L80)

```rust
fn at_end(&self, pos: usize) -> bool
```

`$` without MULTILINE: the end, or before one final line terminator.

**Calls** (1): [`is_line_terminator`](clojure-interp-src-pattern-matcher_rs)  

### `Matcher::at_boundary`

**method** · `pub(in ::pattern::matcher)` · in `impl Matcher` · [lines 82–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L82-L90)

```rust
fn at_boundary(&self, pos: usize) -> bool
```

*undocumented.*

**Used by** (1): `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L40))  

### `Matcher::group`

**method** · `pub(in ::pattern::matcher)` · in `impl Matcher` · [lines 92–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L92-L111)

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

*undocumented.*

**Calls** (4): [`Captures`](clojure-interp-src-pattern-matcher_rs), [`Next`](clojure-interp-src-pattern-matcher_rs), [`node`](clojure-interp-src-pattern-matcher_rs), [`Node`](clojure-interp-src-pattern-parse_rs)  

### `Matcher::sequence`

**method** · `pub(in ::pattern::matcher)` · in `impl Matcher` · [lines 113–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L113-L120)

```rust
fn sequence(&self, items: &[Node], pos: usize, caps: &mut Captures, next: Next) -> bool
```

*undocumented.*

**Calls** (4): [`Captures`](clojure-interp-src-pattern-matcher_rs), [`Next`](clojure-interp-src-pattern-matcher_rs), [`node`](clojure-interp-src-pattern-matcher_rs), [`Node`](clojure-interp-src-pattern-parse_rs)  

### `Matcher::repeat`

**method** · `pub(in ::pattern::matcher)` · in `impl Matcher` · [lines 123–150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L123-L150)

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

**enum** · `pub(in ::pattern::matcher)` · [lines 155–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L155-L158)

```rust
enum Step
```

The two choices of a repetition, in the order its greediness tries them.

**Used by** (1): `repeat` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L142))  

| Member | Description |
| --- | --- |
| `Iterate` | — |
| `Stop` | — |

### `Repeat`

**struct** · `pub(in ::pattern::matcher)` · [lines 161–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L161-L166)

```rust
struct Repeat<'n>
```

One quantified node and its bounds.

**Used by** (4): `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L44)), `repeat` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L125)), `Node` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L52)), `finish_repeat` in [parse.rs](clojure-interp-src-pattern-parse_rs) ([L268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L268))  
**Calls** (1): [`Node`](clojure-interp-src-pattern-parse_rs)  
**Exercised by tests** (1): `quantifiers_record_bounds_and_laziness` in [mod.rs](clojure-interp-tests-unit-pattern-mod_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L23))  

| Member | Description |
| --- | --- |
| `node` | — |
| `min` | — |
| `max` | — |
| `greedy` | — |

### `class_contains`

**fn** · `pub(in ::pattern::matcher)` · [lines 168–173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L168-L173)

```rust
fn class_contains(items: &[ClassItem], c: char) -> bool
```

*undocumented.*

**Used by** (1): `node` in [matcher.rs](clojure-interp-src-pattern-matcher_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/matcher.rs#L36))  
**Calls** (3): [`ClassItem`](clojure-interp-src-pattern-parse_rs), [`Perl`](clojure-interp-src-pattern-parse_rs), [`iter`](clojure-value-src-lib_rs)
