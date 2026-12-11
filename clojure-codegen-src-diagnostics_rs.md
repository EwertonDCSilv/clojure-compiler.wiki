# `src/compiler/clojure-codegen/src/diagnostics.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [diagnostics.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/diagnostics.rs) · **Language:** Rust · **Lines:** 13 · **Functions:** 2 (0 documented)

## Overview

Single-diagnostic construction helpers for backend errors, all reported
under the stable `E0120` code shared by every codegen-stage failure.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/diagnostics.rs#L6) | fn | `single` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/diagnostics.rs#L10) | fn | `single_d` | *undocumented* |

## Items

### `single`

**fn** · `pub(crate)` · [lines 6–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/diagnostics.rs#L6-L8)

```rust
pub(crate) fn single(msg: impl Into<String>) -> Diagnostics
```

*undocumented.*

### `single_d`

**fn** · `pub(crate)` · [lines 10–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/diagnostics.rs#L10-L12)

```rust
pub(crate) fn single_d(msg: impl Into<String>) -> Diagnostic
```

*undocumented.*
