# `src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/prim_values](clojure-analyzer-tests-unit-prim_values) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs) · **Language:** Rust · **Lines:** 74 · **Functions:** 0 (0 documented)

## Overview

Unit tests for prim_values.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L6) | test | `every_variadic_source_reads_as_one_fn_form` | *test; its name states the checked behavior* |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L34) | test | `respan_moves_every_node_to_the_use_site` | *test; its name states the checked behavior* |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L48) | test | `conj_outside_arity_two_rewrites_to_binary_calls` | *test; its name states the checked behavior* |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L63) | test | `only_chained_comparisons_outside_arity_two_call_the_variadic_function` | *test; its name states the checked behavior* |

## Items

### `every_variadic_source_reads_as_one_fn_form`

**test** · `private` · [lines 6–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L6-L31)

```rust
fn every_variadic_source_reads_as_one_fn_form()
```

*test; its name states the checked behavior.*

### `respan_moves_every_node_to_the_use_site`

**test** · `private` · [lines 34–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L34-L45)

```rust
fn respan_moves_every_node_to_the_use_site()
```

*test; its name states the checked behavior.*

### `conj_outside_arity_two_rewrites_to_binary_calls`

**test** · `private` · [lines 48–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L48-L60)

```rust
fn conj_outside_arity_two_rewrites_to_binary_calls()
```

*test; its name states the checked behavior.*

### `only_chained_comparisons_outside_arity_two_call_the_variadic_function`

**test** · `private` · [lines 63–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L63-L74)

```rust
fn only_chained_comparisons_outside_arity_two_call_the_variadic_function()
```

*test; its name states the checked behavior.*
