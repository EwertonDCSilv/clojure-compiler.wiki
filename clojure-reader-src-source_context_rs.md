# `src/compiler/clojure-reader/src/source_context.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [source_context.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/source_context.rs) · **Language:** Rust · **Lines:** 177 · **Functions:** 4 (1 documented)

## Overview

Derives snapshots from literal top-level namespace and Var declarations.

This source-file policy neither evaluates forms nor loads namespaces/classes.
Literal aliases, named refers, imports and core exclusions/renames are visible
to later forms. Dynamic declarations and `:refer :all` require evaluation and
are deliberately outside this reader boundary.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/source_context.rs#L13) | fn | `after_form` | Returns the snapshot after a supported static top-level declaration. |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/source_context.rs#L99) | fn | `option` | *undocumented* |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/source_context.rs#L106) | fn | `require` | *undocumented* |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/source_context.rs#L156) | fn | `import` | *undocumented* |

## Items

### `after_form`

**fn** · `pub(crate)` · [lines 13–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/source_context.rs#L13-L97)

```rust
pub(super) fn after_form(
    form: &SForm,
    current: &Resolver,
    namespaces: &mut BTreeMap<String, Resolver>,
) -> Option<Resolver>
```

Returns the snapshot after a supported static top-level declaration.

### `option`

**fn** · `pub(in ::source_context)` · [lines 99–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/source_context.rs#L99-L104)

```rust
fn option<'a>(parts: &'a [SForm], key: &str) -> Option<&'a Form>
```

*undocumented.*

### `require`

**fn** · `pub(in ::source_context)` · [lines 106–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/source_context.rs#L106-L154)

```rust
fn require(form: &SForm, prefix: &str, mut resolver: Resolver) -> Resolver
```

*undocumented.*

### `import`

**fn** · `pub(in ::source_context)` · [lines 156–176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/source_context.rs#L156-L176)

```rust
fn import(form: &SForm, mut resolver: Resolver) -> Resolver
```

*undocumented.*
