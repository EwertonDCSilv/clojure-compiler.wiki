# `src/compiler/clojure-reader/src/metadata.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [metadata.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs) · **Language:** Rust · **Lines:** 150 · **Functions:** 6 (6 documented)

## Overview

Reads reader metadata `^meta form` and its legacy spelling `#^meta form`.

As in Clojure 1.12.5 `LispReader.MetaReader`, the descriptor after `^` is
normalized to a map before it is attached: a keyword `:k` becomes
`{:k true}`, a symbol or string becomes `{:tag descriptor}`, a vector
becomes `{:param-tags descriptor}`, and a map is used as is. Any other
descriptor is E0027 over the descriptor, reported before the target is
read.

The target must accept metadata: a symbol, list, vector, map, or set,
including forms that read as lists such as `'x` or `#(...)`. Any other
target is E0027 over `^` through the target. Chained metadata
(`^:a ^:b x`) merges into one `Form::Meta` wrapper around the
unannotated target: the inner entries come first and each outer entry
replaces an equal key in place or is appended, as `RT.assoc` does. Tags are
kept as written; resolving them belongs to later stages, as on the JVM.
Positional `:line`/`:column` metadata on lists is not added here (#80).

## At a glance

- **Defines:** 5 fn, 1 method, 1 type
- **Used by:** [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) (5), [lib.rs](clojure-reader-src-lib_rs) (2)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (9), [lib.rs](clojure-span-src-lib_rs) (5), [lib.rs](clojure-diagnostics-src-lib_rs) (2), [lib.rs](clojure-reader-src-lib_rs) (2), [prefix_form.rs](clojure-reader-src-prefix_form_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-metadata-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L25) | type | `MetadataPairs` | Key/value entries of a normalized metadata map, in insertion order. |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L31) | fn | `metadata_entries` | Normalizes the descriptor `meta` of `^meta` into map entries, or `None` when Clojure rejects the descriptor kind. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L54) | fn | `accepts_metadata` | Whether the form `target` can carry metadata, like a Clojure `IMeta` value read from source. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L63) | fn | `merge_metadata` | Adds the `outer` entries to `inner`: an equal key is replaced in place and a new key is appended, so outer metadata wins. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L78) | fn | `split_metadata` | Splits `target` into the unannotated form and the entries already attached to it by an inner `^`. |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L95) | fn | `metadata_span` | Span of the metadata map built from the descriptor at `descriptor` and the `inherited` entries of metadata read on the target before it. |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L112) | method | `crate::Reader::read_meta` | Reads `^meta form`, spelled `syntax`, which starts at `start`, and attaches the normalized metadata to `form`. |

## Items

### `MetadataPairs`

**type** · `pub(crate)` · [lines 25–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L25)

```rust
pub(crate) type MetadataPairs = Vec<(SForm, SForm)>;
```

Key/value entries of a normalized metadata map, in insertion order.

**Used by** (6): `metadata_entries` in [metadata.rs](clojure-reader-src-metadata_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L31)), `merge_metadata` in [metadata.rs](clojure-reader-src-metadata_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L63)), `split_metadata` in [metadata.rs](clojure-reader-src-metadata_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L78)), `metadata_span` in [metadata.rs](clojure-reader-src-metadata_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L95)), `(top level)` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L9)), `explicit_metadata` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L321))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `metadata_entries`

**fn** · `pub(crate)` · [lines 31–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L31-L50)

```rust
pub(crate) fn metadata_entries(meta: &SForm) -> Option<MetadataPairs>
```

Normalizes the descriptor `meta` of `^meta` into map entries, or `None`
when Clojure rejects the descriptor kind.

Metadata attached to the descriptor itself is ignored, as on the JVM.

**Used by** (3): `split_metadata` in [metadata.rs](clojure-reader-src-metadata_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L82)), `read_meta` in [metadata.rs](clojure-reader-src-metadata_rs) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L115)), `explicit_metadata` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L333))  
**Calls** (7): [`MetadataPairs`](clojure-reader-src-metadata_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `entries_of_each_descriptor_kind` in [mod.rs](clojure-reader-tests-unit-metadata-mod_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L130))  

### `accepts_metadata`

**fn** · `pub(crate)` · [lines 54–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L54-L59)

```rust
pub(crate) fn accepts_metadata(target: &Form) -> bool
```

Whether the form `target` can carry metadata, like a Clojure `IMeta`
value read from source.

**Used by** (2): `read_meta` in [metadata.rs](clojure-reader-src-metadata_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L124)), `explicit_metadata` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L326))  
**Calls** (1): [`Form`](clojure-syntax-src-lib_rs)  

### `merge_metadata`

**fn** · `pub(crate)` · [lines 63–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L63-L74)

```rust
pub(crate) fn merge_metadata(mut inner: MetadataPairs, outer: MetadataPairs) -> MetadataPairs
```

Adds the `outer` entries to `inner`: an equal key is replaced in place and
a new key is appended, so outer metadata wins.

**Used by** (2): `read_meta` in [metadata.rs](clojure-reader-src-metadata_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L136)), `explicit_metadata` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L340))  
**Calls** (1): [`MetadataPairs`](clojure-reader-src-metadata_rs)  

### `split_metadata`

**fn** · `pub(in ::metadata)` · [lines 78–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L78-L87)

```rust
fn split_metadata(target: SForm) -> (SForm, MetadataPairs)
```

Splits `target` into the unannotated form and the entries already attached
to it by an inner `^`.

**Used by** (1): `read_meta` in [metadata.rs](clojure-reader-src-metadata_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L122))  
**Calls** (4): [`MetadataPairs`](clojure-reader-src-metadata_rs), [`metadata_entries`](clojure-reader-src-metadata_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `metadata_span`

**fn** · `pub(in ::metadata)` · [lines 95–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L95-L101)

```rust
fn metadata_span(descriptor: Span, inherited: &MetadataPairs) -> Span
```

Span of the metadata map built from the descriptor at `descriptor` and the
`inherited` entries of metadata read on the target before it.

INVARIANT: the map runs from the descriptor's first character to the last
character of the last descriptor it merges, so it never covers the trivia
before the target and always contains the spans of its entries.

**Used by** (1): `read_meta` in [metadata.rs](clojure-reader-src-metadata_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L135))  
**Calls** (2): [`MetadataPairs`](clojure-reader-src-metadata_rs), [`Span`](clojure-span-src-lib_rs)  

### `crate::Reader::read_meta`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 112–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L112-L144)

```rust
pub(super) fn read_meta(&mut self, start: u32, syntax: &str) -> Result<SForm, Diagnostic>
```

Reads `^meta form`, spelled `syntax`, which starts at `start`, and
attaches the normalized metadata to `form`.

#### Errors

E0033 when the source ends before the descriptor or the target, E0027
for an invalid descriptor or a target that cannot carry metadata, and
otherwise any error of the two forms.

**Used by** (2): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L280)), `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L305))  
**Calls** (13): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`accepts_metadata`](clojure-reader-src-metadata_rs), [`merge_metadata`](clojure-reader-src-metadata_rs), [`metadata_entries`](clojure-reader-src-metadata_rs), [`metadata_span`](clojure-reader-src-metadata_rs), [`split_metadata`](clojure-reader-src-metadata_rs), [`read_required_form`](clojure-reader-src-prefix_form_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
