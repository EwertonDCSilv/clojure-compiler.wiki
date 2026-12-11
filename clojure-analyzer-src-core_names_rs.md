# `src/compiler/clojure-analyzer/src/core_names.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [core_names.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs) · **Language:** Rust · **Lines:** 35 · **Functions:** 3 (3 documented)

## Overview

`clojure.core`-qualified names in the compiled pipeline.

Syntax quote qualifies every core reference (`clojure.core/+`,
`clojure.core/let`), so expanded macro output names core forms that way. The
pipeline treats `clojure.core/x` exactly like `x` wherever it recognizes a
built-in form, core macro, primitive, dynamic Var, or top-level definition
form. A qualified name never refers to a lexical local or to a same-named
definition of the current namespace; other namespaces are unaffected.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L13) | const | `CORE_NS` | The namespace whose qualified names alias the built-in vocabulary. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L16) | fn | `is_core` | Whether `ns` is the namespace qualifier of the built-in vocabulary. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L23) | fn | `builtin_name` | The built-in name spelled by `name`, unqualified or `clojure.core`-qualified. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L28) | fn | `names_form` | Whether `name` spells the built-in form `form`, with or without `clojure.core/`. |

## Items

### `CORE_NS`

**const** · `pub(crate)` · [lines 13–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L13)

```rust
pub(crate) const CORE_NS: &str
```

The namespace whose qualified names alias the built-in vocabulary.

### `is_core`

**fn** · `pub(crate)` · [lines 16–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L16-L18)

```rust
pub(crate) fn is_core(ns: Option<&str>) -> bool
```

Whether `ns` is the namespace qualifier of the built-in vocabulary.

### `builtin_name`

**fn** · `pub(crate)` · [lines 23–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L23-L25)

```rust
pub(crate) fn builtin_name(name: &Name) -> Option<&str>
```

The built-in name spelled by `name`, unqualified or `clojure.core`-qualified.

Returns `None` for names qualified by any other namespace.

### `names_form`

**fn** · `pub(crate)` · [lines 28–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L28-L30)

```rust
pub(crate) fn names_form(name: &Name, form: &str) -> bool
```

Whether `name` spells the built-in form `form`, with or without `clojure.core/`.
