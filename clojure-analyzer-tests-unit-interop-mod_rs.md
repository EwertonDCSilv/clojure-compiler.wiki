# `src/compiler/clojure-analyzer/tests/unit/interop/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/interop](clojure-analyzer-tests-unit-interop) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs) · **Language:** Rust · **Lines:** 241 · **Functions:** 2 (0 documented)

## Overview

Unit tests for interop.rs.

## At a glance

- **Defines:** 2 fn, 8 test
- **Depends on:** [interop.rs](clojure-analyzer-src-interop_rs) (8), [lib.rs](clojure-syntax-src-lib_rs) (5), [lib.rs](clojure-span-src-lib_rs) (2), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (1), [lib.rs](clojure-reader-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L5) | fn | `read` | *undocumented* |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L9) | fn | `lowered` | *undocumented* |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L28) | test | `operators_are_classified_by_shape` | *test; its name states the checked behavior* |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L54) | test | `registered_string_members_lower_to_core_functions` | *test; its name states the checked behavior* |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L74) | test | `string_builder_constructors_and_methods_lower_to_core_calls` | *test; its name states the checked behavior* |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L90) | test | `unregistered_classes_and_members_are_build_errors` | *test; its name states the checked behavior* |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L134) | test | `throwable_constructors_pass_the_quoted_class_to_their_family` | *test; its name states the checked behavior* |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L154) | test | `statics_and_imported_classes_lower_to_core_functions` | *test; its name states the checked behavior* |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L179) | test | `a_class_target_with_that_static_is_a_static_call` | *test; its name states the checked behavior* |
| [208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L208) | test | `bridge_lowers_unregistered_classes_and_guards_registered_members` | *test; its name states the checked behavior* |

## Items

### `read`

**fn** · `private` · [lines 5–7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L5-L7)

```rust
fn read(source: &str) -> Vec<SForm>
```

*undocumented.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `lowered`

**fn** · `private` · [lines 9–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L9-L25)

```rust
fn lowered(source: &str) -> Result<String, String>
```

*undocumented.*

**Calls** (6): [`Resolvers`](clojure-analyzer-src-interop_rs), [`classify`](clojure-analyzer-src-interop_rs), [`lower`](clojure-analyzer-src-interop_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (7): `registered_string_members_lower_to_core_functions` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L56)), `string_builder_constructors_and_methods_lower_to_core_calls` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L76)), `unregistered_classes_and_members_are_build_errors` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L92)), `throwable_constructors_pass_the_quoted_class_to_their_family` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L136)), `statics_and_imported_classes_lower_to_core_functions` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L156)), `a_class_target_with_that_static_is_a_static_call` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L181)), `bridge_lowers_unregistered_classes_and_guards_registered_members` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L226))  

### `operators_are_classified_by_shape`

**test** · `private` · [lines 28–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L28-L51)

```rust
fn operators_are_classified_by_shape()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Operator`](clojure-analyzer-src-interop_rs), [`classify`](clojure-analyzer-src-interop_rs)  

### `registered_string_members_lower_to_core_functions`

**test** · `private` · [lines 54–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L54-L71)

```rust
fn registered_string_members_lower_to_core_functions()
```

*test; its name states the checked behavior.*

**Calls** (1): [`lowered`](clojure-analyzer-tests-unit-interop-mod_rs)  

### `string_builder_constructors_and_methods_lower_to_core_calls`

**test** · `private` · [lines 74–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L74-L87)

```rust
fn string_builder_constructors_and_methods_lower_to_core_calls()
```

*test; its name states the checked behavior.*

**Calls** (1): [`lowered`](clojure-analyzer-tests-unit-interop-mod_rs)  

### `unregistered_classes_and_members_are_build_errors`

**test** · `private` · [lines 90–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L90-L131)

```rust
fn unregistered_classes_and_members_are_build_errors()
```

*test; its name states the checked behavior.*

**Calls** (1): [`lowered`](clojure-analyzer-tests-unit-interop-mod_rs)  

### `throwable_constructors_pass_the_quoted_class_to_their_family`

**test** · `private` · [lines 134–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L134-L151)

```rust
fn throwable_constructors_pass_the_quoted_class_to_their_family()
```

*test; its name states the checked behavior.*

**Calls** (1): [`lowered`](clojure-analyzer-tests-unit-interop-mod_rs)  

### `statics_and_imported_classes_lower_to_core_functions`

**test** · `private` · [lines 154–176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L154-L176)

```rust
fn statics_and_imported_classes_lower_to_core_functions()
```

*test; its name states the checked behavior.*

**Calls** (1): [`lowered`](clojure-analyzer-tests-unit-interop-mod_rs)  

### `a_class_target_with_that_static_is_a_static_call`

**test** · `private` · [lines 179–205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L179-L205)

```rust
fn a_class_target_with_that_static_is_a_static_call()
```

*test; its name states the checked behavior.*

**Calls** (1): [`lowered`](clojure-analyzer-tests-unit-interop-mod_rs)  

### `bridge_lowers_unregistered_classes_and_guards_registered_members`

**test** · `private` · [lines 208–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L208-L241)

```rust
fn bridge_lowers_unregistered_classes_and_guards_registered_members()
```

*test; its name states the checked behavior.*

**Calls** (8): [`Resolvers`](clojure-analyzer-src-interop_rs), [`classify`](clojure-analyzer-src-interop_rs), [`lower`](clojure-analyzer-src-interop_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`lowered`](clojure-analyzer-tests-unit-interop-mod_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
