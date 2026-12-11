# `src/compiler/clojure-native-cli/tests/regex.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [regex.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs) · **Language:** Rust · **Lines:** 145 · **Functions:** 2 (2 documented)

## Overview

CLI regex reading, bootstrap data, and native compilation of regex literals:
a literal in the ADR-0022 dialect builds into a Pattern, and one outside it
or invalid is a build error at the literal (E0150, E0151).

## At a glance

- **Defines:** 2 fn, 5 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L9) | fn | `build` | Builds `source` from an isolated file; returns the build output and the path of the source. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L26) | test | `a_literal_outside_the_dialect_is_e0150_at_the_literal` | *test; its name states the checked behavior* |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L45) | test | `an_invalid_literal_is_e0151` | *test; its name states the checked behavior* |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L57) | test | `regex_can_be_read_evaluated_and_compiled` | *test; its name states the checked behavior* |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L105) | fn | `run` | Builds and runs `source`, returning its stdout; the build and run must succeed. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L122) | test | `a_runtime_pattern_outside_the_dialect_throws_pattern_syntax_exception` | *test; its name states the checked behavior* |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L137) | test | `replacement_errors_have_the_jvm_class_or_an_explicit_kind` | *test; its name states the checked behavior* |

## Items

### `build`

**fn** · `private` · [lines 9–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L9-L23)

```rust
fn build(name: &str, source: &str) -> (Output, std::path::PathBuf)
```

Builds `source` from an isolated file; returns the build output and the
path of the source.

### `a_literal_outside_the_dialect_is_e0150_at_the_literal`

**test** · `private` · [lines 26–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L26-L42)

```rust
fn a_literal_outside_the_dialect_is_e0150_at_the_literal()
```

*test; its name states the checked behavior.*

### `an_invalid_literal_is_e0151`

**test** · `private` · [lines 45–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L45-L54)

```rust
fn an_invalid_literal_is_e0151()
```

*test; its name states the checked behavior.*

### `regex_can_be_read_evaluated_and_compiled`

**test** · `private` · [lines 57–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L57-L102)

```rust
fn regex_can_be_read_evaluated_and_compiled()
```

*test; its name states the checked behavior.*

### `run`

**fn** · `private` · [lines 105–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L105-L119)

```rust
fn run(name: &str, source: &str) -> String
```

Builds and runs `source`, returning its stdout; the build and run must succeed.

### `a_runtime_pattern_outside_the_dialect_throws_pattern_syntax_exception`

**test** · `private` · [lines 122–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L122-L134)

```rust
fn a_runtime_pattern_outside_the_dialect_throws_pattern_syntax_exception()
```

*test; its name states the checked behavior.*

### `replacement_errors_have_the_jvm_class_or_an_explicit_kind`

**test** · `private` · [lines 137–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/regex.rs#L137-L145)

```rust
fn replacement_errors_have_the_jvm_class_or_an_explicit_kind()
```

*test; its name states the checked behavior.*
