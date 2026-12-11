# `src/compiler/clojure-analyzer/src/optimizations.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [optimizations.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs) · **Language:** Rust · **Lines:** 390 · **Functions:** 14 (12 documented)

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
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L7) | fn | `ast_is_local` | *undocumented* |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L11) | fn | `s_derived` | Tests whether `e` is slot `s` or a persistent update chain rooted at `s`. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L22) | type | `LinMap` | Function-name to linearly consumed parameter-index summary. |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L24) | fn | `is_lin_call` | Tests whether `e` calls a summarized function with `s` in its linear position. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L37) | fn | `transient_producing` | Tests whether `e` produces the next representation of transient slot `s`. |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L44) | fn | `linear_ok` | Verifies that every occurrence of slot `s` occupies an accepted linear use. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L143) | fn | `count_local` | Counts occurrences of local slot `s` throughout an AST. |
| [194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L194) | fn | `all_escapes_derived` | Tests whether every terminating loop path returns a value derived from `s`. |
| [210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L210) | fn | `linear_param` | Infers the parameter a function consumes linearly and returns. |
| [235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L235) | fn | `rewrite_bang` | Rewrites a rooted conj/assoc chain to conj!/assoc!. |
| [252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L252) | fn | `rewrite_transient_value` | Rewrites leaf updates in the value transferred to the same recur slot. |
| [271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L271) | fn | `transform_body` | Applies transient operations and freezes every terminating tail result. |
| [299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L299) | fn | `linearize_loop` | *undocumented* |
| [319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L319) | fn | `walk_and_linearize` | Walks bottom-up and linearizes each loop using `lin` summaries. |
| [371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L371) | fn | `optimize_transients` | Computes first-stage linearity summaries and rewrites eligible accumulators. |

## Items

### `ast_is_local`

**fn** · `pub(crate)` · [lines 7–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L7-L9)

```rust
pub(crate) fn ast_is_local(e: &Ast, s: u32) -> bool
```

*undocumented.*

**Used by** (3): `is_lin_call` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L31)), `linear_ok` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L71)), `linear_param` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L219))  
**Calls** (1): [`Ast`](clojure-analyzer-src-ast_rs)  

### `s_derived`

**fn** · `pub(crate)` · [lines 11–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L11-L20)

```rust
pub(crate) fn s_derived(e: &Ast, s: u32) -> bool
```

Tests whether `e` is slot `s` or a persistent update chain rooted at `s`.

**Used by** (3): `transient_producing` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L38)), `linear_ok` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L61)), `rewrite_bang` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L241))  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs)  

### `LinMap`

**type** · `pub(crate)` · [lines 22–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L22)

```rust
pub(crate) type LinMap = HashMap<String, usize>;
```

Function-name to linearly consumed parameter-index summary.

**Used by** (9): `is_lin_call` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L24)), `transient_producing` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L37)), `linear_ok` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L44)), `all_escapes_derived` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L194)), `linear_param` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L210)), `transform_body` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L271)), `linearize_loop` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L299)), `walk_and_linearize` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L319)), `optimize_transients` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L373))  

### `is_lin_call`

**fn** · `pub(crate)` · [lines 24–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L24-L35)

```rust
pub(crate) fn is_lin_call(e: &Ast, s: u32, lin: &LinMap) -> bool
```

Tests whether `e` calls a summarized function with `s` in its linear position.

**Used by** (1): `transient_producing` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L38))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`ast_is_local`](clojure-analyzer-src-optimizations_rs)  

### `transient_producing`

**fn** · `pub(crate)` · [lines 37–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L37-L39)

```rust
pub(crate) fn transient_producing(e: &Ast, s: u32, lin: &LinMap) -> bool
```

Tests whether `e` produces the next representation of transient slot `s`.

**Used by** (2): `all_escapes_derived` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L202)), `transform_body` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L288))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`is_lin_call`](clojure-analyzer-src-optimizations_rs), [`s_derived`](clojure-analyzer-src-optimizations_rs)  

### `linear_ok`

**fn** · `pub(crate)` · [lines 44–141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L44-L141)

```rust
pub(crate) fn linear_ok(e: &Ast, s: u32, pos: usize, tail: bool, lin: &LinMap) -> bool
```

Verifies that every occurrence of slot `s` occupies an accepted linear use.

`tail` permits a derived value to escape or rebind here. `pos` is the slot's
position in the loop binding vector and therefore in each `Ast::Recur`.

**Used by** (2): `linear_param` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L227)), `linearize_loop` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L305))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`ast_is_local`](clojure-analyzer-src-optimizations_rs), [`s_derived`](clojure-analyzer-src-optimizations_rs), [`len`](clojure-span-src-lib_rs)  

