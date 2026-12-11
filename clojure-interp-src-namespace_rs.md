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

## At a glance

- **Defines:** 2 fn, 3 method
- **Entry points** (public or exported): `crate::Interp::set_namespace`
- **Used by:** [lib.rs](clojure-interp-src-lib_rs) (2), [gensym.rs](clojure-interp-src-gensym_rs) (1), [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (10), [lib.rs](clojure-value-src-lib_rs) (5), [lib.rs](clojure-span-src-lib_rs) (1)
- **Exercised by tests in:** [macro_support.rs](clojure-interp-tests-macro_support_rs) (1)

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

**Used by** (4): `with_core_and_gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L48)), `with_gensym` in [lib.rs](clojure-interp-src-lib_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L123)), `enter_namespace` in [namespace.rs](clojure-interp-src-namespace_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L32)), `invoke` in [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L84))  
**Calls** (3): [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `star_ns_names_the_current_or_assigned_namespace` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L138))  

### `crate::Interp::enter_namespace`

**method** · `pub(crate)` · in `impl crate::Interp` · [lines 29–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L29-L35)

```rust
pub(crate) fn enter_namespace(&mut self, args: &[SForm])
```

Evaluates an `ns` form's arguments: the name and its require aliases.

**Calls** (6): [`set_namespace`](clojure-interp-src-namespace_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `crate::Interp::qualified_global`

**method** · `pub(crate)` · in `impl crate::Interp` · [lines 39–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L39-L46)

```rust
pub(crate) fn qualified_global(&self, n: &Name) -> Option<&Value>
```

The global stored under `n`'s qualified name, its qualifier resolved
through the current aliases; `None` for an unqualified symbol.

**Used by** (1): `resolve` in [lib.rs](clojure-interp-src-lib_rs) ([L275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L275))  
**Calls** (2): [`Name`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `require_aliases`

**fn** · `pub(in ::namespace)` · [lines 50–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L50-L60)

```rust
fn require_aliases(clause: &SForm) -> Vec<(String, String)>
```

The `(alias, namespace)` pairs of one `ns` clause, when it is `:require`.

**Calls** (4): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `spec_alias`

**fn** · `pub(in ::namespace)` · [lines 63–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L63-L78)

```rust
fn spec_alias(spec: &SForm) -> Option<(String, String)>
```

The alias of a `[lib :as alias]` (or `:as-alias`) spec.

**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
