# `src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/syntax_quote](clojure-reader-tests-unit-syntax_quote) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs) · **Language:** Rust · **Lines:** 69 · **Functions:** 3 (3 documented)

## Overview

Unit tests for syntax_quote.rs.

The reader merges and validates metadata before expansion, so these tests
build `Form::Meta` wrappers directly to cover the nested wrappers that later
stages may construct.

## At a glance

- **Defines:** 3 fn, 3 test
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (15), [lib.rs](clojure-span-src-lib_rs) (5), [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L10) | fn | `at` | Returns `node` spanned over `start..end` of source zero. |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L15) | fn | `with_meta` | Wraps `form` in a metadata node whose descriptor is `meta`. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L27) | fn | `keyword` | Returns a simple keyword spanned over `start..end`. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L32) | test | `nested_wrappers_merge_outer_metadata_over_inner` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L43) | test | `invalid_descriptor_reports_its_own_span` | *test; its name states the checked behavior* |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L60) | test | `metadata_on_a_non_collection_base_reports_the_wrapper_span` | *test; its name states the checked behavior* |

## Items

### `at`

**fn** · `private` · [lines 10–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L10-L12)

```rust
fn at(node: Form, start: u32, end: u32) -> SForm
```

Returns `node` spanned over `start..end` of source zero.

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `with_meta`

**fn** · `private` · [lines 15–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L15-L24)

```rust
fn with_meta(meta: SForm, form: SForm, start: u32, end: u32) -> SForm
```

Wraps `form` in a metadata node whose descriptor is `meta`.

**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (3): `nested_wrappers_merge_outer_metadata_over_inner` in [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L34)), `invalid_descriptor_reports_its_own_span` in [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L44)), `metadata_on_a_non_collection_base_reports_the_wrapper_span` in [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L61))  

### `keyword`

**fn** · `private` · [lines 27–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L27-L29)

```rust
fn keyword(name: &str, start: u32, end: u32) -> SForm
```

Returns a simple keyword spanned over `start..end`.

**Calls** (4): [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `nested_wrappers_merge_outer_metadata_over_inner`

**test** · `private` · [lines 32–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L32-L40)

```rust
fn nested_wrappers_merge_outer_metadata_over_inner()
```

*test; its name states the checked behavior.*

**Calls** (6): [`explicit_metadata`](clojure-reader-src-syntax_quote_rs), [`with_meta`](clojure-reader-tests-unit-syntax_quote-mod_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `invalid_descriptor_reports_its_own_span`

**test** · `private` · [lines 43–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L43-L57)

```rust
fn invalid_descriptor_reports_its_own_span()
```

*test; its name states the checked behavior.*

**Calls** (6): [`explicit_metadata`](clojure-reader-src-syntax_quote_rs), [`with_meta`](clojure-reader-tests-unit-syntax_quote-mod_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `metadata_on_a_non_collection_base_reports_the_wrapper_span`

**test** · `private` · [lines 60–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L60-L69)

```rust
fn metadata_on_a_non_collection_base_reports_the_wrapper_span()
```

*test; its name states the checked behavior.*

**Calls** (4): [`explicit_metadata`](clojure-reader-src-syntax_quote_rs), [`with_meta`](clojure-reader-tests-unit-syntax_quote-mod_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)
