# `src/compiler/clojure-native-cli/tests/ns_macros.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [ns_macros.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ns_macros.rs) · **Language:** Rust · **Lines:** 61 · **Functions:** 2 (2 documented)

## Overview

`*ns*`, `ns-name` and `dissoc` in build-time macros (#256).

As on the JVM, `*ns*` names the namespace being compiled while a macro expands,
not the namespace that defines the macro. The expected output was produced by
Clojure/JVM 1.12.5 with the fixture directory on the classpath.

## At a glance

- **Defines:** 2 fn, 1 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ns_macros.rs#L15) | fn | `project` | Writes the library tree and `main` into an isolated project directory. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ns_macros.rs#L25) | fn | `build` | Builds `main.clj` of `dir` into `dir/app`. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ns_macros.rs#L36) | test | `star_ns_is_the_namespace_being_compiled` | *test; its name states the checked behavior* |

## Items

### `project`

**fn** · `private` · [lines 15–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ns_macros.rs#L15-L22)

```rust
fn project() -> PathBuf
```

Writes the library tree and `main` into an isolated project directory.

### `build`

**fn** · `private` · [lines 25–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ns_macros.rs#L25-L33)

```rust
fn build(dir: &Path) -> Output
```

Builds `main.clj` of `dir` into `dir/app`.

### `star_ns_is_the_namespace_being_compiled`

**test** · `private` · [lines 36–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ns_macros.rs#L36-L61)

```rust
fn star_ns_is_the_namespace_being_compiled()
```

*test; its name states the checked behavior.*
