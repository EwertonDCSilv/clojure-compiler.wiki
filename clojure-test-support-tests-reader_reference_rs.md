# `src/compiler/clojure-test-support/tests/reader_reference.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/tests](clojure-test-support-tests) · **Source:** [reader_reference.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/reader_reference.rs) · **Language:** Rust · **Lines:** 54 · **Functions:** 0 (0 documented)

## Overview

Offline integrity of the opt-in reader identity profile exported from Clojure.

## At a glance

- **Defines:** 1 test
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/reader_reference.rs#L7) | test | `pinned_resolution_profile_has_exact_version_counts_and_hashes` | *test; its name states the checked behavior* |

## Items

### `pinned_resolution_profile_has_exact_version_counts_and_hashes`

**test** · `private` · [lines 7–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/reader_reference.rs#L7-L54)

```rust
fn pinned_resolution_profile_has_exact_version_counts_and_hashes()
```

*test; its name states the checked behavior.*

**Calls** (2): [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)
