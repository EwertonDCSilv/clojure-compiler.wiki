# `src/compiler/clojure-analyzer/src/quote.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [quote.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/quote.rs) · **Language:** Rust · **Lines:** 85 · **Functions:** 3 (3 documented)

## Overview

Lowering of `quote` to constant-data construction (issue #214).

`(quote form)` evaluates to `form` as data. `quoted` maps each literal to
the AST node that builds it: scalars and keywords as literals, symbols as
`Ast::Symbol`, lists through the `list` primitive (an empty list is the
empty list), and vectors, maps and sets through their literal nodes. Nothing
inside is evaluated or macro-expanded. Metadata on quoted forms is dropped,
and regex literals are rejected until a native regex value exists.

## At a glance

- **Defines:** 3 fn
- **Used by:** [analysis.rs](clojure-analyzer-src-analysis_rs) (1)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (5), [lib.rs](clojure-diagnostics-src-lib_rs) (5), [lib.rs](clojure-syntax-src-lib_rs) (5), [lib.rs](clojure-span-src-lib_rs) (4), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (2), [top_level.rs](clojure-analyzer-src-top_level_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-quote-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/quote.rs#L23) | fn | `quote_operands` | Builds the data denoted by the single operand of `(quote form)`. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/quote.rs#L42) | fn | `quoted` | Builds the data denoted by one quoted form, recursively. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/quote.rs#L78) | fn | `all_quoted` | Quotes each of `items` as data. |

## Items

### `quote_operands`

**fn** · `pub(crate)` · [lines 23–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/quote.rs#L23-L35)

```rust
pub(crate) fn quote_operands(args: &[SForm], span: Span) -> Result<Ast, Diagnostic>
```

Builds the data denoted by the single operand of `(quote form)`.

#### Errors

Returns E0105 at `span` unless exactly one operand is given, as the JVM
rejects other arities, and E0100 for a quoted regex literal.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L381))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `quote_operands_follow_jvm_arity_and_reject_regex` in [mod.rs](clojure-analyzer-tests-unit-quote-mod_rs) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L47))  

### `quoted`

**fn** · `pub(crate)` · [lines 42–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/quote.rs#L42-L75)

```rust
pub(crate) fn quoted(form: &SForm) -> Result<Ast, Diagnostic>
```

Builds the data denoted by one quoted form, recursively.

#### Errors

Returns E0100 for a regex literal anywhere inside `form`.

**Calls** (11): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`all_quoted`](clojure-analyzer-src-quote_rs), [`keyword_text`](clojure-analyzer-src-top_level_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `all_quoted`

**fn** · `pub(in ::quote)` · [lines 78–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/quote.rs#L78-L80)

```rust
fn all_quoted(items: &[SForm]) -> Result<Vec<Ast>, Diagnostic>
```

Quotes each of `items` as data.

**Used by** (1): `quoted` in [quote.rs](clojure-analyzer-src-quote_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/quote.rs#L57))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
