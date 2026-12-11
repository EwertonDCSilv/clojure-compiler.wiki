# `src/compiler/clojure-interp/tests/unit/gensym/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/tests/unit/gensym](clojure-interp-tests-unit-gensym) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/gensym/mod.rs) · **Language:** Rust · **Lines:** 23 · **Functions:** 0 (0 documented)

## Overview

Unit tests for generated-name numbering.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/gensym/mod.rs#L7) | test | `clones_share_one_increasing_sequence` | *test; its name states the checked behavior* |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/gensym/mod.rs#L16) | test | `gensym_names_follow_the_jvm_shapes` | *test; its name states the checked behavior* |

## Items

### `clones_share_one_increasing_sequence`

**test** · `private` · [lines 7–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/gensym/mod.rs#L7-L13)

```rust
fn clones_share_one_increasing_sequence()
```

*test; its name states the checked behavior.*

### `gensym_names_follow_the_jvm_shapes`

**test** · `private` · [lines 16–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/gensym/mod.rs#L16-L23)

```rust
fn gensym_names_follow_the_jvm_shapes()
```

*test; its name states the checked behavior.*
