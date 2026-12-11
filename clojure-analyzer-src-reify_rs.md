# `src/compiler/clojure-analyzer/src/reify.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [reify.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs) · **Language:** Rust · **Lines:** 124 · **Functions:** 4 (4 documented)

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

## At a glance

- **Defines:** 1 const, 4 fn
- **Used by:** [analysis.rs](clojure-analyzer-src-analysis_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (11), [lib.rs](clojure-span-src-lib_rs) (3), [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) (1), [named_fn.rs](clojure-analyzer-src-named_fn_rs) (1), [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-reify-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L26) | const | `REDUCE_INIT_CLASS` | The class of reified `IReduceInit` objects, which `reduce` recognizes. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L30) | fn | `is_reduce_init` | Whether `form` names `clojure.lang.IReduceInit`, qualified or by its default-imported short name. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L39) | fn | `reduce_method` | The `this` parameter, the `[f init]` parameters and the body of `(reduce [this f init] body...)`, or `None`. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L58) | fn | `unsupported_message` | The diagnostic of a `reify` that `expand` does not support, naming its first interface. |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L70) | fn | `expand` | Rewrites `(reify clojure.lang.IReduceInit (reduce [this f init] body...))`, or returns `None` for another head, interface or shape. |

## Items

### `REDUCE_INIT_CLASS`

**const** · `pub(crate)` · [lines 26–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L26)

```rust
pub(crate) const REDUCE_INIT_CLASS: &str
```

The class of reified `IReduceInit` objects, which `reduce` recognizes.

**Used by** (2): `is_reduce_init` in [reify.rs](clojure-analyzer-src-reify_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L32)), `expand` in [reify.rs](clojure-analyzer-src-reify_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L105))  

### `is_reduce_init`

**fn** · `pub(in ::reify)` · [lines 30–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L30-L35)

```rust
fn is_reduce_init(form: &SForm) -> bool
```

Whether `form` names `clojure.lang.IReduceInit`, qualified or by its
default-imported short name.

**Used by** (1): `expand` in [reify.rs](clojure-analyzer-src-reify_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L79))  
**Calls** (4): [`REDUCE_INIT_CLASS`](clojure-analyzer-src-reify_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `reduce_method`

**fn** · `pub(in ::reify)` · [lines 39–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L39-L54)

```rust
fn reduce_method(form: &SForm) -> Option<(&SForm, Vec<SForm>, &[SForm])>
```

The `this` parameter, the `[f init]` parameters and the body of
`(reduce [this f init] body...)`, or `None`.

**Used by** (1): `expand` in [reify.rs](clojure-analyzer-src-reify_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L82))  
**Calls** (4): [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `unsupported_message`

**fn** · `pub(crate)` · [lines 58–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L58-L66)

```rust
pub(crate) fn unsupported_message(args: &[SForm]) -> String
```

The diagnostic of a `reify` that `expand` does not support, naming its
first interface.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L330))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `the_unsupported_message_names_the_interface` in [mod.rs](clojure-analyzer-tests-unit-reify-mod_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reify/mod.rs#L53))  

### `expand`

**fn** · `pub(crate)` · [lines 70–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reify.rs#L70-L119)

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

**Calls** (12): [`Gensym`](clojure-analyzer-src-destructure-pattern_rs), [`mentions`](clojure-analyzer-src-named_fn_rs), [`quote`](clojure-analyzer-src-regex_dialect-grammar_rs), [`REDUCE_INIT_CLASS`](clojure-analyzer-src-reify_rs), [`is_reduce_init`](clojure-analyzer-src-reify_rs), [`reduce_method`](clojure-analyzer-src-reify_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
