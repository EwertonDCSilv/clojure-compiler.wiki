# `src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/reflection](clojure-analyzer-tests-unit-reflection) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs) · **Language:** Rust · **Lines:** 37 · **Functions:** 1 (0 documented)

## Overview

Unit tests for reflection.rs.

## At a glance

- **Defines:** 1 fn, 3 test
- **Depends on:** [reflection.rs](clojure-analyzer-src-reflection_rs) (4), [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L5) | fn | `forms` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L10) | test | `programs_without_reflection_get_no_table` | *test; its name states the checked behavior* |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L15) | test | `the_table_lists_every_namespace_and_top_level_definition` | *test; its name states the checked behavior* |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L30) | test | `substitute_replaces_only_the_placeholder` | *test; its name states the checked behavior* |

## Items

### `forms`

**fn** · `private` · [lines 5–7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L5-L7)

```rust
fn forms(source: &str) -> Vec<SForm>
```

*undocumented.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (3): `programs_without_reflection_get_no_table` in [mod.rs](clojure-analyzer-tests-unit-reflection-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L11)), `the_table_lists_every_namespace_and_top_level_definition` in [mod.rs](clojure-analyzer-tests-unit-reflection-mod_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L16)), `substitute_replaces_only_the_placeholder` in [mod.rs](clojure-analyzer-tests-unit-reflection-mod_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L31))  

### `programs_without_reflection_get_no_table`

**test** · `private` · [lines 10–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L10-L12)

```rust
fn programs_without_reflection_get_no_table()
```

*test; its name states the checked behavior.*

**Calls** (2): [`table_forms`](clojure-analyzer-src-reflection_rs), [`forms`](clojure-analyzer-tests-unit-reflection-mod_rs)  

### `the_table_lists_every_namespace_and_top_level_definition`

**test** · `private` · [lines 15–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L15-L27)

```rust
fn the_table_lists_every_namespace_and_top_level_definition()
```

*test; its name states the checked behavior.*

**Calls** (4): [`table_forms`](clojure-analyzer-src-reflection_rs), [`table_source`](clojure-analyzer-src-reflection_rs), [`forms`](clojure-analyzer-tests-unit-reflection-mod_rs), [`len`](clojure-span-src-lib_rs)  

### `substitute_replaces_only_the_placeholder`

**test** · `private` · [lines 30–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L30-L37)

```rust
fn substitute_replaces_only_the_placeholder()
```

*test; its name states the checked behavior.*

**Calls** (2): [`substitute`](clojure-analyzer-src-reflection_rs), [`forms`](clojure-analyzer-tests-unit-reflection-mod_rs)
