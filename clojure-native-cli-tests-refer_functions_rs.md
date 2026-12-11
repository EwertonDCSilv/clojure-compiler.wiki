# `src/compiler/clojure-native-cli/tests/refer_functions.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [refer_functions.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/refer_functions.rs) · **Language:** Rust · **Lines:** 77 · **Functions:** 2 (2 documented)

## Overview

`:refer`, `:refer :all` and `:use ... :only` of functions and vars (#244).

Referred names resolve after the namespace's own definitions and before
`clojure.core`, as on the JVM. The expected output was produced by
Clojure/JVM 1.12.5 with the fixture directory on the classpath.

## At a glance

- **Defines:** 2 fn, 2 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/refer_functions.rs#L17) | fn | `project` | Writes the library tree and `main` into an isolated project directory. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/refer_functions.rs#L29) | fn | `build` | Builds `main.clj` of `dir` into `dir/app`. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/refer_functions.rs#L40) | test | `referred_functions_and_vars_resolve_like_the_jvm` | *test; its name states the checked behavior* |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/refer_functions.rs#L68) | test | `a_referred_name_the_target_does_not_define_is_diagnosed` | *test; its name states the checked behavior* |

## Items

### `project`

**fn** · `private` · [lines 17–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/refer_functions.rs#L17-L26)

```rust
fn project(name: &str, main: &str) -> PathBuf
```

Writes the library tree and `main` into an isolated project directory.

### `build`

**fn** · `private` · [lines 29–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/refer_functions.rs#L29-L37)

```rust
fn build(dir: &Path) -> Output
```

Builds `main.clj` of `dir` into `dir/app`.

### `referred_functions_and_vars_resolve_like_the_jvm`

**test** · `private` · [lines 40–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/refer_functions.rs#L40-L65)

```rust
fn referred_functions_and_vars_resolve_like_the_jvm()
```

*test; its name states the checked behavior.*

### `a_referred_name_the_target_does_not_define_is_diagnosed`

**test** · `private` · [lines 68–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/refer_functions.rs#L68-L77)

```rust
fn a_referred_name_the_target_does_not_define_is_diagnosed()
```

*test; its name states the checked behavior.*
