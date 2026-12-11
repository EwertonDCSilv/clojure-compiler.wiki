# `src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/conditional](clojure-analyzer-tests-unit-conditional) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs) · **Language:** Rust · **Lines:** 133 · **Functions:** 1 (0 documented)

## Overview

Unit tests for conditional.rs.

## At a glance

- **Defines:** 1 fn, 8 test
- **Depends on:** [conditional.rs](clojure-analyzer-src-conditional_rs) (2), [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L5) | fn | `expanded` | *undocumented* |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L24) | test | `binding_conditionals_bind_the_test_once_then_destructure` | *test; its name states the checked behavior* |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L44) | test | `threading_conditionals_rebind_one_local_per_step` | *test; its name states the checked behavior* |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L56) | test | `condp_tests_each_clause_and_throws_without_a_default` | *test; its name states the checked behavior* |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L68) | test | `declare_is_nil_and_malformed_calls_stay_unexpanded` | *test; its name states the checked behavior* |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L84) | test | `assert_returns_nil_or_throws_the_jvm_message` | *test; its name states the checked behavior* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L98) | test | `comment_discards_its_body` | *test; its name states the checked behavior* |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L107) | test | `case_binds_once_and_compares_quoted_constants` | *test; its name states the checked behavior* |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L120) | test | `delay_and_future_wrap_their_body_in_a_thunk` | *test; its name states the checked behavior* |

## Items

### `expanded`

**fn** · `private` · [lines 5–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L5-L21)

```rust
fn expanded(source: &str) -> Option<String>
```

*undocumented.*

**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `binding_conditionals_bind_the_test_once_then_destructure`

**test** · `private` · [lines 24–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L24-L41)

```rust
fn binding_conditionals_bind_the_test_once_then_destructure()
```

*test; its name states the checked behavior.*

### `threading_conditionals_rebind_one_local_per_step`

**test** · `private` · [lines 44–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L44-L53)

```rust
fn threading_conditionals_rebind_one_local_per_step()
```

*test; its name states the checked behavior.*

### `condp_tests_each_clause_and_throws_without_a_default`

**test** · `private` · [lines 56–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L56-L65)

```rust
fn condp_tests_each_clause_and_throws_without_a_default()
```

*test; its name states the checked behavior.*

### `declare_is_nil_and_malformed_calls_stay_unexpanded`

**test** · `private` · [lines 68–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L68-L81)

```rust
fn declare_is_nil_and_malformed_calls_stay_unexpanded()
```

*test; its name states the checked behavior.*

**Calls** (1): [`nil`](clojure-analyzer-src-conditional_rs)  

### `assert_returns_nil_or_throws_the_jvm_message`

**test** · `private` · [lines 84–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L84-L95)

```rust
fn assert_returns_nil_or_throws_the_jvm_message()
```

*test; its name states the checked behavior.*

### `comment_discards_its_body`

**test** · `private` · [lines 98–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L98-L104)

```rust
fn comment_discards_its_body()
```

*test; its name states the checked behavior.*

**Calls** (1): [`nil`](clojure-analyzer-src-conditional_rs)  

### `case_binds_once_and_compares_quoted_constants`

**test** · `private` · [lines 107–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L107-L117)

```rust
fn case_binds_once_and_compares_quoted_constants()
```

*test; its name states the checked behavior.*

### `delay_and_future_wrap_their_body_in_a_thunk`

**test** · `private` · [lines 120–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L120-L133)

```rust
fn delay_and_future_wrap_their_body_in_a_thunk()
```

*test; its name states the checked behavior.*
