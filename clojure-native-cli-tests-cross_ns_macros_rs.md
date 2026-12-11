# `src/compiler/clojure-native-cli/tests/cross_ns_macros.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [cross_ns_macros.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cross_ns_macros.rs) · **Language:** Rust · **Lines:** 98 · **Functions:** 2 (2 documented)

## Overview

Macros defined in one namespace and used from another (#213, ADR-0004).

The expected output was produced by Clojure/JVM 1.12.5 with the fixture
directory on the classpath.

## At a glance

- **Defines:** 2 fn, 2 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cross_ns_macros.rs#L15) | fn | `project` | Writes the library tree and `main` into an isolated project directory. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cross_ns_macros.rs#L26) | fn | `build` | Builds `main.clj` of `dir` into `dir/app`. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cross_ns_macros.rs#L37) | test | `aliased_qualified_and_referred_macros_expand_in_their_own_namespace` | *test; its name states the checked behavior* |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cross_ns_macros.rs#L65) | test | `private_macros_and_calls_before_definition_are_rejected` | *test; its name states the checked behavior* |

## Items

### `project`

**fn** · `private` · [lines 15–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cross_ns_macros.rs#L15-L23)

```rust
fn project(name: &str, main: &str) -> PathBuf
```

Writes the library tree and `main` into an isolated project directory.

### `build`

**fn** · `private` · [lines 26–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cross_ns_macros.rs#L26-L34)

```rust
fn build(dir: &Path) -> Output
```

Builds `main.clj` of `dir` into `dir/app`.

### `aliased_qualified_and_referred_macros_expand_in_their_own_namespace`

**test** · `private` · [lines 37–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cross_ns_macros.rs#L37-L62)

```rust
fn aliased_qualified_and_referred_macros_expand_in_their_own_namespace()
```

*test; its name states the checked behavior.*

### `private_macros_and_calls_before_definition_are_rejected`

**test** · `private` · [lines 65–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/cross_ns_macros.rs#L65-L98)

```rust
fn private_macros_and_calls_before_definition_are_rejected()
```

*test; its name states the checked behavior.*
