# `src/compiler/clojure-analyzer/src/optimizations.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [optimizations.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs) · **Language:** Rust · **Lines:** 390 · **Functions:** 14 (12 documented)

## Overview

Transient-accumulator auto-optimization: rewrites eligible persistent
accumulation loops into transient/`conj!`-based ones (ADR-0009/0010).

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

### `s_derived`

**fn** · `pub(crate)` · [lines 11–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L11-L20)

```rust
pub(crate) fn s_derived(e: &Ast, s: u32) -> bool
```

Tests whether `e` is slot `s` or a persistent update chain rooted at `s`.

### `LinMap`

**type** · `pub(crate)` · [lines 22–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L22)

```rust
pub(crate) type LinMap = HashMap<String, usize>;
```

Function-name to linearly consumed parameter-index summary.

### `is_lin_call`

**fn** · `pub(crate)` · [lines 24–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L24-L35)

```rust
pub(crate) fn is_lin_call(e: &Ast, s: u32, lin: &LinMap) -> bool
```

Tests whether `e` calls a summarized function with `s` in its linear position.

### `transient_producing`

**fn** · `pub(crate)` · [lines 37–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L37-L39)

```rust
pub(crate) fn transient_producing(e: &Ast, s: u32, lin: &LinMap) -> bool
```

Tests whether `e` produces the next representation of transient slot `s`.

### `linear_ok`

**fn** · `pub(crate)` · [lines 44–141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L44-L141)

```rust
pub(crate) fn linear_ok(e: &Ast, s: u32, pos: usize, tail: bool, lin: &LinMap) -> bool
```

Verifies that every occurrence of slot `s` occupies an accepted linear use.

`tail` permits a derived value to escape or rebind here. `pos` is the slot's
position in the loop binding vector and therefore in each `Ast::Recur`.

### `count_local`

**fn** · `pub(crate)` · [lines 143–190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L143-L190)

```rust
pub(crate) fn count_local(e: &Ast, s: u32) -> usize
```

Counts occurrences of local slot `s` throughout an AST.

### `all_escapes_derived`

**fn** · `pub(crate)` · [lines 194–204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L194-L204)

```rust
pub(crate) fn all_escapes_derived(e: &Ast, s: u32, lin: &LinMap) -> bool
```

Tests whether every terminating loop path returns a value derived from `s`.

`recur` is a back edge, not a terminating path.

### `linear_param`

**fn** · `pub(crate)` · [lines 210–233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L210-L233)

```rust
pub(crate) fn linear_param(m: &FnMethod, lin: &LinMap) -> Option<usize>
```

Infers the parameter a function consumes linearly and returns.

Stage one accepts a single-method non-variadic function whose body is a loop:
one accumulator initializes directly from the parameter, that parameter
occurs nowhere else, the slot is linear, and every exit returns it.

### `rewrite_bang`

**fn** · `pub(crate)` · [lines 235–250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L235-L250)

```rust
pub(crate) fn rewrite_bang(e: &mut Ast, s: u32)
```

Rewrites a rooted conj/assoc chain to conj!/assoc!.

### `rewrite_transient_value`

**fn** · `pub(crate)` · [lines 252–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L252-L266)

```rust
pub(crate) fn rewrite_transient_value(e: &mut Ast, s: u32)
```

Rewrites leaf updates in the value transferred to the same recur slot.

### `transform_body`

**fn** · `pub(crate)` · [lines 271–298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L271-L298)

```rust
pub(crate) fn transform_body(e: &mut Ast, s: u32, pos: usize, tail: bool, lin: &LinMap)
```

Applies transient operations and freezes every terminating tail result.

Recur transfers use mutating updates. Calls summarized as linear thread the
transient unchanged because runtime conj/assoc dispatch recognizes `T_TVEC`.

### `linearize_loop`

**fn** · `pub(crate)` · [lines 299–317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L299-L317)

```rust
pub(crate) fn linearize_loop(slots: &mut [(u32, Ast)], body: &mut Ast, lin: &LinMap)
```

*undocumented.*

### `walk_and_linearize`

**fn** · `pub(crate)` · [lines 319–369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L319-L369)

```rust
pub(crate) fn walk_and_linearize(e: &mut Ast, lin: &LinMap)
```

Walks bottom-up and linearizes each loop using `lin` summaries.

### `optimize_transients`

**fn** · `pub(crate)` · [lines 371–389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/optimizations.rs#L371-L389)

```rust
pub(crate) fn optimize_transients(functions: &mut [Function], main_body: &mut [Ast])
```

Computes first-stage linearity summaries and rewrites eligible accumulators.
