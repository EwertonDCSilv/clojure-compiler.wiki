# `src/compiler/clojure-native-cli/tests/jvm_bridge.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [jvm_bridge.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs) · **Language:** Rust · **Lines:** 146 · **Functions:** 3 (3 documented)

## Overview

Generic JVM bridge, `build --jvm-interop` (ADR-0024 amendment, #459).

Native verification must not require Java. The tests that need a JDK
(`javac` and `libjvm`) are `#`ignore``d and run through
`make test-jvm-bridge`. The tests without a JDK run in the default suite.
Expected outputs were produced by Clojure 1.12.5 on the JVM.

## At a glance

- **Defines:** 3 fn, 5 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L41) | fn | `scratch` | A fresh scratch directory named after `name`. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L49) | fn | `build` | Builds `source` in `dir` into `dir/app` with the extra build `flags`. |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L62) | fn | `stdout` | Asserts that `output` succeeded and returns its stdout. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L72) | test | `default_build_keeps_unregistered_classes_as_e0140` | *test; its name states the checked behavior* |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L81) | test | `classpath_without_jvm_interop_is_rejected` | *test; its name states the checked behavior* |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L94) | test | `bridged_program_matches_the_jvm_under_gc_stress` | *test; its name states the checked behavior* |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L108) | test | `recorded_classpath_loads_third_party_classes` | *test; its name states the checked behavior* |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L134) | test | `missing_jvm_is_a_catchable_error` | *test; its name states the checked behavior* |

## Items

### `scratch`

**fn** · `private` · [lines 41–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L41-L46)

```rust
fn scratch(name: &str) -> PathBuf
```

A fresh scratch directory named after `name`.

### `build`

**fn** · `private` · [lines 49–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L49-L59)

```rust
fn build(dir: &Path, source: &str, flags: &[&str]) -> Output
```

Builds `source` in `dir` into `dir/app` with the extra build `flags`.

### `stdout`

**fn** · `private` · [lines 62–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L62-L69)

```rust
fn stdout(output: &Output) -> String
```

Asserts that `output` succeeded and returns its stdout.

**Exercised by tests** (3): `bridged_program_matches_the_jvm_under_gc_stress` in [jvm_bridge.rs](clojure-native-cli-tests-jvm_bridge_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L96)), `recorded_classpath_loads_third_party_classes` in [jvm_bridge.rs](clojure-native-cli-tests-jvm_bridge_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L123)), `missing_jvm_is_a_catchable_error` in [jvm_bridge.rs](clojure-native-cli-tests-jvm_bridge_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L139))  

### `default_build_keeps_unregistered_classes_as_e0140`

**test** · `private` · [lines 72–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L72-L78)

```rust
fn default_build_keeps_unregistered_classes_as_e0140()
```

*test; its name states the checked behavior.*

### `classpath_without_jvm_interop_is_rejected`

**test** · `private` · [lines 81–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L81-L90)

```rust
fn classpath_without_jvm_interop_is_rejected()
```

*test; its name states the checked behavior.*

### `bridged_program_matches_the_jvm_under_gc_stress`

**test** · `private` · [lines 94–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L94-L104)

```rust
fn bridged_program_matches_the_jvm_under_gc_stress()
```

*test; its name states the checked behavior.*

**Calls** (1): [`stdout`](clojure-native-cli-tests-jvm_bridge_rs)  

### `recorded_classpath_loads_third_party_classes`

**test** · `private` · [lines 108–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L108-L146)

```rust
fn recorded_classpath_loads_third_party_classes()
```

*test; its name states the checked behavior.*

**Calls** (1): [`stdout`](clojure-native-cli-tests-jvm_bridge_rs)  

### `missing_jvm_is_a_catchable_error`

**test** · `private` · [lines 134–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/jvm_bridge.rs#L134-L146)

```rust
fn missing_jvm_is_a_catchable_error()
```

*test; its name states the checked behavior.*

**Calls** (1): [`stdout`](clojure-native-cli-tests-jvm_bridge_rs)
