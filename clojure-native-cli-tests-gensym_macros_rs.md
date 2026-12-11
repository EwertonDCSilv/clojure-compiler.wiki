# `src/compiler/clojure-native-cli/tests/gensym_macros.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [gensym_macros.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gensym_macros.rs) · **Language:** Rust · **Lines:** 65 · **Functions:** 2 (2 documented)

## Overview

`gensym` in build-time macros of several namespaces (#247).

Each namespace expands macros in its own interpreter. `lib.outer/bind-scaled`
passes its generated local to `lib.scale/scale`, which generates another local:
names drawn from per-interpreter counters would collide and make the inner
binding capture the outer one. The expected output was produced by
Clojure/JVM 1.12.5 with the fixture directory on the classpath.

## At a glance

- **Defines:** 2 fn, 1 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gensym_macros.rs#L18) | fn | `project` | Writes the library tree and `main` into an isolated project directory. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gensym_macros.rs#L29) | fn | `build` | Builds `main.clj` of `dir` into `dir/app`. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gensym_macros.rs#L40) | test | `generated_names_stay_distinct_across_namespace_interpreters` | *test; its name states the checked behavior* |

## Items

### `project`

**fn** · `private` · [lines 18–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gensym_macros.rs#L18-L26)

```rust
fn project() -> PathBuf
```

Writes the library tree and `main` into an isolated project directory.

### `build`

**fn** · `private` · [lines 29–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gensym_macros.rs#L29-L37)

```rust
fn build(dir: &Path) -> Output
```

Builds `main.clj` of `dir` into `dir/app`.

### `generated_names_stay_distinct_across_namespace_interpreters`

**test** · `private` · [lines 40–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gensym_macros.rs#L40-L65)

```rust
fn generated_names_stay_distinct_across_namespace_interpreters()
```

*test; its name states the checked behavior.*
