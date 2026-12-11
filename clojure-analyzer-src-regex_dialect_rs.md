# `src/compiler/clojure-analyzer/src/regex_dialect.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [regex_dialect.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs) · **Language:** Rust · **Lines:** 237 · **Functions:** 9 (8 documented)

## Overview

Build-time recognizer for regex literals (ADR-0022 §1, §4 and §8).

The runtime owns the only regex compiler (`clojure-codegen/runtime/
99_regex_{syntax,parse,program}.c`). This module walks the same
grammar over a `#"…"` literal without building a program, so the analyzer
can reject a pattern at its span: **E0150** for a construct outside the
dialect and **E0151** for an invalid pattern or one above the ADR-0022
limits. It also counts the instructions the runtime would emit, so the
65,535-instruction limit is enforced at build time as well.

INVARIANT: this recognizer and the C parser accept, reject and classify the
same patterns, and their messages match. The shared table
`tests/regex/dialect_table.inc` runs through both (the unit tests of this
module and `clojure-codegen/tests/c/runtime_regex.c`); change both sides and
the table together.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L22) | const | `MAX_SOURCE` | Pattern source limit in bytes (ADR-0022 §8; C `RX_MAX_SOURCE`). |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L24) | const | `MAX_INSTS` | Instructions per program (ADR-0022 §8; C `RX_MAX_INSTS`). |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L26) | const | `MAX_REPEAT` | Bound of a counted repetition (ADR-0022 §8; C `RX_MAX_REPEAT`). |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L29) | const | `MAX_NULLABLE_DEPTH` | Nesting of loops over sub-patterns that match "" (ADR-0022 §8; C `RX_MAX_NULLABLE_DEPTH`). |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L33) | enum | `RegexErrorKind` | Why a pattern is rejected. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L43) | struct | `RegexError` | A rejected pattern: its class and the Portuguese message the runtime's PatternSyntaxException carries for the same pattern. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L51) | const | `COMMENTS` | Flags in effect while parsing, as in the C parser (`RXF_*`). |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L57) | struct | `Shape` | What the runtime would generate for a parsed sub-pattern: its instruction count, whether it can match the empty string (`rxg_nullable`), and its deepest nestin… |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L81) | method | `Shape::cat` | Concatenation (`RXN_CAT`). |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L90) | method | `Shape::alt` | Alternation (`rxg_alt`: SPLIT, left, JMP, right). |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L99) | method | `Shape::group` | A capturing group (`RXN_GROUP`: two SAVE instructions). |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L108) | method | `Shape::repeat` | `x{min,max}` (`rxg_repeat`); `max` None is unbounded, and a loop over a nullable body nests one MARK/CHECK level deeper. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L126) | enum | `Atom` | A parsed atom. |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L132) | struct | `Failure` | A failure at a byte offset of the pattern. |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L138) | type | `Parse` | *undocumented* |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L141) | struct | `Recognizer` | The recursive-descent state, mirroring `RxParser`. |
| [153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L153) | fn | `check` | Checks a regex literal's pattern against the ADR-0022 dialect and limits. |
| [180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L180) | fn | `diagnostic` | The diagnostic of a rejected literal at `span`: E0150 or E0151. |
| [198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L198) | fn | `literal_form` | Lowers the regex literal `#"source"` at `span` to `(clojure.core/__cljn-regex-literal "<source-id>:<offset>" "source")`, the compiled-core call that compiles i… |
| [212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L212) | fn | `invalid_message` | *undocumented* |
| [220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L220) | fn | `failure_error` | Formats a parse failure as `rx_error_value` does, with the UTF-16 index. |

## Items

### `MAX_SOURCE`

**const** · `pub(in ::regex_dialect)` · [lines 22–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L22)

```rust
const MAX_SOURCE: usize
```

Pattern source limit in bytes (ADR-0022 §8; C `RX_MAX_SOURCE`).

### `MAX_INSTS`

**const** · `pub(in ::regex_dialect)` · [lines 24–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L24)

```rust
const MAX_INSTS: u64
```

Instructions per program (ADR-0022 §8; C `RX_MAX_INSTS`).

### `MAX_REPEAT`

**const** · `pub(in ::regex_dialect)` · [lines 26–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L26)

```rust
const MAX_REPEAT: u64
```

Bound of a counted repetition (ADR-0022 §8; C `RX_MAX_REPEAT`).

### `MAX_NULLABLE_DEPTH`

**const** · `pub(in ::regex_dialect)` · [lines 29–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L29)

```rust
const MAX_NULLABLE_DEPTH: u32
```

Nesting of loops over sub-patterns that match "" (ADR-0022 §8; C
`RX_MAX_NULLABLE_DEPTH`).

### `RegexErrorKind`

**enum** · `pub(crate)` · [lines 33–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L33-L38)

```rust
pub(crate) enum RegexErrorKind
```

Why a pattern is rejected.

| Member | Description |
| --- | --- |
| `Dialect` | Valid `java.util.regex` syntax outside the ADR-0022 dialect (E0150). |
| `Invalid` | A pattern Java also rejects, or one above the limits (E0151). |

