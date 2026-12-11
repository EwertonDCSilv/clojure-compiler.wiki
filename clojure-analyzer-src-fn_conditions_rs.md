# `src/compiler/clojure-analyzer/src/fn_conditions.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [fn_conditions.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs) · **Language:** Rust · **Lines:** 151 · **Functions:** 8 (8 documented)

## Overview

Condition maps of `fn`, `defn`, and `defn-` (issue #392).

As in the JVM `fn` macro, a method body whose first form is a map followed by
more forms treats that map as conditions. Each `:pre` form becomes an `assert`
before the body; each `:post` form becomes an `assert` evaluated with `%` bound
to the body result, which is then returned:

```text
([n] {:pre [(even? n)] :post [(pos? %)]} body...)
=> ([n] (clojure.core/assert (even? n))
        (let* [% (do body...)] (clojure.core/assert (pos? %)) %))
```

A map that is the only body form stays the return value. A condition map without
conditions is dropped and the rest of the body is kept in a `do`, so a following
map literal is never mistaken for another condition map. This rewrite runs before
self-reference (`crate::named_fn`) and destructuring (`crate::destructure`),
which both wrap the body and would hide the map; destructured names are therefore
visible to the conditions, as on the JVM.

## At a glance

- **Defines:** 8 fn
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (21), [lib.rs](clojure-span-src-lib_rs) (12), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (2), [conditional.rs](clojure-analyzer-src-conditional_rs) (1), [destructure.rs](clojure-analyzer-src-destructure_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L30) | fn | `expand` | Rewrites the condition maps of every method of `(head args...)`, or returns `None` when no method has one. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L47) | fn | `rewrite_methods` | Rewrites a single ``params` body...` method or a sequence of `(`params` body...)` arities; `None` when nothing changes. |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L68) | fn | `rewrite_arity` | Rewrites one `(`params` body...)` arity list, or returns `None`. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L82) | fn | `rewrite_body` | Replaces a leading condition map of `body` with its assertions. |
| [104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L104) | fn | `condition_forms` | The forms under keyword `key` of a condition map: empty when absent, `None` when the value is not a vector. |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L117) | fn | `checked_result` | `(let* [% (do body...)] (clojure.core/assert post)... |
| [130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L130) | fn | `assertion` | `(clojure.core/assert condition)`, spanned at the condition. |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L142) | fn | `do_form` | `(do body...)`. |

## Items

### `expand`

**fn** · `pub(crate)` · [lines 30–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L30-L40)

```rust
pub(crate) fn expand(head: &str, args: &[SForm], span: Span) -> Option<SForm>
```

Rewrites the condition maps of every method of `(head args...)`, or returns
`None` when no method has one.

`head` must be `fn`, `defn`, or `defn-`; other heads return `None`. The name,
docstring, and attribute map before the methods are kept unchanged.

**Calls** (5): [`prefix_len`](clojure-analyzer-src-destructure_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `rewrite_methods`

**fn** · `pub(in ::fn_conditions)` · [lines 47–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L47-L65)

```rust
fn rewrite_methods(methods: &[SForm]) -> Option<Vec<SForm>>
```

Rewrites a single ``params` body...` method or a sequence of
`(`params` body...)` arities; `None` when nothing changes.

Forms that are not arity lists (such as a trailing `defn` attribute map) are
copied unchanged.

**Calls** (7): [`rewrite_arity`](clojure-analyzer-src-fn_conditions_rs), [`rewrite_body`](clojure-analyzer-src-fn_conditions_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `rewrite_arity`

**fn** · `pub(in ::fn_conditions)` · [lines 68–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L68-L76)

```rust
fn rewrite_arity(method: &SForm) -> Option<SForm>
```

Rewrites one `(`params` body...)` arity list, or returns `None`.

**Used by** (1): `rewrite_methods` in [fn_conditions.rs](clojure-analyzer-src-fn_conditions_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L56))  
**Calls** (5): [`rewrite_body`](clojure-analyzer-src-fn_conditions_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `rewrite_body`

**fn** · `pub(in ::fn_conditions)` · [lines 82–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L82-L100)

```rust
fn rewrite_body(body: &[SForm]) -> Option<Vec<SForm>>
```

Replaces a leading condition map of `body` with its assertions.

Returns `None` when `body` does not start with a map followed by more forms, or
when `:pre`/`:post` is present but is not a vector of forms.

**Used by** (2): `rewrite_methods` in [fn_conditions.rs](clojure-analyzer-src-fn_conditions_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L50)), `rewrite_arity` in [fn_conditions.rs](clojure-analyzer-src-fn_conditions_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L73))  
**Calls** (8): [`checked_result`](clojure-analyzer-src-fn_conditions_rs), [`condition_forms`](clojure-analyzer-src-fn_conditions_rs), [`do_form`](clojure-analyzer-src-fn_conditions_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `condition_forms`

**fn** · `pub(in ::fn_conditions)` · [lines 104–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L104-L114)

```rust
fn condition_forms(pairs: &[(SForm, SForm)], key: &str) -> Option<Vec<SForm>>
```

The forms under keyword `key` of a condition map: empty when absent, `None`
when the value is not a vector.

**Used by** (1): `rewrite_body` in [fn_conditions.rs](clojure-analyzer-src-fn_conditions_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L90))  
**Calls** (4): [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `checked_result`

**fn** · `pub(in ::fn_conditions)` · [lines 117–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L117-L127)

```rust
fn checked_result(body: &[SForm], post: &[SForm], span: Span) -> SForm
```

`(let* [% (do body...)] (clojure.core/assert post)... %)`.

**Used by** (1): `rewrite_body` in [fn_conditions.rs](clojure-analyzer-src-fn_conditions_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L95))  
**Calls** (6): [`do_form`](clojure-analyzer-src-fn_conditions_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `assertion`

**fn** · `pub(in ::fn_conditions)` · [lines 130–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L130-L139)

```rust
fn assertion(condition: &SForm) -> SForm
```

`(clojure.core/assert condition)`, spanned at the condition.

**Calls** (5): [`assert`](clojure-analyzer-src-conditional_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `do_form`

**fn** · `pub(in ::fn_conditions)` · [lines 142–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L142-L146)

```rust
fn do_form(body: &[SForm], span: Span) -> SForm
```

`(do body...)`.

**Used by** (2): `rewrite_body` in [fn_conditions.rs](clojure-analyzer-src-fn_conditions_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L97)), `checked_result` in [fn_conditions.rs](clojure-analyzer-src-fn_conditions_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L120))  
**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
