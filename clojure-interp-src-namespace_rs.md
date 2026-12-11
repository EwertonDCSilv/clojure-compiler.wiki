# `src/compiler/clojure-interp/src/namespace.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [namespace.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs) · **Language:** Rust · **Lines:** 79 · **Functions:** 5 (5 documented)

## Overview

Current-namespace state of the bootstrap interpreter (`*ns*`, issue #256).

`ns` forms and the CLI's macro expander set the current namespace. As on the
JVM, the expander makes `*ns*` name the namespace being compiled while a macro
expands, so a macro such as `io.pedestal.log/debug` sees its caller.
Interpreter namespaces are names only: `*ns*` is the namespace's symbol rather
than a namespace object, and `ns-name` returns that symbol.

An `ns` form also records its `(:require [lib :as alias])` aliases (#429).
Globals stay in one flat table; the few library functions the interpreter
provides by qualified name (`clojure.string/join`) are stored under that
name, and a qualified symbol resolves to them through the alias or the full
namespace before falling back to its simple name.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L23) | method | `crate::Interp::set_namespace` | Makes `ns` the current namespace: `*ns*` evaluates to its symbol. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L29) | method | `crate::Interp::enter_namespace` | Evaluates an `ns` form's arguments: the name and its require aliases. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L39) | method | `crate::Interp::qualified_global` | The global stored under `n`'s qualified name, its qualifier resolved through the current aliases; `None` for an unqualified symbol. |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L50) | fn | `require_aliases` | The `(alias, namespace)` pairs of one `ns` clause, when it is `:require`. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L63) | fn | `spec_alias` | The alias of a `[lib :as alias]` (or `:as-alias`) spec. |

## Items

### `crate::Interp::set_namespace`

**method** · `pub` · in `impl crate::Interp` · [lines 23–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L23-L26)

```rust
pub fn set_namespace(&mut self, ns: &str)
```

Makes `ns` the current namespace: `*ns*` evaluates to its symbol.

`str`, `name` of `ns-name` and printing give the name as on the JVM.

### `crate::Interp::enter_namespace`

**method** · `pub(crate)` · in `impl crate::Interp` · [lines 29–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L29-L35)

```rust
pub(crate) fn enter_namespace(&mut self, args: &[SForm])
```

Evaluates an `ns` form's arguments: the name and its require aliases.

### `crate::Interp::qualified_global`

**method** · `pub(crate)` · in `impl crate::Interp` · [lines 39–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L39-L46)

```rust
pub(crate) fn qualified_global(&self, n: &Name) -> Option<&Value>
```

The global stored under `n`'s qualified name, its qualifier resolved
through the current aliases; `None` for an unqualified symbol.

### `require_aliases`

**fn** · `pub(in ::namespace)` · [lines 50–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L50-L60)

```rust
fn require_aliases(clause: &SForm) -> Vec<(String, String)>
```

The `(alias, namespace)` pairs of one `ns` clause, when it is `:require`.

### `spec_alias`

**fn** · `pub(in ::namespace)` · [lines 63–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L63-L78)

```rust
fn spec_alias(spec: &SForm) -> Option<(String, String)>
```

The alias of a `[lib :as alias]` (or `:as-alias`) spec.
