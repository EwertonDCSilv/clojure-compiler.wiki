# `src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-diagnostics/tests/unit/lib](clojure-diagnostics-tests-unit-lib) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs) · **Language:** Rust · **Lines:** 59 · **Functions:** 0 (0 documented)

## Overview

Unit tests for lib.rs.

## At a glance

- **Defines:** 4 test
- **Depends on:** [lib.rs](clojure-diagnostics-src-lib_rs) (18), [lib.rs](clojure-span-src-lib_rs) (8)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L6) | test | `render_has_location_and_cursor` | *test; its name states the checked behavior* |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L20) | test | `warning_with_notes_is_not_an_error` | *test; its name states the checked behavior* |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L38) | test | `diagnostics_from_error_and_multiple_rendering` | *test; its name states the checked behavior* |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L51) | test | `zero_width_span_still_renders_one_cursor` | *test; its name states the checked behavior* |

## Items

### `render_has_location_and_cursor`

**test** · `private` · [lines 6–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L6-L17)

```rust
fn render_has_location_and_cursor()
```

*test; its name states the checked behavior.*

**Calls** (6): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `warning_with_notes_is_not_an_error`

**test** · `private` · [lines 20–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L20-L35)

```rust
fn warning_with_notes_is_not_an_error()
```

*test; its name states the checked behavior.*

**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`has_errors`](clojure-diagnostics-src-lib_rs), [`warning`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`with_note`](clojure-diagnostics-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs)  

### `diagnostics_from_error_and_multiple_rendering`

**test** · `private` · [lines 38–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L38-L48)

```rust
fn diagnostics_from_error_and_multiple_rendering()
```

*test; its name states the checked behavior.*

**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`has_errors`](clojure-diagnostics-src-lib_rs), [`warning`](clojure-diagnostics-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs)  

### `zero_width_span_still_renders_one_cursor`

**test** · `private` · [lines 51–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L51-L59)

```rust
fn zero_width_span_still_renders_one_cursor()
```

*test; its name states the checked behavior.*

**Calls** (6): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs)
