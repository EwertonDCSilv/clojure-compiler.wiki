# `src/compiler/clojure-native-cli/tests/destructuring.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [destructuring.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/destructuring.rs) · **Language:** Rust · **Lines:** 136 · **Functions:** 2 (2 documented)

## Overview

Native sequential destructuring in `let`, `loop`, `fn`, `defn`, and `defn-`.

The expected output of the shared fixture was produced by Clojure/JVM 1.12.5
(`java -cp 'target/benchmark-clojure/clojure-1.12.5/*' clojure.main
tests/fixtures/destructuring/sequential.clj`).

## At a glance

- **Defines:** 2 fn, 3 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/destructuring.rs#L16) | fn | `scratch` | Creates an isolated scratch directory for one test. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/destructuring.rs#L25) | fn | `build` | Builds `source` as `main.clj` inside `dir` and returns the compiler output. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/destructuring.rs#L38) | test | `sequential_patterns_match_jvm_output_with_and_without_gc_stress` | *test; its name states the checked behavior* |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/destructuring.rs#L66) | test | `associative_patterns_and_get_defaults_match_jvm_output_with_and_without_gc_stress` | *test; its name states the checked behavior* |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/destructuring.rs#L94) | test | `malformed_and_unsupported_patterns_report_specific_diagnostics` | *test; its name states the checked behavior* |

## Items

### `scratch`

**fn** · `private` · [lines 16–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/destructuring.rs#L16-L22)

```rust
fn scratch(name: &str) -> PathBuf
```

Creates an isolated scratch directory for one test.

### `build`

**fn** · `private` · [lines 25–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/destructuring.rs#L25-L35)

```rust
fn build(dir: &Path, source: &str) -> Output
```

Builds `source` as `main.clj` inside `dir` and returns the compiler output.

### `sequential_patterns_match_jvm_output_with_and_without_gc_stress`

**test** · `private` · [lines 38–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/destructuring.rs#L38-L63)

```rust
fn sequential_patterns_match_jvm_output_with_and_without_gc_stress()
```

*test; its name states the checked behavior.*

### `associative_patterns_and_get_defaults_match_jvm_output_with_and_without_gc_stress`

**test** · `private` · [lines 66–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/destructuring.rs#L66-L91)

```rust
fn associative_patterns_and_get_defaults_match_jvm_output_with_and_without_gc_stress()
```

*test; its name states the checked behavior.*

### `malformed_and_unsupported_patterns_report_specific_diagnostics`

**test** · `private` · [lines 94–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/destructuring.rs#L94-L136)

```rust
fn malformed_and_unsupported_patterns_report_specific_diagnostics()
```

*test; its name states the checked behavior.*
