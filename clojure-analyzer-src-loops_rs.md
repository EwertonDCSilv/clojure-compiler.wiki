# `src/compiler/clojure-analyzer/src/loops.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [loops.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs) · **Language:** Rust · **Lines:** 105 · **Functions:** 7 (7 documented)

## Overview

Imperative loop macros `dotimes` and `while` (issue #349).

Core-macro expansion calls `expand` before semantic analysis. Both follow
the Clojure 1.12.5 macros and return nil:

- `(dotimes [i n] body...)` evaluates `n` once, coerced with `long`, and runs
  the body for `i` from 0 below it: `(let* [n# (long n)] (loop* [i 0] (if (<
  i n#) (do body... (recur (inc i))))))`. The binding name must be a symbol, as
  in Clojure (no destructuring).
- `(while test body...)` is `(loop* [] (if test (do body... (recur))))`.

A malformed call returns `None` and stays unexpanded, so the analyzer reports
it as an unresolved call.

## At a glance

- **Defines:** 7 fn
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (14), [lib.rs](clojure-span-src-lib_rs) (12), [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L21) | fn | `expand` | Expands `dotimes` or `while`, or returns `None` for any other name or a malformed call. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L35) | fn | `list` | A list form at `span`. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L40) | fn | `symbol` | A symbol form at `span`. |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L45) | fn | `core` | A `clojure.core` function symbol at `span`, immune to local shadowing. |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L50) | fn | `repeat_while` | `(if test (do body... |
| [59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L59) | fn | `dotimes` | Expands `(dotimes [i n] body...)`; `None` unless the bindings are a vector of one simple symbol and one expression. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L89) | fn | `while_loop` | Expands `(while test body...)`; `None` without a test. |

## Items

### `expand`

**fn** · `pub(crate)` · [lines 21–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L21-L32)

```rust
pub(crate) fn expand(
    name: &str,
    args: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Option<SForm>
```

Expands `dotimes` or `while`, or returns `None` for any other name or a
malformed call.

**Calls** (5): [`Gensym`](clojure-analyzer-src-destructure-pattern_rs), [`dotimes`](clojure-analyzer-src-loops_rs), [`while_loop`](clojure-analyzer-src-loops_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `list`

**fn** · `pub(in ::loops)` · [lines 35–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L35-L37)

```rust
fn list(items: Vec<SForm>, span: Span) -> SForm
```

A list form at `span`.

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `symbol`

**fn** · `pub(in ::loops)` · [lines 40–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L40-L42)

```rust
fn symbol(name: &str, span: Span) -> SForm
```

A symbol form at `span`.

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `core`

**fn** · `pub(in ::loops)` · [lines 45–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L45-L47)

```rust
fn core(name: &str, span: Span) -> SForm
```

A `clojure.core` function symbol at `span`, immune to local shadowing.

**Calls** (5): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `repeat_while`

**fn** · `pub(in ::loops)` · [lines 50–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L50-L55)

```rust
fn repeat_while(test: SForm, body: &[SForm], step: SForm, span: Span) -> SForm
```

`(if test (do body... step))`: run `body` then `step` while `test` holds.

**Used by** (2): `dotimes` in [loops.rs](clojure-analyzer-src-loops_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L80)), `while_loop` in [loops.rs](clojure-analyzer-src-loops_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L96))  
**Calls** (2): [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `dotimes`

**fn** · `pub(in ::loops)` · [lines 59–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L59-L86)

```rust
fn dotimes(args: &[SForm], span: Span, gensym: &mut Gensym<'_>) -> Option<SForm>
```

Expands `(dotimes [i n] body...)`; `None` unless the bindings are a vector of
one simple symbol and one expression.

**Used by** (1): `expand` in [loops.rs](clojure-analyzer-src-loops_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L28))  
**Calls** (7): [`Gensym`](clojure-analyzer-src-destructure-pattern_rs), [`repeat_while`](clojure-analyzer-src-loops_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `while_loop`

**fn** · `pub(in ::loops)` · [lines 89–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L89-L100)

```rust
fn while_loop(args: &[SForm], span: Span) -> Option<SForm>
```

Expands `(while test body...)`; `None` without a test.

**Used by** (1): `expand` in [loops.rs](clojure-analyzer-src-loops_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/loops.rs#L29))  
**Calls** (5): [`repeat_while`](clojure-analyzer-src-loops_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
