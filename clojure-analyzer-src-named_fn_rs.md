# `src/compiler/clojure-analyzer/src/named_fn.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [named_fn.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/named_fn.rs) · **Language:** Rust · **Lines:** 97 · **Functions:** 2 (2 documented)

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

## At a glance

- **Defines:** 2 fn
- **Used by:** [letfn.rs](clojure-analyzer-src-letfn_rs) (2), [reify.rs](clojure-analyzer-src-reify_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (7), [lib.rs](clojure-span-src-lib_rs) (2), [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/named_fn.rs#L23) | fn | `mentions` | Whether `form` mentions the unqualified symbol `name`; also used by `crate::letfn`. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/named_fn.rs#L37) | fn | `expand` | Rewrites `(fn name ...)` whose body uses `name`, or returns `None`. |

## Items

### `mentions`

**fn** · `pub(crate)` · [lines 23–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/named_fn.rs#L23-L34)

```rust
pub(crate) fn mentions(form: &SForm, name: &str) -> bool
```

Whether `form` mentions the unqualified symbol `name`; also used by
`crate::letfn`.

**Used by** (4): `wrap_method` in [letfn.rs](clojure-analyzer-src-letfn_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L114)), `is_referenced` in [letfn.rs](clojure-analyzer-src-letfn_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/letfn.rs#L152)), `expand` in [named_fn.rs](clojure-analyzer-src-named_fn_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/named_fn.rs#L50)), `expand` in [reify.rs](clojure-analyzer-src-reify_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L91))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `expand`

**fn** · `pub(crate)` · [lines 37–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/named_fn.rs#L37-L92)

```rust
pub(crate) fn expand(
    head: &str,
    args: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Option<SForm>
```

Rewrites `(fn name ...)` whose body uses `name`, or returns `None`.

**Calls** (8): [`Gensym`](clojure-analyzer-src-destructure-pattern_rs), [`mentions`](clojure-analyzer-src-named_fn_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
