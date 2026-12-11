# `src/compiler/clojure-native-cli/tests/macro_metadata.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [macro_metadata.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/macro_metadata.rs) · **Language:** Rust · **Lines:** 45 · **Functions:** 0 (0 documented)

## Overview

Type hints and array-map in build-time user macros (#246).

The expected output was produced by Clojure/JVM 1.12.5 from the same fixture.

## At a glance

- **Defines:** 1 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/macro_metadata.rs#L11) | test | `hinted_macro_expansions_match_jvm_output_with_and_without_gc_stress` | *test; its name states the checked behavior* |

## Items

### `hinted_macro_expansions_match_jvm_output_with_and_without_gc_stress`

**test** · `private` · [lines 11–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/macro_metadata.rs#L11-L45)

```rust
fn hinted_macro_expansions_match_jvm_output_with_and_without_gc_stress()
```

*test; its name states the checked behavior.*
