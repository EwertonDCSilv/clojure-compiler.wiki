# `src/compiler/clojure-analyzer/src/go_blocks/cps.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src/go_blocks](clojure-analyzer-src-go_blocks) · **Source:** [cps.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs) · **Language:** Rust · **Lines:** 387 · **Functions:** 22 (22 documented)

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
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L18) | struct | `At` | Small form constructors at one span. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L22) | method | `At::form` | `node` at this span. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L26) | method | `At::sym` | Unqualified symbol at this span. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L30) | method | `At::async_sym` | Symbol in the core.async namespace. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L34) | method | `At::list` | List form at this span. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L38) | method | `At::lambda` | `(fn* [params...] body)`. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L43) | method | `At::bind` | `(let* [name value] body)`. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L48) | method | `At::apply` | `(k value)`. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L54) | type | `Finish` | How the evaluated values of a sequence of operands are finally used. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L58) | method | `super::Rewriter::rewrite_go` | `(go body...)` with nested blocks already rewritten. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L67) | method | `super::Rewriter::needs` | Whether evaluating `form` parks, or recurs to the rewritten loop `lp`. |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L93) | method | `super::Rewriter::cps` | Evaluates `form` and passes its value to the continuation named `k`. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L122) | method | `super::Rewriter::cps_list` | `Self::cps` for a list that parks. |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L156) | method | `super::Rewriter::cps_call` | A call: the head stays in place and the operands are evaluated in order. |
| [183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L183) | method | `super::Rewriter::values` | Evaluates `items` left to right and builds the result with `finish`. |
| [193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L193) | method | `super::Rewriter::values_from` | Continues `values` from `items`; `done` holds the operands already placed. |
| [223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L223) | method | `super::Rewriter::cps_do` | `(do forms...)`: every value but the last is discarded. |
| [248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L248) | method | `super::Rewriter::cps_if` | `(if test then else?)`: both branches continue with `k`. |
| [271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L271) | method | `super::Rewriter::cps_let` | `(let [name value ...] body...)`. |
| [284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L284) | method | `super::Rewriter::cps_bindings` | Binds each `(name value)` pair in order around `body`. |
| [311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L311) | method | `super::Rewriter::cps_loop` | `(loop [name init ...] body...)` that parks: a local function `lp` whose body continues with `k`, called with the initial values. |
| [340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L340) | method | `super::Rewriter::cps_recur` | `(recur args...)` in a rewritten loop: re-enters it through the queue. |
| [360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L360) | fn | `park_call` | `(clojure.core.async/<target> operands... |
| [368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L368) | type | `BindingForm` | The `(name value)` binding pairs and the body forms of a `let` or `loop`. |
| [371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L371) | fn | `binding_vector` | The `(name value)` pairs and body of `([bindings...] body...)`. |

## Items

### `At`

**struct** · `pub(in ::go_blocks::cps)` · [lines 18–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L18)

```rust
struct At(Span);
```

Small form constructors at one span.

**Calls** (1): [`Span`](clojure-span-src-lib_rs)  

| Member | Description |
| --- | --- |
| `0` | — |

### `At::form`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 22–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L22-L24)

```rust
fn form(&self, node: Form) -> SForm
```

`node` at this span.

**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `At::sym`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 26–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L26-L28)

```rust
fn sym(&self, name: &str) -> SForm
```

Unqualified symbol at this span.

**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `At::async_sym`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 30–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L30-L32)

```rust
fn async_sym(&self, name: &str) -> SForm
```

Symbol in the core.async namespace.

**Used by** (3): `rewrite_go` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L63)), `cps_recur` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L354)), `park_call` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L361))  
**Calls** (4): [`ASYNC_NS`](clojure-analyzer-src-go_blocks_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `At::list`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 34–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L34-L36)

```rust
fn list(&self, items: Vec<SForm>) -> SForm
```

List form at this span.

**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `At::lambda`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 38–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L38-L41)

```rust
fn lambda(&self, params: Vec<SForm>, body: SForm) -> SForm
```

`(fn* [params...] body)`.

**Used by** (6): `rewrite_go` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L62)), `values_from` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L209)), `cps_do` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L243)), `cps_bindings` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L306)), `cps_loop` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L333)), `cps_recur` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L353))  
**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `At::bind`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 43–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L43-L46)

```rust
fn bind(&self, name: SForm, value: SForm, body: SForm) -> SForm
```

`(let* [name value] body)`.

**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `At::apply`

**method** · `pub(in ::go_blocks::cps)` · in `impl At` · [lines 48–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L48-L50)

```rust
fn apply(&self, k: &str, value: SForm) -> SForm
```

`(k value)`.

**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `Finish`

**type** · `pub(in ::go_blocks::cps)` · [lines 54–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L54)

```rust
type Finish<'f> = &'f dyn Fn(Vec<SForm>) -> SForm;
```

How the evaluated values of a sequence of operands are finally used.

**Used by** (2): `values` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L187)), `values_from` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L198))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::rewrite_go`

**method** · `pub(in ::go_blocks)` · in `impl super::Rewriter` · [lines 58–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L58-L64)

```rust
pub(super) fn rewrite_go(&mut self, body: &[SForm], span: Span) -> Result<SForm, Diagnostic>
```

`(go body...)` with nested blocks already rewritten.

