# `src/compiler/clojure-analyzer/src/named_fn.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [named_fn.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/named_fn.rs) · **Language:** Rust · **Lines:** 97 · **Functions:** 2 (2 documented)

## Overview

Self-reference of a named `fn` (issue #308).

`(fn name `params` body)` binds `name` to the function itself inside `body`. The
native closure has no handle on itself, so when a body uses its name the form is
rewritten through a mutable cell that is filled right after the closure exists:

```text
(let* [cell (clojure.core/atom nil)
       f    (fn ([params] (let* [name (clojure.core/deref cell)] body)) ...)]
  (clojure.core/reset! cell f))
```

`reset!` returns the function. Each call reads the cell once; `recur` still
targets the method, because the `let*` wraps the whole body. A named `fn` whose
body never uses its name keeps the plain unnamed form.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/named_fn.rs#L23) | fn | `mentions` | Whether `form` mentions the unqualified symbol `name`; also used by `crate::letfn`. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/named_fn.rs#L37) | fn | `expand` | Rewrites `(fn name ...)` whose body uses `name`, or returns `None`. |

## Items

### `mentions`

**fn** · `pub(crate)` · [lines 23–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/named_fn.rs#L23-L34)

```rust
pub(crate) fn mentions(form: &SForm, name: &str) -> bool
```

Whether `form` mentions the unqualified symbol `name`; also used by
`crate::letfn`.

### `expand`

**fn** · `pub(crate)` · [lines 37–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/named_fn.rs#L37-L92)

```rust
pub(crate) fn expand(
    head: &str,
    args: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Option<SForm>
```

Rewrites `(fn name ...)` whose body uses `name`, or returns `None`.
