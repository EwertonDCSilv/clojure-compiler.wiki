# `src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/fn_conditions](clojure-analyzer-tests-unit-fn_conditions) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs) · **Language:** Rust · **Lines:** 61 · **Functions:** 1 (0 documented)

## Overview

Unit tests for fn_conditions.rs.

## At a glance

- **Defines:** 1 fn, 5 test
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L5) | fn | `expanded` | *undocumented* |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L19) | test | `pre_conditions_become_assertions_before_the_body` | *test; its name states the checked behavior* |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L27) | test | `post_conditions_check_the_result_bound_to_percent` | *test; its name states the checked behavior* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L35) | test | `every_arity_and_a_named_fn_are_rewritten` | *test; its name states the checked behavior* |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L47) | test | `a_map_without_conditions_is_dropped_but_the_rest_stays_in_a_do` | *test; its name states the checked behavior* |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L55) | test | `a_lone_map_malformed_conditions_and_other_heads_are_left_alone` | *test; its name states the checked behavior* |

## Items

### `expanded`

**fn** · `private` · [lines 5–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L5-L16)

```rust
fn expanded(source: &str) -> Option<String>
```

*undocumented.*

**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `pre_conditions_become_assertions_before_the_body`

**test** · `private` · [lines 19–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L19-L24)

```rust
fn pre_conditions_become_assertions_before_the_body()
```

*test; its name states the checked behavior.*

### `post_conditions_check_the_result_bound_to_percent`

**test** · `private` · [lines 27–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L27-L32)

```rust
fn post_conditions_check_the_result_bound_to_percent()
```

*test; its name states the checked behavior.*

### `every_arity_and_a_named_fn_are_rewritten`

**test** · `private` · [lines 35–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L35-L44)

```rust
fn every_arity_and_a_named_fn_are_rewritten()
```

*test; its name states the checked behavior.*

### `a_map_without_conditions_is_dropped_but_the_rest_stays_in_a_do`

**test** · `private` · [lines 47–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L47-L52)

```rust
fn a_map_without_conditions_is_dropped_but_the_rest_stays_in_a_do()
```

*test; its name states the checked behavior.*

### `a_lone_map_malformed_conditions_and_other_heads_are_left_alone`

**test** · `private` · [lines 55–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L55-L61)

```rust
fn a_lone_map_malformed_conditions_and_other_heads_are_left_alone()
```

*test; its name states the checked behavior.*
