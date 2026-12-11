# `src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/letfn](clojure-analyzer-tests-unit-letfn) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs) · **Language:** Rust · **Lines:** 58 · **Functions:** 1 (0 documented)

## Overview

Unit tests for letfn.rs.

## At a glance

- **Defines:** 1 fn, 4 test
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L6) | fn | `expanded` | *undocumented* |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L22) | test | `functions_that_call_each_other_go_through_cells` | *test; its name states the checked behavior* |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L33) | test | `each_arity_binds_only_the_names_it_mentions` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L43) | test | `non_recursive_functions_are_plain_locals` | *test; its name states the checked behavior* |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L52) | test | `malformed_letfn_and_other_heads_are_left_alone` | *test; its name states the checked behavior* |

## Items

### `expanded`

**fn** · `private` · [lines 6–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L6-L19)

```rust
fn expanded(source: &str) -> Option<String>
```

*undocumented.*

**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `functions_that_call_each_other_go_through_cells`

**test** · `private` · [lines 22–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L22-L30)

```rust
fn functions_that_call_each_other_go_through_cells()
```

*test; its name states the checked behavior.*

### `each_arity_binds_only_the_names_it_mentions`

**test** · `private` · [lines 33–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L33-L40)

```rust
fn each_arity_binds_only_the_names_it_mentions()
```

*test; its name states the checked behavior.*

### `non_recursive_functions_are_plain_locals`

**test** · `private` · [lines 43–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L43-L49)

```rust
fn non_recursive_functions_are_plain_locals()
```

*test; its name states the checked behavior.*

### `malformed_letfn_and_other_heads_are_left_alone`

**test** · `private` · [lines 52–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L52-L58)

```rust
fn malformed_letfn_and_other_heads_are_left_alone()
```

*test; its name states the checked behavior.*
