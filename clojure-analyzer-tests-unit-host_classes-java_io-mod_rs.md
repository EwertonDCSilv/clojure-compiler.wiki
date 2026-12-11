# `src/compiler/clojure-analyzer/tests/unit/host_classes/java_io/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/host_classes/java_io](clojure-analyzer-tests-unit-host_classes-java_io) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/host_classes/java_io/mod.rs) · **Language:** Rust · **Lines:** 24 · **Functions:** 0 (0 documented)

## Overview

Runtime characterization of the const stream descriptor and registry contract.

## At a glance

- **Defines:** 1 test
- **Depends on:** [java_io.rs](clojure-analyzer-src-host_classes-java_io_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/host_classes/java_io/mod.rs#L7) | test | `pushback_stream_descriptor_matches_the_registered_native_view` | Runtime construction preserves the registered stream's arity and inheritance. |

## Items

### `pushback_stream_descriptor_matches_the_registered_native_view`

**test** · `private` · [lines 7–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/host_classes/java_io/mod.rs#L7-L24)

```rust
fn pushback_stream_descriptor_matches_the_registered_native_view()
```

Runtime construction preserves the registered stream's arity and inheritance.

**Calls** (2): [`INPUT_STREAM`](clojure-analyzer-src-host_classes-java_io_rs), [`stream_class`](clojure-analyzer-src-host_classes-java_io_rs)
