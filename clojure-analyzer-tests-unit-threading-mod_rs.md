# `src/compiler/clojure-analyzer/tests/unit/threading/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/threading](clojure-analyzer-tests-unit-threading) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs) · **Language:** Rust · **Lines:** 44 · **Functions:** 1 (1 documented)

## Overview

Unit tests for threading.rs.

## At a glance

- **Defines:** 1 fn, 3 test
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (3), [threading.rs](clojure-analyzer-src-threading_rs) (2), [lib.rs](clojure-reader-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L6) | fn | `threaded` | Threads `(name source...)` once, rendering the result. |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L12) | test | `thread_first_and_last_insert_without_generated_locals` | *test; its name states the checked behavior* |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L27) | test | `some_and_cond_threading_use_stage_specific_locals` | *test; its name states the checked behavior* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L39) | test | `other_names_and_malformed_calls_are_left_alone` | *test; its name states the checked behavior* |

## Items

### `threaded`

**fn** · `private` · [lines 6–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L6-L9)

```rust
fn threaded(name: &str, source: &str, counter: &mut u64) -> Option<String>
```

Threads `(name source...)` once, rendering the result.

**Calls** (5): [`expand_threading`](clojure-analyzer-src-threading_rs), [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs)  
**Exercised by tests** (3): `thread_first_and_last_insert_without_generated_locals` in [mod.rs](clojure-analyzer-tests-unit-threading-mod_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L15)), `some_and_cond_threading_use_stage_specific_locals` in [mod.rs](clojure-analyzer-tests-unit-threading-mod_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L29)), `other_names_and_malformed_calls_are_left_alone` in [mod.rs](clojure-analyzer-tests-unit-threading-mod_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L41))  

### `thread_first_and_last_insert_without_generated_locals`

**test** · `private` · [lines 12–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L12-L24)

```rust
fn thread_first_and_last_insert_without_generated_locals()
```

*test; its name states the checked behavior.*

**Calls** (1): [`threaded`](clojure-analyzer-tests-unit-threading-mod_rs)  

### `some_and_cond_threading_use_stage_specific_locals`

**test** · `private` · [lines 27–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L27-L36)

```rust
fn some_and_cond_threading_use_stage_specific_locals()
```

*test; its name states the checked behavior.*

**Calls** (1): [`threaded`](clojure-analyzer-tests-unit-threading-mod_rs)  

### `other_names_and_malformed_calls_are_left_alone`

**test** · `private` · [lines 39–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L39-L44)

```rust
fn other_names_and_malformed_calls_are_left_alone()
```

*test; its name states the checked behavior.*

**Calls** (2): [`THREADING_MACROS`](clojure-analyzer-src-threading_rs), [`threaded`](clojure-analyzer-tests-unit-threading-mod_rs)
