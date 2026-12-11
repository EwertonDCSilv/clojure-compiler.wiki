# `src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/comprehension](clojure-analyzer-tests-unit-comprehension) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs) · **Language:** Rust · **Lines:** 65 · **Functions:** 1 (0 documented)

## Overview

Unit tests for comprehension.rs.

## At a glance

- **Defines:** 1 fn, 4 test
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs#L5) | fn | `expanded` | *undocumented* |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs#L24) | test | `for_folds_each_level_and_reverses_the_list` | *test; its name states the checked behavior* |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs#L36) | test | `modifiers_apply_in_order_to_their_level` | *test; its name states the checked behavior* |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs#L44) | test | `doseq_runs_the_body_for_effect_and_returns_nil` | *test; its name states the checked behavior* |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs#L52) | test | `malformed_comprehensions_stay_unexpanded` | *test; its name states the checked behavior* |

## Items

### `expanded`

**fn** · `private` · [lines 5–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs#L5-L21)

```rust
fn expanded(source: &str) -> Option<String>
```

*undocumented.*

**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `for_folds_each_level_and_reverses_the_list`

**test** · `private` · [lines 24–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs#L24-L33)

```rust
fn for_folds_each_level_and_reverses_the_list()
```

*test; its name states the checked behavior.*

### `modifiers_apply_in_order_to_their_level`

**test** · `private` · [lines 36–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs#L36-L41)

```rust
fn modifiers_apply_in_order_to_their_level()
```

*test; its name states the checked behavior.*

### `doseq_runs_the_body_for_effect_and_returns_nil`

**test** · `private` · [lines 44–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs#L44-L49)

```rust
fn doseq_runs_the_body_for_effect_and_returns_nil()
```

*test; its name states the checked behavior.*

### `malformed_comprehensions_stay_unexpanded`

**test** · `private` · [lines 52–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs#L52-L65)

```rust
fn malformed_comprehensions_stay_unexpanded()
```

*test; its name states the checked behavior.*
