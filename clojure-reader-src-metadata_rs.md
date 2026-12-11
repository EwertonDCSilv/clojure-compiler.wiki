# `src/compiler/clojure-reader/src/metadata.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [metadata.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs) · **Language:** Rust · **Lines:** 150 · **Functions:** 6 (6 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L25) | type | `MetadataPairs` | Key/value entries of a normalized metadata map, in insertion order. |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L31) | fn | `metadata_entries` | Normalizes the descriptor `meta` of `^meta` into map entries, or `None` when Clojure rejects the descriptor kind. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L54) | fn | `accepts_metadata` | Whether the form `target` can carry metadata, like a Clojure `IMeta` value read from source. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L63) | fn | `merge_metadata` | Adds the `outer` entries to `inner`: an equal key is replaced in place and a new key is appended, so outer metadata wins. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L78) | fn | `split_metadata` | Splits `target` into the unannotated form and the entries already attached to it by an inner `^`. |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L95) | fn | `metadata_span` | Span of the metadata map built from the descriptor at `descriptor` and the `inherited` entries of metadata read on the target before it. |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L112) | method | `crate::Reader::read_meta` | Reads `^meta form`, spelled `syntax`, which starts at `start`, and attaches the normalized metadata to `form`. |

## Items

### `MetadataPairs`

**type** · `pub(crate)` · [lines 25–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L25)

```rust
pub(crate) type MetadataPairs = Vec<(SForm, SForm)>;
```

Key/value entries of a normalized metadata map, in insertion order.

### `metadata_entries`

**fn** · `pub(crate)` · [lines 31–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L31-L50)

```rust
pub(crate) fn metadata_entries(meta: &SForm) -> Option<MetadataPairs>
```

Normalizes the descriptor `meta` of `^meta` into map entries, or `None`
when Clojure rejects the descriptor kind.

Metadata attached to the descriptor itself is ignored, as on the JVM.

### `accepts_metadata`

**fn** · `pub(crate)` · [lines 54–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L54-L59)

```rust
pub(crate) fn accepts_metadata(target: &Form) -> bool
```

Whether the form `target` can carry metadata, like a Clojure `IMeta`
value read from source.

### `merge_metadata`

**fn** · `pub(crate)` · [lines 63–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L63-L74)

```rust
pub(crate) fn merge_metadata(mut inner: MetadataPairs, outer: MetadataPairs) -> MetadataPairs
```

Adds the `outer` entries to `inner`: an equal key is replaced in place and
a new key is appended, so outer metadata wins.

### `split_metadata`

**fn** · `pub(in ::metadata)` · [lines 78–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L78-L87)

```rust
fn split_metadata(target: SForm) -> (SForm, MetadataPairs)
```

Splits `target` into the unannotated form and the entries already attached
to it by an inner `^`.

### `metadata_span`

**fn** · `pub(in ::metadata)` · [lines 95–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L95-L101)

```rust
fn metadata_span(descriptor: Span, inherited: &MetadataPairs) -> Span
```

Span of the metadata map built from the descriptor at `descriptor` and the
`inherited` entries of metadata read on the target before it.

INVARIANT: the map runs from the descriptor's first character to the last
character of the last descriptor it merges, so it never covers the trivia
before the target and always contains the spans of its entries.

### `crate::Reader::read_meta`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 112–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L112-L144)

```rust
pub(super) fn read_meta(&mut self, start: u32, syntax: &str) -> Result<SForm, Diagnostic>
```

Reads `^meta form`, spelled `syntax`, which starts at `start`, and
attaches the normalized metadata to `form`.

#### Errors

E0033 when the source ends before the descriptor or the target, E0027
for an invalid descriptor or a target that cannot carry metadata, and
otherwise any error of the two forms.
