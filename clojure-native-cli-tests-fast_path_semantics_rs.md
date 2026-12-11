# `src/compiler/clojure-native-cli/tests/fast_path_semantics.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [fast_path_semantics.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs) · **Language:** Rust · **Lines:** 96 · **Functions:** 1 (1 documented)

## Overview

Semantic contracts of inline fast paths from the pre-release performance
audit (#651).

Each fixture exercises the fast path and the values it must hand to the
complete runtime slow path. The expected output was produced by
Clojure/JVM 1.12.5 from the same fixture, and every program also runs under
`CLJN_GC_STRESS=1`.

## At a glance

- **Defines:** 1 fn, 4 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L17) | fn | `assert_matches_jvm` | Builds `program` and asserts that it prints `expected` with and without GC stress. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L54) | test | `fixnum_literal_and_dynamic_equality_match_jvm` | *test; its name states the checked behavior* |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L65) | test | `str_reuses_strings_and_keeps_jvm_text` | *test; its name states the checked behavior* |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L76) | test | `short_vector_literals_keep_order_effects_and_persistence` | *test; its name states the checked behavior* |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L87) | test | `interned_keywords_and_inline_text_keep_jvm_identity` | *test; its name states the checked behavior* |

## Items

### `assert_matches_jvm`

**fn** · `private` · [lines 17–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L17-L51)

```rust
fn assert_matches_jvm(name: &str, program: &str, expected: &str)
```

Builds `program` and asserts that it prints `expected` with and without GC
stress.

#### Panics

Panics when the build or a run fails, or the output differs.

**Exercised by tests** (4): `fixnum_literal_and_dynamic_equality_match_jvm` in [fast_path_semantics.rs](clojure-native-cli-tests-fast_path_semantics_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L57)), `str_reuses_strings_and_keeps_jvm_text` in [fast_path_semantics.rs](clojure-native-cli-tests-fast_path_semantics_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L68)), `short_vector_literals_keep_order_effects_and_persistence` in [fast_path_semantics.rs](clojure-native-cli-tests-fast_path_semantics_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L79)), `interned_keywords_and_inline_text_keep_jvm_identity` in [fast_path_semantics.rs](clojure-native-cli-tests-fast_path_semantics_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L91))  

### `fixnum_literal_and_dynamic_equality_match_jvm`

**test** · `private` · [lines 54–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L54-L62)

```rust
fn fixnum_literal_and_dynamic_equality_match_jvm()
```

*test; its name states the checked behavior.*

**Calls** (1): [`assert_matches_jvm`](clojure-native-cli-tests-fast_path_semantics_rs)  

### `str_reuses_strings_and_keeps_jvm_text`

**test** · `private` · [lines 65–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L65-L73)

```rust
fn str_reuses_strings_and_keeps_jvm_text()
```

*test; its name states the checked behavior.*

**Calls** (1): [`assert_matches_jvm`](clojure-native-cli-tests-fast_path_semantics_rs)  

### `short_vector_literals_keep_order_effects_and_persistence`

**test** · `private` · [lines 76–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L76-L84)

```rust
fn short_vector_literals_keep_order_effects_and_persistence()
```

*test; its name states the checked behavior.*

**Calls** (1): [`assert_matches_jvm`](clojure-native-cli-tests-fast_path_semantics_rs)  

### `interned_keywords_and_inline_text_keep_jvm_identity`

**test** · `private` · [lines 87–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/fast_path_semantics.rs#L87-L96)

```rust
fn interned_keywords_and_inline_text_keep_jvm_identity()
```

*test; its name states the checked behavior.*

**Calls** (1): [`assert_matches_jvm`](clojure-native-cli-tests-fast_path_semantics_rs)
