# `src/compiler/clojure-analyzer/tests/unit/records/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/records](clojure-analyzer-tests-unit-records) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs) · **Language:** Rust · **Lines:** 79 · **Functions:** 2 (0 documented)

## Overview

Unit tests for records.rs.

## At a glance

- **Defines:** 2 fn, 6 test
- **Depends on:** [records.rs](clojure-analyzer-src-records_rs) (3), [lib.rs](clojure-span-src-lib_rs) (3), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (2), [lib.rs](clojure-reader-src-lib_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L5) | fn | `split_source` | *undocumented* |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L14) | test | `inline_methods_become_an_extend_type_with_fields_bound` | *test; its name states the checked behavior* |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L25) | test | `plain_records_and_other_forms_are_unchanged` | *test; its name states the checked behavior* |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L32) | fn | `factories` | *undocumented* |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L41) | test | `every_record_gets_a_map_factory_right_after_it` | *test; its name states the checked behavior* |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L53) | test | `a_record_without_fields_gets_a_factory_through_a_qualified_mention` | *test; its name states the checked behavior* |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L65) | test | `unmentioned_factories_are_not_generated` | *test; its name states the checked behavior* |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L73) | test | `records_with_inline_methods_get_their_factory_after_the_plain_record` | *test; its name states the checked behavior* |

## Items

### `split_source`

**fn** · `private` · [lines 5–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L5-L11)

```rust
fn split_source(source: &str) -> Vec<String>
```

*undocumented.*

**Calls** (4): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`split_inline_impls`](clojure-analyzer-src-records_rs), [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (2): `inline_methods_become_an_extend_type_with_fields_bound` in [mod.rs](clojure-analyzer-tests-unit-records-mod_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L16)), `plain_records_and_other_forms_are_unchanged` in [mod.rs](clojure-analyzer-tests-unit-records-mod_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L27))  

### `inline_methods_become_an_extend_type_with_fields_bound`

**test** · `private` · [lines 14–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L14-L22)

```rust
fn inline_methods_become_an_extend_type_with_fields_bound()
```

*test; its name states the checked behavior.*

**Calls** (1): [`split_source`](clojure-analyzer-tests-unit-records-mod_rs)  

### `plain_records_and_other_forms_are_unchanged`

**test** · `private` · [lines 25–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L25-L30)

```rust
fn plain_records_and_other_forms_are_unchanged()
```

*test; its name states the checked behavior.*

**Calls** (1): [`split_source`](clojure-analyzer-tests-unit-records-mod_rs)  

### `factories`

**fn** · `private` · [lines 32–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L32-L38)

```rust
fn factories(source: &str) -> Vec<String>
```

*undocumented.*

**Calls** (5): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`split_inline_impls`](clojure-analyzer-src-records_rs), [`with_map_factories`](clojure-analyzer-src-records_rs), [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (4): `every_record_gets_a_map_factory_right_after_it` in [mod.rs](clojure-analyzer-tests-unit-records-mod_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L43)), `a_record_without_fields_gets_a_factory_through_a_qualified_mention` in [mod.rs](clojure-analyzer-tests-unit-records-mod_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L55)), `unmentioned_factories_are_not_generated` in [mod.rs](clojure-analyzer-tests-unit-records-mod_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L67)), `records_with_inline_methods_get_their_factory_after_the_plain_record` in [mod.rs](clojure-analyzer-tests-unit-records-mod_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L74))  

### `every_record_gets_a_map_factory_right_after_it`

**test** · `private` · [lines 41–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L41-L50)

```rust
fn every_record_gets_a_map_factory_right_after_it()
```

*test; its name states the checked behavior.*

**Calls** (1): [`factories`](clojure-analyzer-tests-unit-records-mod_rs)  

### `a_record_without_fields_gets_a_factory_through_a_qualified_mention`

**test** · `private` · [lines 53–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L53-L62)

```rust
fn a_record_without_fields_gets_a_factory_through_a_qualified_mention()
```

*test; its name states the checked behavior.*

**Calls** (1): [`factories`](clojure-analyzer-tests-unit-records-mod_rs)  

### `unmentioned_factories_are_not_generated`

**test** · `private` · [lines 65–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L65-L70)

```rust
fn unmentioned_factories_are_not_generated()
```

*test; its name states the checked behavior.*

**Calls** (1): [`factories`](clojure-analyzer-tests-unit-records-mod_rs)  

### `records_with_inline_methods_get_their_factory_after_the_plain_record`

**test** · `private` · [lines 73–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L73-L79)

```rust
fn records_with_inline_methods_get_their_factory_after_the_plain_record()
```

*test; its name states the checked behavior.*

**Calls** (2): [`factories`](clojure-analyzer-tests-unit-records-mod_rs), [`len`](clojure-span-src-lib_rs)
