# `src/compiler/clojure-test-support/src/comparison.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [comparison.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/comparison.rs) · **Language:** Rust · **Lines:** 93 · **Functions:** 4 (4 documented)

## Overview

Structural comparison of Clojure source forms, ignoring incidental formatting.

## At a glance

- **Defines:** 4 fn
- **Entry points** (public or exported): `structurally_equal`
- **Used by:** [execution.rs](clojure-test-support-src-execution_rs) (1), [oracle.rs](clojure-test-support-src-oracle_rs) (1)
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (4), [lib.rs](clojure-syntax-src-lib_rs) (4), [lib.rs](clojure-reader-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/comparison.rs#L14) | fn | `structurally_equal` | Compares two sequences of Clojure forms after structural canonicalization. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/comparison.rs#L32) | fn | `parse_forms` | Reads every form of `text` with the native reader; `name` labels the source in diagnostics. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/comparison.rs#L47) | fn | `canonical_form` | Canonical text of a form, ignoring source positions. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/comparison.rs#L83) | fn | `canonical_sequence` | Canonical text of an ordered collection: `kind[item\|item\|...]`. |

## Items

### `structurally_equal`

**fn** · `pub` · [lines 14–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/comparison.rs#L14-L24)

```rust
pub fn structurally_equal(expected: &str, actual: &str) -> Result<bool, String>
```

Compares two sequences of Clojure forms after structural canonicalization.

Map entries and set elements are sorted during canonicalization, while
sequence order and metadata remain significant.

#### Errors

Returns a rendered reader diagnostic if either input is not valid forms.

**Used by** (2): `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L346)), `oracle_result` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L293))  
**Calls** (3): [`len`](clojure-span-src-lib_rs), [`canonical_form`](clojure-test-support-src-comparison_rs), [`parse_forms`](clojure-test-support-src-comparison_rs)  
**Exercised by tests** (1): `compares_maps_and_sets_structurally` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L356))  

### `parse_forms`

**fn** · `pub(crate)` · [lines 32–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/comparison.rs#L32-L41)

```rust
pub(crate) fn parse_forms(name: &str, text: &str) -> Result<Vec<clojure_syntax::SForm>, String>
```

Reads every form of `text` with the native reader; `name` labels the source
in diagnostics.

#### Errors

Returns the rendered reader diagnostics when `text` is not valid.

**Used by** (1): `structurally_equal` in [comparison.rs](clojure-test-support-src-comparison_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/comparison.rs#L15))  
**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `canonical_form`

**fn** · `pub(crate)` · [lines 47–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/comparison.rs#L47-L80)

```rust
pub(crate) fn canonical_form(form: &Form) -> String
```

Canonical text of a form, ignoring source positions.

Set elements and map entries are sorted, so two forms are structurally equal
exactly when their canonical texts are equal.

**Used by** (2): `structurally_equal` in [comparison.rs](clojure-test-support-src-comparison_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/comparison.rs#L23)), `canonical_sequence` in [comparison.rs](clojure-test-support-src-comparison_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/comparison.rs#L88))  
**Calls** (4): [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`kind`](clojure-syntax-src-lib_rs), [`canonical_sequence`](clojure-test-support-src-comparison_rs)  

### `canonical_sequence`

**fn** · `pub(crate)` · [lines 83–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/comparison.rs#L83-L92)

```rust
pub(crate) fn canonical_sequence(kind: &str, items: &[clojure_syntax::SForm]) -> String
```

Canonical text of an ordered collection: `kind[item|item|...]`.

**Used by** (1): `canonical_form` in [comparison.rs](clojure-test-support-src-comparison_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/comparison.rs#L49))  
**Calls** (3): [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`canonical_form`](clojure-test-support-src-comparison_rs)
