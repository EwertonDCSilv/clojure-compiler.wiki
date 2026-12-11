# `src/compiler/clojure-analyzer/src/loops.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [loops.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs) · **Language:** Rust · **Lines:** 105 · **Functions:** 7 (7 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L21) | fn | `expand` | Expands `dotimes` or `while`, or returns `None` for any other name or a malformed call. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L35) | fn | `list` | A list form at `span`. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L40) | fn | `symbol` | A symbol form at `span`. |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L45) | fn | `core` | A `clojure.core` function symbol at `span`, immune to local shadowing. |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L50) | fn | `repeat_while` | `(if test (do body... |
| [59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L59) | fn | `dotimes` | Expands `(dotimes [i n] body...)`; `None` unless the bindings are a vector of one simple symbol and one expression. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L89) | fn | `while_loop` | Expands `(while test body...)`; `None` without a test. |

## Items

### `expand`

**fn** · `pub(crate)` · [lines 21–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L21-L32)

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

### `list`

**fn** · `pub(in ::loops)` · [lines 35–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L35-L37)

```rust
fn list(items: Vec<SForm>, span: Span) -> SForm
```

A list form at `span`.

### `symbol`

**fn** · `pub(in ::loops)` · [lines 40–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L40-L42)

```rust
fn symbol(name: &str, span: Span) -> SForm
```

A symbol form at `span`.

### `core`

**fn** · `pub(in ::loops)` · [lines 45–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L45-L47)

```rust
fn core(name: &str, span: Span) -> SForm
```

A `clojure.core` function symbol at `span`, immune to local shadowing.

### `repeat_while`

**fn** · `pub(in ::loops)` · [lines 50–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L50-L55)

```rust
fn repeat_while(test: SForm, body: &[SForm], step: SForm, span: Span) -> SForm
```

`(if test (do body... step))`: run `body` then `step` while `test` holds.

### `dotimes`

**fn** · `pub(in ::loops)` · [lines 59–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L59-L86)

```rust
fn dotimes(args: &[SForm], span: Span, gensym: &mut Gensym<'_>) -> Option<SForm>
```

Expands `(dotimes [i n] body...)`; `None` unless the bindings are a vector of
one simple symbol and one expression.

### `while_loop`

**fn** · `pub(in ::loops)` · [lines 89–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/loops.rs#L89-L100)

```rust
fn while_loop(args: &[SForm], span: Span) -> Option<SForm>
```

Expands `(while test body...)`; `None` without a test.
