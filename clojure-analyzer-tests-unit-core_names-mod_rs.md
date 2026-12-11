# `src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/core_names](clojure-analyzer-tests-unit-core_names) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs) · **Language:** Rust · **Lines:** 30 · **Functions:** 1 (0 documented)

## Overview

Unit tests for core_names.rs.

## At a glance

- **Defines:** 1 fn, 2 test
- **Depends on:** [core_names.rs](clojure-analyzer-src-core_names_rs) (5), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L5) | fn | `name` | *undocumented* |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L13) | test | `unqualified_and_core_qualified_names_spell_the_same_builtin` | *test; its name states the checked behavior* |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L24) | test | `other_namespaces_and_other_names_are_not_builtins` | *test; its name states the checked behavior* |

## Items

### `name`

**fn** · `private` · [lines 5–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L5-L10)

```rust
fn name(ns: Option<&str>, local: &str) -> Name
```

*undocumented.*

**Calls** (2): [`map`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `unqualified_and_core_qualified_names_spell_the_same_builtin`

**test** · `private` · [lines 13–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L13-L21)

```rust
fn unqualified_and_core_qualified_names_spell_the_same_builtin()
```

*test; its name states the checked behavior.*

**Calls** (2): [`builtin_name`](clojure-analyzer-src-core_names_rs), [`names_form`](clojure-analyzer-src-core_names_rs)  

### `other_namespaces_and_other_names_are_not_builtins`

**test** · `private` · [lines 24–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L24-L30)

```rust
fn other_namespaces_and_other_names_are_not_builtins()
```

*test; its name states the checked behavior.*

**Calls** (3): [`builtin_name`](clojure-analyzer-src-core_names_rs), [`is_core`](clojure-analyzer-src-core_names_rs), [`names_form`](clojure-analyzer-src-core_names_rs)
