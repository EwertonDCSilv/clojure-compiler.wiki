# `src/compiler/clojure-analyzer/src/letfn.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [letfn.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs) · **Language:** Rust · **Lines:** 193 · **Functions:** 9 (5 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L28) | struct | `FnSpec` | One function of a `letfn` binding vector. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L40) | fn | `parse_spec` | Parses `(name `params` body...)` or `(name (`params` body...)...)`, or `None`. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L77) | struct | `Builder` | Form builders sharing the span of the `letfn` call. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L82) | method | `Builder::sym` | *undocumented* |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L86) | method | `Builder::core` | *undocumented* |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L93) | method | `Builder::list` | *undocumented* |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L97) | method | `Builder::vector` | *undocumented* |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L105) | fn | `wrap_method` | The method ``params` body...` with each celled name it mentions, and its parameters do not, bound from its cell around the body (after a leading condition map). |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L129) | fn | `function` | The anonymous `fn` of `spec`, its methods reading celled names. |
| [144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L144) | fn | `is_referenced` | Whether some function of `specs` mentions `name` in a method. |
| [153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L153) | fn | `expand` | Rewrites `(letfn [fnspecs...] body...)`, or returns `None` for another head or a malformed call. |

## Items

### `FnSpec`

**struct** · `pub(in ::letfn)` · [lines 28–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L28-L37)

```rust
struct FnSpec<'a>
```

One function of a `letfn` binding vector.

| Member | Description |
| --- | --- |
| `name` | The name symbol as written. |
| `text` | The unqualified name. |
| `methods` | Each method as `[params] body...`. |
| `single` | Whether the methods were written without their own lists, `(f [x] ...)`. |

### `parse_spec`

**fn** · `pub(in ::letfn)` · [lines 40–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L40-L74)

```rust
fn parse_spec(spec: &SForm) -> Option<FnSpec<'_>>
```

Parses `(name `params` body...)` or `(name (`params` body...)...)`, or `None`.

### `Builder`

**struct** · `pub(in ::letfn)` · [lines 77–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L77-L79)

```rust
struct Builder
```

Form builders sharing the span of the `letfn` call.

| Member | Description |
| --- | --- |
| `span` | — |

### `Builder::sym`

**method** · `pub(in ::letfn)` · in `impl Builder` · [lines 82–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L82-L84)

```rust
fn sym(&self, text: &str) -> SForm
```

*undocumented.*

### `Builder::core`

**method** · `pub(in ::letfn)` · in `impl Builder` · [lines 86–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L86-L91)

```rust
fn core(&self, text: &str) -> SForm
```

*undocumented.*

### `Builder::list`

**method** · `pub(in ::letfn)` · in `impl Builder` · [lines 93–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L93-L95)

```rust
fn list(&self, items: Vec<SForm>) -> SForm
```

*undocumented.*

### `Builder::vector`

**method** · `pub(in ::letfn)` · in `impl Builder` · [lines 97–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L97-L99)

```rust
fn vector(&self, items: Vec<SForm>) -> SForm
```

*undocumented.*

### `wrap_method`

**fn** · `pub(in ::letfn)` · [lines 105–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L105-L126)

```rust
fn wrap_method(b: &Builder, method: &[SForm], cells: &[(&FnSpec<'_>, SForm)]) -> Vec<SForm>
```

The method ``params` body...` with each celled name it mentions, and its
parameters do not, bound from its cell around the body (after a leading
condition map).

### `function`

**fn** · `pub(in ::letfn)` · [lines 129–141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L129-L141)

```rust
fn function(b: &Builder, spec: &FnSpec<'_>, cells: &[(&FnSpec<'_>, SForm)]) -> SForm
```

The anonymous `fn` of `spec`, its methods reading celled names.

### `is_referenced`

**fn** · `pub(in ::letfn)` · [lines 144–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L144-L149)

```rust
fn is_referenced(specs: &[FnSpec<'_>], name: &str) -> bool
```

Whether some function of `specs` mentions `name` in a method.

### `expand`

**fn** · `pub(crate)` · [lines 153–188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/letfn.rs#L153-L188)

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
