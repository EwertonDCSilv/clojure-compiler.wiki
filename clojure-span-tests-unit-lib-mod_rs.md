# `src/compiler/clojure-span/tests/unit/lib/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-span/tests/unit/lib](clojure-span-tests-unit-lib) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs) · **Language:** Rust · **Lines:** 106 · **Functions:** 0 (0 documented)

## Overview

Unit tests for lib.rs.

## At a glance

- **Defines:** 9 test
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (34)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L6) | test | `line_col_basic` | *test; its name states the checked behavior* |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L18) | test | `span_union` | *test; its name states the checked behavior* |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L25) | test | `snippet_extracts` | *test; its name states the checked behavior* |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L32) | test | `span_and_spanned_helpers_preserve_location` | *test; its name states the checked behavior* |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L47) | test | `source_map_exposes_name_text_and_unicode_columns` | *test; its name states the checked behavior* |
| [59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L59) | test | `source_map_handles_exact_line_boundaries_and_eof` | *test; its name states the checked behavior* |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L68) | test | `cr_lf_and_crlf_each_end_one_line` | *test; its name states the checked behavior* |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L86) | test | `line_col_of_matches_the_source_map_without_registering` | *test; its name states the checked behavior* |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L100) | test | `line_col_of_moves_offsets_inside_a_character_back_to_its_start` | *test; its name states the checked behavior* |

## Items

### `line_col_basic`

**test** · `private` · [lines 6–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L6-L15)

```rust
fn line_col_basic()
```

*test; its name states the checked behavior.*

**Calls** (4): [`LineCol`](clojure-span-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs), [`line_col`](clojure-span-src-lib_rs), [`line_text`](clojure-span-src-lib_rs)  

### `span_union`

**test** · `private` · [lines 18–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L18-L22)

```rust
fn span_union()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Span`](clojure-span-src-lib_rs)  

### `snippet_extracts`

**test** · `private` · [lines 25–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L25-L29)

```rust
fn snippet_extracts()
```

*test; its name states the checked behavior.*

**Calls** (3): [`SourceMap`](clojure-span-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`snippet`](clojure-span-src-lib_rs)  

### `span_and_spanned_helpers_preserve_location`

**test** · `private` · [lines 32–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L32-L44)

```rust
fn span_and_spanned_helpers_preserve_location()
```

*test; its name states the checked behavior.*

**Calls** (6): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`as_ref`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs)  

### `source_map_exposes_name_text_and_unicode_columns`

**test** · `private` · [lines 47–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L47-L56)

```rust
fn source_map_exposes_name_text_and_unicode_columns()
```

*test; its name states the checked behavior.*

**Calls** (5): [`LineCol`](clojure-span-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs), [`line_col`](clojure-span-src-lib_rs), [`line_text`](clojure-span-src-lib_rs), [`text`](clojure-span-src-lib_rs)  

### `source_map_handles_exact_line_boundaries_and_eof`

**test** · `private` · [lines 59–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L59-L65)

```rust
fn source_map_handles_exact_line_boundaries_and_eof()
```

*test; its name states the checked behavior.*

**Calls** (4): [`LineCol`](clojure-span-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs), [`line_col`](clojure-span-src-lib_rs), [`line_text`](clojure-span-src-lib_rs)  

### `cr_lf_and_crlf_each_end_one_line`

**test** · `private` · [lines 68–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L68-L83)

```rust
fn cr_lf_and_crlf_each_end_one_line()
```

*test; its name states the checked behavior.*

**Calls** (5): [`LineCol`](clojure-span-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs), [`line_col`](clojure-span-src-lib_rs), [`line_text`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `line_col_of_matches_the_source_map_without_registering`

**test** · `private` · [lines 86–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L86-L97)

```rust
fn line_col_of_matches_the_source_map_without_registering()
```

*test; its name states the checked behavior.*

**Calls** (4): [`SourceMap`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`line_col`](clojure-span-src-lib_rs), [`line_col_of`](clojure-span-src-lib_rs)  

### `line_col_of_moves_offsets_inside_a_character_back_to_its_start`

**test** · `private` · [lines 100–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L100-L106)

```rust
fn line_col_of_moves_offsets_inside_a_character_back_to_its_start()
```

*test; its name states the checked behavior.*

**Calls** (2): [`LineCol`](clojure-span-src-lib_rs), [`line_col_of`](clojure-span-src-lib_rs)
