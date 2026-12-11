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

## At a glance

- **Defines:** 5 const, 2 enum, 5 fn, 4 method, 4 struct, 1 type
- **Used by:** [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) (45), [analysis.rs](clojure-analyzer-src-analysis_rs) (1)
- **Depends on:** [lib.rs](clojure-diagnostics-src-lib_rs) (5), [lib.rs](clojure-span-src-lib_rs) (4), [lib.rs](clojure-syntax-src-lib_rs) (3)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) (7)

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

**Used by** (1): `check` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L154))  
**Exercised by tests** (1): `a_source_above_the_limit_is_invalid` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L83))  

### `MAX_INSTS`

**const** · `pub(in ::regex_dialect)` · [lines 24–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L24)

```rust
const MAX_INSTS: u64
```

Instructions per program (ADR-0022 §8; C `RX_MAX_INSTS`).

**Used by** (1): `check` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L166))  

### `MAX_REPEAT`

**const** · `pub(in ::regex_dialect)` · [lines 26–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L26)

```rust
const MAX_REPEAT: u64
```

Bound of a counted repetition (ADR-0022 §8; C `RX_MAX_REPEAT`).

**Used by** (2): `(top level)` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L9)), `bound` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L373))  

### `MAX_NULLABLE_DEPTH`

**const** · `pub(in ::regex_dialect)` · [lines 29–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L29)

```rust
const MAX_NULLABLE_DEPTH: u32
```

Nesting of loops over sub-patterns that match "" (ADR-0022 §8; C
`RX_MAX_NULLABLE_DEPTH`).

**Used by** (1): `check` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L171))  

### `RegexErrorKind`

**enum** · `pub(crate)` · [lines 33–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L33-L38)

```rust
pub(crate) enum RegexErrorKind
```

Why a pattern is rejected.

**Used by** (7): `RegexError` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L45)), `Failure` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L133)), `diagnostic` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L182)), `invalid_message` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L214)), `failure_error` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L222)), `(top level)` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L9)), `fail` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L53))  
**Exercised by tests** (2): `expected` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L60)), `a_source_above_the_limit_is_invalid` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L84))  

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

**Used by** (4): `check` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L153)), `diagnostic` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L180)), `invalid_message` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L212)), `failure_error` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L220))  
**Calls** (1): [`RegexErrorKind`](clojure-analyzer-src-regex_dialect_rs)  
**Exercised by tests** (1): `expected` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L56))  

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

**Used by** (3): `(top level)` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L9)), `skip_comments` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L78)), `flags` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L295))  

### `Shape`

**struct** · `pub(in ::regex_dialect)` · [lines 57–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L57-L61)

```rust
struct Shape
```

What the runtime would generate for a parsed sub-pattern: its instruction
count, whether it can match the empty string (`rxg_nullable`), and its
deepest nesting of MARK/CHECK loops (`RxGen::max_depth`).

**Used by** (16): `(top level)` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L63)), `cat` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L81)), `alt` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L90)), `group` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L99)), `repeat` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L108)), `Atom` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L127)), `(top level)` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L9)), `class` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L243)), `escape_atom` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L282)), `group` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L321)), `atom` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L352)), `repeat` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L436)) and 4 more  
**Exercised by tests** (1): `shapes_mirror_the_runtime_generator` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L94))  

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

**Calls** (1): [`Shape`](clojure-analyzer-src-regex_dialect_rs)  

### `Shape::alt`

**method** · `pub(in ::regex_dialect)` · in `impl Shape` · [lines 90–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L90-L96)

```rust
fn alt(self, other: Shape) -> Shape
```

Alternation (`rxg_alt`: SPLIT, left, JMP, right).

**Calls** (1): [`Shape`](clojure-analyzer-src-regex_dialect_rs)  

### `Shape::group`

**method** · `pub(in ::regex_dialect)` · in `impl Shape` · [lines 99–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L99-L104)

```rust
fn group(self) -> Shape
```

A capturing group (`RXN_GROUP`: two SAVE instructions).

**Calls** (1): [`Shape`](clojure-analyzer-src-regex_dialect_rs)  

### `Shape::repeat`

