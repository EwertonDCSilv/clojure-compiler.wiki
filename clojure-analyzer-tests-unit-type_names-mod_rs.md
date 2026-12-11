# `src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/type_names](clojure-analyzer-tests-unit-type_names) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs) · **Language:** Rust · **Lines:** 244 · **Functions:** 2 (1 documented)

## Overview

Unit tests for type_names.rs.

## At a glance

- **Defines:** 2 fn, 10 test
- **Depends on:** [type_names.rs](clojure-analyzer-src-type_names_rs) (10), [lib.rs](clojure-span-src-lib_rs) (5), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (2), [conditional.rs](clojure-analyzer-src-conditional_rs) (1), [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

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

**Calls** (2): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (2): `records_resolve_by_short_or_qualified_name` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L49)), `instance_tests_prefer_records_then_types_then_host_classes` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L60))  

### `codes`

**fn** · `private` · [lines 11–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L11-L21)

```rust
fn codes(source: &str) -> Vec<String>
```

The diagnostic codes of analyzing program `source`, in emission order.

**Calls** (3): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (3): `instance_calls_resolve_imports_locals_and_reject_unknown_classes` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L125)), `class_values_resolve_only_unbound_class_like_names` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L173)), `hierarchy_classes_are_values_and_run_time_instance_tests` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L197))  

### `dispatch_codes_accept_short_and_native_package_names`

**test** · `private` · [lines 24–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L24-L45)

```rust
fn dispatch_codes_accept_short_and_native_package_names()
```

*test; its name states the checked behavior.*

**Calls** (2): [`nil`](clojure-analyzer-src-conditional_rs), [`dispatch_code`](clojure-analyzer-src-type_names_rs)  

### `records_resolve_by_short_or_qualified_name`

**test** · `private` · [lines 48–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L48-L56)

```rust
fn records_resolve_by_short_or_qualified_name()
```

*test; its name states the checked behavior.*

**Calls** (2): [`record_name`](clojure-analyzer-src-type_names_rs), [`records`](clojure-analyzer-tests-unit-type_names-mod_rs)  

### `instance_tests_prefer_records_then_types_then_host_classes`

**test** · `private` · [lines 59–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L59-L99)

```rust
fn instance_tests_prefer_records_then_types_then_host_classes()
```

*test; its name states the checked behavior.*

**Calls** (3): [`InstanceTest`](clojure-analyzer-src-type_names_rs), [`instance_test`](clojure-analyzer-src-type_names_rs), [`records`](clojure-analyzer-tests-unit-type_names-mod_rs)  

### `test_forms_call_predicates_or_compare_types`

**test** · `private` · [lines 102–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L102-L120)

```rust
fn test_forms_call_predicates_or_compare_types()
```

*test; its name states the checked behavior.*

**Calls** (6): [`InstanceTest`](clojure-analyzer-src-type_names_rs), [`test_form`](clojure-analyzer-src-type_names_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `instance_calls_resolve_imports_locals_and_reject_unknown_classes`

**test** · `private` · [lines 123–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L123-L146)

```rust
fn instance_calls_resolve_imports_locals_and_reject_unknown_classes()
```

*test; its name states the checked behavior.*

**Calls** (1): [`codes`](clojure-analyzer-tests-unit-type_names-mod_rs)  

### `class_names_as_values_are_their_fully_qualified_symbols`

**test** · `private` · [lines 149–169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L149-L169)

```rust
fn class_names_as_values_are_their_fully_qualified_symbols()
```

*test; its name states the checked behavior.*

**Calls** (1): [`class_value`](clojure-analyzer-src-type_names_rs)  

### `class_values_resolve_only_unbound_class_like_names`

**test** · `private` · [lines 172–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L172-L178)

```rust
fn class_values_resolve_only_unbound_class_like_names()
```

*test; its name states the checked behavior.*

**Calls** (1): [`codes`](clojure-analyzer-tests-unit-type_names-mod_rs)  

### `hierarchy_classes_are_values_and_run_time_instance_tests`

**test** · `private` · [lines 181–207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L181-L207)

```rust
fn hierarchy_classes_are_values_and_run_time_instance_tests()
```

*test; its name states the checked behavior.*

**Calls** (2): [`class_value`](clojure-analyzer-src-type_names_rs), [`codes`](clojure-analyzer-tests-unit-type_names-mod_rs)  

### `host_object_keys_name_leaf_host_object_classes_only`

**test** · `private` · [lines 210–234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L210-L234)

```rust
fn host_object_keys_name_leaf_host_object_classes_only()
```

*test; its name states the checked behavior.*

**Calls** (1): [`host_object_key`](clojure-analyzer-src-type_names_rs)  

### `closeable_is_a_predicate_over_native_closeable_values`

**test** · `private` · [lines 237–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L237-L244)

```rust
fn closeable_is_a_predicate_over_native_closeable_values()
```

*test; its name states the checked behavior.*

**Calls** (1): [`type_predicate`](clojure-analyzer-src-type_names_rs)
