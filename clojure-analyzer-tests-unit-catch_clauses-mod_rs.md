# `src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/catch_clauses](clojure-analyzer-tests-unit-catch_clauses) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs) · **Language:** Rust · **Lines:** 205 · **Functions:** 4 (3 documented)

## Overview

Unit tests for catch_clauses.rs.

## At a glance

- **Defines:** 4 fn, 8 test
- **Depends on:** [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) (10), [lib.rs](clojure-span-src-lib_rs) (3), [lib.rs](clojure-syntax-src-lib_rs) (3), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (2), [host_classes.rs](clojure-analyzer-src-host_classes_rs) (1), [lib.rs](clojure-reader-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L6) | fn | `read` | *undocumented* |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L11) | fn | `split` | The parts of `(try ...)` source `source`, or the diagnostic text. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L20) | fn | `handler` | The handler of `(try ...)` source `source` as `parameter => body`. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L32) | fn | `handler_error` | The diagnostic of the handler of `(try ...)` source `source`, as `code message @ start..end`. |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L44) | test | `try_splits_body_catches_and_finally_in_order` | *test; its name states the checked behavior* |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L57) | test | `malformed_try_forms_are_rejected` | *test; its name states the checked behavior* |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L83) | test | `catch_classes_select_by_registered_hierarchy` | *test; its name states the checked behavior* |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L115) | test | `native_io_errors_are_the_values_thrown_directly` | *test; its name states the checked behavior* |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L134) | test | `unregistered_catch_classes_are_e0140_at_the_class` | *test; its name states the checked behavior* |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L150) | test | `single_catch_all_keeps_its_binding_and_body` | *test; its name states the checked behavior* |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L163) | test | `typed_catches_test_the_host_class_and_rethrow_otherwise` | *test; its name states the checked behavior* |
| [192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L192) | test | `imported_class_names_resolve_through_the_resolver` | *test; its name states the checked behavior* |

## Items

### `read`

**fn** · `private` · [lines 6–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L6-L8)

```rust
fn read(source: &str) -> Vec<SForm>
```

*undocumented.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `split`

**fn** · `private` · [lines 11–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L11-L17)

```rust
fn split(source: &str) -> Result<TryParts, String>
```

The parts of `(try ...)` source `source`, or the diagnostic text.

**Calls** (4): [`TryParts`](clojure-analyzer-src-catch_clauses_rs), [`split_try`](clojure-analyzer-src-catch_clauses_rs), [`Form`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `handler`

**fn** · `private` · [lines 20–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L20-L28)

```rust
fn handler(source: &str) -> Option<String>
```

The handler of `(try ...)` source `source` as `parameter => body`.

**Calls** (3): [`catch_handler`](clojure-analyzer-src-catch_clauses_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (3): `native_io_errors_are_the_values_thrown_directly` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L124)), `single_catch_all_keeps_its_binding_and_body` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L152)), `typed_catches_test_the_host_class_and_rethrow_otherwise` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L165))  

### `handler_error`

**fn** · `private` · [lines 32–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L32-L41)

```rust
fn handler_error(source: &str) -> String
```

The diagnostic of the handler of `(try ...)` source `source`, as
`code message @ start..end`.

**Calls** (1): [`catch_handler`](clojure-analyzer-src-catch_clauses_rs)  
**Exercised by tests** (1): `unregistered_catch_classes_are_e0140_at_the_class` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L136))  

### `try_splits_body_catches_and_finally_in_order`

**test** · `private` · [lines 44–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L44-L54)

```rust
fn try_splits_body_catches_and_finally_in_order()
```

*test; its name states the checked behavior.*

**Calls** (3): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `malformed_try_forms_are_rejected`

**test** · `private` · [lines 57–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L57-L80)

```rust
fn malformed_try_forms_are_rejected()
```

*test; its name states the checked behavior.*

### `catch_classes_select_by_registered_hierarchy`

**test** · `private` · [lines 83–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L83-L112)

```rust
fn catch_classes_select_by_registered_hierarchy()
```

*test; its name states the checked behavior.*

**Calls** (2): [`CatchMatch`](clojure-analyzer-src-catch_clauses_rs), [`catch_match`](clojure-analyzer-src-catch_clauses_rs)  

### `native_io_errors_are_the_values_thrown_directly`

**test** · `private` · [lines 115–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L115-L131)

```rust
fn native_io_errors_are_the_values_thrown_directly()
```

*test; its name states the checked behavior.*

**Calls** (3): [`CatchMatch`](clojure-analyzer-src-catch_clauses_rs), [`catch_match`](clojure-analyzer-src-catch_clauses_rs), [`handler`](clojure-analyzer-tests-unit-catch_clauses-mod_rs)  

### `unregistered_catch_classes_are_e0140_at_the_class`

**test** · `private` · [lines 134–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L134-L147)

```rust
fn unregistered_catch_classes_are_e0140_at_the_class()
```

*test; its name states the checked behavior.*

**Calls** (1): [`handler_error`](clojure-analyzer-tests-unit-catch_clauses-mod_rs)  

### `single_catch_all_keeps_its_binding_and_body`

**test** · `private` · [lines 150–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L150-L160)

```rust
fn single_catch_all_keeps_its_binding_and_body()
```

*test; its name states the checked behavior.*

**Calls** (1): [`handler`](clojure-analyzer-tests-unit-catch_clauses-mod_rs)  

### `typed_catches_test_the_host_class_and_rethrow_otherwise`

**test** · `private` · [lines 163–189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L163-L189)

```rust
fn typed_catches_test_the_host_class_and_rethrow_otherwise()
```

*test; its name states the checked behavior.*

**Calls** (1): [`handler`](clojure-analyzer-tests-unit-catch_clauses-mod_rs)  

### `imported_class_names_resolve_through_the_resolver`

**test** · `private` · [lines 192–205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L192-L205)

```rust
fn imported_class_names_resolve_through_the_resolver()
```

*test; its name states the checked behavior.*

**Calls** (3): [`CatchMatch`](clojure-analyzer-src-catch_clauses_rs), [`catch_match`](clojure-analyzer-src-catch_clauses_rs), [`find_class`](clojure-analyzer-src-host_classes_rs)
