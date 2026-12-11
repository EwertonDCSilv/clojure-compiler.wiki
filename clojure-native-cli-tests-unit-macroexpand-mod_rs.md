# `src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests/unit/macroexpand](clojure-native-cli-tests-unit-macroexpand) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs) · **Language:** Rust · **Lines:** 136 · **Functions:** 2 (0 documented)

## Overview

Unit tests for macroexpand.rs.

## At a glance

- **Defines:** 2 fn, 9 test
- **Depends on:** [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) (4), [context.rs](clojure-reader-src-context_rs) (4), [lib.rs](clojure-span-src-lib_rs) (4), [lib.rs](clojure-value-src-lib_rs) (4), [lib.rs](clojure-syntax-src-lib_rs) (2), [definition.rs](clojure-native-cli-src-macroexpand-definition_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L5) | fn | `read` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L10) | fn | `expanded` | *undocumented* |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L20) | test | `namespaces_without_macros_pass_through_unchanged` | *test; its name states the checked behavior* |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L26) | test | `defmacro_is_removed_and_calls_expand_with_the_call_span` | *test; its name states the checked behavior* |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L40) | test | `quoted_forms_and_other_namespaces_are_not_expanded` | *test; its name states the checked behavior* |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L46) | test | `macros_are_local_to_the_namespace_that_defines_them` | *test; its name states the checked behavior* |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L52) | test | `form_env_helpers_and_nested_expansion_are_available` | *test; its name states the checked behavior* |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L60) | test | `failures_name_skipped_helpers` | *test; its name states the checked behavior* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L72) | test | `defmacro_parsing_accepts_docstrings_attribute_maps_and_arities` | *test; its name states the checked behavior* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L98) | test | `each_source_file_starts_in_user_even_after_another_namespace` | *test; its name states the checked behavior* |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L122) | test | `threading_forms_thread_before_their_user_macro_steps_expand` | *test; its name states the checked behavior* |

## Items

### `read`

**fn** · `private` · [lines 5–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L5-L8)

```rust
fn read(source: &str) -> Vec<SForm>
```

*undocumented.*

**Calls** (3): [`Resolver`](clojure-reader-src-context_rs), [`with_clojure_core`](clojure-reader-src-context_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `expanded`

**fn** · `private` · [lines 10–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L10-L17)

```rust
fn expanded(source: &str) -> String
```

*undocumented.*

**Calls** (3): [`expand_user_macros`](clojure-native-cli-src-macroexpand_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `namespaces_without_macros_pass_through_unchanged`

**test** · `private` · [lines 20–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L20-L23)

```rust
fn namespaces_without_macros_pass_through_unchanged()
```

*test; its name states the checked behavior.*

### `defmacro_is_removed_and_calls_expand_with_the_call_span`

**test** · `private` · [lines 26–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L26-L37)

```rust
fn defmacro_is_removed_and_calls_expand_with_the_call_span()
```

*test; its name states the checked behavior.*

**Calls** (4): [`expand_user_macros`](clojure-native-cli-src-macroexpand_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs)  

### `quoted_forms_and_other_namespaces_are_not_expanded`

**test** · `private` · [lines 40–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L40-L43)

```rust
fn quoted_forms_and_other_namespaces_are_not_expanded()
```

*test; its name states the checked behavior.*

### `macros_are_local_to_the_namespace_that_defines_them`

**test** · `private` · [lines 46–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L46-L49)

```rust
fn macros_are_local_to_the_namespace_that_defines_them()
```

*test; its name states the checked behavior.*

### `form_env_helpers_and_nested_expansion_are_available`

**test** · `private` · [lines 52–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L52-L57)

```rust
fn form_env_helpers_and_nested_expansion_are_available()
```

*test; its name states the checked behavior.*

### `failures_name_skipped_helpers`

**test** · `private` · [lines 60–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L60-L69)

```rust
fn failures_name_skipped_helpers()
```

*test; its name states the checked behavior.*

**Calls** (2): [`expand_user_macros`](clojure-native-cli-src-macroexpand_rs), [`iter`](clojure-value-src-lib_rs)  

### `defmacro_parsing_accepts_docstrings_attribute_maps_and_arities`

**test** · `private` · [lines 72–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L72-L95)

```rust
fn defmacro_parsing_accepts_docstrings_attribute_maps_and_arities()
```

*test; its name states the checked behavior.*

**Calls** (2): [`parse_defmacro`](clojure-native-cli-src-macroexpand-definition_rs), [`map`](clojure-span-src-lib_rs)  

### `each_source_file_starts_in_user_even_after_another_namespace`

**test** · `private` · [lines 98–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L98-L119)

```rust
fn each_source_file_starts_in_user_even_after_another_namespace()
```

*test; its name states the checked behavior.*

**Calls** (5): [`expand_user_macros`](clojure-native-cli-src-macroexpand_rs), [`Resolver`](clojure-reader-src-context_rs), [`with_clojure_core`](clojure-reader-src-context_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `threading_forms_thread_before_their_user_macro_steps_expand`

**test** · `private` · [lines 122–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L122-L136)

```rust
fn threading_forms_thread_before_their_user_macro_steps_expand()
```

*test; its name states the checked behavior.*
