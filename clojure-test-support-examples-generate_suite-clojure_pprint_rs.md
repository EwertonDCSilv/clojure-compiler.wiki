# `src/compiler/clojure-test-support/examples/generate_suite/clojure_pprint.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/examples/generate_suite](clojure-test-support-examples-generate_suite) · **Source:** [clojure_pprint.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_pprint.rs) · **Language:** Rust · **Lines:** 43 · **Functions:** 2 (2 documented)

## Overview

Active cases of the native `clojure.pprint` namespace (issue #243).

Expected outputs were produced by Clojure/JVM 1.12.5 from the same inputs. The
data stays short enough to print on one line, where the JVM layout and the
native single-line `pr` form agree.

## At a glance

- **Defines:** 2 fn
- **Depends on:** [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_pprint.rs#L10) | fn | `append_to` | Appends the active `clojure.pprint` cases. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_pprint.rs#L23) | fn | `pprint_case` | One build-run case of `clojure.pprint/<behavior>` compared with the JVM. |

## Items

### `append_to`

**fn** · `pub(crate)` · [lines 10–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_pprint.rs#L10-L20)

```rust
pub(super) fn append_to(mut cases: Vec<Fixture>) -> Vec<Fixture>
```

Appends the active `clojure.pprint` cases.

**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`pprint_case`](clojure-test-support-examples-generate_suite-clojure_pprint_rs)  

### `pprint_case`

**fn** · `pub(in ::clojure_pprint)` · [lines 23–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_pprint.rs#L23-L42)

```rust
fn pprint_case(behavior: &'static str, input: &'static str, expected: &'static str) -> Fixture
```

One build-run case of `clojure.pprint/<behavior>` compared with the JVM.

**Used by** (1): `append_to` in [clojure_pprint.rs](clojure-test-support-examples-generate_suite-clojure_pprint_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/clojure_pprint.rs#L12))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)
