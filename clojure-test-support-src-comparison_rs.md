# `src/compiler/clojure-test-support/src/comparison.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [comparison.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs) · **Language:** Rust · **Lines:** 82 · **Functions:** 4 (1 documented)

## Overview

Structural comparison of Clojure source forms, ignoring incidental formatting.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L14) | fn | `structurally_equal` | Compares two sequences of Clojure forms after structural canonicalization. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L26) | fn | `parse_forms` | *undocumented* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L37) | fn | `canonical_form` | *undocumented* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L72) | fn | `canonical_sequence` | *undocumented* |

## Items

### `structurally_equal`

**fn** · `pub` · [lines 14–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L14-L24)

```rust
pub fn structurally_equal(expected: &str, actual: &str) -> Result<bool, String>
```

Compares two sequences of Clojure forms after structural canonicalization.

Map entries and set elements are sorted during canonicalization, while
sequence order and metadata remain significant.

#### Errors

Returns a rendered reader diagnostic if either input is not valid forms.

### `parse_forms`

**fn** · `pub(crate)` · [lines 26–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L26-L35)

```rust
pub(crate) fn parse_forms(name: &str, text: &str) -> Result<Vec<clojure_syntax::SForm>, String>
```

*undocumented.*

### `canonical_form`

**fn** · `pub(crate)` · [lines 37–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L37-L70)

```rust
pub(crate) fn canonical_form(form: &Form) -> String
```

*undocumented.*

### `canonical_sequence`

**fn** · `pub(crate)` · [lines 72–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L72-L81)

```rust
pub(crate) fn canonical_sequence(kind: &str, items: &[clojure_syntax::SForm]) -> String
```

*undocumented.*
