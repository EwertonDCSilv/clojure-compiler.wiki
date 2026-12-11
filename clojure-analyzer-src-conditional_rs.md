# `src/compiler/clojure-analyzer/src/conditional.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [conditional.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs) · **Language:** Rust · **Lines:** 297 · **Functions:** 19 (19 documented)

## Overview

Binding-conditional, conditional-threading and `condp` macros (issue #226).

Core-macro expansion calls `expand` for `when-let`, `if-let`, `when-some`,
`if-some`, `cond->`, `cond->>`, `some->`, `some->>`, `condp`, `declare`,
`comment`, `assert`, `case`, `delay` (a thunk wrapped by
`clojure.core/__cljn-delay`, issue #280) and `future` (a thunk passed to
`clojure.core/future-call`, #432).
Each expansion follows the Clojure 1.12.5 macro: the tested or threaded value
is bound once to a generated local, and binding forms go through an inner
`let`, so destructuring works. `declare` and `comment` expand to `nil` (the
body of `comment` is never analyzed); `declare` can, because the native
analyzer already resolves top-level names declared later in the namespace.

A malformed call returns `None` and stays unexpanded; the analyzer then reports
it as an unresolved call. `condp` without a matching clause or default throws
`(ex-info "No matching clause: <value>" {})`, mirroring the JVM message.

`case` (issue #228) binds its expression once and compares it with `=` against
each unevaluated (quoted) constant, a list test matching any of its elements;
without a default it throws `No matching clause: <value>`. The JVM's constant-time
hash dispatch is a linear `if` chain here, with the same results.

`assert` (issue #270) returns nil for a truthy test and otherwise throws
`(ex-info "Assert failed: <message>\n<form>" {:kind :assertion-error})` with the
JVM's message text; the printed form is computed at build time, since native
code has no `pr-str`. Assertions are always enabled (no `*assert*`), and the
thrown value is an `ex-info` rather than `java.lang.AssertionError`.

## At a glance

- **Defines:** 1 enum, 2 fn, 17 method, 1 struct
- **Used by:** [fn_conditions.rs](clojure-analyzer-src-fn_conditions_rs) (1), [top_level.rs](clojure-analyzer-src-top_level_rs) (1), [type_names.rs](clojure-analyzer-src-type_names_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (37), [lib.rs](clojure-span-src-lib_rs) (13), [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) (2), [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-conditional-mod_rs) (2), [mod.rs](clojure-analyzer-tests-unit-expand-mod_rs) (1), [mod.rs](clojure-analyzer-tests-unit-quote-mod_rs) (1), [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L34) | fn | `expand` | Expands one supported macro call, or returns `None`. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L63) | enum | `Test` | How a binding conditional tests its value. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L69) | struct | `Builder` | Builds spanned forms and fresh locals for one expansion. |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L76) | method | `Builder::binding_conditional` | `(when-let [b v] body...)` / `(if-let [b v] then else?)` and the `-some` forms. |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L107) | method | `Builder::cond_thread` | `(cond-> x test form ...)`: thread `x` through each form whose test holds. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L128) | method | `Builder::some_thread` | `(some-> x form ...)`: thread `x` until a step yields nil. |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L142) | method | `Builder::condp` | `(condp pred expr test result ... |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L154) | method | `Builder::condp_clauses` | Lowers the clause list of `condp` into nested conditionals. |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L176) | method | `Builder::assert` | `(assert x)` / `(assert x message)`: `(if x nil (throw (ex-info text data)))`, where `text` is `"Assert failed: " message "\n" <printed x>` as on the JVM. |
| [199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L199) | method | `Builder::thunk_call` | `(delay body...)` or `(future body...)`: `(clojure.core/<function> (fn [] body...))`, with `__cljn-delay` (issue #280) or `future-call` (#432). |
| [213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L213) | method | `Builder::case` | `(case e test result ... |
| [228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L228) | method | `Builder::case_test` | `(= local 'constant)`, or an `or` of them for a list of alternatives. |
| [244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L244) | method | `Builder::string` | String literal at the expansion span. |
| [249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L249) | method | `Builder::no_matching_clause` | `(throw (ex-info (str "No matching clause: " expr) {}))`. |
| [258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L258) | method | `Builder::let_one` | `(let [local value] body)`. |
| [263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L263) | method | `Builder::local` | A fresh generated local named after `prefix`. |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L269) | method | `Builder::sym` | Unqualified symbol at the expansion span. |
| [274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L274) | method | `Builder::nil` | `nil` at the expansion span. |
| [279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L279) | method | `Builder::list` | List form at the expansion span. |
| [284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L284) | method | `Builder::vector` | Vector form at the expansion span. |
| [290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L290) | fn | `is_arrow_marker` | Whether `form` is the `:>>` marker of a `condp` clause. |

