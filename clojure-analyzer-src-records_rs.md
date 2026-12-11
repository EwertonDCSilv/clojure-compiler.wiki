# `src/compiler/clojure-analyzer/src/records.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [records.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs) · **Language:** Rust · **Lines:** 168 · **Functions:** 7 (6 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L21) | fn | `split_inline_impls` | `forms` with every `defrecord` carrying inline implementations split in two. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L36) | fn | `with_map_factories` | `forms` with a `map->Name` factory `defn` after every `(defrecord Name `fields`)` whose factory some form mentions, qualified or not. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L53) | fn | `collect_factory_names` | Adds to `used` the name of every `map->...` symbol in `form`, ignoring its namespace. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L72) | fn | `map_factory` | `(defn map->Name `m` (reduce-kv (fn [r k v] (assoc r k v)) (->Name (get m :f) ...) m))`. |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L99) | fn | `split` | The plain record and its `extend-type`, or `None` for other forms. |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L125) | fn | `sym` | *undocumented* |
| [130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L130) | fn | `method_with_fields` | `(m [this args] body)` → `(m [p0 p1] (let [field (get p0 :field) ... |

## Items

### `split_inline_impls`

**fn** · `pub(crate)` · [lines 21–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L21-L30)

```rust
pub(crate) fn split_inline_impls(forms: &[SForm]) -> Vec<SForm>
```

`forms` with every `defrecord` carrying inline implementations split in two.

### `with_map_factories`

**fn** · `pub(crate)` · [lines 36–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L36-L50)

```rust
pub(crate) fn with_map_factories(forms: Vec<SForm>) -> Vec<SForm>
```

`forms` with a `map->Name` factory `defn` after every `(defrecord Name `fields`)`
whose factory some form mentions, qualified or not.

Must run after `split_inline_impls`, which leaves only plain records.

### `collect_factory_names`

**fn** · `pub(in ::records)` · [lines 53–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L53-L69)

```rust
fn collect_factory_names(form: &SForm, used: &mut HashSet<String>)
```

Adds to `used` the name of every `map->...` symbol in `form`, ignoring its namespace.

### `map_factory`

**fn** · `pub(in ::records)` · [lines 72–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L72-L96)

```rust
fn map_factory(name: &str, fields: &[String], span: Span) -> SForm
```

`(defn map->Name `m` (reduce-kv (fn [r k v] (assoc r k v)) (->Name (get m :f) ...) m))`.

### `split`

**fn** · `pub(in ::records)` · [lines 99–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L99-L123)

```rust
fn split(form: &SForm) -> Option<(SForm, SForm)>
```

The plain record and its `extend-type`, or `None` for other forms.

### `sym`

**fn** · `pub(in ::records)` · [lines 125–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L125-L127)

```rust
fn sym(text: &str, span: Span) -> SForm
```

*undocumented.*

### `method_with_fields`

**fn** · `pub(in ::records)` · [lines 130–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L130-L163)

```rust
fn method_with_fields(method: &[SForm], fields: &[SForm], span: Span) -> Option<SForm>
```

`(m [this args] body)` → `(m [p0 p1] (let [field (get p0 :field) ... this p0 args p1] body))`.
