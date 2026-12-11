# `src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/catch_clauses](clojure-analyzer-tests-unit-catch_clauses) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs) · **Language:** Rust · **Lines:** 205 · **Functions:** 4 (3 documented)

## Overview

Unit tests for catch_clauses.rs.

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

### `split`

**fn** · `private` · [lines 11–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L11-L17)

```rust
fn split(source: &str) -> Result<TryParts, String>
```

The parts of `(try ...)` source `source`, or the diagnostic text.

### `handler`

**fn** · `private` · [lines 20–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L20-L28)

```rust
fn handler(source: &str) -> Option<String>
```

The handler of `(try ...)` source `source` as `parameter => body`.

### `handler_error`

**fn** · `private` · [lines 32–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L32-L41)

```rust
fn handler_error(source: &str) -> String
```

The diagnostic of the handler of `(try ...)` source `source`, as
`code message @ start..end`.

### `try_splits_body_catches_and_finally_in_order`

**test** · `private` · [lines 44–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L44-L54)

```rust
fn try_splits_body_catches_and_finally_in_order()
```

*test; its name states the checked behavior.*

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

### `native_io_errors_are_the_values_thrown_directly`

**test** · `private` · [lines 115–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L115-L131)

```rust
fn native_io_errors_are_the_values_thrown_directly()
```

*test; its name states the checked behavior.*

### `unregistered_catch_classes_are_e0140_at_the_class`

**test** · `private` · [lines 134–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L134-L147)

```rust
fn unregistered_catch_classes_are_e0140_at_the_class()
```

*test; its name states the checked behavior.*

### `single_catch_all_keeps_its_binding_and_body`

**test** · `private` · [lines 150–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L150-L160)

```rust
fn single_catch_all_keeps_its_binding_and_body()
```

*test; its name states the checked behavior.*

### `typed_catches_test_the_host_class_and_rethrow_otherwise`

**test** · `private` · [lines 163–189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L163-L189)

```rust
fn typed_catches_test_the_host_class_and_rethrow_otherwise()
```

*test; its name states the checked behavior.*

### `imported_class_names_resolve_through_the_resolver`

**test** · `private` · [lines 192–205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L192-L205)

```rust
fn imported_class_names_resolve_through_the_resolver()
```

*test; its name states the checked behavior.*
