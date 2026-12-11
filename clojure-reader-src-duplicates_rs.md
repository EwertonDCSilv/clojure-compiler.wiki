# `src/compiler/clojure-reader/src/duplicates.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [duplicates.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs) · **Language:** Rust · **Lines:** 148 · **Functions:** 8 (8 documented)

## Overview

Rejects duplicate map keys and set elements while literals are read.

Clojure 1.12.5 builds map and set literals with `createWithCheck`, so a
duplicate fails at read time. Equality here is Clojure value equality on
reader forms, decided through [`value_key`]: metadata is ignored, lists and
vectors with equal elements are equal, sets and maps ignore order, `0.0`
equals `-0.0`, every `##NaN` is the same value (the JVM reader shares one
boxed NaN), and regex literals never equal anything. Forms that could only
coincide at run time, such as `x` and `y`, are distinct.

## At a glance

- **Defines:** 1 enum, 7 fn, 1 method
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (5)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (6), [lib.rs](clojure-span-src-lib_rs) (3), [lib.rs](clojure-diagnostics-src-lib_rs) (2)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-duplicates-mod_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L18) | enum | `DistinctEntries` | Literal whose entries must be pairwise distinct. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L34) | method | `crate::Reader::reject_duplicates` | Reports E0031 on the first entry equal to an earlier one. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L63) | fn | `first_duplicate` | Returns the earliest pair `(first, repeated)` of entries with equal values. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L83) | fn | `value_key` | Builds a key that two forms share exactly when their read values are equal. |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L103) | fn | `float_key` | Keys a float so that `0.0` matches `-0.0` and every NaN matches NaN. |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L114) | fn | `item_keys` | Keys of every item, or None when one has no comparable key. |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L119) | fn | `pair_keys` | Keys of map entries as `key=value`, or None. |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L133) | fn | `sorted` | `keys` in order, so set and map keys ignore element order. |
| [140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L140) | fn | `line_column` | Converts a byte offset into a one-based line and character column, with the same LF, CR, and CRLF line rule as the diagnostics `clojure_span::SourceMap`. |

## Items

### `DistinctEntries`

**enum** · `pub(crate)` · [lines 18–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L18-L23)

```rust
pub(crate) enum DistinctEntries
```

Literal whose entries must be pairwise distinct.

**Used by** (4): `reject_duplicates` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L36)), `(top level)` in [lib.rs](clojure-reader-src-lib_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L25)), `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L295)), `map_from_items` in [lib.rs](clojure-reader-src-lib_rs) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L456))  

| Member | Description |
| --- | --- |
| `MapKeys` | Keys of a `{...}` map literal. |
| `SetElements` | Elements of a `#{...}` set literal. |

### `crate::Reader::reject_duplicates`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 34–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L34-L56)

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

**Used by** (2): `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L295)), `map_from_items` in [lib.rs](clojure-reader-src-lib_rs) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L456))  
**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_note`](clojure-diagnostics-src-lib_rs), [`DistinctEntries`](clojure-reader-src-duplicates_rs), [`first_duplicate`](clojure-reader-src-duplicates_rs), [`line_column`](clojure-reader-src-duplicates_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `first_duplicate`

**fn** · `pub(in ::duplicates)` · [lines 63–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L63-L77)

```rust
fn first_duplicate<'f>(
    entries: impl IntoIterator<Item = &'f SForm>,
) -> Option<(&'f SForm, &'f SForm)>
```

Returns the earliest pair `(first, repeated)` of entries with equal values.

Runs in time linear in the total size of the entries, plus sorting inside
nested sets and maps.

**Used by** (1): `reject_duplicates` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L39))  
**Calls** (2): [`value_key`](clojure-reader-src-duplicates_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `first_duplicate_returns_the_earliest_repeat` in [mod.rs](clojure-reader-tests-unit-duplicates-mod_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L44))  

### `value_key`

**fn** · `pub(in ::duplicates)` · [lines 83–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L83-L100)

```rust
fn value_key(form: &Form) -> Option<String>
```

Builds a key that two forms share exactly when their read values are equal.

Returns `None` for a form that equals no other literal: a regex, or a
collection that contains one.

**Used by** (3): `first_duplicate` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L68)), `item_keys` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L115)), `pair_keys` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L125))  
**Calls** (5): [`float_key`](clojure-reader-src-duplicates_rs), [`item_keys`](clojure-reader-src-duplicates_rs), [`pair_keys`](clojure-reader-src-duplicates_rs), [`sorted`](clojure-reader-src-duplicates_rs), [`Form`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `key` in [mod.rs](clojure-reader-tests-unit-duplicates-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L8))  

### `float_key`

**fn** · `pub(in ::duplicates)` · [lines 103–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L103-L111)

```rust
fn float_key(value: f64) -> String
```

Keys a float so that `0.0` matches `-0.0` and every NaN matches NaN.

**Used by** (1): `value_key` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L90))  

### `item_keys`

**fn** · `pub(in ::duplicates)` · [lines 114–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L114-L116)

```rust
fn item_keys(items: &[SForm]) -> Option<Vec<String>>
```

Keys of every item, or None when one has no comparable key.

**Used by** (1): `value_key` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L95))  
**Calls** (3): [`value_key`](clojure-reader-src-duplicates_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `pair_keys`

**fn** · `pub(in ::duplicates)` · [lines 119–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L119-L130)

```rust
fn pair_keys(pairs: &[(SForm, SForm)]) -> Option<Vec<String>>
```

Keys of map entries as `key=value`, or None.

**Used by** (1): `value_key` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L97))  
**Calls** (3): [`value_key`](clojure-reader-src-duplicates_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `sorted`

**fn** · `pub(in ::duplicates)` · [lines 133–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L133-L136)

```rust
fn sorted(mut keys: Vec<String>) -> Vec<String>
```

`keys` in order, so set and map keys ignore element order.

**Used by** (1): `value_key` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L96))  

### `line_column`

**fn** · `pub(in ::duplicates)` · [lines 140–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L140-L143)

```rust
fn line_column(text: &str, offset: u32) -> (usize, usize)
```

Converts a byte offset into a one-based line and character column, with
the same LF, CR, and CRLF line rule as the diagnostics `clojure_span::SourceMap`.

**Used by** (1): `reject_duplicates` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L46))  
**Calls** (1): [`line_col_of`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `line_column_counts_characters_after_the_last_newline` in [mod.rs](clojure-reader-tests-unit-duplicates-mod_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/duplicates/mod.rs#L52))
