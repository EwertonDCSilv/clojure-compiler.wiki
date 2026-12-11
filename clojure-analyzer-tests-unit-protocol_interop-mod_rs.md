# `src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/protocol_interop](clojure-analyzer-tests-unit-protocol_interop) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs) · **Language:** Rust · **Lines:** 89 · **Functions:** 2 (1 documented)

## Overview

Unit tests for protocol_interop.rs.

## At a glance

- **Defines:** 2 fn, 6 test
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (3), [protocol_interop.rs](clojure-analyzer-src-protocol_interop_rs) (3), [lib.rs](clojure-reader-src-lib_rs) (2), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L5) | fn | `target` | *undocumented* |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L12) | test | `hints_are_reduced_to_their_simple_class_name` | *test; its name states the checked behavior* |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L22) | test | `targets_without_a_class_hint_have_no_hint_name` | *test; its name states the checked behavior* |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L30) | test | `a_method_belongs_to_the_protocol_with_the_greatest_first_id_below_it` | *test; its name states the checked behavior* |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L49) | fn | `run_callee` | The callee of `run`'s body call, as `Debug` text, or the first error code. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L65) | test | `a_protocol_hint_calls_the_protocol_method_not_a_same_named_defn` | *test; its name states the checked behavior* |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L77) | test | `a_class_hint_or_no_hint_keeps_the_host_registry_lowering` | *test; its name states the checked behavior* |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L86) | test | `a_method_of_another_protocol_or_a_wrong_arity_is_rejected` | *test; its name states the checked behavior* |

## Items

### `target`

**fn** · `private` · [lines 5–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L5-L9)

```rust
fn target(source: &str) -> SForm
```

*undocumented.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (2): `hints_are_reduced_to_their_simple_class_name` in [mod.rs](clojure-analyzer-tests-unit-protocol_interop-mod_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L14)), `targets_without_a_class_hint_have_no_hint_name` in [mod.rs](clojure-analyzer-tests-unit-protocol_interop-mod_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L23))  

### `hints_are_reduced_to_their_simple_class_name`

**test** · `private` · [lines 12–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L12-L19)

```rust
fn hints_are_reduced_to_their_simple_class_name()
```

*test; its name states the checked behavior.*

**Calls** (2): [`hint_name`](clojure-analyzer-src-protocol_interop_rs), [`target`](clojure-analyzer-tests-unit-protocol_interop-mod_rs)  

### `targets_without_a_class_hint_have_no_hint_name`

**test** · `private` · [lines 22–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L22-L27)

```rust
fn targets_without_a_class_hint_have_no_hint_name()
```

*test; its name states the checked behavior.*

**Calls** (2): [`hint_name`](clojure-analyzer-src-protocol_interop_rs), [`target`](clojure-analyzer-tests-unit-protocol_interop-mod_rs)  

### `a_method_belongs_to_the_protocol_with_the_greatest_first_id_below_it`

**test** · `private` · [lines 30–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L30-L43)

```rust
fn a_method_belongs_to_the_protocol_with_the_greatest_first_id_below_it()
```

*test; its name states the checked behavior.*

**Calls** (2): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`declares_method`](clojure-analyzer-src-protocol_interop_rs)  

### `run_callee`

**fn** · `private` · [lines 49–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L49-L62)

```rust
fn run_callee(body: &str) -> Result<String, String>
```

The callee of `run`'s body call, as `Debug` text, or the first error code.

**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`read_all`](clojure-reader-src-lib_rs)  
**Exercised by tests** (3): `a_protocol_hint_calls_the_protocol_method_not_a_same_named_defn` in [mod.rs](clojure-analyzer-tests-unit-protocol_interop-mod_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L67)), `a_class_hint_or_no_hint_keeps_the_host_registry_lowering` in [mod.rs](clojure-analyzer-tests-unit-protocol_interop-mod_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L79)), `a_method_of_another_protocol_or_a_wrong_arity_is_rejected` in [mod.rs](clojure-analyzer-tests-unit-protocol_interop-mod_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L87))  

### `a_protocol_hint_calls_the_protocol_method_not_a_same_named_defn`

**test** · `private` · [lines 65–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L65-L74)

```rust
fn a_protocol_hint_calls_the_protocol_method_not_a_same_named_defn()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Callee`](clojure-analyzer-src-ast_rs), [`run_callee`](clojure-analyzer-tests-unit-protocol_interop-mod_rs)  

### `a_class_hint_or_no_hint_keeps_the_host_registry_lowering`

**test** · `private` · [lines 77–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L77-L83)

```rust
fn a_class_hint_or_no_hint_keeps_the_host_registry_lowering()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Callee`](clojure-analyzer-src-ast_rs), [`run_callee`](clojure-analyzer-tests-unit-protocol_interop-mod_rs)  

### `a_method_of_another_protocol_or_a_wrong_arity_is_rejected`

**test** · `private` · [lines 86–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L86-L89)

```rust
fn a_method_of_another_protocol_or_a_wrong_arity_is_rejected()
```

*test; its name states the checked behavior.*

**Calls** (1): [`run_callee`](clojure-analyzer-tests-unit-protocol_interop-mod_rs)
