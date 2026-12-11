# `src/compiler/clojure-reader/tests/unit/discard/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/discard](clojure-reader-tests-unit-discard) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/discard/mod.rs) · **Language:** Rust · **Lines:** 40 · **Functions:** 0 (0 documented)

## Overview

Unit tests for discard.rs.

## At a glance

- **Defines:** 4 test
- **Depends on:** [discard.rs](clojure-reader-src-discard_rs) (5), [lib.rs](clojure-reader-src-lib_rs) (4), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L7) | test | `discarded_placeholders_are_recorded_inside_an_anonymous_function` | *test; its name states the checked behavior* |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L20) | test | `discarded_placeholders_are_ignored_outside_an_anonymous_function` | *test; its name states the checked behavior* |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L27) | test | `a_discard_without_a_form_reports_e0033_over_the_prefix` | *test; its name states the checked behavior* |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L36) | test | `a_malformed_discarded_form_keeps_its_own_error` | *test; its name states the checked behavior* |

## Items

### `discarded_placeholders_are_recorded_inside_an_anonymous_function`

**test** · `private` · [lines 7–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L7-L17)

```rust
fn discarded_placeholders_are_recorded_inside_an_anonymous_function()
```

*test; its name states the checked behavior.*

**Calls** (3): [`DiscardedArgs`](clojure-reader-src-discard_rs), [`skip_discarded_form`](clojure-reader-src-discard_rs), [`Reader`](clojure-reader-src-lib_rs)  

### `discarded_placeholders_are_ignored_outside_an_anonymous_function`

**test** · `private` · [lines 20–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L20-L24)

```rust
fn discarded_placeholders_are_ignored_outside_an_anonymous_function()
```

*test; its name states the checked behavior.*

**Calls** (2): [`skip_discarded_form`](clojure-reader-src-discard_rs), [`Reader`](clojure-reader-src-lib_rs)  

### `a_discard_without_a_form_reports_e0033_over_the_prefix`

**test** · `private` · [lines 27–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L27-L33)

```rust
fn a_discard_without_a_form_reports_e0033_over_the_prefix()
```

*test; its name states the checked behavior.*

**Calls** (3): [`skip_discarded_form`](clojure-reader-src-discard_rs), [`Reader`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `a_malformed_discarded_form_keeps_its_own_error`

**test** · `private` · [lines 36–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L36-L40)

```rust
fn a_malformed_discarded_form_keeps_its_own_error()
```

*test; its name states the checked behavior.*

**Calls** (2): [`skip_discarded_form`](clojure-reader-src-discard_rs), [`Reader`](clojure-reader-src-lib_rs)
