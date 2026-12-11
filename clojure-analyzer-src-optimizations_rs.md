# `src/compiler/clojure-analyzer/src/optimizations.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [optimizations.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs) · **Language:** Rust · **Lines:** 395 · **Functions:** 14 (14 documented)

## Overview

Transient-accumulator auto-optimization: rewrites eligible persistent
accumulation loops into transient/`conj!`-based ones (ADR-0009/0010).

## At a glance

- **Defines:** 14 fn, 1 type
- **Used by:** [top_level.rs](clojure-analyzer-src-top_level_rs) (1)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (25), [lib.rs](clojure-span-src-lib_rs) (4), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L8) | fn | `ast_is_local` | Whether `e` reads local slot `s`. |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L12) | fn | `s_derived` | Tests whether `e` is slot `s` or a persistent update chain rooted at `s`. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L23) | type | `LinMap` | Function-name to linearly consumed parameter-index summary. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L25) | fn | `is_lin_call` | Tests whether `e` calls a summarized function with `s` in its linear position. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L38) | fn | `transient_producing` | Tests whether `e` produces the next representation of transient slot `s`. |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L45) | fn | `linear_ok` | Verifies that every occurrence of slot `s` occupies an accepted linear use. |
| [144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L144) | fn | `count_local` | Counts occurrences of local slot `s` throughout an AST. |
| [195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L195) | fn | `all_escapes_derived` | Tests whether every terminating loop path returns a value derived from `s`. |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L211) | fn | `linear_param` | Infers the parameter a function consumes linearly and returns. |
| [236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L236) | fn | `rewrite_bang` | Rewrites a rooted conj/assoc chain to conj!/assoc!. |
| [253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L253) | fn | `rewrite_transient_value` | Rewrites leaf updates in the value transferred to the same recur slot. |
| [272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L272) | fn | `transform_body` | Applies transient operations and freezes every terminating tail result. |
| [304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L304) | fn | `linearize_loop` | Auto-transient rewrite of one loop (ADR-0009, ADR-0010). |
| [324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L324) | fn | `walk_and_linearize` | Walks bottom-up and linearizes each loop using `lin` summaries. |
| [376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L376) | fn | `optimize_transients` | Computes first-stage linearity summaries and rewrites eligible accumulators. |

## Items

### `ast_is_local`

**fn** · `pub(crate)` · [lines 8–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L8-L10)

```rust
pub(crate) fn ast_is_local(e: &Ast, s: u32) -> bool
```

Whether `e` reads local slot `s`.

**Used by** (3): `is_lin_call` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L32)), `linear_ok` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L72)), `linear_param` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L220))  
**Calls** (1): [`Ast`](clojure-analyzer-src-ast_rs)  

### `s_derived`

**fn** · `pub(crate)` · [lines 12–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L12-L21)

```rust
pub(crate) fn s_derived(e: &Ast, s: u32) -> bool
```

Tests whether `e` is slot `s` or a persistent update chain rooted at `s`.

**Used by** (3): `transient_producing` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L39)), `linear_ok` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L62)), `rewrite_bang` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L242))  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs)  

### `LinMap`

**type** · `pub(crate)` · [lines 23–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L23)

```rust
pub(crate) type LinMap = HashMap<String, usize>;
```

Function-name to linearly consumed parameter-index summary.

**Used by** (9): `is_lin_call` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L25)), `transient_producing` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L38)), `linear_ok` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L45)), `all_escapes_derived` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L195)), `linear_param` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L211)), `transform_body` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L272)), `linearize_loop` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L304)), `walk_and_linearize` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L324)), `optimize_transients` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L378))  

### `is_lin_call`

**fn** · `pub(crate)` · [lines 25–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L25-L36)

```rust
pub(crate) fn is_lin_call(e: &Ast, s: u32, lin: &LinMap) -> bool
```

Tests whether `e` calls a summarized function with `s` in its linear position.

**Used by** (1): `transient_producing` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L39))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`ast_is_local`](clojure-analyzer-src-optimizations_rs)  

### `transient_producing`

**fn** · `pub(crate)` · [lines 38–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L38-L40)

```rust
pub(crate) fn transient_producing(e: &Ast, s: u32, lin: &LinMap) -> bool
```

Tests whether `e` produces the next representation of transient slot `s`.

**Used by** (2): `all_escapes_derived` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L203)), `transform_body` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L289))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`is_lin_call`](clojure-analyzer-src-optimizations_rs), [`s_derived`](clojure-analyzer-src-optimizations_rs)  

### `linear_ok`

**fn** · `pub(crate)` · [lines 45–142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L45-L142)

```rust
pub(crate) fn linear_ok(e: &Ast, s: u32, pos: usize, tail: bool, lin: &LinMap) -> bool
```

Verifies that every occurrence of slot `s` occupies an accepted linear use.

`tail` permits a derived value to escape or rebind here. `pos` is the slot's
position in the loop binding vector and therefore in each `Ast::Recur`.

