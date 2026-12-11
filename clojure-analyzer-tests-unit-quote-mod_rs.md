# `src/compiler/clojure-analyzer/tests/unit/quote/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/quote](clojure-analyzer-tests-unit-quote) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs) · **Language:** Rust · **Lines:** 57 · **Functions:** 1 (0 documented)

## Overview

Unit tests for quote.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L5) | fn | `read` | *undocumented* |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L12) | test | `scalars_keywords_and_symbols_become_literal_nodes` | *test; its name states the checked behavior* |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L21) | test | `collections_are_built_without_evaluating_their_elements` | *test; its name states the checked behavior* |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L45) | test | `quote_operands_follow_jvm_arity_and_reject_regex` | *test; its name states the checked behavior* |

## Items

### `read`

**fn** · `private` · [lines 5–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L5-L9)

```rust
fn read(source: &str) -> SForm
```

*undocumented.*

### `scalars_keywords_and_symbols_become_literal_nodes`

**test** · `private` · [lines 12–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L12-L18)

```rust
fn scalars_keywords_and_symbols_become_literal_nodes()
```

*test; its name states the checked behavior.*

### `collections_are_built_without_evaluating_their_elements`

**test** · `private` · [lines 21–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L21-L42)

```rust
fn collections_are_built_without_evaluating_their_elements()
```

*test; its name states the checked behavior.*

### `quote_operands_follow_jvm_arity_and_reject_regex`

**test** · `private` · [lines 45–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L45-L57)

```rust
fn quote_operands_follow_jvm_arity_and_reject_regex()
```

*test; its name states the checked behavior.*