## Items

### `expand`

**fn** · `pub(crate)` · [lines 34–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L34-L59)

```rust
pub(crate) fn expand(
    name: &str,
    args: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Option<SForm>
```

Expands one supported macro call, or returns `None`.

**Calls** (11): [`Test`](clojure-analyzer-src-conditional_rs), [`assert`](clojure-analyzer-src-conditional_rs), [`binding_conditional`](clojure-analyzer-src-conditional_rs), [`cond_thread`](clojure-analyzer-src-conditional_rs), [`condp`](clojure-analyzer-src-conditional_rs), [`nil`](clojure-analyzer-src-conditional_rs), [`some_thread`](clojure-analyzer-src-conditional_rs), [`thunk_call`](clojure-analyzer-src-conditional_rs), [`Gensym`](clojure-analyzer-src-destructure-pattern_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Test`

**enum** · `pub(in ::conditional)` · [lines 63–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L63-L66)

```rust
enum Test
```

How a binding conditional tests its value.

**Used by** (2): `expand` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L42)), `binding_conditional` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L76))  

| Member | Description |
| --- | --- |
| `Truthy` | — |
| `NotNil` | — |

### `Builder`

**struct** · `pub(in ::conditional)` · [lines 69–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L69-L72)

```rust
struct Builder<'g, 'a>
```

Builds spanned forms and fresh locals for one expansion.

**Calls** (2): [`Gensym`](clojure-analyzer-src-destructure-pattern_rs), [`Span`](clojure-span-src-lib_rs)  

| Member | Description |
| --- | --- |
| `span` | — |
| `gensym` | — |

### `Builder::binding_conditional`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 76–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L76-L104)

```rust
fn binding_conditional(&mut self, args: &[SForm], test: Test, has_else: bool) -> Option<SForm>
```

`(when-let [b v] body...)` / `(if-let [b v] then else?)` and the `-some` forms.

**Used by** (1): `expand` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L42))  
**Calls** (8): [`Test`](clojure-analyzer-src-conditional_rs), [`let_one`](clojure-analyzer-src-conditional_rs), [`local`](clojure-analyzer-src-conditional_rs), [`nil`](clojure-analyzer-src-conditional_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Builder::cond_thread`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 107–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L107-L125)

```rust
fn cond_thread(&mut self, args: &[SForm], arrow: &str) -> Option<SForm>
```

`(cond-> x test form ...)`: thread `x` through each form whose test holds.

**Used by** (1): `expand` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L46))  
**Calls** (3): [`local`](clojure-analyzer-src-conditional_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::some_thread`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 128–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L128-L139)

```rust
fn some_thread(&mut self, args: &[SForm], arrow: &str) -> Option<SForm>
```

`(some-> x form ...)`: thread `x` until a step yields nil.

**Used by** (1): `expand` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L48))  
**Calls** (3): [`local`](clojure-analyzer-src-conditional_rs), [`nil`](clojure-analyzer-src-conditional_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::condp`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 142–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L142-L151)

```rust
fn condp(&mut self, args: &[SForm]) -> Option<SForm>
```

`(condp pred expr test result ... default?)`, including `test :>> f` clauses.

**Used by** (1): `expand` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L50))  
**Calls** (3): [`condp_clauses`](clojure-analyzer-src-conditional_rs), [`local`](clojure-analyzer-src-conditional_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::condp_clauses`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 154–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L154-L172)

```rust
fn condp_clauses(&mut self, clauses: &[SForm], pred: &SForm, expr: &SForm) -> Option<SForm>
```

Lowers the clause list of `condp` into nested conditionals.

**Used by** (1): `condp` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L148))  
**Calls** (5): [`is_arrow_marker`](clojure-analyzer-src-conditional_rs), [`let_one`](clojure-analyzer-src-conditional_rs), [`local`](clojure-analyzer-src-conditional_rs), [`no_matching_clause`](clojure-analyzer-src-conditional_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::assert`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 176–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L176-L195)

```rust
fn assert(&mut self, args: &[SForm]) -> Option<SForm>
```

