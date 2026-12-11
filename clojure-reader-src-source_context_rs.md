# `src/compiler/clojure-reader/src/source_context.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [source_context.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs) · **Language:** Rust · **Lines:** 182 · **Functions:** 4 (4 documented)

## Overview

Derives snapshots from literal top-level namespace and Var declarations.

This source-file policy neither evaluates forms nor loads namespaces/classes.
Literal aliases, named refers, imports and core exclusions/renames are visible
to later forms. Dynamic declarations and `:refer :all` require evaluation and
are deliberately outside this reader boundary.

## At a glance

- **Defines:** 4 fn
- **Used by:** [form_reader.rs](clojure-reader-src-form_reader_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (16), [context.rs](clojure-reader-src-context_rs) (11), [lib.rs](clojure-span-src-lib_rs) (3)
- **Exercised by tests in:** [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L13) | fn | `after_form` | Returns the snapshot after a supported static top-level declaration. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L100) | fn | `option` | The value after keyword option `key` in a libspec. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L109) | fn | `require` | Records the aliases (`:as`, `:as-alias`) and referred names (`:refer`, with `:rename`) of a `:require` libspec, including prefix lists. |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L161) | fn | `import` | Records the classes of an `:import` spec: a qualified class name or a package list. |

## Items

### `after_form`

**fn** · `pub(crate)` · [lines 13–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L13-L97)

```rust
pub(super) fn after_form(
    form: &SForm,
    current: &Resolver,
    namespaces: &mut BTreeMap<String, Resolver>,
) -> Option<Resolver>
```

Returns the snapshot after a supported static top-level declaration.

**Used by** (1): `next_form` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/form_reader.rs#L115))  
**Calls** (14): [`Resolver`](clojure-reader-src-context_rs), [`current_namespace`](clojure-reader-src-context_rs), [`fresh_namespace`](clojure-reader-src-context_rs), [`resolve_var`](clojure-reader-src-context_rs), [`with_var`](clojure-reader-src-context_rs), [`without_var`](clojure-reader-src-context_rs), [`import`](clojure-reader-src-source_context_rs), [`option`](clojure-reader-src-source_context_rs), [`require`](clojure-reader-src-source_context_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `option`

**fn** · `pub(in ::source_context)` · [lines 100–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L100-L105)

```rust
fn option<'a>(parts: &'a [SForm], key: &str) -> Option<&'a Form>
```

The value after keyword option `key` in a libspec.

**Used by** (2): `after_form` in [source_context.rs](clojure-reader-src-source_context_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L58)), `require` in [source_context.rs](clojure-reader-src-source_context_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L117))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `require`

**fn** · `pub(in ::source_context)` · [lines 109–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L109-L157)

```rust
fn require(form: &SForm, prefix: &str, mut resolver: Resolver) -> Resolver
```

Records the aliases (`:as`, `:as-alias`) and referred names (`:refer`, with
`:rename`) of a `:require` libspec, including prefix lists.

**Used by** (1): `after_form` in [source_context.rs](clojure-reader-src-source_context_rs) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L47))  
**Calls** (9): [`Resolver`](clojure-reader-src-context_rs), [`with_alias`](clojure-reader-src-context_rs), [`with_var`](clojure-reader-src-context_rs), [`option`](clojure-reader-src-source_context_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `source_prefix_libspecs_metadata_and_alias_only_specs_are_static` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L117))  

### `import`

**fn** · `pub(in ::source_context)` · [lines 161–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L161-L181)

```rust
fn import(form: &SForm, mut resolver: Resolver) -> Resolver
```

Records the classes of an `:import` spec: a qualified class name or a
package list.

**Used by** (1): `after_form` in [source_context.rs](clojure-reader-src-source_context_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L52))  
**Calls** (8): [`Resolver`](clojure-reader-src-context_rs), [`with_class`](clojure-reader-src-context_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
