# `src/compiler/clojure-reader/tests/unit/symbolic_value/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/symbolic_value](clojure-reader-tests-unit-symbolic_value) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/symbolic_value/mod.rs) · **Language:** Rust · **Lines:** 17 · **Functions:** 0 (0 documented)

## Overview

Unit tests for symbolic_value.rs.

## At a glance

- **Defines:** 2 test
- **Depends on:** [symbolic_value.rs](clojure-reader-src-symbolic_value_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/symbolic_value/mod.rs#L6) | test | `maps_the_three_documented_names` | *test; its name states the checked behavior* |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/symbolic_value/mod.rs#L13) | test | `rejects_other_spellings` | *test; its name states the checked behavior* |

## Items

### `maps_the_three_documented_names`

**test** · `private` · [lines 6–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/symbolic_value/mod.rs#L6-L10)

```rust
fn maps_the_three_documented_names()
```

*test; its name states the checked behavior.*

**Calls** (1): [`symbolic_value`](clojure-reader-src-symbolic_value_rs)  

### `rejects_other_spellings`

**test** · `private` · [lines 13–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/symbolic_value/mod.rs#L13-L17)

```rust
fn rejects_other_spellings()
```

*test; its name states the checked behavior.*

**Calls** (1): [`symbolic_value`](clojure-reader-src-symbolic_value_rs)
