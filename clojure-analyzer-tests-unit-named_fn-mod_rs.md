# `src/compiler/clojure-analyzer/tests/unit/named_fn/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/named_fn](clojure-analyzer-tests-unit-named_fn) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/named_fn/mod.rs) · **Language:** Rust · **Lines:** 37 · **Functions:** 1 (0 documented)

## Overview

Unit tests for named_fn.rs.

## At a glance

- **Defines:** 1 fn, 2 test
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/named_fn/mod.rs#L5) | fn | `expanded` | *undocumented* |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/named_fn/mod.rs#L21) | test | `a_self_referring_named_fn_goes_through_a_cell` | *test; its name states the checked behavior* |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/named_fn/mod.rs#L33) | test | `unused_names_and_unnamed_fns_are_left_alone` | *test; its name states the checked behavior* |

## Items

### `expanded`

**fn** · `private` · [lines 5–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/named_fn/mod.rs#L5-L18)

```rust
fn expanded(source: &str) -> Option<String>
```

*undocumented.*

**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `a_self_referring_named_fn_goes_through_a_cell`

**test** · `private` · [lines 21–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/named_fn/mod.rs#L21-L30)

```rust
fn a_self_referring_named_fn_goes_through_a_cell()
```

*test; its name states the checked behavior.*

### `unused_names_and_unnamed_fns_are_left_alone`

**test** · `private` · [lines 33–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/named_fn/mod.rs#L33-L37)

```rust
fn unused_names_and_unnamed_fns_are_left_alone()
```

*test; its name states the checked behavior.*
