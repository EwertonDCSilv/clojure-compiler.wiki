# `src/compiler/clojure-native-cli/tests/buildtime_config.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [buildtime_config.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/buildtime_config.rs) · **Language:** Rust · **Lines:** 75 · **Functions:** 3 (2 documented)

## Overview

Build-time configuration read by user macros (#268).

The `noisy` macro reads a JVM property and an environment variable while the
build expands, as `io.pedestal.internal/*suppress?*` does. The expected output was produced by Clojure/JVM 1.12.5
with the variable unset.

## At a glance

- **Defines:** 3 fn, 1 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/buildtime_config.rs#L16) | fn | `project` | Writes the library tree and `main` into an isolated project directory. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/buildtime_config.rs#L26) | fn | `build` | Builds `main.clj` of `dir` into `dir/app` with `flag` as the build environment. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/buildtime_config.rs#L40) | fn | `run` | *undocumented* |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/buildtime_config.rs#L51) | test | `macros_read_configuration_from_the_build_environment` | *test; its name states the checked behavior* |

## Items

### `project`

**fn** · `private` · [lines 16–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/buildtime_config.rs#L16-L23)

```rust
fn project(name: &str) -> PathBuf
```

Writes the library tree and `main` into an isolated project directory.

### `build`

**fn** · `private` · [lines 26–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/buildtime_config.rs#L26-L38)

```rust
fn build(dir: &Path, flag: Option<&str>) -> Output
```

Builds `main.clj` of `dir` into `dir/app` with `flag` as the build environment.

### `run`

**fn** · `private` · [lines 40–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/buildtime_config.rs#L40-L48)

```rust
fn run(dir: &Path) -> String
```

*undocumented.*

### `macros_read_configuration_from_the_build_environment`

**test** · `private` · [lines 51–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/buildtime_config.rs#L51-L75)

```rust
fn macros_read_configuration_from_the_build_environment()
```

*test; its name states the checked behavior.*
