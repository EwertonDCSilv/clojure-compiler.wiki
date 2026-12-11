# `src/compiler/clojure-reader/src/duplicates.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [duplicates.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs) · **Language:** Rust · **Lines:** 145 · **Functions:** 8 (5 documented)

## Overview

Rejects duplicate map keys and set elements while literals are read.

Clojure 1.12.5 builds map and set literals with `createWithCheck`, so a
duplicate fails at read time. Equality here is Clojure value equality on
reader forms, decided through [`value_key`]: metadata is ignored, lists and
vectors with equal elements are equal, sets and maps ignore order, `0.0`
equals `-0.0`, every `##NaN` is the same value (the JVM reader shares one
boxed NaN), and regex literals never equal anything. Forms that could only
coincide at run time, such as `x` and `y`, are distinct.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L18) | enum | `DistinctEntries` | Literal whose entries must be pairwise distinct. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L34) | method | `crate::Reader::reject_duplicates` | Reports E0031 on the first entry equal to an earlier one. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L63) | fn | `first_duplicate` | Returns the earliest pair `(first, repeated)` of entries with equal values. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L83) | fn | `value_key` | Builds a key that two forms share exactly when their read values are equal. |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L103) | fn | `float_key` | Keys a float so that `0.0` matches `-0.0` and every NaN matches NaN. |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L113) | fn | `item_keys` | *undocumented* |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L117) | fn | `pair_keys` | *undocumented* |
| [130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L130) | fn | `sorted` | *undocumented* |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L137) | fn | `line_column` | Converts a byte offset into a one-based line and character column, with the same LF, CR, and CRLF line rule as the diagnostics `clojure_span::SourceMap`. |

## Items

### `DistinctEntries`

**enum** · `pub(crate)` · [lines 18–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L18-L23)

```rust
pub(crate) enum DistinctEntries
```

Literal whose entries must be pairwise distinct.

| Member | Description |
| --- | --- |
| `MapKeys` | Keys of a `{...}` map literal. |
| `SetElements` | Elements of a `#{...}` set literal. |

### `crate::Reader::reject_duplicates`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 34–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L34-L56)

```rust
pub(super) fn reject_duplicates<'f>(
    &self,
    kind: DistinctEntries,
    entries: impl IntoIterator<Item = &'f SForm>,
) -> Result<(), Diagnostic>
```

Reports E0031 on the first entry equal to an earlier one.

The span marks the repeated entry; a note gives the line and column of
the first occurrence.

#### Errors

Returns E0031 when two entries have equal read values.

### `first_duplicate`

**fn** · `pub(in ::duplicates)` · [lines 63–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L63-L77)

```rust
fn first_duplicate<'f>(
    entries: impl IntoIterator<Item = &'f SForm>,
) -> Option<(&'f SForm, &'f SForm)>
```

Returns the earliest pair `(first, repeated)` of entries with equal values.

Runs in time linear in the total size of the entries, plus sorting inside
nested sets and maps.

### `value_key`

**fn** · `pub(in ::duplicates)` · [lines 83–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L83-L100)

```rust
fn value_key(form: &Form) -> Option<String>
```

Builds a key that two forms share exactly when their read values are equal.

Returns `None` for a form that equals no other literal: a regex, or a
collection that contains one.

### `float_key`

**fn** · `pub(in ::duplicates)` · [lines 103–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L103-L111)

```rust
fn float_key(value: f64) -> String
```

Keys a float so that `0.0` matches `-0.0` and every NaN matches NaN.

### `item_keys`

**fn** · `pub(in ::duplicates)` · [lines 113–115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L113-L115)

```rust
fn item_keys(items: &[SForm]) -> Option<Vec<String>>
```

*undocumented.*

### `pair_keys`

**fn** · `pub(in ::duplicates)` · [lines 117–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L117-L128)

```rust
fn pair_keys(pairs: &[(SForm, SForm)]) -> Option<Vec<String>>
```

*undocumented.*

### `sorted`

**fn** · `pub(in ::duplicates)` · [lines 130–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L130-L133)

```rust
fn sorted(mut keys: Vec<String>) -> Vec<String>
```

*undocumented.*

### `line_column`

**fn** · `pub(in ::duplicates)` · [lines 137–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L137-L140)

```rust
fn line_column(text: &str, offset: u32) -> (usize, usize)
```

Converts a byte offset into a one-based line and character column, with
the same LF, CR, and CRLF line rule as the diagnostics `clojure_span::SourceMap`.
