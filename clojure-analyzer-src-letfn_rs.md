# `src/compiler/clojure-analyzer/src/letfn.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [letfn.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs) · **Language:** Rust · **Lines:** 197 · **Functions:** 9 (9 documented)

## Overview

`letfn`: mutually recursive local functions (issue #465).

`(letfn [(f params body...) ...] body...)` binds each name to its function in
the body and inside every function. A native closure captures values when it
is created, so a function that mentions a `letfn` name reads it from a cell,
as a self-referring named `fn` does (`crate::named_fn`). The cells are
filled before the body runs:

```text
(let* [cell-f (clojure.core/atom nil) cell-g (clojure.core/atom nil)
       f (fn [n] (let* [g (clojure.core/deref cell-g)] (g n)))
       g (fn [n] (let* [f (clojure.core/deref cell-f)] (f n)))]
  (clojure.core/reset! cell-f f) (clojure.core/reset! cell-g g)
  body...)
```

Each method binds only the names it mentions and its parameters do not
shadow; `recur` still targets the method, because the `let*` wraps its whole
body after an optional condition map. Names no function mentions get no cell.
A malformed `letfn` stays unexpanded and is reported by the analyzer.

## At a glance

- **Defines:** 5 fn, 4 method, 2 struct
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (20), [lib.rs](clojure-span-src-lib_rs) (11), [named_fn.rs](clojure-analyzer-src-named_fn_rs) (2), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (2), [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L28) | struct | `FnSpec` | One function of a `letfn` binding vector. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L40) | fn | `parse_spec` | Parses `(name `params` body...)` or `(name (`params` body...)...)`, or `None`. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L77) | struct | `Builder` | Form builders sharing the span of the `letfn` call. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L83) | method | `Builder::sym` | Unqualified symbol at the expansion span. |
| [88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L88) | method | `Builder::core` | `clojure.core`-qualified symbol, which user locals cannot shadow. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L96) | method | `Builder::list` | List form at the expansion span. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L101) | method | `Builder::vector` | Vector form at the expansion span. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L109) | fn | `wrap_method` | The method ``params` body...` with each celled name it mentions, and its parameters do not, bound from its cell around the body (after a leading condition map). |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L133) | fn | `function` | The anonymous `fn` of `spec`, its methods reading celled names. |
| [148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L148) | fn | `is_referenced` | Whether some function of `specs` mentions `name` in a method. |
| [157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L157) | fn | `expand` | Rewrites `(letfn [fnspecs...] body...)`, or returns `None` for another head or a malformed call. |

## Items

### `FnSpec`

**struct** · `pub(in ::letfn)` · [lines 28–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L28-L37)

```rust
struct FnSpec<'a>
```

One function of a `letfn` binding vector.

**Used by** (5): `parse_spec` in [letfn.rs](clojure-analyzer-src-letfn_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L40)), `wrap_method` in [letfn.rs](clojure-analyzer-src-letfn_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L109)), `function` in [letfn.rs](clojure-analyzer-src-letfn_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L133)), `is_referenced` in [letfn.rs](clojure-analyzer-src-letfn_rs) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L148)), `expand` in [letfn.rs](clojure-analyzer-src-letfn_rs) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L172))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

| Member | Description |
| --- | --- |
| `name` | The name symbol as written. |
| `text` | The unqualified name. |
| `methods` | Each method as `[params] body...`. |
| `single` | Whether the methods were written without their own lists, `(f [x] ...)`. |

### `parse_spec`

**fn** · `pub(in ::letfn)` · [lines 40–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L40-L74)

```rust
fn parse_spec(spec: &SForm) -> Option<FnSpec<'_>>
```

Parses `(name `params` body...)` or `(name (`params` body...)...)`, or `None`.

**Calls** (6): [`FnSpec`](clojure-analyzer-src-letfn_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Builder`

**struct** · `pub(in ::letfn)` · [lines 77–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L77-L79)

```rust
struct Builder
```

Form builders sharing the span of the `letfn` call.

**Calls** (1): [`Span`](clojure-span-src-lib_rs)  

| Member | Description |
| --- | --- |
| `span` | — |

### `Builder::sym`

**method** · `pub(in ::letfn)` · in `impl Builder` · [lines 83–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L83-L85)

```rust
fn sym(&self, text: &str) -> SForm
```

Unqualified symbol at the expansion span.

**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::core`

**method** · `pub(in ::letfn)` · in `impl Builder` · [lines 88–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L88-L93)

```rust
fn core(&self, text: &str) -> SForm
```

`clojure.core`-qualified symbol, which user locals cannot shadow.

**Calls** (4): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::list`

**method** · `pub(in ::letfn)` · in `impl Builder` · [lines 96–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L96-L98)

```rust
fn list(&self, items: Vec<SForm>) -> SForm
```

List form at the expansion span.

**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::vector`

**method** · `pub(in ::letfn)` · in `impl Builder` · [lines 101–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L101-L103)

```rust
fn vector(&self, items: Vec<SForm>) -> SForm
```

Vector form at the expansion span.

**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `wrap_method`

**fn** · `pub(in ::letfn)` · [lines 109–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L109-L130)

```rust
fn wrap_method(b: &Builder, method: &[SForm], cells: &[(&FnSpec<'_>, SForm)]) -> Vec<SForm>
```

The method ``params` body...` with each celled name it mentions, and its
parameters do not, bound from its cell around the body (after a leading
condition map).

**Used by** (1): `function` in [letfn.rs](clojure-analyzer-src-letfn_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L136))  
**Calls** (6): [`FnSpec`](clojure-analyzer-src-letfn_rs), [`mentions`](clojure-analyzer-src-named_fn_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `function`

**fn** · `pub(in ::letfn)` · [lines 133–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L133-L145)

```rust
fn function(b: &Builder, spec: &FnSpec<'_>, cells: &[(&FnSpec<'_>, SForm)]) -> SForm
```

The anonymous `fn` of `spec`, its methods reading celled names.

**Calls** (4): [`FnSpec`](clojure-analyzer-src-letfn_rs), [`wrap_method`](clojure-analyzer-src-letfn_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `is_referenced`

**fn** · `pub(in ::letfn)` · [lines 148–153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L148-L153)

```rust
fn is_referenced(specs: &[FnSpec<'_>], name: &str) -> bool
```

Whether some function of `specs` mentions `name` in a method.

**Used by** (1): `expand` in [letfn.rs](clojure-analyzer-src-letfn_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L174))  
**Calls** (2): [`FnSpec`](clojure-analyzer-src-letfn_rs), [`mentions`](clojure-analyzer-src-named_fn_rs)  

### `expand`

**fn** · `pub(crate)` · [lines 157–192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L157-L192)

```rust
pub(crate) fn expand(
    head: &str,
    args: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Option<SForm>
```

Rewrites `(letfn [fnspecs...] body...)`, or returns `None` for another head
or a malformed call.

**Calls** (10): [`Gensym`](clojure-analyzer-src-destructure-pattern_rs), [`FnSpec`](clojure-analyzer-src-letfn_rs), [`is_referenced`](clojure-analyzer-src-letfn_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
