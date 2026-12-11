# `src/compiler/clojure-test-support/examples/generate_suite/regex.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/examples/generate_suite](clojure-test-support-examples-generate_suite) · **Source:** [regex.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/regex.rs) · **Language:** Rust · **Lines:** 77 · **Functions:** 1 (1 documented)

## Overview

Regex lexical fixtures and the explicit engine/validation boundary.

## At a glance

- **Defines:** 1 fn
- **Depends on:** [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/regex.rs#L6) | fn | `append_to` | Appends regex fixtures without touching unrelated generated expectations. |

## Items

### `append_to`

**fn** · `pub(in ::reader_macros)` · [lines 6–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/regex.rs#L6-L76)

```rust
pub(super) fn append_to(mut cases: Vec<Fixture>) -> Vec<Fixture>
```

Appends regex fixtures without touching unrelated generated expectations.

**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`reader`](clojure-test-support-examples-generate_suite_rs)
