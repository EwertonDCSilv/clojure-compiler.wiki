# `src/compiler/clojure-analyzer/tests/unit/loops/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/loops](clojure-analyzer-tests-unit-loops) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/loops/mod.rs) · **Language:** Rust · **Lines:** 58 · **Functions:** 1 (1 documented)

## Overview

Unit tests for loops.rs.

## At a glance

- **Defines:** 1 fn, 3 test
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (2), [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/loops/mod.rs#L6) | fn | `expanded` | The expansion of macro call `source` as text, or `None` when unexpanded. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/loops/mod.rs#L23) | test | `dotimes_counts_from_zero_below_a_long_limit` | *test; its name states the checked behavior* |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/loops/mod.rs#L34) | test | `while_repeats_its_body_while_the_test_holds` | *test; its name states the checked behavior* |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/loops/mod.rs#L46) | test | `malformed_calls_and_other_names_stay_unexpanded` | *test; its name states the checked behavior* |

## Items

### `expanded`

**fn** · `private` · [lines 6–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/loops/mod.rs#L6-L20)

```rust
fn expanded(source: &str) -> Option<String>
```

The expansion of macro call `source` as text, or `None` when unexpanded.

**Calls** (4): [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `dotimes_counts_from_zero_below_a_long_limit`

**test** · `private` · [lines 23–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/loops/mod.rs#L23-L31)

```rust
fn dotimes_counts_from_zero_below_a_long_limit()
```

*test; its name states the checked behavior.*

### `while_repeats_its_body_while_the_test_holds`

**test** · `private` · [lines 34–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/loops/mod.rs#L34-L43)

```rust
fn while_repeats_its_body_while_the_test_holds()
```

*test; its name states the checked behavior.*

### `malformed_calls_and_other_names_stay_unexpanded`

**test** · `private` · [lines 46–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/loops/mod.rs#L46-L58)

```rust
fn malformed_calls_and_other_names_stay_unexpanded()
```

*test; its name states the checked behavior.*
