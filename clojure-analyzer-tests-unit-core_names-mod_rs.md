# `src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/core_names](clojure-analyzer-tests-unit-core_names) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs) · **Language:** Rust · **Lines:** 30 · **Functions:** 1 (0 documented)

## Overview

Unit tests for core_names.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L5) | fn | `name` | *undocumented* |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L13) | test | `unqualified_and_core_qualified_names_spell_the_same_builtin` | *test; its name states the checked behavior* |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L24) | test | `other_namespaces_and_other_names_are_not_builtins` | *test; its name states the checked behavior* |

## Items

### `name`

**fn** · `private` · [lines 5–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L5-L10)

```rust
fn name(ns: Option<&str>, local: &str) -> Name
```

*undocumented.*

### `unqualified_and_core_qualified_names_spell_the_same_builtin`

**test** · `private` · [lines 13–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L13-L21)

```rust
fn unqualified_and_core_qualified_names_spell_the_same_builtin()
```

*test; its name states the checked behavior.*

### `other_namespaces_and_other_names_are_not_builtins`

**test** · `private` · [lines 24–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L24-L30)

```rust
fn other_namespaces_and_other_names_are_not_builtins()
```

*test; its name states the checked behavior.*
