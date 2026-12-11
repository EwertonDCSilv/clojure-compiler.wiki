# `src/compiler/clojure-interp/tests/regex.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/tests](clojure-interp-tests) · **Source:** [regex.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/regex.rs) · **Language:** Rust · **Lines:** 46 · **Functions:** 0 (0 documented)

## Overview

Opaque bootstrap regex values preserve type, literal identity and printing.

## At a glance

- **Defines:** 2 test
- **Depends on:** [lib.rs](clojure-interp-src-lib_rs) (5), [lib.rs](clojure-value-src-lib_rs) (5), [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/regex.rs#L7) | test | `regex_values_are_self_evaluating_and_quote_preserves_their_type` | *test; its name states the checked behavior* |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/regex.rs#L25) | test | `regex_identity_and_explicit_string_conversion_match_bootstrap_contract` | *test; its name states the checked behavior* |

## Items

### `regex_values_are_self_evaluating_and_quote_preserves_their_type`

**test** · `private` · [lines 7–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/regex.rs#L7-L22)

```rust
fn regex_values_are_self_evaluating_and_quote_preserves_their_type()
```

*test; its name states the checked behavior.*

**Calls** (7): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`eval_top`](clojure-interp-src-lib_rs), [`read_all`](clojure-reader-src-lib_rs), [`is_callable`](clojure-value-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `regex_identity_and_explicit_string_conversion_match_bootstrap_contract`

**test** · `private` · [lines 25–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/regex.rs#L25-L46)

```rust
fn regex_identity_and_explicit_string_conversion_match_bootstrap_contract()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`as_ref`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)
