# `src/compiler/clojure-native-cli/tests/unit/main/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests/unit/main](clojure-native-cli-tests-unit-main) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/main/mod.rs) · **Language:** Rust · **Lines:** 29 · **Functions:** 1 (0 documented)

## Overview

Unit tests for main.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/main/mod.rs#L5) | fn | `read` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/main/mod.rs#L10) | test | `implicit_builtin_requires_walk_nested_forms_once_in_source_order` | *test; its name states the checked behavior* |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/main/mod.rs#L25) | test | `implicit_builtin_requires_ignores_unbundled_namespaces` | *test; its name states the checked behavior* |

## Items

### `read`

**fn** · `private` · [lines 5–7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/main/mod.rs#L5-L7)

```rust
fn read(source: &str) -> Vec<clojure_syntax::SForm>
```

*undocumented.*

### `implicit_builtin_requires_walk_nested_forms_once_in_source_order`

**test** · `private` · [lines 10–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/main/mod.rs#L10-L22)

```rust
fn implicit_builtin_requires_walk_nested_forms_once_in_source_order()
```

*test; its name states the checked behavior.*

### `implicit_builtin_requires_ignores_unbundled_namespaces`

**test** · `private` · [lines 25–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/main/mod.rs#L25-L29)

```rust
fn implicit_builtin_requires_ignores_unbundled_namespaces()
```

*test; its name states the checked behavior.*
