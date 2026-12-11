# `src/compiler/clojure-analyzer/src/go_blocks/cps.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src/go_blocks](clojure-analyzer-src-go_blocks) · **Source:** [cps.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs) · **Language:** Rust · **Lines:** 382 · **Functions:** 22 (17 documented)

## Overview

Continuation-passing rewrite of one `go` body (ADR-0023, #369).

`Rewriter::rewrite_go` turns a block body into a function of its
continuation `k`. Each method takes the continuation as the name of a local
one-argument function and returns a form that evaluates its input and calls
`k` with the value in tail position, or, for a park, hands `k` to the
compiled-core `__take`/`__put`. `lp` names the rewritten loop that a `recur`
re-enters, when there is one. See the parent module for the supported park
positions.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L18) | struct | `At` | Small form constructors at one span. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L21) | method | `At::form` | *undocumented* |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L24) | method | `At::sym` | *undocumented* |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L27) | method | `At::async_sym` | *undocumented* |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L30) | method | `At::list` | *undocumented* |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L34) | method | `At::lambda` | `(fn* [params...] body)`. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L39) | method | `At::bind` | `(let* [name value] body)`. |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L44) | method | `At::apply` | `(k value)`. |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L50) | type | `Finish` | How the evaluated values of a sequence of operands are finally used. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L54) | method | `super::Rewriter::rewrite_go` | `(go body...)` with nested blocks already rewritten. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L63) | method | `super::Rewriter::needs` | Whether evaluating `form` parks, or recurs to the rewritten loop `lp`. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L89) | method | `super::Rewriter::cps` | Evaluates `form` and passes its value to the continuation named `k`. |
| [118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L118) | method | `super::Rewriter::cps_list` | `Self::cps` for a list that parks. |
| [152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L152) | method | `super::Rewriter::cps_call` | A call: the head stays in place and the operands are evaluated in order. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L179) | method | `super::Rewriter::values` | Evaluates `items` left to right and builds the result with `finish`. |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L188) | method | `super::Rewriter::values_from` | *undocumented* |
| [218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L218) | method | `super::Rewriter::cps_do` | `(do forms...)`: every value but the last is discarded. |
| [243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L243) | method | `super::Rewriter::cps_if` | `(if test then else?)`: both branches continue with `k`. |
| [266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L266) | method | `super::Rewriter::cps_let` | `(let [name value ...] body...)`. |
| [279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L279) | method | `super::Rewriter::cps_bindings` | Binds each `(name value)` pair in order around `body`. |
| [306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L306) | method | `super::Rewriter::cps_loop` | `(loop [name init ...] body...)` that parks: a local function `lp` whose body continues with `k`, called with the initial values. |
| [335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L335) | method | `super::Rewriter::cps_recur` | `(recur args...)` in a rewritten loop: re-enters it through the queue. |
| [355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L355) | fn | `park_call` | `(clojure.core.async/<target> operands... |
| [363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L363) | type | `BindingForm` | The `(name value)` binding pairs and the body forms of a `let` or `loop`. |
| [366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L366) | fn | `binding_vector` | The `(name value)` pairs and body of `([bindings...] body...)`. |

## Items

### `At`

**struct** · `pub(in ::go_blocks::cps)` · [lines 18–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L18)

```rust
struct At(Span);
```

Small form constructors at one span.

| Member | Description |
| --- | --- |
| `0` | — |

### `At::form`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 21–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L21-L23)

```rust
fn form(&self, node: Form) -> SForm
```

*undocumented.*

### `At::sym`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 24–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L24-L26)

```rust
fn sym(&self, name: &str) -> SForm
```

*undocumented.*

### `At::async_sym`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 27–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L27-L29)

```rust
fn async_sym(&self, name: &str) -> SForm
```

*undocumented.*

### `At::list`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 30–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L30-L32)

```rust
fn list(&self, items: Vec<SForm>) -> SForm
```

*undocumented.*

### `At::lambda`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 34–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L34-L37)

```rust
fn lambda(&self, params: Vec<SForm>, body: SForm) -> SForm
```

`(fn* [params...] body)`.

### `At::bind`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 39–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L39-L42)

```rust
fn bind(&self, name: SForm, value: SForm, body: SForm) -> SForm
```

`(let* [name value] body)`.

### `At::apply`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 44–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L44-L46)

```rust
fn apply(&self, k: &str, value: SForm) -> SForm
```

`(k value)`.

### `Finish`

**type** · `pub(in ::go_blocks::cps)` · [lines 50–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L50)

```rust
type Finish<'f> = &'f dyn Fn(Vec<SForm>) -> SForm;
```

How the evaluated values of a sequence of operands are finally used.

### `super::Rewriter::rewrite_go`

**method** · `pub(in ::go_blocks)` · in `impl super::Rewriter` · [lines 54–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L54-L60)

```rust
pub(super) fn rewrite_go(&mut self, body: &[SForm], span: Span) -> Result<SForm, Diagnostic>
```

`(go body...)` with nested blocks already rewritten.

### `super::Rewriter::needs`

**method** · `pub(in ::go_blocks)` · in `impl super::Rewriter` · [lines 63–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L63-L86)

```rust
pub(super) fn needs(&self, form: &SForm, lp: Option<&str>) -> bool
```

Whether evaluating `form` parks, or recurs to the rewritten loop `lp`.

### `super::Rewriter::cps`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 89–115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L89-L115)

```rust
fn cps(&mut self, form: &SForm, k: &str, lp: Option<&str>) -> Result<SForm, Diagnostic>
```

Evaluates `form` and passes its value to the continuation named `k`.

### `super::Rewriter::cps_list`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 118–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L118-L149)

```rust
fn cps_list(
    &mut self,
    form: &SForm,
    items: &[SForm],
    k: &str,
    lp: Option<&str>,
) -> Result<SForm, Diagnostic>
```

`Self::cps` for a list that parks.

### `super::Rewriter::cps_call`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 152–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L152-L172)

```rust
fn cps_call(
    &mut self,
    items: &[SForm],
    k: &str,
    lp: Option<&str>,
    span: Span,
) -> Result<SForm, Diagnostic>
```

A call: the head stays in place and the operands are evaluated in order.

### `super::Rewriter::values`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 179–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L179-L186)

```rust
fn values(
    &mut self,
    items: &[SForm],
    lp: Option<&str>,
    finish: Finish<'_>,
) -> Result<SForm, Diagnostic>
```

Evaluates `items` left to right and builds the result with `finish`.

INVARIANT: effects keep their order. An operand that parks is evaluated
through a continuation; a non-trivial operand before a later park is bound
first; symbols, literals and operands after the last park stay in place.

### `super::Rewriter::values_from`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 188–215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L188-L215)

```rust
fn values_from(
    &mut self,
    items: &[SForm],
    lp: Option<&str>,
    mut done: Vec<SForm>,
    finish: Finish<'_>,
) -> Result<SForm, Diagnostic>
```

*undocumented.*

### `super::Rewriter::cps_do`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 218–240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L218-L240)

```rust
fn cps_do(
    &mut self,
    forms: &[SForm],
    k: &str,
    lp: Option<&str>,
    span: Span,
) -> Result<SForm, Diagnostic>
```

`(do forms...)`: every value but the last is discarded.

### `super::Rewriter::cps_if`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 243–263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L243-L263)

```rust
fn cps_if(
    &mut self,
    args: &[SForm],
    k: &str,
    lp: Option<&str>,
    span: Span,
) -> Result<SForm, Diagnostic>
```

`(if test then else?)`: both branches continue with `k`.

### `super::Rewriter::cps_let`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 266–276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L266-L276)

```rust
fn cps_let(
    &mut self,
    args: &[SForm],
    k: &str,
    lp: Option<&str>,
    span: Span,
) -> Result<SForm, Diagnostic>
```

`(let [name value ...] body...)`.

### `super::Rewriter::cps_bindings`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 279–302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L279-L302)

```rust
fn cps_bindings(
    &mut self,
    pairs: &[(SForm, SForm)],
    lp: Option<&str>,
    body: SForm,
) -> Result<SForm, Diagnostic>
```

Binds each `(name value)` pair in order around `body`.

### `super::Rewriter::cps_loop`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 306–332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L306-L332)

```rust
fn cps_loop(
    &mut self,
    args: &[SForm],
    k: &str,
    lp: Option<&str>,
    span: Span,
) -> Result<SForm, Diagnostic>
```

`(loop [name init ...] body...)` that parks: a local function `lp` whose
body continues with `k`, called with the initial values.

### `super::Rewriter::cps_recur`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 335–351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L335-L351)

```rust
fn cps_recur(
    &mut self,
    args: &[SForm],
    lp: Option<&str>,
    span: Span,
) -> Result<SForm, Diagnostic>
```

`(recur args...)` in a rewritten loop: re-enters it through the queue.

### `park_call`

**fn** · `pub(in ::go_blocks::cps)` · [lines 355–360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L355-L360)

```rust
fn park_call(at: &At, target: &str, operands: Vec<SForm>, k: &str) -> SForm
```

`(clojure.core.async/<target> operands... k)`.

### `BindingForm`

**type** · `pub(in ::go_blocks::cps)` · [lines 363–363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L363)

```rust
type BindingForm<'a> = (Vec<(SForm, SForm)>, &'a [SForm]);
```

The `(name value)` binding pairs and the body forms of a `let` or `loop`.

### `binding_vector`

**fn** · `pub(in ::go_blocks::cps)` · [lines 366–381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L366-L381)

```rust
fn binding_vector(args: &[SForm], span: Span) -> Result<BindingForm<'_>, Diagnostic>
```

The `(name value)` pairs and body of `([bindings...] body...)`.
