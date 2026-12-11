# `src/compiler/clojure-native-cli/tests/slf4j_provider.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [slf4j_provider.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/slf4j_provider.rs) · **Language:** Rust · **Lines:** 128 · **Functions:** 2 (2 documented)

## Overview

The native slf4j provider (#367).

The behavior shared with slf4j-simple 2.0.17 under the default level is
covered by the conformance case `e.java_interop.slf4j_logger_mdc`; these tests
cover the native-only contracts: the `CLJN_LOG_LEVEL` threshold, a Throwable
printed without frames, the unsupported slf4j format arguments, and the
reflection and array stubs that `maybe-init-java-util-log` compiles against.

## At a glance

- **Defines:** 2 fn, 4 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/slf4j_provider.rs#L13) | fn | `build` | Builds `source` in an isolated directory and returns the executable path. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/slf4j_provider.rs#L35) | fn | `run` | Runs `app` with `CLJN_LOG_LEVEL` set to `level` (unset for `None`) and returns its success, stdout and stderr. |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/slf4j_provider.rs#L56) | test | `the_threshold_comes_from_cljn_log_level` | *test; its name states the checked behavior* |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/slf4j_provider.rs#L83) | test | `a_throwable_prints_its_text_without_frames` | *test; its name states the checked behavior* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/slf4j_provider.rs#L98) | test | `format_arguments_and_foreign_receivers_are_unsupported` | *test; its name states the checked behavior* |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/slf4j_provider.rs#L112) | test | `reflection_and_arrays_throw_catchable_unsupported_errors` | *test; its name states the checked behavior* |

## Items

### `build`

**fn** · `private` · [lines 13–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/slf4j_provider.rs#L13-L31)

```rust
fn build(name: &str, source: &str) -> PathBuf
```

Builds `source` in an isolated directory and returns the executable path.

### `run`

**fn** · `private` · [lines 35–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/slf4j_provider.rs#L35-L47)

```rust
fn run(app: &PathBuf, level: Option<&str>) -> (bool, String, String)
```

Runs `app` with `CLJN_LOG_LEVEL` set to `level` (unset for `None`) and
returns its success, stdout and stderr.

### `the_threshold_comes_from_cljn_log_level`

**test** · `private` · [lines 56–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/slf4j_provider.rs#L56-L80)

```rust
fn the_threshold_comes_from_cljn_log_level()
```

*test; its name states the checked behavior.*

### `a_throwable_prints_its_text_without_frames`

**test** · `private` · [lines 83–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/slf4j_provider.rs#L83-L95)

```rust
fn a_throwable_prints_its_text_without_frames()
```

*test; its name states the checked behavior.*

### `format_arguments_and_foreign_receivers_are_unsupported`

**test** · `private` · [lines 98–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/slf4j_provider.rs#L98-L109)

```rust
fn format_arguments_and_foreign_receivers_are_unsupported()
```

*test; its name states the checked behavior.*

### `reflection_and_arrays_throw_catchable_unsupported_errors`

**test** · `private` · [lines 112–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/slf4j_provider.rs#L112-L128)

```rust
fn reflection_and_arrays_throw_catchable_unsupported_errors()
```

*test; its name states the checked behavior.*
