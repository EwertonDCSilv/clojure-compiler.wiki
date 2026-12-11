# `src/compiler/clojure-test-support/examples/generate_suite/clojure_walk.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/examples/generate_suite](clojure-test-support-examples-generate_suite) · **Source:** [clojure_walk.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_walk.rs) · **Language:** Rust · **Lines:** 41 · **Functions:** 2 (2 documented)

## Overview

Active cases of the native `clojure.walk` namespace (issue #262).

`walk`, `postwalk` and `prewalk` promote the former pending inventory cases.
Expected outputs were produced by Clojure/JVM 1.12.5 from the same inputs; the
data avoids sets and records, which native `clojure.walk` treats as leaves.

## At a glance

- **Defines:** 2 fn
- **Depends on:** [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_walk.rs#L10) | fn | `append_to` | Appends the active `clojure.walk` cases. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_walk.rs#L21) | fn | `walk_case` | One build-run case of `clojure.walk/<behavior>` compared with the JVM. |

## Items

### `append_to`

**fn** · `pub(crate)` · [lines 10–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_walk.rs#L10-L18)

```rust
pub(super) fn append_to(mut cases: Vec<Fixture>) -> Vec<Fixture>
```

Appends the active `clojure.walk` cases.

**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`walk_case`](clojure-test-support-examples-generate_suite-clojure_walk_rs)  

### `walk_case`

**fn** · `pub(in ::clojure_walk)` · [lines 21–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_walk.rs#L21-L40)

```rust
fn walk_case(behavior: &'static str, input: &'static str, expected: &'static str) -> Fixture
```

One build-run case of `clojure.walk/<behavior>` compared with the JVM.

**Used by** (1): `append_to` in [clojure_walk.rs](clojure-test-support-examples-generate_suite-clojure_walk_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/clojure_walk.rs#L12))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)
