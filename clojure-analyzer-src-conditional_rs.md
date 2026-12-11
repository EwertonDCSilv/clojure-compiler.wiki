# `src/compiler/clojure-analyzer/src/conditional.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [conditional.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs) · **Language:** Rust · **Lines:** 290 · **Functions:** 19 (12 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L34) | fn | `expand` | Expands one supported macro call, or returns `None`. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L63) | enum | `Test` | How a binding conditional tests its value. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L69) | struct | `Builder` | Builds spanned forms and fresh locals for one expansion. |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L76) | method | `Builder::binding_conditional` | `(when-let [b v] body...)` / `(if-let [b v] then else?)` and the `-some` forms. |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L107) | method | `Builder::cond_thread` | `(cond-> x test form ...)`: thread `x` through each form whose test holds. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L128) | method | `Builder::some_thread` | `(some-> x form ...)`: thread `x` until a step yields nil. |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L142) | method | `Builder::condp` | `(condp pred expr test result ... |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L154) | method | `Builder::condp_clauses` | Lowers the clause list of `condp` into nested conditionals. |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L176) | method | `Builder::assert` | `(assert x)` / `(assert x message)`: `(if x nil (throw (ex-info text data)))`, where `text` is `"Assert failed: " message "\n" <printed x>` as on the JVM. |
| [199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L199) | method | `Builder::thunk_call` | `(delay body...)` or `(future body...)`: `(clojure.core/<function> (fn [] body...))`, with `__cljn-delay` (issue #280) or `future-call` (#432). |
| [213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L213) | method | `Builder::case` | `(case e test result ... |
| [228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L228) | method | `Builder::case_test` | `(= local 'constant)`, or an `or` of them for a list of alternatives. |
| [243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L243) | method | `Builder::string` | *undocumented* |
| [248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L248) | method | `Builder::no_matching_clause` | `(throw (ex-info (str "No matching clause: " expr) {}))`. |
| [256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L256) | method | `Builder::let_one` | *undocumented* |
| [260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L260) | method | `Builder::local` | *undocumented* |
| [265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L265) | method | `Builder::sym` | *undocumented* |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L269) | method | `Builder::nil` | *undocumented* |
| [273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L273) | method | `Builder::list` | *undocumented* |
| [277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L277) | method | `Builder::vector` | *undocumented* |
| [283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L283) | fn | `is_arrow_marker` | Whether `form` is the `:>>` marker of a `condp` clause. |

## Items

### `expand`

**fn** · `pub(crate)` · [lines 34–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L34-L59)

```rust
pub(crate) fn expand(
    name: &str,
    args: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Option<SForm>
```

Expands one supported macro call, or returns `None`.

### `Test`

**enum** · `pub(in ::conditional)` · [lines 63–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L63-L66)

```rust
enum Test
```

How a binding conditional tests its value.

| Member | Description |
| --- | --- |
| `Truthy` | — |
| `NotNil` | — |

### `Builder`

**struct** · `pub(in ::conditional)` · [lines 69–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L69-L72)

```rust
struct Builder<'g, 'a>
```

Builds spanned forms and fresh locals for one expansion.

| Member | Description |
| --- | --- |
| `span` | — |
| `gensym` | — |

### `Builder::binding_conditional`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 76–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L76-L104)

```rust
fn binding_conditional(&mut self, args: &[SForm], test: Test, has_else: bool) -> Option<SForm>
```

`(when-let [b v] body...)` / `(if-let [b v] then else?)` and the `-some` forms.

### `Builder::cond_thread`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 107–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L107-L125)

```rust
fn cond_thread(&mut self, args: &[SForm], arrow: &str) -> Option<SForm>
```

`(cond-> x test form ...)`: thread `x` through each form whose test holds.

### `Builder::some_thread`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 128–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L128-L139)

```rust
fn some_thread(&mut self, args: &[SForm], arrow: &str) -> Option<SForm>
```

`(some-> x form ...)`: thread `x` until a step yields nil.

### `Builder::condp`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 142–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L142-L151)

```rust
fn condp(&mut self, args: &[SForm]) -> Option<SForm>
```

`(condp pred expr test result ... default?)`, including `test :>> f` clauses.

### `Builder::condp_clauses`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 154–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L154-L172)

```rust
fn condp_clauses(&mut self, clauses: &[SForm], pred: &SForm, expr: &SForm) -> Option<SForm>
```

Lowers the clause list of `condp` into nested conditionals.

### `Builder::assert`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 176–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L176-L195)

```rust
fn assert(&mut self, args: &[SForm]) -> Option<SForm>
```

`(assert x)` / `(assert x message)`: `(if x nil (throw (ex-info text data)))`,
where `text` is `"Assert failed: " message "\n" <printed x>` as on the JVM.

### `Builder::thunk_call`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 199–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L199-L210)

```rust
fn thunk_call(&mut self, function: &str, body: &[SForm]) -> SForm
```

`(delay body...)` or `(future body...)`: `(clojure.core/<function> (fn []
body...))`, with `__cljn-delay` (issue #280) or `future-call` (#432).

### `Builder::case`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 213–225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L213-L225)

```rust
fn case(&mut self, args: &[SForm]) -> Option<SForm>
```

`(case e test result ... default?)` as a linear chain over one local.

### `Builder::case_test`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 228–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L228-L241)

```rust
fn case_test(&self, local: &SForm, constant: &SForm) -> SForm
```

`(= local 'constant)`, or an `or` of them for a list of alternatives.

### `Builder::string`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 243–245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L243-L245)

```rust
fn string(&self, text: &str) -> SForm
```

*undocumented.*

### `Builder::no_matching_clause`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 248–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L248-L254)

```rust
fn no_matching_clause(&mut self, expr: &SForm) -> SForm
```

`(throw (ex-info (str "No matching clause: " expr) {}))`.

### `Builder::let_one`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 256–258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L256-L258)

```rust
fn let_one(&self, local: SForm, value: SForm, body: SForm) -> SForm
```

*undocumented.*

### `Builder::local`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 260–263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L260-L263)

```rust
fn local(&mut self, prefix: &str) -> SForm
```

*undocumented.*

### `Builder::sym`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 265–267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L265-L267)

```rust
fn sym(&self, name: &str) -> SForm
```

*undocumented.*

### `Builder::nil`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 269–271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L269-L271)

```rust
fn nil(&self) -> SForm
```

*undocumented.*

### `Builder::list`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 273–275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L273-L275)

```rust
fn list(&self, items: Vec<SForm>) -> SForm
```

*undocumented.*

### `Builder::vector`

**method** · `pub(in ::conditional)` · in `impl Builder` · [lines 277–279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L277-L279)

```rust
fn vector(&self, items: Vec<SForm>) -> SForm
```

*undocumented.*

### `is_arrow_marker`

**fn** · `pub(in ::conditional)` · [lines 283–285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L283-L285)

```rust
fn is_arrow_marker(form: &SForm) -> bool
```

Whether `form` is the `:>>` marker of a `condp` clause.
