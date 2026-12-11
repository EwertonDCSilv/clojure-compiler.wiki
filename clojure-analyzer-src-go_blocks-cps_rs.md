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

## At a glance

- **Defines:** 2 fn, 20 method, 1 struct, 2 type
- **Used by:** [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (42), [lib.rs](clojure-span-src-lib_rs) (14), [lib.rs](clojure-diagnostics-src-lib_rs) (13), [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) (6), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (3), [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) (1)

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

**Calls** (1): [`Span`](clojure-span-src-lib_rs)  

| Member | Description |
| --- | --- |
| `0` | — |

### `At::form`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 21–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L21-L23)

```rust
fn form(&self, node: Form) -> SForm
```

*undocumented.*

**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `At::sym`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 24–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L24-L26)

```rust
fn sym(&self, name: &str) -> SForm
```

*undocumented.*

**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `At::async_sym`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 27–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L27-L29)

```rust
fn async_sym(&self, name: &str) -> SForm
```

*undocumented.*

**Used by** (3): `rewrite_go` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L59)), `cps_recur` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L349)), `park_call` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L356))  
**Calls** (4): [`ASYNC_NS`](clojure-analyzer-src-go_blocks_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `At::list`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 30–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L30-L32)

```rust
fn list(&self, items: Vec<SForm>) -> SForm
```

*undocumented.*

**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `At::lambda`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 34–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L34-L37)

```rust
fn lambda(&self, params: Vec<SForm>, body: SForm) -> SForm
```

`(fn* [params...] body)`.

**Used by** (6): `rewrite_go` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L58)), `values_from` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L204)), `cps_do` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L238)), `cps_bindings` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L301)), `cps_loop` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L328)), `cps_recur` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L348](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L348))  
**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `At::bind`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 39–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L39-L42)

```rust
fn bind(&self, name: SForm, value: SForm, body: SForm) -> SForm
```

`(let* [name value] body)`.

**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `At::apply`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 44–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L44-L46)

```rust
fn apply(&self, k: &str, value: SForm) -> SForm
```

`(k value)`.

**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `Finish`

**type** · `pub(in ::go_blocks::cps)` · [lines 50–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L50)

```rust
type Finish<'f> = &'f dyn Fn(Vec<SForm>) -> SForm;
```

How the evaluated values of a sequence of operands are finally used.

**Used by** (2): `values` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L183)), `values_from` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L193))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::rewrite_go`

**method** · `pub(in ::go_blocks)` · in `impl super::Rewriter` · [lines 54–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L54-L60)

```rust
pub(super) fn rewrite_go(&mut self, body: &[SForm], span: Span) -> Result<SForm, Diagnostic>
```

`(go body...)` with nested blocks already rewritten.

**Used by** (1): `walk` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L191))  
**Calls** (6): [`async_sym`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_do`](clojure-analyzer-src-go_blocks-cps_rs), [`lambda`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::needs`

**method** · `pub(in ::go_blocks)` · in `impl super::Rewriter` · [lines 63–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L63-L86)

```rust
pub(super) fn needs(&self, form: &SForm, lp: Option<&str>) -> bool
```

Whether evaluating `form` parks, or recurs to the rewritten loop `lp`.

**Used by** (5): `cps` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L91)), `cps_call` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L161)), `values_from` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L199)), `cps_do` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L233)), `cps_bindings` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L290))  
**Calls** (5): [`is_park`](clojure-analyzer-src-go_blocks_rs), [`quote`](clojure-analyzer-src-regex_dialect-grammar_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::cps`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 89–115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L89-L115)

```rust
fn cps(&mut self, form: &SForm, k: &str, lp: Option<&str>) -> Result<SForm, Diagnostic>
```

Evaluates `form` and passes its value to the continuation named `k`.

**Used by** (4): `values_from` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L203)), `cps_do` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L230)), `cps_if` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L255)), `cps_bindings` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L300))  
**Calls** (8): [`cps_list`](clojure-analyzer-src-go_blocks-cps_rs), [`needs`](clojure-analyzer-src-go_blocks-cps_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `cps` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L95))  
**Calls** (12): [`OPAQUE_FORMS`](clojure-analyzer-src-go_blocks_rs), [`head_symbol`](clojure-analyzer-src-go_blocks_rs), [`names`](clojure-analyzer-src-go_blocks_rs), [`cps_call`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_do`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_if`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_let`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_loop`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_recur`](clojure-analyzer-src-go_blocks-cps_rs), [`park_call`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L145))  
**Calls** (4): [`needs`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Calls** (4): [`Finish`](clojure-analyzer-src-go_blocks-cps_rs), [`values_from`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `values` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L185))  
**Calls** (7): [`list_items`](clojure-analyzer-src-go_blocks_rs), [`Finish`](clojure-analyzer-src-go_blocks-cps_rs), [`cps`](clojure-analyzer-src-go_blocks-cps_rs), [`lambda`](clojure-analyzer-src-go_blocks-cps_rs), [`needs`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (4): `rewrite_go` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L57)), `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L137)), `cps_let` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L274)), `cps_loop` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L316))  
**Calls** (7): [`cps`](clojure-analyzer-src-go_blocks-cps_rs), [`lambda`](clojure-analyzer-src-go_blocks-cps_rs), [`needs`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L138))  
**Calls** (5): [`cps`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L139))  
**Calls** (6): [`binding_vector`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_bindings`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_do`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (2): `cps_let` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L275)), `cps_loop` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L331))  
**Calls** (7): [`cps`](clojure-analyzer-src-go_blocks-cps_rs), [`lambda`](clojure-analyzer-src-go_blocks-cps_rs), [`needs`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L140))  
**Calls** (10): [`binding_vector`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_bindings`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_do`](clojure-analyzer-src-go_blocks-cps_rs), [`lambda`](clojure-analyzer-src-go_blocks-cps_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L136))  
**Calls** (5): [`async_sym`](clojure-analyzer-src-go_blocks-cps_rs), [`lambda`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `park_call`

**fn** · `pub(in ::go_blocks::cps)` · [lines 355–360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L355-L360)

```rust
fn park_call(at: &At, target: &str, operands: Vec<SForm>, k: &str) -> SForm
```

`(clojure.core.async/<target> operands... k)`.

**Used by** (1): `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L130))  
**Calls** (2): [`async_sym`](clojure-analyzer-src-go_blocks-cps_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `BindingForm`

**type** · `pub(in ::go_blocks::cps)` · [lines 363–363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L363)

```rust
type BindingForm<'a> = (Vec<(SForm, SForm)>, &'a [SForm]);
```

The `(name value)` binding pairs and the body forms of a `let` or `loop`.

**Used by** (1): `binding_vector` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L366))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `binding_vector`

**fn** · `pub(in ::go_blocks::cps)` · [lines 366–381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L366-L381)

```rust
fn binding_vector(args: &[SForm], span: Span) -> Result<BindingForm<'_>, Diagnostic>
```

The `(name value)` pairs and body of `([bindings...] body...)`.

**Used by** (2): `cps_let` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L273)), `cps_loop` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L314))  
**Calls** (9): [`BindingForm`](clojure-analyzer-src-go_blocks-cps_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
