# `src/compiler/clojure-test-support/examples/generate_suite/reader_macros.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/examples/generate_suite](clojure-test-support-examples-generate_suite) · **Source:** [reader_macros.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/reader_macros.rs) · **Language:** Rust · **Lines:** 13 · **Functions:** 1 (1 documented)

## Overview

Registers delivered syntax-quote and regex fixtures without moving their definitions.

## At a glance

- **Defines:** 1 fn
- **Depends on:** [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/reader_macros.rs#L10) | fn | `append_to` | Appends the delivered macro-family fixtures to the existing suite. |

## Items

### `append_to`

**fn** · `pub(crate)` · [lines 10–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/reader_macros.rs#L10-L12)

```rust
pub(super) fn append_to(cases: Vec<Fixture>) -> Vec<Fixture>
```

Appends the delivered macro-family fixtures to the existing suite.

**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)
