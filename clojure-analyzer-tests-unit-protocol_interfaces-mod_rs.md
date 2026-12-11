# `src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/protocol_interfaces](clojure-analyzer-tests-unit-protocol_interfaces) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs) · **Language:** Rust · **Lines:** 62 · **Functions:** 1 (0 documented)

## Overview

Unit tests for protocol_interfaces.rs.

## At a glance

- **Defines:** 1 fn, 4 test
- **Depends on:** [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (2), [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L5) | fn | `expand_source` | *undocumented* |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L14) | test | `an_interface_target_becomes_one_extension_per_inline_implementor` | *test; its name states the checked behavior* |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L28) | test | `a_direct_implementation_keeps_precedence_per_protocol` | *test; its name states the checked behavior* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L39) | test | `records_builtins_and_unimplemented_interfaces_are_handled` | *test; its name states the checked behavior* |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L55) | test | `a_record_implementing_only_through_extend_type_is_not_reached` | *test; its name states the checked behavior* |

## Items

### `expand_source`

**fn** · `private` · [lines 5–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L5-L11)

```rust
fn expand_source(source: &str) -> Vec<String>
```

*undocumented.*

**Calls** (4): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`expand_interface_targets`](clojure-analyzer-src-protocol_interfaces_rs), [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (4): `an_interface_target_becomes_one_extension_per_inline_implementor` in [mod.rs](clojure-analyzer-tests-unit-protocol_interfaces-mod_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L16)), `a_direct_implementation_keeps_precedence_per_protocol` in [mod.rs](clojure-analyzer-tests-unit-protocol_interfaces-mod_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L30)), `records_builtins_and_unimplemented_interfaces_are_handled` in [mod.rs](clojure-analyzer-tests-unit-protocol_interfaces-mod_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L41)), `a_record_implementing_only_through_extend_type_is_not_reached` in [mod.rs](clojure-analyzer-tests-unit-protocol_interfaces-mod_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L57))  

### `an_interface_target_becomes_one_extension_per_inline_implementor`

**test** · `private` · [lines 14–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L14-L25)

```rust
fn an_interface_target_becomes_one_extension_per_inline_implementor()
```

*test; its name states the checked behavior.*

**Calls** (1): [`expand_source`](clojure-analyzer-tests-unit-protocol_interfaces-mod_rs)  

### `a_direct_implementation_keeps_precedence_per_protocol`

**test** · `private` · [lines 28–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L28-L36)

```rust
fn a_direct_implementation_keeps_precedence_per_protocol()
```

*test; its name states the checked behavior.*

**Calls** (1): [`expand_source`](clojure-analyzer-tests-unit-protocol_interfaces-mod_rs)  

### `records_builtins_and_unimplemented_interfaces_are_handled`

**test** · `private` · [lines 39–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L39-L52)

```rust
fn records_builtins_and_unimplemented_interfaces_are_handled()
```

*test; its name states the checked behavior.*

**Calls** (1): [`expand_source`](clojure-analyzer-tests-unit-protocol_interfaces-mod_rs)  

### `a_record_implementing_only_through_extend_type_is_not_reached`

**test** · `private` · [lines 55–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L55-L62)

```rust
fn a_record_implementing_only_through_extend_type_is_not_reached()
```

*test; its name states the checked behavior.*

**Calls** (1): [`expand_source`](clojure-analyzer-tests-unit-protocol_interfaces-mod_rs)
