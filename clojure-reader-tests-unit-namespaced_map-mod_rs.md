# `src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/namespaced_map](clojure-reader-tests-unit-namespaced_map) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs) · **Language:** Rust · **Lines:** 129 · **Functions:** 2 (2 documented)

## Overview

Unit tests for namespaced_map.rs.

## At a glance

- **Defines:** 2 fn, 8 test
- **Depends on:** [context.rs](clojure-reader-src-context_rs) (6), [lib.rs](clojure-reader-src-lib_rs) (4), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L7) | fn | `printed` | Reads `source` in the namespace `app`, where `s` aliases `clojure.string`, and prints its forms as `clojure-native read` does. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L19) | fn | `first_error` | Reads `source` in the same context and returns the first diagnostic's code and byte range. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L30) | test | `explicit_namespace_qualifies_simple_keyword_and_symbol_keys` | *test; its name states the checked behavior* |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L45) | test | `qualified_underscore_and_other_keys_follow_the_jvm` | *test; its name states the checked behavior* |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L63) | test | `auto_resolved_maps_use_the_current_namespace_or_an_alias` | *test; its name states the checked behavior* |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L76) | test | `missing_or_invalid_namespaces_are_e0039` | *test; its name states the checked behavior* |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L93) | test | `a_namespace_without_a_following_map_is_e0040` | *test; its name states the checked behavior* |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L106) | test | `map_contents_keep_the_map_diagnostics` | *test; its name states the checked behavior* |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L115) | test | `auto_resolution_needs_a_known_alias_and_a_reader_context` | *test; its name states the checked behavior* |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L126) | test | `the_map_spans_the_whole_literal` | *test; its name states the checked behavior* |

## Items

### `printed`

**fn** · `private` · [lines 7–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L7-L15)

```rust
fn printed(source: &str) -> String
```

Reads `source` in the namespace `app`, where `s` aliases `clojure.string`,
and prints its forms as `clojure-native read` does.

**Calls** (5): [`ReaderContext`](clojure-reader-src-context_rs), [`Resolver`](clojure-reader-src-context_rs), [`with_alias`](clojure-reader-src-context_rs), [`read_all_with_context`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `first_error`

**fn** · `private` · [lines 19–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L19-L27)

```rust
fn first_error(source: &str) -> (&'static str, u32, u32)
```

Reads `source` in the same context and returns the first diagnostic's code
and byte range.

**Calls** (4): [`ReaderContext`](clojure-reader-src-context_rs), [`Resolver`](clojure-reader-src-context_rs), [`with_alias`](clojure-reader-src-context_rs), [`read_all_with_context`](clojure-reader-src-lib_rs)  

### `explicit_namespace_qualifies_simple_keyword_and_symbol_keys`

**test** · `private` · [lines 30–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L30-L42)

```rust
fn explicit_namespace_qualifies_simple_keyword_and_symbol_keys()
```

*test; its name states the checked behavior.*

### `qualified_underscore_and_other_keys_follow_the_jvm`

**test** · `private` · [lines 45–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L45-L60)

```rust
fn qualified_underscore_and_other_keys_follow_the_jvm()
```

*test; its name states the checked behavior.*

### `auto_resolved_maps_use_the_current_namespace_or_an_alias`

**test** · `private` · [lines 63–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L63-L73)

```rust
fn auto_resolved_maps_use_the_current_namespace_or_an_alias()
```

*test; its name states the checked behavior.*

### `missing_or_invalid_namespaces_are_e0039`

**test** · `private` · [lines 76–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L76-L90)

```rust
fn missing_or_invalid_namespaces_are_e0039()
```

*test; its name states the checked behavior.*

### `a_namespace_without_a_following_map_is_e0040`

**test** · `private` · [lines 93–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L93-L103)

```rust
fn a_namespace_without_a_following_map_is_e0040()
```

*test; its name states the checked behavior.*

### `map_contents_keep_the_map_diagnostics`

**test** · `private` · [lines 106–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L106-L112)

```rust
fn map_contents_keep_the_map_diagnostics()
```

*test; its name states the checked behavior.*

### `auto_resolution_needs_a_known_alias_and_a_reader_context`

**test** · `private` · [lines 115–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L115-L123)

```rust
fn auto_resolution_needs_a_known_alias_and_a_reader_context()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `the_map_spans_the_whole_literal`

**test** · `private` · [lines 126–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L126-L129)

```rust
fn the_map_spans_the_whole_literal()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)
