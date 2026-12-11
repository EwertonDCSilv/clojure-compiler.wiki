# `src/compiler/clojure-value/tests/unit/lib/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-value/tests/unit/lib](clojure-value-tests-unit-lib) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs) · **Language:** Rust · **Lines:** 200 · **Functions:** 0 (0 documented)

## Overview

Unit tests for lib.rs.

## At a glance

- **Defines:** 11 test
- **Depends on:** [lib.rs](clojure-value-src-lib_rs) (43), [lib.rs](clojure-syntax-src-lib_rs) (6), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L7) | test | `readable_escapes_and_debug_formatting_cover_character_boundaries` | Reader names and escaped strings remain round-trippable in readable output. |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L24) | test | `sequential_equality_is_symmetric_and_characters_compare_by_value` | *test; its name states the checked behavior* |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L34) | test | `truthiness` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L43) | test | `equality` | *test; its name states the checked behavior* |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L53) | test | `printing` | *test; its name states the checked behavior* |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L62) | test | `persistent_list_keeps_count_and_order` | *test; its name states the checked behavior* |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L76) | test | `function_methods_prefer_fixed_arity_then_variadic` | *test; its name states the checked behavior* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L98) | test | `scope_lookup_prefers_latest_local_then_parent` | *test; its name states the checked behavior* |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L116) | test | `type_names_and_callability_cover_runtime_values` | *test; its name states the checked behavior* |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L149) | test | `maps_and_sets_compare_without_insertion_order` | *test; its name states the checked behavior* |
| [166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L166) | test | `printing_covers_collections_functions_and_escapes` | *test; its name states the checked behavior* |

## Items

### `readable_escapes_and_debug_formatting_cover_character_boundaries`

**test** · `private` · [lines 7–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L7-L21)

```rust
fn readable_escapes_and_debug_formatting_cover_character_boundaries()
```

Reader names and escaped strings remain round-trippable in readable output.

**Calls** (4): [`Value`](clojure-value-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs), [`print_str`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `sequential_equality_is_symmetric_and_characters_compare_by_value`

**test** · `private` · [lines 24–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L24-L31)

```rust
fn sequential_equality_is_symmetric_and_characters_compare_by_value()
```

*test; its name states the checked behavior.*

**Calls** (3): [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs)  

### `truthiness`

**test** · `private` · [lines 34–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L34-L40)

```rust
fn truthiness()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Value`](clojure-value-src-lib_rs), [`is_truthy`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `equality`

**test** · `private` · [lines 43–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L43-L50)

```rust
fn equality()
```

*test; its name states the checked behavior.*

**Calls** (3): [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs)  

### `printing`

**test** · `private` · [lines 53–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L53-L59)

```rust
fn printing()
```

*test; its name states the checked behavior.*

**Calls** (6): [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs), [`print_str`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `persistent_list_keeps_count_and_order`

**test** · `private` · [lines 62–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L62-L73)

```rust
fn persistent_list_keeps_count_and_order()
```

*test; its name states the checked behavior.*

**Calls** (4): [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`empty`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `function_methods_prefer_fixed_arity_then_variadic`

**test** · `private` · [lines 76–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L76-L95)

```rust
fn function_methods_prefer_fixed_arity_then_variadic()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Closure`](clojure-value-src-lib_rs), [`method_for`](clojure-value-src-lib_rs)  

### `scope_lookup_prefers_latest_local_then_parent`

**test** · `private` · [lines 98–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L98-L113)

```rust
fn scope_lookup_prefers_latest_local_then_parent()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`child`](clojure-value-src-lib_rs)  

### `type_names_and_callability_cover_runtime_values`

**test** · `private` · [lines 116–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L116-L146)

```rust
fn type_names_and_callability_cover_runtime_values()
```

*test; its name states the checked behavior.*

**Calls** (11): [`map`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`Closure`](clojure-value-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`NativeFn`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`empty`](clojure-value-src-lib_rs), [`is_callable`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `maps_and_sets_compare_without_insertion_order`

**test** · `private` · [lines 149–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L149-L163)

```rust
fn maps_and_sets_compare_without_insertion_order()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `printing_covers_collections_functions_and_escapes`

**test** · `private` · [lines 166–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-value/tests/unit/lib/mod.rs#L166-L200)

```rust
fn printing_covers_collections_functions_and_escapes()
```

*test; its name states the checked behavior.*

**Calls** (8): [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`Closure`](clojure-value-src-lib_rs), [`NativeFn`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs), [`print_str`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)
