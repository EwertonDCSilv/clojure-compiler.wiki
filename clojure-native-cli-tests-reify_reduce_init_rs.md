# `src/compiler/clojure-native-cli/tests/reify_reduce_init.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [reify_reduce_init.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reify_reduce_init.rs) · **Language:** Rust · **Lines:** 63 · **Functions:** 1 (1 documented)

## Overview

Native-only contracts of `reify` (#462).

The JVM-matched results are covered by the conformance case
`b.records_protocols.extend_object_map_reify`; these tests cover the build
diagnostic for an unsupported interface and the catchable error of reducing
a reified `IReduceInit` without an init value.

## At a glance

- **Defines:** 1 fn, 2 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reify_reduce_init.rs#L12) | fn | `build` | Writes `source` to an isolated directory and builds it into `app`. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reify_reduce_init.rs#L28) | test | `reify_of_another_interface_is_a_build_error_naming_it` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reify_reduce_init.rs#L43) | test | `reducing_a_reified_reduce_init_without_init_throws` | *test; its name states the checked behavior* |

## Items

### `build`

**fn** · `private` · [lines 12–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reify_reduce_init.rs#L12-L25)

```rust
fn build(name: &str, source: &str) -> (PathBuf, Output)
```

Writes `source` to an isolated directory and builds it into `app`.

### `reify_of_another_interface_is_a_build_error_naming_it`

**test** · `private` · [lines 28–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reify_reduce_init.rs#L28-L40)

```rust
fn reify_of_another_interface_is_a_build_error_naming_it()
```

*test; its name states the checked behavior.*

### `reducing_a_reified_reduce_init_without_init_throws`

**test** · `private` · [lines 43–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reify_reduce_init.rs#L43-L63)

```rust
fn reducing_a_reified_reduce_init_without_init_throws()
```

*test; its name states the checked behavior.*
