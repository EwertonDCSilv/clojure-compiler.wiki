# `src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/type_names](clojure-analyzer-tests-unit-type_names) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs) · **Language:** Rust · **Lines:** 244 · **Functions:** 2 (1 documented)

## Overview

Unit tests for type_names.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L6) | fn | `records` | *undocumented* |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L11) | fn | `codes` | The diagnostic codes of analyzing program `source`, in emission order. |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L24) | test | `dispatch_codes_accept_short_and_native_package_names` | *test; its name states the checked behavior* |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L48) | test | `records_resolve_by_short_or_qualified_name` | *test; its name states the checked behavior* |
| [59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L59) | test | `instance_tests_prefer_records_then_types_then_host_classes` | *test; its name states the checked behavior* |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L102) | test | `test_forms_call_predicates_or_compare_types` | *test; its name states the checked behavior* |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L123) | test | `instance_calls_resolve_imports_locals_and_reject_unknown_classes` | *test; its name states the checked behavior* |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L149) | test | `class_names_as_values_are_their_fully_qualified_symbols` | *test; its name states the checked behavior* |
| [172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L172) | test | `class_values_resolve_only_unbound_class_like_names` | *test; its name states the checked behavior* |
| [181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L181) | test | `hierarchy_classes_are_values_and_run_time_instance_tests` | *test; its name states the checked behavior* |
| [210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L210) | test | `host_object_keys_name_leaf_host_object_classes_only` | *test; its name states the checked behavior* |
| [237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L237) | test | `closeable_is_a_predicate_over_native_closeable_values` | *test; its name states the checked behavior* |

## Items

### `records`

**fn** · `private` · [lines 6–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L6-L8)

```rust
fn records(names: &[&str]) -> HashSet<String>
```

*undocumented.*

### `codes`

**fn** · `private` · [lines 11–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L11-L21)

```rust
fn codes(source: &str) -> Vec<String>
```

The diagnostic codes of analyzing program `source`, in emission order.

### `dispatch_codes_accept_short_and_native_package_names`

**test** · `private` · [lines 24–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L24-L45)

```rust
fn dispatch_codes_accept_short_and_native_package_names()
```

*test; its name states the checked behavior.*

### `records_resolve_by_short_or_qualified_name`

**test** · `private` · [lines 48–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L48-L56)

```rust
fn records_resolve_by_short_or_qualified_name()
```

*test; its name states the checked behavior.*

### `instance_tests_prefer_records_then_types_then_host_classes`

**test** · `private` · [lines 59–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L59-L99)

```rust
fn instance_tests_prefer_records_then_types_then_host_classes()
```

*test; its name states the checked behavior.*

### `test_forms_call_predicates_or_compare_types`

**test** · `private` · [lines 102–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L102-L120)

```rust
fn test_forms_call_predicates_or_compare_types()
```

*test; its name states the checked behavior.*

### `instance_calls_resolve_imports_locals_and_reject_unknown_classes`

**test** · `private` · [lines 123–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L123-L146)

```rust
fn instance_calls_resolve_imports_locals_and_reject_unknown_classes()
```

*test; its name states the checked behavior.*

### `class_names_as_values_are_their_fully_qualified_symbols`

**test** · `private` · [lines 149–169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L149-L169)

```rust
fn class_names_as_values_are_their_fully_qualified_symbols()
```

*test; its name states the checked behavior.*

### `class_values_resolve_only_unbound_class_like_names`

**test** · `private` · [lines 172–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L172-L178)

```rust
fn class_values_resolve_only_unbound_class_like_names()
```

*test; its name states the checked behavior.*

### `hierarchy_classes_are_values_and_run_time_instance_tests`

**test** · `private` · [lines 181–207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L181-L207)

```rust
fn hierarchy_classes_are_values_and_run_time_instance_tests()
```

*test; its name states the checked behavior.*

### `host_object_keys_name_leaf_host_object_classes_only`

**test** · `private` · [lines 210–234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L210-L234)

```rust
fn host_object_keys_name_leaf_host_object_classes_only()
```

*test; its name states the checked behavior.*

### `closeable_is_a_predicate_over_native_closeable_values`

**test** · `private` · [lines 237–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L237-L244)

```rust
fn closeable_is_a_predicate_over_native_closeable_values()
```

*test; its name states the checked behavior.*
