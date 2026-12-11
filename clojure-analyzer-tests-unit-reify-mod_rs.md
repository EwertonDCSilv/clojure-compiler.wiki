# `src/compiler/clojure-analyzer/tests/unit/reify/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/reify](clojure-analyzer-tests-unit-reify) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reify/mod.rs) · **Language:** Rust · **Lines:** 80 · **Functions:** 1 (0 documented)

## Overview

Unit tests for reify.rs.

## At a glance

- **Defines:** 1 fn, 4 test
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (2), [lib.rs](clojure-syntax-src-lib_rs) (2), [reify.rs](clojure-analyzer-src-reify_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reify/mod.rs#L6) | fn | `expanded` | *undocumented* |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reify/mod.rs#L22) | test | `a_reduce_init_reify_is_a_host_object_holding_its_method` | *test; its name states the checked behavior* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reify/mod.rs#L35) | test | `a_method_using_this_reads_the_object_from_a_cell` | *test; its name states the checked behavior* |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reify/mod.rs#L45) | test | `the_unsupported_message_names_the_interface` | *test; its name states the checked behavior* |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reify/mod.rs#L61) | test | `other_interfaces_and_shapes_are_left_alone` | *test; its name states the checked behavior* |

## Items

### `expanded`

**fn** · `private` · [lines 6–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reify/mod.rs#L6-L19)

```rust
fn expanded(source: &str) -> Option<String>
```

*undocumented.*

**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `a_reduce_init_reify_is_a_host_object_holding_its_method`

**test** · `private` · [lines 22–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reify/mod.rs#L22-L32)

```rust
fn a_reduce_init_reify_is_a_host_object_holding_its_method()
```

*test; its name states the checked behavior.*

### `a_method_using_this_reads_the_object_from_a_cell`

**test** · `private` · [lines 35–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reify/mod.rs#L35-L42)

```rust
fn a_method_using_this_reads_the_object_from_a_cell()
```

*test; its name states the checked behavior.*

### `the_unsupported_message_names_the_interface`

**test** · `private` · [lines 45–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reify/mod.rs#L45-L58)

```rust
fn the_unsupported_message_names_the_interface()
```

*test; its name states the checked behavior.*

**Calls** (3): [`unsupported_message`](clojure-analyzer-src-reify_rs), [`read_all`](clojure-reader-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `other_interfaces_and_shapes_are_left_alone`

**test** · `private` · [lines 61–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reify/mod.rs#L61-L80)

```rust
fn other_interfaces_and_shapes_are_left_alone()
```

*test; its name states the checked behavior.*
