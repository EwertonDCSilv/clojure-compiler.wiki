# `src/compiler/clojure-native-cli/tests/unit/resources/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests/unit/resources](clojure-native-cli-tests-unit-resources) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs) · **Language:** Rust · **Lines:** 116 · **Functions:** 3 (0 documented)

## Overview

Unit tests for resources.rs.

## At a glance

- **Defines:** 3 fn, 6 test
- **Depends on:** [resources.rs](clojure-native-cli-src-resources_rs) (7), [lib.rs](clojure-span-src-lib_rs) (4), [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-value-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L10) | fn | `new` | *undocumented* |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L22) | fn | `file` | *undocumented* |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L31) | fn | `drop` | *undocumented* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L37) | test | `string_literals_escape_only_backslash_and_quote` | *test; its name states the checked behavior* |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L44) | test | `generated_form_reads_back_as_the_resource_map` | *test; its name states the checked behavior* |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L63) | test | `names_are_relative_slash_separated_paths` | *test; its name states the checked behavior* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L72) | test | `the_first_root_wins_and_empty_roots_generate_no_form` | *test; its name states the checked behavior* |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L90) | test | `missing_roots_and_binary_files_are_rejected` | *test; its name states the checked behavior* |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L103) | test | `symlinks_to_files_are_followed_and_to_directories_skipped` | *test; its name states the checked behavior* |

## Items

### `new`

**fn** · `private` · [lines 10–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L10-L20)

```rust
fn new() -> Self
```

*undocumented.*

### `file`

**fn** · `private` · [lines 22–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L22-L27)

```rust
fn file(&self, relative: &str, bytes: &[u8]) -> PathBuf
```

*undocumented.*

### `drop`

**fn** · `private` · [lines 31–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L31-L33)

```rust
fn drop(&mut self)
```

*undocumented.*

### `string_literals_escape_only_backslash_and_quote`

**test** · `private` · [lines 37–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L37-L41)

```rust
fn string_literals_escape_only_backslash_and_quote()
```

*test; its name states the checked behavior.*

**Calls** (1): [`string_literal`](clojure-native-cli-src-resources_rs)  

### `generated_form_reads_back_as_the_resource_map`

**test** · `private` · [lines 44–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L44-L60)

```rust
fn generated_form_reads_back_as_the_resource_map()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Resources`](clojure-native-cli-src-resources_rs), [`init_source`](clojure-native-cli-src-resources_rs), [`read_all`](clojure-reader-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs)  

### `names_are_relative_slash_separated_paths`

**test** · `private` · [lines 63–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L63-L69)

```rust
fn names_are_relative_slash_separated_paths()
```

*test; its name states the checked behavior.*

**Calls** (1): [`resource_name`](clojure-native-cli-src-resources_rs)  

### `the_first_root_wins_and_empty_roots_generate_no_form`

**test** · `private` · [lines 72–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L72-L87)

```rust
fn the_first_root_wins_and_empty_roots_generate_no_form()
```

*test; its name states the checked behavior.*

**Calls** (3): [`resource_forms`](clojure-native-cli-src-resources_rs), [`SourceMap`](clojure-span-src-lib_rs), [`empty`](clojure-value-src-lib_rs)  

### `missing_roots_and_binary_files_are_rejected`

**test** · `private` · [lines 90–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L90-L99)

```rust
fn missing_roots_and_binary_files_are_rejected()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_root`](clojure-native-cli-src-resources_rs)  

### `symlinks_to_files_are_followed_and_to_directories_skipped`

**test** · `private` · [lines 103–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L103-L116)

```rust
fn symlinks_to_files_are_followed_and_to_directories_skipped()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_root`](clojure-native-cli-src-resources_rs), [`map`](clojure-span-src-lib_rs)
