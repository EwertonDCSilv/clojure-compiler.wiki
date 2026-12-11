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

### `ClassItem`

**enum** · `pub(in ::pattern)` · [lines 32–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L32-L35)

```rust
pub(super) enum ClassItem
```

One member of a bracketed class.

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

### `Parser::parse`

**method** · `pub(in ::pattern)` · in `impl Parser` · [lines 89–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L89-L96)

```rust
pub(super) fn parse(&mut self) -> Parsed<Node>
```

Parses the whole pattern.

#### Errors

Returns a Portuguese message for an unsupported or malformed construct.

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

### `Parser::eat`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 108–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L108-L112)

```rust
fn eat(&mut self, c: char) -> bool
```

*undocumented.*

### `Parser::alternation`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 114–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L114-L124)

```rust
fn alternation(&mut self) -> Parsed<Node>
```

*undocumented.*

### `Parser::sequence`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 126–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L126-L136)

```rust
fn sequence(&mut self) -> Parsed<Node>
```

*undocumented.*

### `Parser::atom`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 138–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L138-L149)

```rust
fn atom(&mut self) -> Parsed<Node>
```

*undocumented.*

### `Parser::group`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 151–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L151-L166)

```rust
fn group(&mut self) -> Parsed<Node>
```

*undocumented.*

### `Parser::escape`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 168–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L168-L181)

```rust
fn escape(&mut self) -> Parsed<Node>
```

*undocumented.*

### `Parser::class`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 183–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L183-L194)

```rust
fn class(&mut self) -> Parsed<Node>
```

*undocumented.*

### `Parser::class_item`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 196–211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L196-L211)

```rust
fn class_item(&mut self, first: char) -> Parsed<ClassItem>
```

*undocumented.*

### `Parser::class_char`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 213–220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L213-L220)

```rust
fn class_char(&mut self, c: char) -> Parsed<Escaped>
```

*undocumented.*

### `Parser::quantified`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 222–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L222-L232)

```rust
fn quantified(&mut self, atom: Node) -> Parsed<Node>
```

*undocumented.*

### `Parser::counted`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 234–250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L234-L250)

```rust
fn counted(&mut self, atom: Node) -> Parsed<Node>
```

*undocumented.*

### `Parser::number`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 252–261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L252-L261)

```rust
fn number(&mut self) -> Parsed<u32>
```

*undocumented.*

### `Parser::finish_repeat`

**method** · `pub(in ::pattern::parse)` · in `impl Parser` · [lines 263–274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L263-L274)

```rust
fn finish_repeat(&mut self, atom: Node, min: u32, max: Option<u32>) -> Parsed<Node>
```

*undocumented.*

### `Escaped`

**enum** · `pub(in ::pattern::parse)` · [lines 278–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L278-L281)

```rust
enum Escaped
```

The meaning of one escaped character.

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

### `hex_char`

**fn** · `pub(in ::pattern::parse)` · [lines 305–315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern/parse.rs#L305-L315)

```rust
fn hex_char(parser: &mut Parser, digits: usize) -> Parsed<char>
```

*undocumented.*
