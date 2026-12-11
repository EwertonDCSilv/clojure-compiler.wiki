# `src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/prim_values](clojure-analyzer-tests-unit-prim_values) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs) · **Language:** Rust · **Lines:** 74 · **Functions:** 0 (0 documented)

## Overview

Unit tests for prim_values.rs.

## At a glance

- **Defines:** 4 test
- **Depends on:** [prim_values.rs](clojure-analyzer-src-prim_values_rs) (5), [lib.rs](clojure-span-src-lib_rs) (4), [ast.rs](clojure-analyzer-src-ast_rs) (3), [lib.rs](clojure-reader-src-lib_rs) (3), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L6) | test | `every_variadic_source_reads_as_one_fn_form` | *test; its name states the checked behavior* |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L34) | test | `respan_moves_every_node_to_the_use_site` | *test; its name states the checked behavior* |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L48) | test | `conj_outside_arity_two_rewrites_to_binary_calls` | *test; its name states the checked behavior* |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L63) | test | `only_chained_comparisons_outside_arity_two_call_the_variadic_function` | *test; its name states the checked behavior* |

## Items

### `every_variadic_source_reads_as_one_fn_form`

**test** · `private` · [lines 6–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L6-L31)

```rust
fn every_variadic_source_reads_as_one_fn_form()
```

*test; its name states the checked behavior.*

**Calls** (4): [`Prim`](clojure-analyzer-src-ast_rs), [`variadic_value_source`](clojure-analyzer-src-prim_values_rs), [`read_all`](clojure-reader-src-lib_rs), [`len`](clojure-span-src-lib_rs)  

### `respan_moves_every_node_to_the_use_site`

**test** · `private` · [lines 34–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L34-L45)

```rust
fn respan_moves_every_node_to_the_use_site()
```

*test; its name states the checked behavior.*

**Calls** (4): [`respan`](clojure-analyzer-src-prim_values_rs), [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `conj_outside_arity_two_rewrites_to_binary_calls`

**test** · `private` · [lines 48–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L48-L60)

```rust
fn conj_outside_arity_two_rewrites_to_binary_calls()
```

*test; its name states the checked behavior.*

**Calls** (6): [`Prim`](clojure-analyzer-src-ast_rs), [`conj_call_form`](clojure-analyzer-src-prim_values_rs), [`variadic_value_source`](clojure-analyzer-src-prim_values_rs), [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs)  

### `only_chained_comparisons_outside_arity_two_call_the_variadic_function`

**test** · `private` · [lines 63–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L63-L74)

```rust
fn only_chained_comparisons_outside_arity_two_call_the_variadic_function()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Prim`](clojure-analyzer-src-ast_rs), [`calls_variadic_comparison`](clojure-analyzer-src-prim_values_rs)
