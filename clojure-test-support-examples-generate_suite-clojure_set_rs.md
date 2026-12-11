# `src/compiler/clojure-test-support/examples/generate_suite/clojure_set.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/examples/generate_suite](clojure-test-support-examples-generate_suite) · **Source:** [clojure_set.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_set.rs) · **Language:** Rust · **Lines:** 41 · **Functions:** 2 (2 documented)

## Overview

Active cases of the native `clojure.set` namespace (issue #231).

Expected outputs were produced by Clojure/JVM 1.12.5 from the same inputs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_set.rs#L8) | fn | `append_to` | Appends the active `clojure.set` cases. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_set.rs#L21) | fn | `set_case` | One build-run case of `clojure.set/<function>` compared with the JVM. |

## Items

### `append_to`

**fn** · `pub(crate)` · [lines 8–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_set.rs#L8-L18)

```rust
pub(super) fn append_to(mut cases: Vec<Fixture>) -> Vec<Fixture>
```

Appends the active `clojure.set` cases.

### `set_case`

**fn** · `pub(in ::clojure_set)` · [lines 21–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_set.rs#L21-L40)

```rust
fn set_case(function: &'static str, input: &'static str, expected: &'static str) -> Fixture
```

One build-run case of `clojure.set/<function>` compared with the JVM.