### `RegexError`

**struct** · `pub(crate)` · [lines 43–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L43-L48)

```rust
pub(crate) struct RegexError
```

A rejected pattern: its class and the Portuguese message the runtime's
PatternSyntaxException carries for the same pattern.

| Member | Description |
| --- | --- |
| `kind` | The error class. |
| `message` | The full message, including the UTF-16 index when there is one. |

### `COMMENTS`

**const** · `pub(in ::regex_dialect)` · [lines 51–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L51)

```rust
const COMMENTS: u8
```

Flags in effect while parsing, as in the C parser (`RXF_*`).

### `Shape`

**struct** · `pub(in ::regex_dialect)` · [lines 57–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L57-L61)

```rust
struct Shape
```

What the runtime would generate for a parsed sub-pattern: its instruction
count, whether it can match the empty string (`rxg_nullable`), and its
deepest nesting of MARK/CHECK loops (`RxGen::max_depth`).

| Member | Description |
| --- | --- |
| `insts` | — |
| `nullable` | — |
| `depth` | — |

### `Shape::cat`

**method** · `pub(in ::regex_dialect)` · in `impl Shape` · [lines 81–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L81-L87)

```rust
fn cat(self, next: Shape) -> Shape
```

Concatenation (`RXN_CAT`).

### `Shape::alt`

**method** · `pub(in ::regex_dialect)` · in `impl Shape` · [lines 90–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L90-L96)

```rust
fn alt(self, other: Shape) -> Shape
```

Alternation (`rxg_alt`: SPLIT, left, JMP, right).

### `Shape::group`

**method** · `pub(in ::regex_dialect)` · in `impl Shape` · [lines 99–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L99-L104)

```rust
fn group(self) -> Shape
```

A capturing group (`RXN_GROUP`: two SAVE instructions).

### `Shape::repeat`

**method** · `pub(in ::regex_dialect)` · in `impl Shape` · [lines 108–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L108-L121)

```rust
fn repeat(self, min: u64, max: Option<u64>) -> Shape
```

`x{min,max}` (`rxg_repeat`); `max` None is unbounded, and a loop over a
nullable body nests one MARK/CHECK level deeper.

### `Atom`

**enum** · `pub(in ::regex_dialect)` · [lines 126–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L126-L129)

```rust
enum Atom
```

A parsed atom. A `\Q…\E` quote keeps its character count because a
following quantifier applies to its last character only, as in Java.

| Member | Description |
| --- | --- |
| `Plain` | — |
| `Quote` | — |

### `Failure`

**struct** · `pub(in ::regex_dialect)` · [lines 132–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L132-L136)

```rust
struct Failure
```

A failure at a byte offset of the pattern.

| Member | Description |
| --- | --- |
| `kind` | — |
| `message` | — |
| `pos` | — |

### `Parse`

**type** · `pub(in ::regex_dialect)` · [lines 138–138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L138)

```rust
type Parse<T> = Result<T, Failure>;
```

*undocumented.*

### `Recognizer`

**struct** · `pub(in ::regex_dialect)` · [lines 141–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L141-L145)

```rust
struct Recognizer<'a>
```

The recursive-descent state, mirroring `RxParser`.

| Member | Description |
| --- | --- |
| `src` | — |
| `pos` | — |
| `flags` | — |

### `check`

**fn** · `pub(crate)` · [lines 153–177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L153-L177)

```rust
pub(crate) fn check(source: &str) -> Result<(), RegexError>
```

Checks a regex literal's pattern against the ADR-0022 dialect and limits.

#### Errors

Returns a `RegexError` classified as `RegexErrorKind::Dialect` or
`RegexErrorKind::Invalid` with the runtime's message for the pattern.

### `diagnostic`

**fn** · `pub(crate)` · [lines 180–188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L180-L188)

```rust
pub(crate) fn diagnostic(error: &RegexError, span: Span) -> Diagnostic
```

The diagnostic of a rejected literal at `span`: E0150 or E0151.

### `literal_form`

**fn** · `pub(crate)` · [lines 198–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L198-L210)

```rust
pub(crate) fn literal_form(source: &str, span: Span) -> Result<SForm, Diagnostic>
```

Lowers the regex literal `#"source"` at `span` to
`(clojure.core/__cljn-regex-literal "<source-id>:<offset>" "source")`, the
compiled-core call that compiles it on first evaluation and returns the same
Pattern afterwards (ADR-0022 §4); the key names the literal's site.

#### Errors

E0150 or E0151 at `span` when `check` rejects the pattern.

### `invalid_message`

**fn** · `pub(in ::regex_dialect)` · [lines 212–217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L212-L217)

```rust
fn invalid_message(message: &str) -> RegexError
```

*undocumented.*

### `failure_error`

**fn** · `pub(in ::regex_dialect)` · [lines 220–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L220-L230)

```rust
fn failure_error(source: &str, failure: &Failure) -> RegexError
```

Formats a parse failure as `rx_error_value` does, with the UTF-16 index.
