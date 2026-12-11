# `src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/reflection](clojure-analyzer-tests-unit-reflection) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs) · **Language:** Rust · **Lines:** 37 · **Functions:** 1 (0 documented)

## Overview

Unit tests for reflection.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L5) | fn | `forms` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L10) | test | `programs_without_reflection_get_no_table` | *test; its name states the checked behavior* |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L15) | test | `the_table_lists_every_namespace_and_top_level_definition` | *test; its name states the checked behavior* |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L30) | test | `substitute_replaces_only_the_placeholder` | *test; its name states the checked behavior* |

## Items

### `forms`

**fn** · `private` · [lines 5–7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L5-L7)

```rust
fn forms(source: &str) -> Vec<SForm>
```

*undocumented.*

### `programs_without_reflection_get_no_table`

**test** · `private` · [lines 10–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L10-L12)

```rust
fn programs_without_reflection_get_no_table()
```

*test; its name states the checked behavior.*

### `the_table_lists_every_namespace_and_top_level_definition`

**test** · `private` · [lines 15–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L15-L27)

```rust
fn the_table_lists_every_namespace_and_top_level_definition()
```

*test; its name states the checked behavior.*

### `substitute_replaces_only_the_placeholder`

**test** · `private` · [lines 30–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L30-L37)

```rust
fn substitute_replaces_only_the_placeholder()
```

*test; its name states the checked behavior.*
