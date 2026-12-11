# `src/compiler/clojure-reader/tests/unit/metadata/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/metadata](clojure-reader-tests-unit-metadata) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs) · **Language:** Rust · **Lines:** 146 · **Functions:** 2 (2 documented)

## Overview

Unit tests for metadata.rs.

## At a glance

- **Defines:** 2 fn, 7 test
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (6), [lib.rs](clojure-span-src-lib_rs) (4), [lib.rs](clojure-syntax-src-lib_rs) (2), [metadata.rs](clojure-reader-src-metadata_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L7) | fn | `printed` | Reads one form from `source` and prints it as `clojure-native read` does. |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L12) | fn | `first_error` | Reads `source` and returns the first diagnostic's code and byte range. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L19) | test | `shorthand_descriptors_normalize_to_maps` | *test; its name states the checked behavior* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L37) | test | `chained_metadata_merges_outer_over_inner` | *test; its name states the checked behavior* |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L60) | test | `metadata_applies_to_symbols_and_collections` | *test; its name states the checked behavior* |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L75) | test | `invalid_descriptor_is_rejected_before_the_target` | *test; its name states the checked behavior* |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L96) | test | `metadata_on_a_value_without_metadata_is_rejected` | *test; its name states the checked behavior* |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L120) | test | `missing_forms_keep_the_prefix_diagnostic` | *test; its name states the checked behavior* |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L126) | test | `entries_of_each_descriptor_kind` | *test; its name states the checked behavior* |

## Items

### `printed`

**fn** · `private` · [lines 7–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L7-L9)

```rust
fn printed(source: &str) -> String
```

Reads one form from `source` and prints it as `clojure-native read` does.

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `first_error`

**fn** · `private` · [lines 12–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L12-L16)

```rust
fn first_error(source: &str) -> (&'static str, u32, u32)
```

Reads `source` and returns the first diagnostic's code and byte range.

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `shorthand_descriptors_normalize_to_maps`

**test** · `private` · [lines 19–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L19-L34)

```rust
fn shorthand_descriptors_normalize_to_maps()
```

*test; its name states the checked behavior.*

### `chained_metadata_merges_outer_over_inner`

**test** · `private` · [lines 37–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L37-L57)

```rust
fn chained_metadata_merges_outer_over_inner()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `metadata_applies_to_symbols_and_collections`

**test** · `private` · [lines 60–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L60-L72)

```rust
fn metadata_applies_to_symbols_and_collections()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `invalid_descriptor_is_rejected_before_the_target`

**test** · `private` · [lines 75–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L75-L93)

```rust
fn invalid_descriptor_is_rejected_before_the_target()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `metadata_on_a_value_without_metadata_is_rejected`

**test** · `private` · [lines 96–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L96-L117)

```rust
fn metadata_on_a_value_without_metadata_is_rejected()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `missing_forms_keep_the_prefix_diagnostic`

**test** · `private` · [lines 120–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L120-L123)

```rust
fn missing_forms_keep_the_prefix_diagnostic()
```

*test; its name states the checked behavior.*

### `entries_of_each_descriptor_kind`

**test** · `private` · [lines 126–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L126-L146)

```rust
fn entries_of_each_descriptor_kind()
```

*test; its name states the checked behavior.*

**Calls** (6): [`metadata_entries`](clojure-reader-src-metadata_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)