### `count_local`

**fn** · `pub(crate)` · [lines 143–190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L143-L190)

```rust
pub(crate) fn count_local(e: &Ast, s: u32) -> usize
```

Counts occurrences of local slot `s` throughout an AST.

**Used by** (1): `linear_param` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L224))  
**Calls** (1): [`Ast`](clojure-analyzer-src-ast_rs)  

### `all_escapes_derived`

**fn** · `pub(crate)` · [lines 194–204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L194-L204)

```rust
pub(crate) fn all_escapes_derived(e: &Ast, s: u32, lin: &LinMap) -> bool
```

Tests whether every terminating loop path returns a value derived from `s`.

`recur` is a back edge, not a terminating path.

**Used by** (1): `linear_param` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L227))  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`transient_producing`](clojure-analyzer-src-optimizations_rs)  

### `linear_param`

**fn** · `pub(crate)` · [lines 210–233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L210-L233)

```rust
pub(crate) fn linear_param(m: &FnMethod, lin: &LinMap) -> Option<usize>
```

Infers the parameter a function consumes linearly and returns.

Stage one accepts a single-method non-variadic function whose body is a loop:
one accumulator initializes directly from the parameter, that parameter
occurs nowhere else, the slot is linear, and every exit returns it.

**Used by** (1): `optimize_transients` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L376))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`all_escapes_derived`](clojure-analyzer-src-optimizations_rs), [`ast_is_local`](clojure-analyzer-src-optimizations_rs), [`count_local`](clojure-analyzer-src-optimizations_rs), [`linear_ok`](clojure-analyzer-src-optimizations_rs), [`len`](clojure-span-src-lib_rs)  

### `rewrite_bang`

**fn** · `pub(crate)` · [lines 235–250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L235-L250)

```rust
pub(crate) fn rewrite_bang(e: &mut Ast, s: u32)
```

Rewrites a rooted conj/assoc chain to conj!/assoc!.

**Used by** (2): `rewrite_transient_value` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L264)), `transform_body` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L290))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`s_derived`](clojure-analyzer-src-optimizations_rs)  

### `rewrite_transient_value`

**fn** · `pub(crate)` · [lines 252–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L252-L266)

```rust
pub(crate) fn rewrite_transient_value(e: &mut Ast, s: u32)
```

Rewrites leaf updates in the value transferred to the same recur slot.

**Used by** (1): `transform_body` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L285))  
**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`rewrite_bang`](clojure-analyzer-src-optimizations_rs)  

### `transform_body`

**fn** · `pub(crate)` · [lines 271–298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L271-L298)

```rust
pub(crate) fn transform_body(e: &mut Ast, s: u32, pos: usize, tail: bool, lin: &LinMap)
```

Applies transient operations and freezes every terminating tail result.

Recur transfers use mutating updates. Calls summarized as linear thread the
transient unchanged because runtime conj/assoc dispatch recognizes `T_TVEC`.

**Used by** (1): `linearize_loop` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L315))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`rewrite_bang`](clojure-analyzer-src-optimizations_rs), [`rewrite_transient_value`](clojure-analyzer-src-optimizations_rs), [`transient_producing`](clojure-analyzer-src-optimizations_rs)  

### `linearize_loop`

**fn** · `pub(crate)` · [lines 299–317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L299-L317)

```rust
pub(crate) fn linearize_loop(slots: &mut [(u32, Ast)], body: &mut Ast, lin: &LinMap)
```

*undocumented.*

**Used by** (1): `walk_and_linearize` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L326))  
**Calls** (8): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`linear_ok`](clojure-analyzer-src-optimizations_rs), [`transform_body`](clojure-analyzer-src-optimizations_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`len`](clojure-span-src-lib_rs)  

### `walk_and_linearize`

**fn** · `pub(crate)` · [lines 319–369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L319-L369)

```rust
pub(crate) fn walk_and_linearize(e: &mut Ast, lin: &LinMap)
```

Walks bottom-up and linearizes each loop using `lin` summaries.

**Used by** (1): `optimize_transients` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L383](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L383))  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`linearize_loop`](clojure-analyzer-src-optimizations_rs)  

### `optimize_transients`

**fn** · `pub(crate)` · [lines 371–389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L371-L389)

```rust
pub(crate) fn optimize_transients(functions: &mut [Function], main_body: &mut [Ast])
```

Computes first-stage linearity summaries and rewrites eligible accumulators.

**Used by** (1): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L337))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`LinMap`](clojure-analyzer-src-optimizations_rs), [`linear_param`](clojure-analyzer-src-optimizations_rs), [`walk_and_linearize`](clojure-analyzer-src-optimizations_rs), [`len`](clojure-span-src-lib_rs)