**Used by** (1): `walk` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L192))  
**Calls** (6): [`async_sym`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_do`](clojure-analyzer-src-go_blocks-cps_rs), [`lambda`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::needs`

**method** · `pub(in ::go_blocks)` · in `impl super::Rewriter` · [lines 67–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L67-L90)

```rust
pub(super) fn needs(&self, form: &SForm, lp: Option<&str>) -> bool
```

Whether evaluating `form` parks, or recurs to the rewritten loop `lp`.

**Used by** (5): `cps` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L95)), `cps_call` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L165)), `values_from` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L204)), `cps_do` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L238)), `cps_bindings` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L295))  
**Calls** (5): [`is_park`](clojure-analyzer-src-go_blocks_rs), [`quote`](clojure-analyzer-src-regex_dialect-grammar_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::cps`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 93–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L93-L119)

```rust
fn cps(&mut self, form: &SForm, k: &str, lp: Option<&str>) -> Result<SForm, Diagnostic>
```

Evaluates `form` and passes its value to the continuation named `k`.

**Used by** (4): `values_from` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L208)), `cps_do` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L235)), `cps_if` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L260)), `cps_bindings` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L305))  
**Calls** (8): [`cps_list`](clojure-analyzer-src-go_blocks-cps_rs), [`needs`](clojure-analyzer-src-go_blocks-cps_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::cps_list`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 122–153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L122-L153)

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

**Used by** (1): `cps` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L99))  
**Calls** (12): [`OPAQUE_FORMS`](clojure-analyzer-src-go_blocks_rs), [`head_symbol`](clojure-analyzer-src-go_blocks_rs), [`names`](clojure-analyzer-src-go_blocks_rs), [`cps_call`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_do`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_if`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_let`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_loop`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_recur`](clojure-analyzer-src-go_blocks-cps_rs), [`park_call`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::cps_call`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 156–176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L156-L176)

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

**Used by** (1): `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L149))  
**Calls** (4): [`needs`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::values`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 183–190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L183-L190)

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

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 193–220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L193-L220)

```rust
fn values_from(
    &mut self,
    items: &[SForm],
    lp: Option<&str>,
    mut done: Vec<SForm>,
    finish: Finish<'_>,
) -> Result<SForm, Diagnostic>
```

Continues `values` from `items`; `done` holds the operands already placed.

**Used by** (1): `values` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L189))  
**Calls** (7): [`list_items`](clojure-analyzer-src-go_blocks_rs), [`Finish`](clojure-analyzer-src-go_blocks-cps_rs), [`cps`](clojure-analyzer-src-go_blocks-cps_rs), [`lambda`](clojure-analyzer-src-go_blocks-cps_rs), [`needs`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::cps_do`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 223–245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L223-L245)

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

**Used by** (4): `rewrite_go` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L61)), `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L141)), `cps_let` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L279)), `cps_loop` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L321))  
**Calls** (7): [`cps`](clojure-analyzer-src-go_blocks-cps_rs), [`lambda`](clojure-analyzer-src-go_blocks-cps_rs), [`needs`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::cps_if`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 248–268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L248-L268)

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

**Used by** (1): `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L142))  
**Calls** (5): [`cps`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::cps_let`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 271–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L271-L281)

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

**Used by** (1): `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L143))  
**Calls** (6): [`binding_vector`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_bindings`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_do`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::cps_bindings`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 284–307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L284-L307)

```rust
fn cps_bindings(
    &mut self,
    pairs: &[(SForm, SForm)],
    lp: Option<&str>,
    body: SForm,
) -> Result<SForm, Diagnostic>
```

Binds each `(name value)` pair in order around `body`.

**Used by** (2): `cps_let` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L280)), `cps_loop` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L336))  
**Calls** (7): [`cps`](clojure-analyzer-src-go_blocks-cps_rs), [`lambda`](clojure-analyzer-src-go_blocks-cps_rs), [`needs`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::cps_loop`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 311–337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L311-L337)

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

**Used by** (1): `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L144))  
**Calls** (10): [`binding_vector`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_bindings`](clojure-analyzer-src-go_blocks-cps_rs), [`cps_do`](clojure-analyzer-src-go_blocks-cps_rs), [`lambda`](clojure-analyzer-src-go_blocks-cps_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `super::Rewriter::cps_recur`

**method** · `pub(in ::go_blocks::cps)` · in `impl super::Rewriter` · [lines 340–356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L340-L356)

```rust
fn cps_recur(
    &mut self,
    args: &[SForm],
    lp: Option<&str>,
    span: Span,
) -> Result<SForm, Diagnostic>
```

`(recur args...)` in a rewritten loop: re-enters it through the queue.

**Used by** (1): `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L140))  
**Calls** (5): [`async_sym`](clojure-analyzer-src-go_blocks-cps_rs), [`lambda`](clojure-analyzer-src-go_blocks-cps_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `park_call`

**fn** · `pub(in ::go_blocks::cps)` · [lines 360–365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L360-L365)

```rust
fn park_call(at: &At, target: &str, operands: Vec<SForm>, k: &str) -> SForm
```

`(clojure.core.async/<target> operands... k)`.

**Used by** (1): `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L134))  
**Calls** (2): [`async_sym`](clojure-analyzer-src-go_blocks-cps_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `BindingForm`

**type** · `pub(in ::go_blocks::cps)` · [lines 368–368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L368)

```rust
type BindingForm<'a> = (Vec<(SForm, SForm)>, &'a [SForm]);
```

The `(name value)` binding pairs and the body forms of a `let` or `loop`.

**Used by** (1): `binding_vector` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L371))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `binding_vector`

**fn** · `pub(in ::go_blocks::cps)` · [lines 371–386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L371-L386)

```rust
fn binding_vector(args: &[SForm], span: Span) -> Result<BindingForm<'_>, Diagnostic>
```

The `(name value)` pairs and body of `([bindings...] body...)`.

**Used by** (2): `cps_let` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L278)), `cps_loop` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L319))  
**Calls** (9): [`BindingForm`](clojure-analyzer-src-go_blocks-cps_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
