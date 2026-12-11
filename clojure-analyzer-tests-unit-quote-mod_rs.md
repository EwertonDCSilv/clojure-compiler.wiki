# `src/compiler/clojure-analyzer/tests/unit/quote/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/quote](clojure-analyzer-tests-unit-quote) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs) · **Language:** Rust · **Lines:** 57 · **Functions:** 1 (0 documented)

## Overview

Unit tests for quote.rs.

## At a glance

- **Defines:** 1 fn, 3 test
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (5), [conditional.rs](clojure-analyzer-src-conditional_rs) (1), [quote.rs](clojure-analyzer-src-quote_rs) (1), [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L5) | fn | `read` | *undocumented* |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L12) | test | `scalars_keywords_and_symbols_become_literal_nodes` | *test; its name states the checked behavior* |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L21) | test | `collections_are_built_without_evaluating_their_elements` | *test; its name states the checked behavior* |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L45) | test | `quote_operands_follow_jvm_arity_and_reject_regex` | *test; its name states the checked behavior* |

## Items

### `read`

**fn** · `private` · [lines 5–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L5-L9)

```rust
fn read(source: &str) -> SForm
```

*undocumented.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `scalars_keywords_and_symbols_become_literal_nodes`

**test** · `private` · [lines 12–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L12-L18)

```rust
fn scalars_keywords_and_symbols_become_literal_nodes()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`nil`](clojure-analyzer-src-conditional_rs)  

### `collections_are_built_without_evaluating_their_elements`

**test** · `private` · [lines 21–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L21-L42)

```rust
fn collections_are_built_without_evaluating_their_elements()
```

*test; its name states the checked behavior.*

**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`len`](clojure-span-src-lib_rs)  

### `quote_operands_follow_jvm_arity_and_reject_regex`

**test** · `private` · [lines 45–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L45-L57)

```rust
fn quote_operands_follow_jvm_arity_and_reject_regex()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`quote_operands`](clojure-analyzer-src-quote_rs)
