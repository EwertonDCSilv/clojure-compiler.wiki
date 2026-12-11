# `src/compiler/clojure-reader/tests/unit/span_contract/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/span_contract](clojure-reader-tests-unit-span_contract) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs) · **Language:** Rust · **Lines:** 416 · **Functions:** 6 (6 documented)

## Overview

Span contract of forms built by reader macros (#85).

The contract is specified in `specs/READER_SPAN_SPEC.md`. The corpus test
checks its structural rules on every level-A fixture; the snapshot test pins
the exact spans of each reader macro, so any change shows up as a failure
that must be reviewed as a breaking change of the span contract.

## At a glance

- **Defines:** 6 fn, 2 test
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (6), [context.rs](clojure-reader-src-context_rs) (4), [lib.rs](clojure-span-src-lib_rs) (3), [lib.rs](clojure-reader-src-lib_rs) (1), [trivia.rs](clojure-reader-src-trivia_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L13) | fn | `children` | Returns the direct children of `form` in source order of construction. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L23) | fn | `is_edge_trivia` | Reports whether `c` is trivia that a non-empty span must not start or end with. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L29) | fn | `check` | Checks the structural span rules for `form` inside `parent`, returning the first violation found. |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L62) | fn | `inputs` | Lists every level-A conformance input below `dir`. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L74) | test | `every_level_a_fixture_keeps_spans_inside_the_file_and_their_parents` | *test; its name states the checked behavior* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L98) | fn | `snapshot` | Renders `form` and its descendants, one per line, as `node start..end`. |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L116) | fn | `spans_of` | Reads `source` in namespace `app`, where `s` aliases `clojure.string`, and renders the spans of every form. |
| [412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L412) | test | `reader_macro_spans_match_their_snapshots` | *test; its name states the checked behavior* |

## Items

### `children`

**fn** · `private` · [lines 13–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L13-L20)

```rust
fn children(form: &SForm) -> Vec<&SForm>
```

Returns the direct children of `form` in source order of construction.

**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `is_edge_trivia`

**fn** · `private` · [lines 23–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L23-L25)

```rust
fn is_edge_trivia(c: char) -> bool
```

Reports whether `c` is trivia that a non-empty span must not start or end with.

**Calls** (1): [`is_separator`](clojure-reader-src-trivia_rs)  

### `check`

**fn** · `private` · [lines 29–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L29-L59)

```rust
fn check(form: &SForm, parent: (u32, u32), text: &str) -> Result<(), String>
```

Checks the structural span rules for `form` inside `parent`, returning the
first violation found.

**Calls** (3): [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `inputs`

**fn** · `private` · [lines 62–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L62-L71)

```rust
fn inputs(dir: &Path, out: &mut Vec<PathBuf>)
```

Lists every level-A conformance input below `dir`.

**Exercised by tests** (1): `every_level_a_fixture_keeps_spans_inside_the_file_and_their_parents` in [mod.rs](clojure-reader-tests-unit-span_contract-mod_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L78))  

### `every_level_a_fixture_keeps_spans_inside_the_file_and_their_parents`

**test** · `private` · [lines 74–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L74-L95)

```rust
fn every_level_a_fixture_keeps_spans_inside_the_file_and_their_parents()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Resolver`](clojure-reader-src-context_rs), [`inputs`](clojure-reader-tests-unit-span_contract-mod_rs), [`len`](clojure-span-src-lib_rs)  

### `snapshot`

**fn** · `private` · [lines 98–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L98-L112)

```rust
fn snapshot(form: &SForm, depth: usize, out: &mut String)
```

Renders `form` and its descendants, one per line, as `node start..end`.

**Calls** (3): [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `spans_of` in [mod.rs](clojure-reader-tests-unit-span_contract-mod_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L121))  

### `spans_of`

**fn** · `private` · [lines 116–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L116-L123)

```rust
fn spans_of(source: &str) -> String
```

Reads `source` in namespace `app`, where `s` aliases `clojure.string`, and
renders the spans of every form.

**Calls** (5): [`ReaderContext`](clojure-reader-src-context_rs), [`Resolver`](clojure-reader-src-context_rs), [`with_alias`](clojure-reader-src-context_rs), [`read_all_with_context`](clojure-reader-src-lib_rs), [`snapshot`](clojure-reader-tests-unit-span_contract-mod_rs)  
**Exercised by tests** (1): `reader_macro_spans_match_their_snapshots` in [mod.rs](clojure-reader-tests-unit-span_contract-mod_rs) ([L414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L414))  

### `reader_macro_spans_match_their_snapshots`

**test** · `private` · [lines 412–416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L412-L416)

```rust
fn reader_macro_spans_match_their_snapshots()
```

*test; its name states the checked behavior.*

**Calls** (1): [`spans_of`](clojure-reader-tests-unit-span_contract-mod_rs)
