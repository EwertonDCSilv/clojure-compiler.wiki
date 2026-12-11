# `src/compiler/clojure-analyzer/src/expand.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [expand.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs) · **Language:** Rust · **Lines:** 351 · **Functions:** 8 (8 documented)

## Overview

Deterministic core-macro expansion for the compiled pipeline.

AOT compilation does not execute a general macro interpreter. This module
expands the supported `clojure.core` macros (`when`, `when-not`, `if-not`,
`cond`, `and`, `or`, `->`, `->>`, and `doto`) into forms handled directly by
semantic analysis. Top-level `extend-protocol` becomes ordered `extend-type`
declarations. `let`, `loop`, `fn`, `defn`, and `defn-` with vector or map binding
patterns are rewritten by `crate::destructure`; without patterns they remain
intact. Condition maps of `fn`/`defn`/`defn-` are rewritten first by
`crate::fn_conditions`. Other special forms are kept, and quoted data is
never traversed.

Core-macro expansion mirrors the bootstrap interpreter without creating a
dependency on it; destructuring is implemented only for the compiled pipeline.
Generated symbols use a deterministic per-call counter.

## At a glance

- **Defines:** 5 fn, 3 method, 1 struct
- **Entry points** (public or exported): `expand_all`
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (18), [lib.rs](clojure-span-src-lib_rs) (9), [destructure.rs](clojure-analyzer-src-destructure_rs) (3), [core_names.rs](clojure-analyzer-src-core_names_rs) (2), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (2), [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L27) | fn | `expand_all` | Recursively expands supported macros in all top-level forms. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L42) | fn | `expand_protocol` | Desugars a top-level protocol extension without crossing expression boundaries. |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L85) | fn | `simple_params` | Whether `params` is a vector of simple, non-`&` symbols. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L96) | fn | `method_arities_ok` | Whether the forms after a protocol method name are ``params` body...` or one or more `(`params` body...)` arities, each with simple parameters. |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L110) | struct | `Expander` | Core-macro expander; `g` numbers its generated symbols. |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L116) | method | `Expander::gensym` | Fresh `__cljn_<prefix>_<n>` symbol name. |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L123) | method | `Expander::expand` | Expands `f` and its subforms until no supported macro remains; quoted forms are left intact. |
| [177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L177) | method | `Expander::try_expand` | Performs one supported macro rewrite, or returns `None`. |
| [330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L330) | fn | `thread_into` | Inserts `expr` first for `->` or last for `->>` in one threading step. |

## Items

### `expand_all`

**fn** · `pub` · [lines 27–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L27-L34)

```rust
pub fn expand_all(forms: &[SForm]) -> Vec<SForm>
```

Recursively expands supported macros in all top-level forms.

Source spans are preserved or inherited from the enclosing macro call.
Malformed macro forms remain unexpanded so semantic analysis can issue the
appropriate source diagnostic.

**Calls** (5): [`Expander`](clojure-analyzer-src-expand_rs), [`expand_protocol`](clojure-analyzer-src-expand_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `expand_protocol`

**fn** · `pub(in ::expand)` · [lines 42–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L42-L82)

```rust
fn expand_protocol(form: &SForm) -> Option<Vec<SForm>>
```

Desugars a top-level protocol extension without crossing expression boundaries.

Targets and method forms retain their original spans. Validate every target
before returning any declarations so malformed tails cannot be discarded.
A method is `(name `params` body...)` or, with several arities (#364),
`(name (`params` body...) ...)`; parameters are simple symbols without `&`.

**Used by** (1): `expand_all` in [expand.rs](clojure-analyzer-src-expand_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L31))  
**Calls** (6): [`names_form`](clojure-analyzer-src-core_names_rs), [`method_arities_ok`](clojure-analyzer-src-expand_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `simple_params`

**fn** · `pub(in ::expand)` · [lines 85–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L85-L92)

```rust
fn simple_params(params: &SForm) -> bool
```

Whether `params` is a vector of simple, non-`&` symbols.

**Used by** (1): `method_arities_ok` in [expand.rs](clojure-analyzer-src-expand_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L101))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `method_arities_ok`

**fn** · `pub(in ::expand)` · [lines 96–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L96-L107)

```rust
fn method_arities_ok(forms: &[SForm]) -> bool
```

Whether the forms after a protocol method name are ``params` body...` or one
or more `(`params` body...)` arities, each with simple parameters.

**Used by** (1): `expand_protocol` in [expand.rs](clojure-analyzer-src-expand_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L73))  
**Calls** (4): [`simple_params`](clojure-analyzer-src-expand_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Expander`

**struct** · `pub(in ::expand)` · [lines 110–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L110-L112)

```rust
struct Expander
```

Core-macro expander; `g` numbers its generated symbols.

**Used by** (2): `expand_all` in [expand.rs](clojure-analyzer-src-expand_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L28)), `(top level)` in [expand.rs](clojure-analyzer-src-expand_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L114))  

| Member | Description |
| --- | --- |
| `g` | — |

### `Expander::gensym`

**method** · `pub(in ::expand)` · in `impl Expander` · [lines 116–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L116-L119)

```rust
fn gensym(&mut self, prefix: &str) -> String
```

Fresh `__cljn_<prefix>_<n>` symbol name.

### `Expander::expand`

**method** · `pub(in ::expand)` · in `impl Expander` · [lines 123–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L123-L174)

```rust
fn expand(&mut self, f: SForm) -> SForm
```

Expands `f` and its subforms until no supported macro remains; quoted forms
are left intact.

**Calls** (9): [`builtin_name`](clojure-analyzer-src-core_names_rs), [`try_expand`](clojure-analyzer-src-expand_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`quote`](clojure-analyzer-src-regex_dialect-grammar_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Expander::try_expand`

**method** · `pub(in ::expand)` · in `impl Expander` · [lines 177–326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L177-L326)

```rust
fn try_expand(&mut self, name: &str, args: &[SForm], span: Span) -> Option<SForm>
```

Performs one supported macro rewrite, or returns `None`.

**Used by** (1): `expand` in [expand.rs](clojure-analyzer-src-expand_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L133))  
**Calls** (8): [`expand_fn`](clojure-analyzer-src-destructure_rs), [`expand_let`](clojure-analyzer-src-destructure_rs), [`expand_loop`](clojure-analyzer-src-destructure_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `thread_into`

**fn** · `pub(crate)` · [lines 330–346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/expand.rs#L330-L346)

```rust
pub(crate) fn thread_into(step: &SForm, expr: SForm, first: bool, span: Span) -> SForm
```

Inserts `expr` first for `->` or last for `->>` in one threading step.

**Calls** (5): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
