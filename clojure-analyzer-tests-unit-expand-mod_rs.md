# `src/compiler/clojure-analyzer/tests/unit/expand/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/expand](clojure-analyzer-tests-unit-expand) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs) · **Language:** Rust · **Lines:** 240 · **Functions:** 1 (0 documented)

## Overview

Unit tests for expand.rs.

## At a glance

- **Defines:** 1 fn, 17 test
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (2), [conditional.rs](clojure-analyzer-src-conditional_rs) (1), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L5) | fn | `expanded` | *undocumented* |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L15) | test | `expands_conditional_macros` | *test; its name states the checked behavior* |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L27) | test | `expands_doto_threading_the_object_and_returning_it` | *test; its name states the checked behavior* |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L42) | test | `expands_boolean_macros_without_double_evaluation` | *test; its name states the checked behavior* |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L52) | test | `expands_both_threading_directions_and_symbol_steps` | *test; its name states the checked behavior* |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L61) | test | `preserves_quote_and_expands_inside_collections_and_metadata` | *test; its name states the checked behavior* |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L70) | test | `malformed_or_unknown_forms_remain_for_analyzer_diagnostics` | *test; its name states the checked behavior* |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L79) | test | `extend_protocol_expands_each_target_without_changing_method_order` | *test; its name states the checked behavior* |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L89) | test | `extend_protocol_preserves_target_and_method_spans` | *test; its name states the checked behavior* |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L105) | test | `extend_protocol_keeps_quoted_and_malformed_declarations_for_diagnostics` | *test; its name states the checked behavior* |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L127) | test | `extend_protocol_accepts_methods_with_several_arities` | *test; its name states the checked behavior* |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L135) | test | `let_vector_patterns_bind_a_gensym_then_positional_nth_reads` | *test; its name states the checked behavior* |
| [144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L144) | test | `let_rest_as_and_nested_patterns_follow_source_order` | *test; its name states the checked behavior* |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L162) | test | `fn_and_defn_parameters_move_patterns_into_an_inner_let` | *test; its name states the checked behavior* |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L176) | test | `loop_patterns_keep_recur_arity_and_outer_initialization_order` | *test; its name states the checked behavior* |
| [187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L187) | test | `malformed_quoted_and_associative_patterns_are_not_rewritten` | *test; its name states the checked behavior* |
| [202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L202) | test | `map_patterns_expand_in_let_and_fn_parameters` | *test; its name states the checked behavior* |
| [233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L233) | test | `dissoc_with_several_keys_nests_one_key_calls` | *test; its name states the checked behavior* |

## Items

### `expanded`

**fn** · `private` · [lines 5–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L5-L12)

```rust
fn expanded(source: &str) -> String
```

*undocumented.*

**Calls** (3): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `expands_conditional_macros`

**test** · `private` · [lines 15–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L15-L24)

```rust
fn expands_conditional_macros()
```

*test; its name states the checked behavior.*

### `expands_doto_threading_the_object_and_returning_it`

**test** · `private` · [lines 27–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L27-L39)

```rust
fn expands_doto_threading_the_object_and_returning_it()
```

*test; its name states the checked behavior.*

### `expands_boolean_macros_without_double_evaluation`

**test** · `private` · [lines 42–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L42-L49)

```rust
fn expands_boolean_macros_without_double_evaluation()
```

*test; its name states the checked behavior.*

**Calls** (1): [`nil`](clojure-analyzer-src-conditional_rs)  

### `expands_both_threading_directions_and_symbol_steps`

**test** · `private` · [lines 52–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L52-L58)

```rust
fn expands_both_threading_directions_and_symbol_steps()
```

*test; its name states the checked behavior.*

### `preserves_quote_and_expands_inside_collections_and_metadata`

**test** · `private` · [lines 61–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L61-L67)

```rust
fn preserves_quote_and_expands_inside_collections_and_metadata()
```

*test; its name states the checked behavior.*

### `malformed_or_unknown_forms_remain_for_analyzer_diagnostics`

**test** · `private` · [lines 70–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L70-L76)

```rust
fn malformed_or_unknown_forms_remain_for_analyzer_diagnostics()
```

*test; its name states the checked behavior.*

### `extend_protocol_expands_each_target_without_changing_method_order`

**test** · `private` · [lines 79–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L79-L86)

```rust
fn extend_protocol_expands_each_target_without_changing_method_order()
```

*test; its name states the checked behavior.*

### `extend_protocol_preserves_target_and_method_spans`

**test** · `private` · [lines 89–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L89-L102)

```rust
fn extend_protocol_preserves_target_and_method_spans()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `extend_protocol_keeps_quoted_and_malformed_declarations_for_diagnostics`

**test** · `private` · [lines 105–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L105-L124)

```rust
fn extend_protocol_keeps_quoted_and_malformed_declarations_for_diagnostics()
```

*test; its name states the checked behavior.*

### `extend_protocol_accepts_methods_with_several_arities`

**test** · `private` · [lines 127–132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L127-L132)

```rust
fn extend_protocol_accepts_methods_with_several_arities()
```

*test; its name states the checked behavior.*

### `let_vector_patterns_bind_a_gensym_then_positional_nth_reads`

**test** · `private` · [lines 135–141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L135-L141)

```rust
fn let_vector_patterns_bind_a_gensym_then_positional_nth_reads()
```

*test; its name states the checked behavior.*

### `let_rest_as_and_nested_patterns_follow_source_order`

**test** · `private` · [lines 144–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L144-L159)

```rust
fn let_rest_as_and_nested_patterns_follow_source_order()
```

*test; its name states the checked behavior.*

### `fn_and_defn_parameters_move_patterns_into_an_inner_let`

**test** · `private` · [lines 162–173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L162-L173)

```rust
fn fn_and_defn_parameters_move_patterns_into_an_inner_let()
```

*test; its name states the checked behavior.*

### `loop_patterns_keep_recur_arity_and_outer_initialization_order`

**test** · `private` · [lines 176–184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L176-L184)

```rust
fn loop_patterns_keep_recur_arity_and_outer_initialization_order()
```

*test; its name states the checked behavior.*

### `malformed_quoted_and_associative_patterns_are_not_rewritten`

**test** · `private` · [lines 187–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L187-L199)

```rust
fn malformed_quoted_and_associative_patterns_are_not_rewritten()
```

*test; its name states the checked behavior.*

### `map_patterns_expand_in_let_and_fn_parameters`

**test** · `private` · [lines 202–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L202-L230)

```rust
fn map_patterns_expand_in_let_and_fn_parameters()
```

*test; its name states the checked behavior.*

### `dissoc_with_several_keys_nests_one_key_calls`

**test** · `private` · [lines 233–240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L233-L240)

```rust
fn dissoc_with_several_keys_nests_one_key_calls()
```

*test; its name states the checked behavior.*
