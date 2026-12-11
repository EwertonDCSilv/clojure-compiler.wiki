# `src/compiler/clojure-analyzer/src/records.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [records.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs) · **Language:** Rust · **Lines:** 169 · **Functions:** 7 (7 documented)

## Overview

Inline protocol implementations of `defrecord` (issue #303).

`(defrecord Name `fields` Proto (method [this args] body) ...)` becomes the plain
`(defrecord Name `fields`)` followed by `(extend-type Name Proto (method ...) ...)`,
the form native dispatch already registers. Inside each method the record's
fields are bound by name, as on the JVM, and then the method's own parameters,
so parameters shadow fields. Parameters are renamed to fresh locals first, so a
parameter pattern such as `_` still works.

A `defrecord` whose map factory the program mentions also gets it (issue #313):
`(map->Name m)` builds the record from the field values of `m`, absent fields
being `nil`, then associates every entry of `m`, so extra keys are kept as on
the JVM. Unreferenced factories are not generated, so programs that do not use
them compile exactly as before.

## At a glance

- **Defines:** 7 fn
- **Used by:** [top_level.rs](clojure-analyzer-src-top_level_rs) (2)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (19), [lib.rs](clojure-span-src-lib_rs) (14), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (1), [top_level.rs](clojure-analyzer-src-top_level_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-records-mod_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L21) | fn | `split_inline_impls` | `forms` with every `defrecord` carrying inline implementations split in two. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L36) | fn | `with_map_factories` | `forms` with a `map->Name` factory `defn` after every `(defrecord Name `fields`)` whose factory some form mentions, qualified or not. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L53) | fn | `collect_factory_names` | Adds to `used` the name of every `map->...` symbol in `form`, ignoring its namespace. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L72) | fn | `map_factory` | `(defn map->Name `m` (reduce-kv (fn [r k v] (assoc r k v)) (->Name (get m :f) ...) m))`. |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L99) | fn | `split` | The plain record and its `extend-type`, or `None` for other forms. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L126) | fn | `sym` | Unqualified symbol at `span`. |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L131) | fn | `method_with_fields` | `(m [this args] body)` → `(m [p0 p1] (let [field (get p0 :field) ... |

## Items

### `split_inline_impls`

**fn** · `pub(crate)` · [lines 21–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L21-L30)

```rust
pub(crate) fn split_inline_impls(forms: &[SForm]) -> Vec<SForm>
```

`forms` with every `defrecord` carrying inline implementations split in two.

**Used by** (1): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L63))  
**Calls** (2): [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (2): `split_source` in [mod.rs](clojure-analyzer-tests-unit-records-mod_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L7)), `factories` in [mod.rs](clojure-analyzer-tests-unit-records-mod_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L34))  

### `with_map_factories`

**fn** · `pub(crate)` · [lines 36–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L36-L50)

```rust
pub(crate) fn with_map_factories(forms: Vec<SForm>) -> Vec<SForm>
```

`forms` with a `map->Name` factory `defn` after every `(defrecord Name `fields`)`
whose factory some form mentions, qualified or not.

Must run after `split_inline_impls`, which leaves only plain records.

**Used by** (1): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L63))  
**Calls** (6): [`collect_factory_names`](clojure-analyzer-src-records_rs), [`map_factory`](clojure-analyzer-src-records_rs), [`match_defrecord`](clojure-analyzer-src-top_level_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `factories` in [mod.rs](clojure-analyzer-tests-unit-records-mod_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L34))  

### `collect_factory_names`

**fn** · `pub(in ::records)` · [lines 53–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L53-L69)

```rust
fn collect_factory_names(form: &SForm, used: &mut HashSet<String>)
```

Adds to `used` the name of every `map->...` symbol in `form`, ignoring its namespace.

**Used by** (1): `with_map_factories` in [records.rs](clojure-analyzer-src-records_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L40))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `map_factory`

**fn** · `pub(in ::records)` · [lines 72–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L72-L96)

```rust
fn map_factory(name: &str, fields: &[String], span: Span) -> SForm
```

`(defn map->Name `m` (reduce-kv (fn [r k v] (assoc r k v)) (->Name (get m :f) ...) m))`.

**Used by** (1): `with_map_factories` in [records.rs](clojure-analyzer-src-records_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L45))  
**Calls** (7): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `split`

**fn** · `pub(in ::records)` · [lines 99–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L99-L123)

```rust
fn split(form: &SForm) -> Option<(SForm, SForm)>
```

The plain record and its `extend-type`, or `None` for other forms.

**Calls** (6): [`method_with_fields`](clojure-analyzer-src-records_rs), [`Spanned`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `sym`

**fn** · `pub(in ::records)` · [lines 126–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L126-L128)

```rust
fn sym(text: &str, span: Span) -> SForm
```

Unqualified symbol at `span`.

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `method_with_fields`

**fn** · `pub(in ::records)` · [lines 131–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L131-L164)

```rust
fn method_with_fields(method: &[SForm], fields: &[SForm], span: Span) -> Option<SForm>
```

`(m [this args] body)` → `(m [p0 p1] (let [field (get p0 :field) ... this p0 args p1] body))`.

**Used by** (1): `split` in [records.rs](clojure-analyzer-src-records_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L117))  
**Calls** (10): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
