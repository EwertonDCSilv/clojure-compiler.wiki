# `src/compiler/clojure-native-cli/tests/allocation_budget.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [allocation_budget.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs) · **Language:** Rust · **Lines:** 144 · **Functions:** 1 (1 documented)

## Overview

Allocation budgets of hot operations (#470, #471, #472, #484, #653).

Each test compiles a program that runs one operation in a loop with the
collector disabled (`CLJN_GC_OFF=1`) and prints the growth of the process
peak resident set (`VmHWM`) across the loop. Without collection every
allocated object stays resident, so the growth bounds the bytes the loop
allocates. The 1 MiB budget absorbs page-granular noise while failing any
per-iteration allocation: 200,000 iterations of even one 16-byte object
exceed it.

## At a glance

- **Defines:** 1 fn, 5 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L29) | fn | `growth_kib` | Builds `body`, a `(defn spin `n` ...)` form, and returns the `VmHWM` growth in KiB of `(spin ITERATIONS)` with the collector off. |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L68) | test | `binary_max_and_min_do_not_allocate` | *test; its name states the checked behavior* |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L79) | test | `keyword_and_symbol_literals_do_not_allocate` | *test; its name states the checked behavior* |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L95) | test | `str_of_a_string_does_not_allocate` | *test; its name states the checked behavior* |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L107) | test | `reduce_over_a_vector_does_not_allocate_per_item` | *test; its name states the checked behavior* |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L126) | test | `capture_free_functions_passed_to_reduce_do_not_allocate` | *test; its name states the checked behavior* |

## Items

### `growth_kib`

**fn** · `private` · [lines 29–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L29-L65)

```rust
fn growth_kib(name: &str, body: &str) -> i64
```

Builds `body`, a `(defn spin `n` ...)` form, and returns the `VmHWM` growth
in KiB of `(spin ITERATIONS)` with the collector off.

#### Panics

Panics when the build or the run fails, or the output is malformed.

**Exercised by tests** (5): `binary_max_and_min_do_not_allocate` in [allocation_budget.rs](clojure-native-cli-tests-allocation_budget_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L69)), `keyword_and_symbol_literals_do_not_allocate` in [allocation_budget.rs](clojure-native-cli-tests-allocation_budget_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L80)), `str_of_a_string_does_not_allocate` in [allocation_budget.rs](clojure-native-cli-tests-allocation_budget_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L97)), `reduce_over_a_vector_does_not_allocate_per_item` in [allocation_budget.rs](clojure-native-cli-tests-allocation_budget_rs) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L110)), `capture_free_functions_passed_to_reduce_do_not_allocate` in [allocation_budget.rs](clojure-native-cli-tests-allocation_budget_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L130))  

### `binary_max_and_min_do_not_allocate`

**test** · `private` · [lines 68–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L68-L76)

```rust
fn binary_max_and_min_do_not_allocate()
```

*test; its name states the checked behavior.*

**Calls** (1): [`growth_kib`](clojure-native-cli-tests-allocation_budget_rs)  

### `keyword_and_symbol_literals_do_not_allocate`

**test** · `private` · [lines 79–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L79-L92)

```rust
fn keyword_and_symbol_literals_do_not_allocate()
```

*test; its name states the checked behavior.*

**Calls** (1): [`growth_kib`](clojure-native-cli-tests-allocation_budget_rs)  

### `str_of_a_string_does_not_allocate`

**test** · `private` · [lines 95–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L95-L104)

```rust
fn str_of_a_string_does_not_allocate()
```

*test; its name states the checked behavior.*

**Calls** (1): [`growth_kib`](clojure-native-cli-tests-allocation_budget_rs)  

### `reduce_over_a_vector_does_not_allocate_per_item`

**test** · `private` · [lines 107–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L107-L123)

```rust
fn reduce_over_a_vector_does_not_allocate_per_item()
```

*test; its name states the checked behavior.*

**Calls** (1): [`growth_kib`](clojure-native-cli-tests-allocation_budget_rs)  

### `capture_free_functions_passed_to_reduce_do_not_allocate`

**test** · `private` · [lines 126–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/allocation_budget.rs#L126-L144)

```rust
fn capture_free_functions_passed_to_reduce_do_not_allocate()
```

*test; its name states the checked behavior.*

**Calls** (1): [`growth_kib`](clojure-native-cli-tests-allocation_budget_rs)
