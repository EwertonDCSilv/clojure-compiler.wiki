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

### `is_separator`

**fn** · `pub(crate)` · [lines 38–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L38-L40)

```rust
pub(crate) fn is_separator(c: char) -> bool
```

Reports whether `c` separates forms in source: whitespace or a comma.

### `ends_line_comment`

**fn** · `pub(in ::trivia)` · [lines 43–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L43-L45)

```rust
fn ends_line_comment(c: char) -> bool
```

Reports whether `c` ends a line comment.

### `crate::Reader::skip_separators`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 49–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L49-L53)

```rust
pub(crate) fn skip_separators(&mut self)
```

Consumes whitespace and commas, but not comments.

### `crate::Reader::skip_line_comment`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 58–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/trivia.rs#L58-L65)

```rust
pub(crate) fn skip_line_comment(&mut self)
```

Consumes a line comment through its CR or LF terminator, or to EOF.

The caller has positioned the reader at the comment's opening `;` or `#!`.
