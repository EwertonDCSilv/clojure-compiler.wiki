# `src/compiler/clojure-test-support/examples/generate_suite/syntax_quote.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/examples/generate_suite](clojure-test-support-examples-generate_suite) · **Source:** [syntax_quote.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/syntax_quote.rs) · **Language:** Rust · **Lines:** 91 · **Functions:** 1 (1 documented)

## Overview

Fixture definitions for syntax-quote expansion and structural unquote.

## At a glance

- **Defines:** 1 fn
- **Depends on:** [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/syntax_quote.rs#L6) | fn | `append_to` | Appends the reviewed syntax-quote fixtures without regenerating other cases. |

## Items

### `append_to`

**fn** · `pub(in ::reader_macros)` · [lines 6–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/syntax_quote.rs#L6-L90)

```rust
pub(super) fn append_to(mut cases: Vec<Fixture>) -> Vec<Fixture>
```

Appends the reviewed syntax-quote fixtures without regenerating other cases.

**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`reader`](clojure-test-support-examples-generate_suite_rs)
