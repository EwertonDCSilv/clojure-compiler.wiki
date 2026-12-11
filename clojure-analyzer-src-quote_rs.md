# `src/compiler/clojure-analyzer/src/quote.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [quote.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/quote.rs) · **Language:** Rust · **Lines:** 84 · **Functions:** 3 (2 documented)

## Overview

Lowering of `quote` to constant-data construction (issue #214).

`(quote form)` evaluates to `form` as data. `quoted` maps each literal to
the AST node that builds it: scalars and keywords as literals, symbols as
`Ast::Symbol`, lists through the `list` primitive (an empty list is the
empty list), and vectors, maps and sets through their literal nodes. Nothing
inside is evaluated or macro-expanded. Metadata on quoted forms is dropped,
and regex literals are rejected until a native regex value exists.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/quote.rs#L23) | fn | `quote_operands` | Builds the data denoted by the single operand of `(quote form)`. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/quote.rs#L42) | fn | `quoted` | Builds the data denoted by one quoted form, recursively. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/quote.rs#L77) | fn | `all_quoted` | *undocumented* |

## Items

### `quote_operands`

**fn** · `pub(crate)` · [lines 23–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/quote.rs#L23-L35)

```rust
pub(crate) fn quote_operands(args: &[SForm], span: Span) -> Result<Ast, Diagnostic>
```

Builds the data denoted by the single operand of `(quote form)`.

#### Errors

Returns E0105 at `span` unless exactly one operand is given, as the JVM
rejects other arities, and E0100 for a quoted regex literal.

### `quoted`

**fn** · `pub(crate)` · [lines 42–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/quote.rs#L42-L75)

```rust
pub(crate) fn quoted(form: &SForm) -> Result<Ast, Diagnostic>
```

Builds the data denoted by one quoted form, recursively.

#### Errors

Returns E0100 for a regex literal anywhere inside `form`.

### `all_quoted`

**fn** · `pub(in ::quote)` · [lines 77–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/quote.rs#L77-L79)

```rust
fn all_quoted(items: &[SForm]) -> Result<Vec<Ast>, Diagnostic>
```

*undocumented.*