**Used by** (2): `linear_param` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L228)), `linearize_loop` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L310))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`ast_is_local`](clojure-analyzer-src-optimizations_rs), [`s_derived`](clojure-analyzer-src-optimizations_rs), [`len`](clojure-span-src-lib_rs)  

### `count_local`

**fn** · `pub(crate)` · [lines 144–191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L144-L191)

```rust
pub(crate) fn count_local(e: &Ast, s: u32) -> usize
```

Counts occurrences of local slot `s` throughout an AST.

**Used by** (1): `linear_param` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L225))  
**Calls** (1): [`Ast`](clojure-analyzer-src-ast_rs)  

### `all_escapes_derived`

**fn** · `pub(crate)` · [lines 195–205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L195-L205)

```rust
pub(crate) fn all_escapes_derived(e: &Ast, s: u32, lin: &LinMap) -> bool
```

Tests whether every terminating loop path returns a value derived from `s`.

`recur` is a back edge, not a terminating path.

**Used by** (1): `linear_param` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L228))  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`transient_producing`](clojure-analyzer-src-optimizations_rs)  

### `linear_param`

**fn** · `pub(crate)` · [lines 211–234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L211-L234)

```rust
pub(crate) fn linear_param(m: &FnMethod, lin: &LinMap) -> Option<usize>
```

Infers the parameter a function consumes linearly and returns.

Stage one accepts a single-method non-variadic function whose body is a loop:
one accumulator initializes directly from the parameter, that parameter
occurs nowhere else, the slot is linear, and every exit returns it.

**Used by** (1): `optimize_transients` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L381))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`all_escapes_derived`](clojure-analyzer-src-optimizations_rs), [`ast_is_local`](clojure-analyzer-src-optimizations_rs), [`count_local`](clojure-analyzer-src-optimizations_rs), [`linear_ok`](clojure-analyzer-src-optimizations_rs), [`len`](clojure-span-src-lib_rs)  

### `rewrite_bang`

**fn** · `pub(crate)` · [lines 236–251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L236-L251)

```rust
pub(crate) fn rewrite_bang(e: &mut Ast, s: u32)
```

Rewrites a rooted conj/assoc chain to conj!/assoc!.

**Used by** (2): `rewrite_transient_value` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L265)), `transform_body` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L291))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`s_derived`](clojure-analyzer-src-optimizations_rs)  

### `rewrite_transient_value`

**fn** · `pub(crate)` · [lines 253–267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L253-L267)

```rust
pub(crate) fn rewrite_transient_value(e: &mut Ast, s: u32)
```

Rewrites leaf updates in the value transferred to the same recur slot.

**Used by** (1): `transform_body` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L286))  
**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`rewrite_bang`](clojure-analyzer-src-optimizations_rs)  

### `transform_body`

**fn** · `pub(crate)` · [lines 272–299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L272-L299)

```rust
pub(crate) fn transform_body(e: &mut Ast, s: u32, pos: usize, tail: bool, lin: &LinMap)
```

Applies transient operations and freezes every terminating tail result.

Recur transfers use mutating updates. Calls summarized as linear thread the
transient unchanged because runtime conj/assoc dispatch recognizes `T_TVEC`.

**Used by** (1): `linearize_loop` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L320))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`rewrite_bang`](clojure-analyzer-src-optimizations_rs), [`rewrite_transient_value`](clojure-analyzer-src-optimizations_rs), [`transient_producing`](clojure-analyzer-src-optimizations_rs)  

### `linearize_loop`

**fn** · `pub(crate)` · [lines 304–322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L304-L322)

```rust
pub(crate) fn linearize_loop(slots: &mut [(u32, Ast)], body: &mut Ast, lin: &LinMap)
```

Auto-transient rewrite of one loop (ADR-0009, ADR-0010). Each slot initialized
by a vector literal and used linearly by the body starts as a transient; the
body then uses bang operations and persists the value where it leaves the
loop. Eligibility is decided against the original body.

**Used by** (1): `walk_and_linearize` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L331))  
**Calls** (8): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`linear_ok`](clojure-analyzer-src-optimizations_rs), [`transform_body`](clojure-analyzer-src-optimizations_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`len`](clojure-span-src-lib_rs)  

### `walk_and_linearize`

**fn** · `pub(crate)` · [lines 324–374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L324-L374)

```rust
pub(crate) fn walk_and_linearize(e: &mut Ast, lin: &LinMap)
```

Walks bottom-up and linearizes each loop using `lin` summaries.

**Used by** (1): `optimize_transients` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L388))  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`linearize_loop`](clojure-analyzer-src-optimizations_rs)  

### `optimize_transients`

**fn** · `pub(crate)` · [lines 376–394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L376-L394)

```rust
pub(crate) fn optimize_transients(functions: &mut [Function], main_body: &mut [Ast])
```

Computes first-stage linearity summaries and rewrites eligible accumulators.

**Used by** (1): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L341))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`linear_param`](clojure-analyzer-src-optimizations_rs), [`walk_and_linearize`](clojure-analyzer-src-optimizations_rs), [`len`](clojure-span-src-lib_rs)
