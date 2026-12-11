# `src/compiler/clojure-reader/src/trivia.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [trivia.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs) · **Language:** Rust · **Lines:** 71 · **Functions:** 5 (5 documented)

## Overview

Source trivia: whitespace, commas, and line comments.

Trivia separates forms without producing any. The whitespace domain mirrors
`clojure.lang.LispReader/isWhitespace`, which is `java.lang.Character.isWhitespace`
plus the comma, so the same characters separate and terminate tokens on both
readers. A line comment (`;` or the `#!` shebang) ends at CR, LF, or EOF, as in
`LispReader$CommentReader`; a CRLF pair is the CR terminator followed by
whitespace.

The byte order mark U+FEFF is not trivia: Clojure 1.12.5 reads it as a symbol
constituent, and this reader does the same.

## At a glance

- **Defines:** 3 fn, 2 method
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (3), [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) (2), [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) (1), [string_literal.rs](clojure-reader-src-string_literal_rs) (1)
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (2)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-trivia-mod_rs) (6), [mod.rs](clojure-reader-tests-unit-span_contract-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L22) | fn | `is_whitespace` | Reports whether `c` separates forms the way `Character.isWhitespace` does on the JDK 21 Unicode tables. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L38) | fn | `is_separator` | Reports whether `c` separates forms in source: whitespace or a comma. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L43) | fn | `ends_line_comment` | Reports whether `c` ends a line comment. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L49) | method | `crate::Reader::skip_separators` | Consumes whitespace and commas, but not comments. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L58) | method | `crate::Reader::skip_line_comment` | Consumes a line comment through its CR or LF terminator, or to EOF. |

## Items

### `is_whitespace`

**fn** · `pub(crate)` · [lines 22–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L22-L35)

```rust
pub(crate) fn is_whitespace(c: char) -> bool
```

Reports whether `c` separates forms the way `Character.isWhitespace` does on
the JDK 21 Unicode tables.

The domain is U+0009..U+000D, the information separators U+001C..U+001F, and
every space, line, or paragraph separator except the non-breaking ones
(U+00A0, U+2007, U+202F). Unlike `char::is_whitespace`, NEL (U+0085) and the
non-breaking spaces are token constituents.

**Used by** (2): `is_terminator` in [lib.rs](clojure-reader-src-lib_rs) ([L596](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L596)), `is_separator` in [trivia.rs](clojure-reader-src-trivia_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L39))  
**Exercised by tests** (3): `whitespace_matches_the_java_domain_exactly` in [mod.rs](clojure-reader-tests-unit-trivia-mod_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L15)), `non_breaking_spaces_nel_and_bom_are_not_whitespace` in [mod.rs](clojure-reader-tests-unit-trivia-mod_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L26)), `the_comma_separates_but_is_not_whitespace` in [mod.rs](clojure-reader-tests-unit-trivia-mod_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L34))  

### `is_separator`

**fn** · `pub(crate)` · [lines 38–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L38-L40)

```rust
pub(crate) fn is_separator(c: char) -> bool
```

Reports whether `c` separates forms in source: whitespace or a comma.

**Used by** (2): `skip_trivia` in [lib.rs](clojure-reader-src-lib_rs) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L219)), `ends_escape_digits` in [string_literal.rs](clojure-reader-src-string_literal_rs) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/string_literal.rs#L235))  
**Calls** (1): [`is_whitespace`](clojure-reader-src-trivia_rs)  
**Exercised by tests** (3): `is_edge_trivia` in [mod.rs](clojure-reader-tests-unit-span_contract-mod_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L24)), `non_breaking_spaces_nel_and_bom_are_not_whitespace` in [mod.rs](clojure-reader-tests-unit-trivia-mod_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L27)), `the_comma_separates_but_is_not_whitespace` in [mod.rs](clojure-reader-tests-unit-trivia-mod_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L33))  

### `ends_line_comment`

**fn** · `pub(in ::trivia)` · [lines 43–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L43-L45)

```rust
fn ends_line_comment(c: char) -> bool
```

Reports whether `c` ends a line comment.

**Used by** (1): `skip_line_comment` in [trivia.rs](clojure-reader-src-trivia_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L61))  
**Exercised by tests** (1): `line_comments_end_after_cr_or_lf` in [mod.rs](clojure-reader-tests-unit-trivia-mod_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L40))  

### `crate::Reader::skip_separators`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 49–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L49-L53)

```rust
pub(crate) fn skip_separators(&mut self)
```

Consumes whitespace and commas, but not comments.

**Used by** (3): `read_namespaced_map` in [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L37)), `map_namespace` in [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L53)), `read_conditional` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/reader_conditional.rs#L60))  
**Calls** (1): [`bump`](clojure-reader-src-lib_rs)  

### `crate::Reader::skip_line_comment`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 58–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L58-L65)

```rust
pub(crate) fn skip_line_comment(&mut self)
```

Consumes a line comment through its CR or LF terminator, or to EOF.

The caller has positioned the reader at the comment's opening `;` or `#!`.

**Used by** (1): `skip_trivia` in [lib.rs](clojure-reader-src-lib_rs) ([L223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L223))  
**Calls** (2): [`bump`](clojure-reader-src-lib_rs), [`ends_line_comment`](clojure-reader-src-trivia_rs)
