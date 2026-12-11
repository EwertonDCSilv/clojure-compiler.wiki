# `src/compiler/clojure-analyzer/src/reify.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [reify.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reify.rs) · **Language:** Rust · **Lines:** 124 · **Functions:** 4 (4 documented)

## Overview

`reify` of `clojure.lang.IReduceInit` (issue #462).

`(reify clojure.lang.IReduceInit (reduce [this f init] body...))` becomes a
host object of class `clojure.lang.IReduceInit` whose slot 0 is the method as
a closure of `[f init]`; `reduce` with an init value calls it, as
`clojure.core/reduce` reaches `IReduceInit.reduce`. When the body mentions
`this`, the closure reads the object from a cell filled right after it is
created, as a self-referring named `fn` does (`crate::named_fn`):

```text
(let* [cell (clojure.core/atom nil)]
  (clojure.core/reset! cell
    (clojure.core/__cljn-host-object (quote clojure.lang.IReduceInit)
      [(fn [f init] (let* [this (clojure.core/deref cell)] body...))])))
```

Any other interface, method or arity stays unexpanded; the analyzer then
reports the unsupported `reify` by its interface.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reify.rs#L26) | const | `REDUCE_INIT_CLASS` | The class of reified `IReduceInit` objects, which `reduce` recognizes. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reify.rs#L30) | fn | `is_reduce_init` | Whether `form` names `clojure.lang.IReduceInit`, qualified or by its default-imported short name. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reify.rs#L39) | fn | `reduce_method` | The `this` parameter, the `[f init]` parameters and the body of `(reduce [this f init] body...)`, or `None`. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reify.rs#L58) | fn | `unsupported_message` | The diagnostic of a `reify` that `expand` does not support, naming its first interface. |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reify.rs#L70) | fn | `expand` | Rewrites `(reify clojure.lang.IReduceInit (reduce [this f init] body...))`, or returns `None` for another head, interface or shape. |

## Items

### `REDUCE_INIT_CLASS`

**const** · `pub(crate)` · [lines 26–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reify.rs#L26)

```rust
pub(crate) const REDUCE_INIT_CLASS: &str
```

The class of reified `IReduceInit` objects, which `reduce` recognizes.

### `is_reduce_init`

**fn** · `pub(in ::reify)` · [lines 30–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reify.rs#L30-L35)

```rust
fn is_reduce_init(form: &SForm) -> bool
```

Whether `form` names `clojure.lang.IReduceInit`, qualified or by its
default-imported short name.

### `reduce_method`

**fn** · `pub(in ::reify)` · [lines 39–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reify.rs#L39-L54)

```rust
fn reduce_method(form: &SForm) -> Option<(&SForm, Vec<SForm>, &[SForm])>
```

The `this` parameter, the `[f init]` parameters and the body of
`(reduce [this f init] body...)`, or `None`.

### `unsupported_message`

**fn** · `pub(crate)` · [lines 58–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reify.rs#L58-L66)

```rust
pub(crate) fn unsupported_message(args: &[SForm]) -> String
```

The diagnostic of a `reify` that `expand` does not support, naming its
first interface.

### `expand`

**fn** · `pub(crate)` · [lines 70–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reify.rs#L70-L119)

```rust
pub(crate) fn expand(
    head: &str,
    args: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Option<SForm>
```

Rewrites `(reify clojure.lang.IReduceInit (reduce [this f init] body...))`,
or returns `None` for another head, interface or shape.
