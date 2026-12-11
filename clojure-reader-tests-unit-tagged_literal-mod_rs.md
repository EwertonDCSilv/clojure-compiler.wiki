# `src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/tagged_literal](clojure-reader-tests-unit-tagged_literal) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs) · **Language:** Rust · **Lines:** 103 · **Functions:** 1 (1 documented)

## Overview

Unit tests for tagged_literal.rs.

## At a glance

- **Defines:** 1 fn, 8 test
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (4), [tagged_literal.rs](clojure-reader-src-tagged_literal_rs) (2), [lib.rs](clojure-syntax-src-lib_rs) (2), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L7) | fn | `first_error` | Reads `source` and returns the first diagnostic's code and byte range. |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L14) | test | `classifies_tags_by_their_name_component` | *test; its name states the checked behavior* |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L26) | test | `unknown_tag_is_reported_over_the_complete_tag` | *test; its name states the checked behavior* |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L45) | test | `trivia_between_dispatch_and_tag_is_allowed` | *test; its name states the checked behavior* |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L52) | test | `dotted_tag_is_a_record_constructor` | *test; its name states the checked behavior* |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L63) | test | `non_symbol_tag_is_rejected_before_its_value` | *test; its name states the checked behavior* |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L81) | test | `missing_value_reports_the_tag_at_end_of_file` | *test; its name states the checked behavior* |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L90) | test | `value_errors_come_before_the_tag_error` | *test; its name states the checked behavior* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L98) | test | `messages_name_the_tag_and_its_category` | *test; its name states the checked behavior* |

## Items

### `first_error`

**fn** · `private` · [lines 7–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L7-L11)

```rust
fn first_error(source: &str) -> (String, u32, u32)
```

Reads `source` and returns the first diagnostic's code and byte range.

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `classifies_tags_by_their_name_component`

**test** · `private` · [lines 14–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L14-L23)

```rust
fn classifies_tags_by_their_name_component()
```

*test; its name states the checked behavior.*

**Calls** (4): [`TagKind`](clojure-reader-src-tagged_literal_rs), [`tag_kind`](clojure-reader-src-tagged_literal_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `unknown_tag_is_reported_over_the_complete_tag`

**test** · `private` · [lines 26–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L26-L42)

```rust
fn unknown_tag_is_reported_over_the_complete_tag()
```

*test; its name states the checked behavior.*

### `trivia_between_dispatch_and_tag_is_allowed`

**test** · `private` · [lines 45–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L45-L49)

```rust
fn trivia_between_dispatch_and_tag_is_allowed()
```

*test; its name states the checked behavior.*

### `dotted_tag_is_a_record_constructor`

**test** · `private` · [lines 52–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L52-L60)

```rust
fn dotted_tag_is_a_record_constructor()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `non_symbol_tag_is_rejected_before_its_value`

**test** · `private` · [lines 63–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L63-L78)

```rust
fn non_symbol_tag_is_rejected_before_its_value()
```

*test; its name states the checked behavior.*

### `missing_value_reports_the_tag_at_end_of_file`

**test** · `private` · [lines 81–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L81-L87)

```rust
fn missing_value_reports_the_tag_at_end_of_file()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `value_errors_come_before_the_tag_error`

**test** · `private` · [lines 90–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L90-L95)

```rust
fn value_errors_come_before_the_tag_error()
```

*test; its name states the checked behavior.*

### `messages_name_the_tag_and_its_category`

**test** · `private` · [lines 98–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L98-L103)

```rust
fn messages_name_the_tag_and_its_category()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)
