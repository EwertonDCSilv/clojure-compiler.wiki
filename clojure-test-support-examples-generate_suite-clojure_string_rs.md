# `src/compiler/clojure-test-support/examples/generate_suite/clojure_string.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/examples/generate_suite](clojure-test-support-examples-generate_suite) · **Source:** [clojure_string.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_string.rs) · **Language:** Rust · **Lines:** 48 · **Functions:** 2 (2 documented)

## Overview

Active cases of the native, regex-free `clojure.string` namespace (issue #230).

Expected outputs were produced by Clojure/JVM 1.12.5 from the same inputs.
`split` stays pending in the main inventory until a native regex engine exists.

## At a glance

- **Defines:** 2 fn
- **Depends on:** [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_string.rs#L9) | fn | `append_to` | Appends the active `clojure.string` cases. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_string.rs#L28) | fn | `string_case` | One build-run case of `clojure.string/<function>` compared with the JVM. |

## Items

### `append_to`

**fn** · `pub(crate)` · [lines 9–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_string.rs#L9-L25)

```rust
pub(super) fn append_to(mut cases: Vec<Fixture>) -> Vec<Fixture>
```

Appends the active `clojure.string` cases.

**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`string_case`](clojure-test-support-examples-generate_suite-clojure_string_rs)  

### `string_case`

**fn** · `pub(in ::clojure_string)` · [lines 28–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_string.rs#L28-L47)

```rust
fn string_case(function: &'static str, input: &'static str, expected: &'static str) -> Fixture
```

One build-run case of `clojure.string/<function>` compared with the JVM.

**Used by** (1): `append_to` in [clojure_string.rs](clojure-test-support-examples-generate_suite-clojure_string_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_string.rs#L11))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)