**method** · `pub(in ::regex_dialect)` · in `impl Shape` · [lines 108–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L108-L121)

```rust
fn repeat(self, min: u64, max: Option<u64>) -> Shape
```

`x{min,max}` (`rxg_repeat`); `max` None is unbounded, and a loop over a
nullable body nests one MARK/CHECK level deeper.

**Calls** (1): [`Shape`](clojure-analyzer-src-regex_dialect_rs)  

### `Atom`

**enum** · `pub(in ::regex_dialect)` · [lines 126–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L126-L129)

```rust
enum Atom
```

A parsed atom. A `\Q…\E` quote keeps its character count because a
following quantifier applies to its last character only, as in Java.

**Used by** (5): `(top level)` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L9)), `quote` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L265)), `escape_atom` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L279)), `atom` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L341)), `repeat` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L440))  
**Calls** (1): [`Shape`](clojure-analyzer-src-regex_dialect_rs)  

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

**Used by** (4): `Parse` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L138)), `failure_error` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L220)), `(top level)` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L9)), `fail` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L54))  
**Calls** (1): [`RegexErrorKind`](clojure-analyzer-src-regex_dialect_rs)  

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

**Used by** (20): `(top level)` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L9)), `fail` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L53)), `numeric_escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L161)), `letter_escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L176)), `escape` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L193)), `class_endpoint` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L211)), `class_item` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L223)), `class` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L243)), `escape_atom` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L279)), `flags` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L288)), `group_prefix` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L306)), `group` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L321)) and 8 more  
**Calls** (1): [`Failure`](clojure-analyzer-src-regex_dialect_rs)  

### `Recognizer`

**struct** · `pub(in ::regex_dialect)` · [lines 141–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L141-L145)

```rust
struct Recognizer<'a>
```

The recursive-descent state, mirroring `RxParser`.

**Used by** (2): `check` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L159)), `(top level)` in [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect/grammar.rs#L9))  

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

**Calls** (8): [`MAX_INSTS`](clojure-analyzer-src-regex_dialect_rs), [`MAX_NULLABLE_DEPTH`](clojure-analyzer-src-regex_dialect_rs), [`MAX_SOURCE`](clojure-analyzer-src-regex_dialect_rs), [`Recognizer`](clojure-analyzer-src-regex_dialect_rs), [`RegexError`](clojure-analyzer-src-regex_dialect_rs), [`failure_error`](clojure-analyzer-src-regex_dialect_rs), [`invalid_message`](clojure-analyzer-src-regex_dialect_rs), [`len`](clojure-span-src-lib_rs)  

### `diagnostic`

**fn** · `pub(crate)` · [lines 180–188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L180-L188)

```rust
pub(crate) fn diagnostic(error: &RegexError, span: Span) -> Diagnostic
```

The diagnostic of a rejected literal at `span`: E0150 or E0151.

**Calls** (7): [`RegexError`](clojure-analyzer-src-regex_dialect_rs), [`RegexErrorKind`](clojure-analyzer-src-regex_dialect_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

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

**Used by** (1): `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L174))  
**Calls** (6): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (2): `a_valid_literal_lowers_to_a_call_keyed_by_its_site` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L118)), `a_rejected_literal_reports_at_its_span` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L129))  

### `invalid_message`

**fn** · `pub(in ::regex_dialect)` · [lines 212–217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L212-L217)

```rust
fn invalid_message(message: &str) -> RegexError
```

*undocumented.*

**Used by** (1): `check` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L155))  
**Calls** (2): [`RegexError`](clojure-analyzer-src-regex_dialect_rs), [`RegexErrorKind`](clojure-analyzer-src-regex_dialect_rs)  

### `failure_error`

**fn** · `pub(in ::regex_dialect)` · [lines 220–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L220-L230)

```rust
fn failure_error(source: &str, failure: &Failure) -> RegexError
```

Formats a parse failure as `rx_error_value` does, with the UTF-16 index.

**Used by** (1): `check` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L164))  
**Calls** (3): [`Failure`](clojure-analyzer-src-regex_dialect_rs), [`RegexError`](clojure-analyzer-src-regex_dialect_rs), [`RegexErrorKind`](clojure-analyzer-src-regex_dialect_rs)
