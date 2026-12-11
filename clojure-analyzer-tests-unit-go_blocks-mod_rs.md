# `src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/go_blocks](clojure-analyzer-tests-unit-go_blocks) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs) · **Language:** Rust · **Lines:** 102 · **Functions:** 1 (1 documented)

## Overview

Unit tests for go_blocks.rs.

## At a glance

- **Defines:** 1 fn, 10 test
- **Depends on:** [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) (4), [lib.rs](clojure-reader-src-lib_rs) (2), [lib.rs](clojure-span-src-lib_rs) (2), [lib.rs](clojure-diagnostics-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L8) | fn | `rewritten` | Rewrites the forms of `source` after `NS`, rendering the last one. |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L15) | test | `names_follow_the_namespace_alias_refer_and_full_name` | *test; its name states the checked behavior* |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L34) | test | `a_pure_go_body_calls_its_continuation_once` | *test; its name states the checked behavior* |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L42) | test | `a_take_continues_with_the_rest_of_the_call` | *test; its name states the checked behavior* |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L52) | test | `an_operand_before_a_park_is_bound_first_to_keep_its_order` | *test; its name states the checked behavior* |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L60) | test | `a_parking_loop_recurs_through_bounce` | *test; its name states the checked behavior* |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L67) | test | `a_loop_without_parks_is_kept` | *test; its name states the checked behavior* |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L74) | test | `nested_blocks_are_rewritten_first_and_quoted_data_is_kept` | *test; its name states the checked behavior* |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L81) | test | `unreferred_names_and_other_namespaces_are_not_rewritten` | *test; its name states the checked behavior* |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L87) | test | `a_park_in_an_opaque_form_is_rejected_at_that_form` | *test; its name states the checked behavior* |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L97) | test | `a_park_in_function_position_or_destructuring_is_rejected` | *test; its name states the checked behavior* |

## Items

### `rewritten`

**fn** · `private` · [lines 8–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L8-L12)

```rust
fn rewritten(source: &str) -> Result<String, Diagnostic>
```

Rewrites the forms of `source` after `NS`, rendering the last one.

**Calls** (3): [`rewrite_program`](clojure-analyzer-src-go_blocks_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`read_all`](clojure-reader-src-lib_rs)  
**Exercised by tests** (9): `a_pure_go_body_calls_its_continuation_once` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L36)), `a_take_continues_with_the_rest_of_the_call` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L44)), `an_operand_before_a_park_is_bound_first_to_keep_its_order` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L53)), `a_parking_loop_recurs_through_bounce` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L61)), `a_loop_without_parks_is_kept` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L68)), `nested_blocks_are_rewritten_first_and_quoted_data_is_kept` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L75)), `unreferred_names_and_other_namespaces_are_not_rewritten` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L82)), `a_park_in_an_opaque_form_is_rejected_at_that_form` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L89)), `a_park_in_function_position_or_destructuring_is_rejected` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L98))  

### `names_follow_the_namespace_alias_refer_and_full_name`

**test** · `private` · [lines 15–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L15-L31)

```rust
fn names_follow_the_namespace_alias_refer_and_full_name()
```

*test; its name states the checked behavior.*

**Calls** (5): [`AsyncNames`](clojure-analyzer-src-go_blocks_rs), [`names`](clojure-analyzer-src-go_blocks_rs), [`of_ns_form`](clojure-analyzer-src-go_blocks_rs), [`read_all`](clojure-reader-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `a_pure_go_body_calls_its_continuation_once`

**test** · `private` · [lines 34–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L34-L39)

```rust
fn a_pure_go_body_calls_its_continuation_once()
```

*test; its name states the checked behavior.*

**Calls** (1): [`rewritten`](clojure-analyzer-tests-unit-go_blocks-mod_rs)  

### `a_take_continues_with_the_rest_of_the_call`

**test** · `private` · [lines 42–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L42-L49)

```rust
fn a_take_continues_with_the_rest_of_the_call()
```

*test; its name states the checked behavior.*

**Calls** (1): [`rewritten`](clojure-analyzer-tests-unit-go_blocks-mod_rs)  

### `an_operand_before_a_park_is_bound_first_to_keep_its_order`

**test** · `private` · [lines 52–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L52-L57)

```rust
fn an_operand_before_a_park_is_bound_first_to_keep_its_order()
```

*test; its name states the checked behavior.*

**Calls** (1): [`rewritten`](clojure-analyzer-tests-unit-go_blocks-mod_rs)  

### `a_parking_loop_recurs_through_bounce`

**test** · `private` · [lines 60–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L60-L64)

```rust
fn a_parking_loop_recurs_through_bounce()
```

*test; its name states the checked behavior.*

**Calls** (1): [`rewritten`](clojure-analyzer-tests-unit-go_blocks-mod_rs)  

### `a_loop_without_parks_is_kept`

**test** · `private` · [lines 67–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L67-L71)

```rust
fn a_loop_without_parks_is_kept()
```

*test; its name states the checked behavior.*

**Calls** (1): [`rewritten`](clojure-analyzer-tests-unit-go_blocks-mod_rs)  

### `nested_blocks_are_rewritten_first_and_quoted_data_is_kept`

**test** · `private` · [lines 74–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L74-L78)

```rust
fn nested_blocks_are_rewritten_first_and_quoted_data_is_kept()
```

*test; its name states the checked behavior.*

**Calls** (1): [`rewritten`](clojure-analyzer-tests-unit-go_blocks-mod_rs)  

### `unreferred_names_and_other_namespaces_are_not_rewritten`

**test** · `private` · [lines 81–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L81-L84)

```rust
fn unreferred_names_and_other_namespaces_are_not_rewritten()
```

*test; its name states the checked behavior.*

**Calls** (1): [`rewritten`](clojure-analyzer-tests-unit-go_blocks-mod_rs)  

### `a_park_in_an_opaque_form_is_rejected_at_that_form`

**test** · `private` · [lines 87–94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L87-L94)

```rust
fn a_park_in_an_opaque_form_is_rejected_at_that_form()
```

*test; its name states the checked behavior.*

**Calls** (3): [`rewritten`](clojure-analyzer-tests-unit-go_blocks-mod_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `a_park_in_function_position_or_destructuring_is_rejected`

**test** · `private` · [lines 97–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L97-L102)

```rust
fn a_park_in_function_position_or_destructuring_is_rejected()
```

*test; its name states the checked behavior.*

**Calls** (1): [`rewritten`](clojure-analyzer-tests-unit-go_blocks-mod_rs)
