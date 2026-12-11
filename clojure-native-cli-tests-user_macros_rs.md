# `src/compiler/clojure-native-cli/tests/user_macros.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [user_macros.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/user_macros.rs) · **Language:** Rust · **Lines:** 114 · **Functions:** 2 (2 documented)

## Overview

Build-time expansion of same-namespace user macros (#212, ADR-0004).

The expected output was produced by Clojure/JVM 1.12.5 from the same fixture.

## At a glance

- **Defines:** 2 fn, 3 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/user_macros.rs#L12) | fn | `scratch` | Creates an isolated scratch directory for one test. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/user_macros.rs#L20) | fn | `build` | Builds `source` as `main.clj` inside `dir` and returns the compiler output. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/user_macros.rs#L33) | test | `local_macros_expand_at_build_time_and_match_jvm_output` | *test; its name states the checked behavior* |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/user_macros.rs#L61) | test | `failing_unbounded_unrepresentable_and_malformed_macros_report_diagnostics` | *test; its name states the checked behavior* |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/user_macros.rs#L94) | test | `a_skipped_build_time_definition_reports_its_reason` | *test; its name states the checked behavior* |

## Items

### `scratch`

**fn** · `private` · [lines 12–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/user_macros.rs#L12-L17)

```rust
fn scratch(name: &str) -> PathBuf
```

Creates an isolated scratch directory for one test.

### `build`

**fn** · `private` · [lines 20–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/user_macros.rs#L20-L30)

```rust
fn build(dir: &Path, source: &str) -> Output
```

Builds `source` as `main.clj` inside `dir` and returns the compiler output.

### `local_macros_expand_at_build_time_and_match_jvm_output`

**test** · `private` · [lines 33–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/user_macros.rs#L33-L58)

```rust
fn local_macros_expand_at_build_time_and_match_jvm_output()
```

*test; its name states the checked behavior.*

### `failing_unbounded_unrepresentable_and_malformed_macros_report_diagnostics`

**test** · `private` · [lines 61–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/user_macros.rs#L61-L91)

```rust
fn failing_unbounded_unrepresentable_and_malformed_macros_report_diagnostics()
```

*test; its name states the checked behavior.*

### `a_skipped_build_time_definition_reports_its_reason`

**test** · `private` · [lines 94–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/user_macros.rs#L94-L114)

```rust
fn a_skipped_build_time_definition_reports_its_reason()
```

*test; its name states the checked behavior.*
