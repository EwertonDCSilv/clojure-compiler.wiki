# `src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/top_level](clojure-analyzer-tests-unit-top_level) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs) · **Language:** Rust · **Lines:** 123 · **Functions:** 3 (0 documented)

## Overview

Unit tests for top_level.rs.

## At a glance

- **Defines:** 3 fn, 6 test
- **Depends on:** [top_level.rs](clojure-analyzer-src-top_level_rs) (5), [lib.rs](clojure-reader-src-lib_rs) (5), [lib.rs](clojure-span-src-lib_rs) (5), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L5) | fn | `params` | *undocumented* |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L13) | test | `parse_params_splits_fixed_and_rest_names` | *test; its name states the checked behavior* |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L27) | test | `parse_params_rejects_anything_but_one_name_after_the_rest_marker` | *test; its name states the checked behavior* |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L42) | fn | `defn_arities` | *undocumented* |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L50) | test | `match_defn_skips_docstring_and_attribute_maps` | *test; its name states the checked behavior* |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L68) | test | `protocol_methods_record_every_signature_arity` | *test; its name states the checked behavior* |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L80) | test | `extend_type_joins_arities_of_the_same_method` | *test; its name states the checked behavior* |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L97) | fn | `multi_dispatch` | *undocumented* |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L105) | test | `match_defmulti_skips_docstring_and_attribute_map` | *test; its name states the checked behavior* |

## Items

### `params`

**fn** · `private` · [lines 5–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L5-L10)

```rust
fn params(source: &str) -> Option<(Vec<String>, Option<String>)>
```

*undocumented.*

**Calls** (2): [`parse_params`](clojure-analyzer-src-top_level_rs), [`read_all`](clojure-reader-src-lib_rs)  
**Exercised by tests** (2): `parse_params_splits_fixed_and_rest_names` in [mod.rs](clojure-analyzer-tests-unit-top_level-mod_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L14)), `parse_params_rejects_anything_but_one_name_after_the_rest_marker` in [mod.rs](clojure-analyzer-tests-unit-top_level-mod_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L38))  

### `parse_params_splits_fixed_and_rest_names`

**test** · `private` · [lines 13–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L13-L24)

```rust
fn parse_params_splits_fixed_and_rest_names()
```

*test; its name states the checked behavior.*

**Calls** (1): [`params`](clojure-analyzer-tests-unit-top_level-mod_rs)  

### `parse_params_rejects_anything_but_one_name_after_the_rest_marker`

**test** · `private` · [lines 27–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L27-L40)

```rust
fn parse_params_rejects_anything_but_one_name_after_the_rest_marker()
```

*test; its name states the checked behavior.*

**Calls** (1): [`params`](clojure-analyzer-tests-unit-top_level-mod_rs)  

### `defn_arities`

**fn** · `private` · [lines 42–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L42-L47)

```rust
fn defn_arities(source: &str) -> Option<Vec<usize>>
```

*undocumented.*

**Calls** (5): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`match_defn`](clojure-analyzer-src-top_level_rs), [`read_all`](clojure-reader-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `match_defn_skips_docstring_and_attribute_maps` in [mod.rs](clojure-analyzer-tests-unit-top_level-mod_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L52))  

### `match_defn_skips_docstring_and_attribute_maps`

**test** · `private` · [lines 50–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L50-L65)

```rust
fn match_defn_skips_docstring_and_attribute_maps()
```

*test; its name states the checked behavior.*

**Calls** (1): [`defn_arities`](clojure-analyzer-tests-unit-top_level-mod_rs)  

### `protocol_methods_record_every_signature_arity`

**test** · `private` · [lines 68–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L68-L77)

```rust
fn protocol_methods_record_every_signature_arity()
```

*test; its name states the checked behavior.*

**Calls** (2): [`match_defprotocol`](clojure-analyzer-src-top_level_rs), [`read_all`](clojure-reader-src-lib_rs)  

### `extend_type_joins_arities_of_the_same_method`

**test** · `private` · [lines 80–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L80-L95)

```rust
fn extend_type_joins_arities_of_the_same_method()
```

*test; its name states the checked behavior.*

**Calls** (5): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`match_extend_type`](clojure-analyzer-src-top_level_rs), [`read_all`](clojure-reader-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `multi_dispatch`

**fn** · `private` · [lines 97–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L97-L102)

```rust
fn multi_dispatch(source: &str) -> Option<String>
```

*undocumented.*

**Calls** (3): [`match_defmulti`](clojure-analyzer-src-top_level_rs), [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `match_defmulti_skips_docstring_and_attribute_map` in [mod.rs](clojure-analyzer-tests-unit-top_level-mod_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L107))  

### `match_defmulti_skips_docstring_and_attribute_map`

**test** · `private` · [lines 105–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L105-L123)

```rust
fn match_defmulti_skips_docstring_and_attribute_map()
```

*test; its name states the checked behavior.*

**Calls** (1): [`multi_dispatch`](clojure-analyzer-tests-unit-top_level-mod_rs)
