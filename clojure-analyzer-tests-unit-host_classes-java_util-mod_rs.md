# `src/compiler/clojure-analyzer/tests/unit/host_classes/java_util/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/host_classes/java_util](clojure-analyzer-tests-unit-host_classes-java_util) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/java_util/mod.rs) · **Language:** Rust · **Lines:** 22 · **Functions:** 0 (0 documented)

## Overview

Runtime characterization of the const codec descriptor and registry contract.

## At a glance

- **Defines:** 1 test
- **Depends on:** [java_util.rs](clojure-analyzer-src-host_classes-java_util_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/java_util/mod.rs#L7) | test | `base64_encoder_descriptor_matches_the_registered_slotless_view` | The encoder view has instance methods but no construction or inherited state. |

## Items

### `base64_encoder_descriptor_matches_the_registered_slotless_view`

**test** · `private` · [lines 7–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/java_util/mod.rs#L7-L22)

```rust
fn base64_encoder_descriptor_matches_the_registered_slotless_view()
```

The encoder view has instance methods but no construction or inherited state.

**Calls** (1): [`method_class`](clojure-analyzer-src-host_classes-java_util_rs)
