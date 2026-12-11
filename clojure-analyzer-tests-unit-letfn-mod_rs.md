# `src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/letfn](clojure-analyzer-tests-unit-letfn) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs) · **Language:** Rust · **Lines:** 58 · **Functions:** 1 (0 documented)

## Overview

Unit tests for letfn.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L6) | fn | `expanded` | *undocumented* |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L22) | test | `functions_that_call_each_other_go_through_cells` | *test; its name states the checked behavior* |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L33) | test | `each_arity_binds_only_the_names_it_mentions` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L43) | test | `non_recursive_functions_are_plain_locals` | *test; its name states the checked behavior* |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L52) | test | `malformed_letfn_and_other_heads_are_left_alone` | *test; its name states the checked behavior* |

## Items

### `expanded`

**fn** · `private` · [lines 6–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L6-L19)

```rust
fn expanded(source: &str) -> Option<String>
```

*undocumented.*

### `functions_that_call_each_other_go_through_cells`

**test** · `private` · [lines 22–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L22-L30)

```rust
fn functions_that_call_each_other_go_through_cells()
```

*test; its name states the checked behavior.*

### `each_arity_binds_only_the_names_it_mentions`

**test** · `private` · [lines 33–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L33-L40)

```rust
fn each_arity_binds_only_the_names_it_mentions()
```

*test; its name states the checked behavior.*

### `non_recursive_functions_are_plain_locals`

**test** · `private` · [lines 43–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L43-L49)

```rust
fn non_recursive_functions_are_plain_locals()
```

*test; its name states the checked behavior.*

### `malformed_letfn_and_other_heads_are_left_alone`

**test** · `private` · [lines 52–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L52-L58)

```rust
fn malformed_letfn_and_other_heads_are_left_alone()
```

*test; its name states the checked behavior.*