`(assert x)` / `(assert x message)`: `(if x nil (throw (ex-info text data)))`,
where `text` is `"Assert failed: " message "\n" <printed x>` as on the JVM.

**Used by** (2): `expand` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L53)), `assertion` in [fn_conditions.rs](clojure-analyzer-src-fn_conditions_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/fn_conditions.rs#L131))  
**Calls** (7): [`nil`](clojure-analyzer-src-conditional_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`kind`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `Builder::thunk_call`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 199–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L199-L210)

```rust
fn thunk_call(&mut self, function: &str, body: &[SForm]) -> SForm
```

`(delay body...)` or `(future body...)`: `(clojure.core/<function> (fn []
body...))`, with `__cljn-delay` (issue #280) or `future-call` (#432).

**Used by** (1): `expand` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L55))  
**Calls** (4): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::case`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 213–225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L213-L225)

```rust
fn case(&mut self, args: &[SForm]) -> Option<SForm>
```

`(case e test result ... default?)` as a linear chain over one local.

**Calls** (5): [`case_test`](clojure-analyzer-src-conditional_rs), [`let_one`](clojure-analyzer-src-conditional_rs), [`local`](clojure-analyzer-src-conditional_rs), [`no_matching_clause`](clojure-analyzer-src-conditional_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::case_test`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 228–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L228-L241)

```rust
fn case_test(&self, local: &SForm, constant: &SForm) -> SForm
```

`(= local 'constant)`, or an `or` of them for a list of alternatives.

**Used by** (1): `case` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L221))  
**Calls** (5): [`quote`](clojure-analyzer-src-regex_dialect-grammar_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Builder::string`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 244–246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L244-L246)

```rust
fn string(&self, text: &str) -> SForm
```

String literal at the expansion span.

**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::no_matching_clause`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 249–255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L249-L255)

```rust
fn no_matching_clause(&mut self, expr: &SForm) -> SForm
```

`(throw (ex-info (str "No matching clause: " expr) {}))`.

**Used by** (2): `condp_clauses` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L156)), `case` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L218))  
**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::let_one`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 258–260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L258-L260)

```rust
fn let_one(&self, local: SForm, value: SForm, body: SForm) -> SForm
```

`(let [local value] body)`.

**Used by** (3): `binding_conditional` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L103)), `condp_clauses` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L164)), `case` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L224))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::local`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 263–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L263-L266)

```rust
fn local(&mut self, prefix: &str) -> SForm
```

A fresh generated local named after `prefix`.

**Used by** (6): `binding_conditional` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L87)), `cond_thread` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L112)), `some_thread` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L130)), `condp` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L146)), `condp_clauses` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L159)), `case` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L215))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::sym`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 269–271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L269-L271)

```rust
fn sym(&self, name: &str) -> SForm
```

Unqualified symbol at the expansion span.

**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::nil`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 274–276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L274-L276)

```rust
fn nil(&self) -> SForm
```

`nil` at the expansion span.

**Used by** (6): `expand` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L52)), `binding_conditional` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L99)), `some_thread` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L135)), `assert` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L194)), `match_extend_type` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L598)), `dispatch_code` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/type_names.rs#L59))  
**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (5): `declare_is_nil_and_malformed_calls_stay_unexpanded` in [mod.rs](clojure-analyzer-tests-unit-conditional-mod_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L69)), `comment_discards_its_body` in [mod.rs](clojure-analyzer-tests-unit-conditional-mod_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L101)), `expands_boolean_macros_without_double_evaluation` in [mod.rs](clojure-analyzer-tests-unit-expand-mod_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L46)), `scalars_keywords_and_symbols_become_literal_nodes` in [mod.rs](clojure-analyzer-tests-unit-quote-mod_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L13)), `dispatch_codes_accept_short_and_native_package_names` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L33))  

### `Builder::list`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 279–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L279-L281)

```rust
fn list(&self, items: Vec<SForm>) -> SForm
```

List form at the expansion span.

**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::vector`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 284–286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L284-L286)

```rust
fn vector(&self, items: Vec<SForm>) -> SForm
```

Vector form at the expansion span.

**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `is_arrow_marker`

**fn** · `pub(in ::conditional)` · [lines 290–292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L290-L292)

```rust
fn is_arrow_marker(form: &SForm) -> bool
```

Whether `form` is the `:>>` marker of a `condp` clause.

**Used by** (1): `condp_clauses` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L158))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
