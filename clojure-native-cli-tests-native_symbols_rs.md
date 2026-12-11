# `src/compiler/clojure-native-cli/tests/native_symbols.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [native_symbols.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/native_symbols.rs) · **Language:** Rust · **Lines:** 83 · **Functions:** 2 (2 documented)

## Overview

Native symbol values and `quote` of constant data (#214).

The expected output was produced by Clojure/JVM 1.12.5 from the same fixture.

## At a glance

- **Defines:** 2 fn, 2 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/native_symbols.rs#L12) | fn | `scratch` | Creates an isolated scratch directory for one test. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/native_symbols.rs#L21) | fn | `build` | Builds `source` as `main.clj` inside `dir` and returns the compiler output. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/native_symbols.rs#L34) | test | `quoted_data_and_symbol_functions_match_jvm_output_with_and_without_gc_stress` | *test; its name states the checked behavior* |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/native_symbols.rs#L62) | test | `quoted_regex_and_wrong_symbol_arities_report_diagnostics` | *test; its name states the checked behavior* |

## Items

### `scratch`

**fn** · `private` · [lines 12–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/native_symbols.rs#L12-L18)

```rust
fn scratch(name: &str) -> PathBuf
```

Creates an isolated scratch directory for one test.

### `build`

**fn** · `private` · [lines 21–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/native_symbols.rs#L21-L31)

```rust
fn build(dir: &Path, source: &str) -> Output
```

Builds `source` as `main.clj` inside `dir` and returns the compiler output.

### `quoted_data_and_symbol_functions_match_jvm_output_with_and_without_gc_stress`

**test** · `private` · [lines 34–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/native_symbols.rs#L34-L59)

```rust
fn quoted_data_and_symbol_functions_match_jvm_output_with_and_without_gc_stress()
```

*test; its name states the checked behavior.*

### `quoted_regex_and_wrong_symbol_arities_report_diagnostics`

**test** · `private` · [lines 62–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/native_symbols.rs#L62-L83)

```rust
fn quoted_regex_and_wrong_symbol_arities_report_diagnostics()
```

*test; its name states the checked behavior.*
