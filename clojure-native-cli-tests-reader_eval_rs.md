# `src/compiler/clojure-native-cli/tests/reader_eval.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [reader_eval.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reader_eval.rs) · **Language:** Rust · **Lines:** 60 · **Functions:** 2 (2 documented)

## Overview

Reader-eval `#=` is a security boundary: building or reading a source that
contains it fails with E0032, and the embedded form never runs.

## At a glance

- **Defines:** 2 fn, 2 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reader_eval.rs#L10) | fn | `write_source` | Writes a source whose `#=` form would create `marker` if it were evaluated. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reader_eval.rs#L25) | fn | `assert_rejected` | Asserts the E0032 diagnostic at `#=` (line 2, column 8) and no side effect. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reader_eval.rs#L37) | test | `building_reader_eval_fails_without_running_the_form` | *test; its name states the checked behavior* |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reader_eval.rs#L52) | test | `reading_reader_eval_fails_without_running_the_form` | *test; its name states the checked behavior* |

## Items

### `write_source`

**fn** · `private` · [lines 10–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reader_eval.rs#L10-L22)

```rust
fn write_source(name: &str) -> (PathBuf, PathBuf)
```

Writes a source whose `#=` form would create `marker` if it were evaluated.

Returns the source path and the marker path inside a fresh directory.

### `assert_rejected`

**fn** · `private` · [lines 25–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reader_eval.rs#L25-L34)

```rust
fn assert_rejected(output: &Output, path: &Path, marker: &Path)
```

Asserts the E0032 diagnostic at `#=` (line 2, column 8) and no side effect.

**Exercised by tests** (2): `building_reader_eval_fails_without_running_the_form` in [reader_eval.rs](clojure-native-cli-tests-reader_eval_rs) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reader_eval.rs#L47)), `reading_reader_eval_fails_without_running_the_form` in [reader_eval.rs](clojure-native-cli-tests-reader_eval_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reader_eval.rs#L59))  

### `building_reader_eval_fails_without_running_the_form`

**test** · `private` · [lines 37–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reader_eval.rs#L37-L49)

```rust
fn building_reader_eval_fails_without_running_the_form()
```

*test; its name states the checked behavior.*

**Calls** (1): [`assert_rejected`](clojure-native-cli-tests-reader_eval_rs)  

### `reading_reader_eval_fails_without_running_the_form`

**test** · `private` · [lines 52–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/reader_eval.rs#L52-L60)

```rust
fn reading_reader_eval_fails_without_running_the_form()
```

*test; its name states the checked behavior.*

**Calls** (1): [`assert_rejected`](clojure-native-cli-tests-reader_eval_rs)
