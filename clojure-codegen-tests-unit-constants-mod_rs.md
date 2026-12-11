# `src/compiler/clojure-codegen/tests/unit/constants/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/unit/constants](clojure-codegen-tests-unit-constants) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs) · **Language:** Rust · **Lines:** 139 · **Functions:** 0 (0 documented)

## Overview

Unit tests for constants.rs.

## At a glance

- **Defines:** 10 test
- **Depends on:** [constants.rs](clojure-codegen-src-constants_rs) (24), [ast.rs](clojure-analyzer-src-ast_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L6) | test | `named_literals_share_one_slot_per_kind_and_text` | *test; its name states the checked behavior* |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L19) | test | `a_full_cache_reserves_no_slot` | *test; its name states the checked behavior* |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L29) | test | `char_immediate_matches_the_runtime_tagging` | *test; its name states the checked behavior* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L39) | test | `char_literal_folds_only_a_single_literal_code_point` | *test; its name states the checked behavior* |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L47) | test | `type_test_tags_cover_exactly_the_inline_type_tests` | *test; its name states the checked behavior* |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L64) | test | `only_callback_only_core_functions_hide_their_function_argument` | *test; its name states the checked behavior* |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L87) | test | `function_values_share_one_slot_per_function` | *test; its name states the checked behavior* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L98) | test | `fixnum_literal_equals_its_fixnum_and_its_byte` | *test; its name states the checked behavior* |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L125) | test | `fixnum_literal_outside_the_byte_range_has_no_byte` | *test; its name states the checked behavior* |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L135) | test | `integer_outside_the_fixnum_range_is_not_a_literal` | *test; its name states the checked behavior* |

## Items

### `named_literals_share_one_slot_per_kind_and_text`

**test** · `private` · [lines 6–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L6-L16)

```rust
fn named_literals_share_one_slot_per_kind_and_text()
```

*test; its name states the checked behavior.*

**Calls** (3): [`ConstSites`](clojure-codegen-src-constants_rs), [`NamedKind`](clojure-codegen-src-constants_rs), [`named`](clojure-codegen-src-constants_rs)  

### `a_full_cache_reserves_no_slot`

**test** · `private` · [lines 19–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L19-L26)

```rust
fn a_full_cache_reserves_no_slot()
```

*test; its name states the checked behavior.*

**Calls** (4): [`CONST_CACHE_MAX`](clojure-codegen-src-constants_rs), [`ConstSites`](clojure-codegen-src-constants_rs), [`NamedKind`](clojure-codegen-src-constants_rs), [`named`](clojure-codegen-src-constants_rs)  

### `char_immediate_matches_the_runtime_tagging`

**test** · `private` · [lines 29–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L29-L36)

```rust
fn char_immediate_matches_the_runtime_tagging()
```

*test; its name states the checked behavior.*

**Calls** (1): [`char_immediate`](clojure-codegen-src-constants_rs)  

### `char_literal_folds_only_a_single_literal_code_point`

**test** · `private` · [lines 39–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L39-L44)

```rust
fn char_literal_folds_only_a_single_literal_code_point()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`char_literal`](clojure-codegen-src-constants_rs)  

### `type_test_tags_cover_exactly_the_inline_type_tests`

**test** · `private` · [lines 47–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L47-L61)

```rust
fn type_test_tags_cover_exactly_the_inline_type_tests()
```

*test; its name states the checked behavior.*

**Calls** (7): [`HostObjectOp`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`QueryOp`](clojure-analyzer-src-ast_rs), [`MAP_TYPES`](clojure-codegen-src-constants_rs), [`T_HOST`](clojure-codegen-src-constants_rs), [`T_VEC`](clojure-codegen-src-constants_rs), [`type_test_tags`](clojure-codegen-src-constants_rs)  

### `only_callback_only_core_functions_hide_their_function_argument`

**test** · `private` · [lines 64–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L64-L84)

```rust
fn only_callback_only_core_functions_hide_their_function_argument()
```

*test; its name states the checked behavior.*

**Calls** (1): [`hides_function_argument`](clojure-codegen-src-constants_rs)  

### `function_values_share_one_slot_per_function`

**test** · `private` · [lines 87–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L87-L95)

```rust
fn function_values_share_one_slot_per_function()
```

*test; its name states the checked behavior.*

**Calls** (3): [`ConstSites`](clojure-codegen-src-constants_rs), [`NamedKind`](clojure-codegen-src-constants_rs), [`named`](clojure-codegen-src-constants_rs)  

### `fixnum_literal_equals_its_fixnum_and_its_byte`

**test** · `private` · [lines 98–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L98-L122)

```rust
fn fixnum_literal_equals_its_fixnum_and_its_byte()
```

*test; its name states the checked behavior.*

**Calls** (2): [`FixnumLiteralEquals`](clojure-codegen-src-constants_rs), [`fixnum_literal_equals`](clojure-codegen-src-constants_rs)  

### `fixnum_literal_outside_the_byte_range_has_no_byte`

**test** · `private` · [lines 125–132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L125-L132)

```rust
fn fixnum_literal_outside_the_byte_range_has_no_byte()
```

*test; its name states the checked behavior.*

**Calls** (2): [`FIX_MAX`](clojure-codegen-src-constants_rs), [`fixnum_literal_equals`](clojure-codegen-src-constants_rs)  

### `integer_outside_the_fixnum_range_is_not_a_literal`

**test** · `private` · [lines 135–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L135-L139)

```rust
fn integer_outside_the_fixnum_range_is_not_a_literal()
```

*test; its name states the checked behavior.*

**Calls** (3): [`FIX_MAX`](clojure-codegen-src-constants_rs), [`FIX_MIN`](clojure-codegen-src-constants_rs), [`fixnum_literal_equals`](clojure-codegen-src-constants_rs)
