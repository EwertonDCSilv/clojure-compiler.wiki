# `src/compiler/clojure-reader/tests/unit/trivia/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/trivia](clojure-reader-tests-unit-trivia) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs) · **Language:** Rust · **Lines:** 44 · **Functions:** 0 (0 documented)

## Overview

Unit tests for trivia.rs.

## At a glance

- **Defines:** 4 test
- **Depends on:** [trivia.rs](clojure-reader-src-trivia_rs) (6), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L12) | test | `whitespace_matches_the_java_domain_exactly` | *test; its name states the checked behavior* |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L22) | test | `non_breaking_spaces_nel_and_bom_are_not_whitespace` | *test; its name states the checked behavior* |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L32) | test | `the_comma_separates_but_is_not_whitespace` | *test; its name states the checked behavior* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L39) | test | `line_comments_end_after_cr_or_lf` | *test; its name states the checked behavior* |

## Items

### `whitespace_matches_the_java_domain_exactly`

**test** · `private` · [lines 12–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L12-L19)

```rust
fn whitespace_matches_the_java_domain_exactly()
```

*test; its name states the checked behavior.*

**Calls** (2): [`is_whitespace`](clojure-reader-src-trivia_rs), [`map`](clojure-span-src-lib_rs)  

### `non_breaking_spaces_nel_and_bom_are_not_whitespace`

**test** · `private` · [lines 22–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L22-L29)

```rust
fn non_breaking_spaces_nel_and_bom_are_not_whitespace()
```

*test; its name states the checked behavior.*

**Calls** (2): [`is_separator`](clojure-reader-src-trivia_rs), [`is_whitespace`](clojure-reader-src-trivia_rs)  

### `the_comma_separates_but_is_not_whitespace`

**test** · `private` · [lines 32–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L32-L36)

```rust
fn the_comma_separates_but_is_not_whitespace()
```

*test; its name states the checked behavior.*

**Calls** (2): [`is_separator`](clojure-reader-src-trivia_rs), [`is_whitespace`](clojure-reader-src-trivia_rs)  

### `line_comments_end_after_cr_or_lf`

**test** · `private` · [lines 39–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/trivia/mod.rs#L39-L44)

```rust
fn line_comments_end_after_cr_or_lf()
```

*test; its name states the checked behavior.*

**Calls** (1): [`ends_line_comment`](clojure-reader-src-trivia_rs)
