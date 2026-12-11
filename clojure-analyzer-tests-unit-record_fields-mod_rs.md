# `src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/record_fields](clojure-analyzer-tests-unit-record_fields) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs) · **Language:** Rust · **Lines:** 37 · **Functions:** 1 (0 documented)

## Overview

Unit tests for record_fields.rs.

## At a glance

- **Defines:** 1 fn, 3 test
- **Depends on:** [record_fields.rs](clojure-analyzer-src-record_fields_rs) (3), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (1), [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L6) | fn | `fields` | *undocumented* |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L14) | test | `a_zero_argument_member_named_like_a_record_field_reads_it` | *test; its name states the checked behavior* |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L20) | test | `other_members_arities_and_host_methods_are_not_field_reads` | *test; its name states the checked behavior* |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L28) | test | `the_read_passes_the_target_and_the_field_keyword` | *test; its name states the checked behavior* |

## Items

### `fields`

**fn** · `private` · [lines 6–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L6-L11)

```rust
fn fields() -> HashSet<String>
```

*undocumented.*

**Calls** (2): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (2): `a_zero_argument_member_named_like_a_record_field_reads_it` in [mod.rs](clojure-analyzer-tests-unit-record_fields-mod_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L15)), `other_members_arities_and_host_methods_are_not_field_reads` in [mod.rs](clojure-analyzer-tests-unit-record_fields-mod_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L21))  

### `a_zero_argument_member_named_like_a_record_field_reads_it`

**test** · `private` · [lines 14–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L14-L17)

```rust
fn a_zero_argument_member_named_like_a_record_field_reads_it()
```

*test; its name states the checked behavior.*

**Calls** (2): [`reads_record_field`](clojure-analyzer-src-record_fields_rs), [`fields`](clojure-analyzer-tests-unit-record_fields-mod_rs)  

### `other_members_arities_and_host_methods_are_not_field_reads`

**test** · `private` · [lines 20–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L20-L25)

```rust
fn other_members_arities_and_host_methods_are_not_field_reads()
```

*test; its name states the checked behavior.*

**Calls** (2): [`reads_record_field`](clojure-analyzer-src-record_fields_rs), [`fields`](clojure-analyzer-tests-unit-record_fields-mod_rs)  

### `the_read_passes_the_target_and_the_field_keyword`

**test** · `private` · [lines 28–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L28-L37)

```rust
fn the_read_passes_the_target_and_the_field_keyword()
```

*test; its name states the checked behavior.*

**Calls** (2): [`field_read`](clojure-analyzer-src-record_fields_rs), [`read_all`](clojure-reader-src-lib_rs)
