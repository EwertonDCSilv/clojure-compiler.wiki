# `src/compiler/clojure-test-support/src/comparison.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [comparison.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs) · **Language:** Rust · **Lines:** 82 · **Functions:** 4 (1 documented)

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

**Used by** (2): `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L327)), `oracle_result` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L278))  
**Calls** (3): [`len`](clojure-span-src-lib_rs), [`canonical_form`](clojure-test-support-src-comparison_rs), [`parse_forms`](clojure-test-support-src-comparison_rs)  
**Exercised by tests** (1): `compares_maps_and_sets_structurally` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L350))  

### `parse_forms`

**fn** · `pub(crate)` · [lines 26–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L26-L35)

```rust
pub(crate) fn parse_forms(name: &str, text: &str) -> Result<Vec<clojure_syntax::SForm>, String>
```

*undocumented.*

**Used by** (1): `structurally_equal` in [comparison.rs](clojure-test-support-src-comparison_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L15))  
**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `canonical_form`

**fn** · `pub(crate)` · [lines 37–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L37-L70)

```rust
pub(crate) fn canonical_form(form: &Form) -> String
```

*undocumented.*

**Used by** (2): `structurally_equal` in [comparison.rs](clojure-test-support-src-comparison_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L23)), `canonical_sequence` in [comparison.rs](clojure-test-support-src-comparison_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L77))  
**Calls** (4): [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`kind`](clojure-syntax-src-lib_rs), [`canonical_sequence`](clojure-test-support-src-comparison_rs)  

### `canonical_sequence`

**fn** · `pub(crate)` · [lines 72–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L72-L81)

```rust
pub(crate) fn canonical_sequence(kind: &str, items: &[clojure_syntax::SForm]) -> String
```

*undocumented.*

**Used by** (1): `canonical_form` in [comparison.rs](clojure-test-support-src-comparison_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L39))  
**Calls** (3): [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`canonical_form`](clojure-test-support-src-comparison_rs)
