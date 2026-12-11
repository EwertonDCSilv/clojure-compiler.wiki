# `src/compiler/clojure-native-cli/tests/qualified_core.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [qualified_core.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/qualified_core.rs) · **Language:** Rust · **Lines:** 82 · **Functions:** 2 (2 documented)

## Overview

`clojure.core`-qualified names compile like their unqualified spelling (#218).

Syntax quote qualifies every core reference, so macro output depends on this.
The expected output was produced by Clojure/JVM 1.12.5 from the same fixture.

## At a glance

- **Defines:** 2 fn, 2 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/qualified_core.rs#L13) | fn | `scratch` | Creates an isolated scratch directory for one test. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/qualified_core.rs#L22) | fn | `build` | Builds `source` as `main.clj` inside `dir` and returns the compiler output. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/qualified_core.rs#L35) | test | `qualified_core_forms_prims_and_values_match_jvm_output` | *test; its name states the checked behavior* |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/qualified_core.rs#L63) | test | `unknown_qualified_core_names_and_other_namespaces_keep_their_errors` | *test; its name states the checked behavior* |

## Items

### `scratch`

**fn** · `private` · [lines 13–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/qualified_core.rs#L13-L19)

```rust
fn scratch(name: &str) -> PathBuf
```

Creates an isolated scratch directory for one test.

### `build`

**fn** · `private` · [lines 22–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/qualified_core.rs#L22-L32)

```rust
fn build(dir: &Path, source: &str) -> Output
```

Builds `source` as `main.clj` inside `dir` and returns the compiler output.

### `qualified_core_forms_prims_and_values_match_jvm_output`

**test** · `private` · [lines 35–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/qualified_core.rs#L35-L60)

```rust
fn qualified_core_forms_prims_and_values_match_jvm_output()
```

*test; its name states the checked behavior.*

### `unknown_qualified_core_names_and_other_namespaces_keep_their_errors`

**test** · `private` · [lines 63–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/qualified_core.rs#L63-L82)

```rust
fn unknown_qualified_core_names_and_other_namespaces_keep_their_errors()
```

*test; its name states the checked behavior.*
