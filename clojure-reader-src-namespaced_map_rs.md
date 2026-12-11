# `src/compiler/clojure-reader/src/namespaced_map.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [namespaced_map.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs) · **Language:** Rust · **Lines:** 153 · **Functions:** 9 (9 documented)

## Overview

Namespaced map literals `#:ns{...}`, `#::{...}` and `#::alias{...}`, read as
Clojure 1.12.5 `LispReader$NamespaceMapReader` does.

After `#:` the reader reads one complete form, which must be a symbol
without a namespace; its metadata is ignored. After `#::` it uses the
current namespace when whitespace or `{` follows, and otherwise reads a
symbol that must be a static alias. Only whitespace and commas may separate
the namespace from `{`; a comment may not.

Each key that is a simple keyword or symbol receives the namespace, a key
qualified by `_` loses its namespace, and every other key and every value is
kept as read, so nested maps keep their own context. A symbol key that
changes loses its metadata, as `Symbol.intern` does on the JVM. The result
is an ordinary `Form::Map` spanning the whole literal, whose duplicate keys
are checked after qualification.

Errors: E0039 when the namespace is missing or is not a simple symbol, E0040
when no `{` follows it, E0023 or E0024 for auto-resolution without a reader
context or with an unknown alias, E0033 at end of file, and the ordinary map
diagnostics (E0004, E0005, E0006, E0031).

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L30) | method | `crate::Reader::read_namespaced_map` | Reads a namespaced map whose `#` starts at `start`; `:` is next. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L49) | method | `crate::Reader::map_namespace` | Reads the namespace that follows `#:` or `#::`. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L78) | method | `crate::Reader::resolve_map_namespace` | Resolves the current namespace (`None`) or a static alias for `#::`. |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L87) | method | `crate::Reader::missing_namespace` | Builds E0039 for a `#:` or `#::` prefix, spanning `prefix`, without a namespace. |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L93) | method | `crate::Reader::invalid_namespace` | Builds E0039 for the form `namespace`, which is not a simple symbol. |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L103) | method | `crate::Reader::missing_map` | Builds E0040 when no `{` follows the namespace of the literal at `start`. |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L114) | fn | `qualify_keys` | Qualifies the keys, the forms at even positions, of a map's `items`. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L129) | fn | `qualify_key` | Gives a simple keyword or symbol `key` the `namespace`, and strips `_/`. |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L142) | fn | `qualified` | The new name of a key named `name`, or `None` when it keeps its namespace. |

## Items

### `crate::Reader::read_namespaced_map`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 30–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L30-L43)

```rust
pub(super) fn read_namespaced_map(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Reads a namespaced map whose `#` starts at `start`; `:` is next.

### `crate::Reader::map_namespace`

**method** · `pub(in ::namespaced_map)` · in `impl crate::Reader` · [lines 49–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L49-L75)

```rust
fn map_namespace(&mut self, start: u32, auto: bool) -> Result<String, Diagnostic>
```

Reads the namespace that follows `#:` or `#::`.

With `auto`, whitespace or `{` selects the current namespace and a
symbol names an alias; without it, whitespace or `{` is E0039.

### `crate::Reader::resolve_map_namespace`

**method** · `pub(in ::namespaced_map)` · in `impl crate::Reader` · [lines 78–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L78-L84)

```rust
fn resolve_map_namespace(&self, alias: Option<&str>, span: Span) -> Result<String, Diagnostic>
```

Resolves the current namespace (`None`) or a static alias for `#::`.

### `crate::Reader::missing_namespace`

**method** · `pub(in ::namespaced_map)` · in `impl crate::Reader` · [lines 87–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L87-L90)

```rust
fn missing_namespace(&self, prefix: Span) -> Diagnostic
```

Builds E0039 for a `#:` or `#::` prefix, spanning `prefix`, without a namespace.

### `crate::Reader::invalid_namespace`

**method** · `pub(in ::namespaced_map)` · in `impl crate::Reader` · [lines 93–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L93-L100)

```rust
fn invalid_namespace(&self, namespace: &Form, span: Span) -> Diagnostic
```

Builds E0039 for the form `namespace`, which is not a simple symbol.

### `crate::Reader::missing_map`

**method** · `pub(in ::namespaced_map)` · in `impl crate::Reader` · [lines 103–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L103-L110)

```rust
fn missing_map(&self, start: u32) -> Diagnostic
```

Builds E0040 when no `{` follows the namespace of the literal at `start`.

### `qualify_keys`

**fn** · `pub(in ::namespaced_map)` · [lines 114–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L114-L126)

```rust
fn qualify_keys(items: Vec<SForm>, namespace: &str) -> Vec<SForm>
```

Qualifies the keys, the forms at even positions, of a map's `items`.

### `qualify_key`

**fn** · `pub(in ::namespaced_map)` · [lines 129–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L129-L139)

```rust
fn qualify_key(key: SForm, namespace: &str) -> SForm
```

Gives a simple keyword or symbol `key` the `namespace`, and strips `_/`.

### `qualified`

**fn** · `pub(in ::namespaced_map)` · [lines 142–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L142-L148)

```rust
fn qualified(name: &Name, namespace: &str) -> Option<Name>
```

The new name of a key named `name`, or `None` when it keeps its namespace.
