# `src/compiler/clojure-analyzer/src/analysis.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [analysis.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs) · **Language:** Rust · **Lines:** 844 · **Functions:** 22 (11 documented)

## Overview

Scope, capture, and expression analysis: the `Frame`/`Analyzer` core
that resolves lexical locals and captures, assigns closure-conversion
frame slots, and validates call/`recur` arities. Kept as one cohesive
module rather than split further across private-field boundaries.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L19) | struct | `Frame` | Lexical frame for one function or lambda analysis. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L30) | method | `Frame::new` | *undocumented* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L43) | struct | `Analyzer` | *undocumented* |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L67) | fn | `arity_accepts` | Returns whether any declared arity accepts `n` arguments. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L74) | method | `Analyzer::top` | *undocumented* |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L78) | method | `Analyzer::push_local` | *undocumented* |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L91) | method | `Analyzer::resolve_from` | Resolves `name` in frame `i` as a local, capture, or missing value. |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L111) | method | `Analyzer::resolve` | *undocumented* |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L116) | method | `Analyzer::analyze_body` | *undocumented* |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L137) | method | `Analyzer::analyze` | *undocumented* |
| [181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L181) | method | `Analyzer::analyze_symbol_value` | Resolves a symbol in value position to a local, capture, or function ref. |
| [252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L252) | method | `Analyzer::analyze_list` | *undocumented* |
| [383](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L383) | method | `Analyzer::resolve_top` | Resolves a top-level reference to its mangled linker symbol (ADR-0013). |
| [426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L426) | method | `Analyzer::core_extremum_call` | Lowers a binary `max`/`min` call to `Prim::Max`/`Prim::Min` (#471) when the name means the `clojure.core` function: neither a local nor a global of another nam… |
| [451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L451) | method | `Analyzer::resolve_call` | Resolves a call operator: primitive, local/capture (indirect), top-level function, or a `def` global holding a callable. |
| [521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L521) | method | `Analyzer::analyze_seq` | *undocumented* |
| [525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L525) | method | `Analyzer::analyze_let` | *undocumented* |
| [564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L564) | method | `Analyzer::analyze_loop` | *undocumented* |
| [611](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L611) | method | `Analyzer::analyze_recur` | *undocumented* |
| [641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L641) | method | `Analyzer::analyze_methods` | Analyzes function arities in a dedicated lexical frame. |
| [694](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L694) | method | `Analyzer::make_lambda` | Creates a single fixed-arity lambda and its explicit capture expression. |
| [724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L724) | method | `Analyzer::analyze_try` | Lowers `try`, its `catch` clauses, and optional `finally` into thunks. |
| [754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L754) | method | `Analyzer::analyze_with_open` | Lowers `with-open` to nested bindings and `try/finally` cleanup. |
| [804](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L804) | method | `Analyzer::analyze_fn` | Analyzes named, anonymous, single-, or multi-arity function syntax. |

## Items

### `Frame`

**struct** · `pub(crate)` · [lines 19–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L19-L27)

```rust
pub(crate) struct Frame
```

Lexical frame for one function or lambda analysis.

| Member | Description |
| --- | --- |
| `locals` | — |
| `next_slot` | — |
| `max_slots` | — |
| `recur_arity` | — |
| `is_lambda` | — |
| `captures` | — |
| `capture_names` | — |

### `Frame::new`

**method** · `pub(crate)` · in `impl Frame` · [lines 30–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L30-L40)

```rust
pub(crate) fn new(is_lambda: bool) -> Self
```

*undocumented.*

### `Analyzer`

**struct** · `pub(crate)` · [lines 43–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L43-L64)

```rust
pub(crate) struct Analyzer<'a>
```

*undocumented.*

| Member | Description |
| --- | --- |
| `sigs` | — |
| `protos` | — |
| `protocols` | Protocol name -> first method id, for `satisfies?` (issue #290). |
| `records` | — |
| `record_fields` | Field names declared by any `defrecord`, for `(.field r)` reads (#391). |
| `globals` | Mangled top-level `def` name -> permanent-root index (ADR-0013 Gate 1). |
| `aliases` | Per-namespace alias -> target-namespace, for qualified references. |
| `refers` | Per-namespace names referred with `:refer`/`:use` (issue #244). |
| `cur_ns` | Namespace of the current top-level form; drives `def`/`defn` mangling. |
| `frames` | — |
| `functions` | — |
| `lam` | — |
| `jvm_interop` | Whether unregistered interop lowers to the JVM bridge (`--jvm-interop`). |

### `arity_accepts`

**fn** · `pub(crate)` · [lines 67–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L67-L71)

```rust
pub(crate) fn arity_accepts(arities: &[(usize, bool)], n: usize) -> bool
```

Returns whether any declared arity accepts `n` arguments.

### `Analyzer::top`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 74–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L74-L76)

```rust
pub(crate) fn top(&mut self) -> &mut Frame
```

*undocumented.*

### `Analyzer::push_local`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 78–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L78-L85)

```rust
pub(crate) fn push_local(&mut self, name: String) -> u32
```

*undocumented.*

### `Analyzer::resolve_from`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 91–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L91-L109)

```rust
pub(crate) fn resolve_from(&mut self, i: usize, name: &str) -> Option<Ast>
```

Resolves `name` in frame `i` as a local, capture, or missing value.

Crossing lambda boundaries records transitive captures in deterministic
first-use order.

### `Analyzer::resolve`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 111–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L111-L114)

```rust
pub(crate) fn resolve(&mut self, name: &str) -> Option<Ast>
```

*undocumented.*

### `Analyzer::analyze_body`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 116–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L116-L135)

```rust
pub(crate) fn analyze_body(
    &mut self,
    body: &[SForm],
    _span: Span,
    tail: bool,
) -> Result<Ast, Diagnostic>
```

*undocumented.*

### `Analyzer::analyze`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 137–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L137-L178)

```rust
pub(crate) fn analyze(&mut self, f: &SForm, tail: bool) -> Result<Ast, Diagnostic>
```

*undocumented.*

### `Analyzer::analyze_symbol_value`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 181–250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L181-L250)

```rust
pub(crate) fn analyze_symbol_value(
    &mut self,
    ns: &Option<String>,
    name: &str,
    span: Span,
) -> Result<Ast, Diagnostic>
```

Resolves a symbol in value position to a local, capture, or function ref.

### `Analyzer::analyze_list`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 252–375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L252-L375)

```rust
pub(crate) fn analyze_list(
    &mut self,
    items: &[SForm],
    span: Span,
    tail: bool,
) -> Result<Ast, Diagnostic>
```

*undocumented.*

### `Analyzer::resolve_top`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 383–417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L383-L417)

```rust
pub(crate) fn resolve_top(&self, ns: Option<&str>, name: &str) -> Option<String>
```

Resolves a top-level reference to its mangled linker symbol (ADR-0013).

Unqualified names try the current namespace's own `def`/`defn`, then a
project-global protocol/multimethod/record name, then the auto-referred
`clojure.core`. Qualified names resolve the alias (or literal namespace) to
its target and mangle there.

### `Analyzer::core_extremum_call`

**method** · `pub(in ::analysis)` · in `impl Analyzer` · [lines 426–446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L426-L446)

```rust
fn core_extremum_call(
    &mut self,
    ns: Option<&str>,
    name: &str,
    args: &[SForm],
) -> Result<Option<Ast>, Diagnostic>
```

Lowers a binary `max`/`min` call to `Prim::Max`/`Prim::Min` (#471)
when the name means the `clojure.core` function: neither a local nor a
global of another namespace. Returns `None` to keep the ordinary call.

#### Errors

Propagates argument analysis failures.

### `Analyzer::resolve_call`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 451–519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L451-L519)

```rust
pub(crate) fn resolve_call(
    &mut self,
    ns: Option<&str>,
    name: &str,
    args: &[SForm],
    span: Span,
) -> Result<Ast, Diagnostic>
```

Resolves a call operator: primitive, local/capture (indirect), top-level
function, or a `def` global holding a callable. `ns` is the operator's
namespace qualifier, if any.

### `Analyzer::analyze_seq`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 521–523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L521-L523)

```rust
pub(crate) fn analyze_seq(&mut self, forms: &[SForm]) -> Result<Vec<Ast>, Diagnostic>
```

*undocumented.*

### `Analyzer::analyze_let`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 525–562](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L525-L562)

```rust
pub(crate) fn analyze_let(
    &mut self,
    args: &[SForm],
    span: Span,
    tail: bool,
) -> Result<Ast, Diagnostic>
```

*undocumented.*

### `Analyzer::analyze_loop`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 564–609](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L564-L609)

```rust
pub(crate) fn analyze_loop(
    &mut self,
    args: &[SForm],
    span: Span,
    tail: bool,
) -> Result<Ast, Diagnostic>
```

*undocumented.*

### `Analyzer::analyze_recur`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 611–635](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L611-L635)

```rust
pub(crate) fn analyze_recur(
    &mut self,
    args: &[SForm],
    span: Span,
    tail: bool,
) -> Result<Ast, Diagnostic>
```

*undocumented.*

### `Analyzer::analyze_methods`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 641–689](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L641-L689)

```rust
pub(crate) fn analyze_methods(
    &mut self,
    decls: &[MethodDecl],
    is_lambda: bool,
    span: Span,
) -> Result<(Vec<FnMethod>, u32, Vec<Ast>), Diagnostic>
```

Analyzes function arities in a dedicated lexical frame.

Returns methods, maximum slot count, and captures. All arities of a
lambda share one capture layout.

### `Analyzer::make_lambda`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 694–717](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L694-L717)

```rust
pub(crate) fn make_lambda(
    &mut self,
    params: Vec<String>,
    body: Vec<SForm>,
    span: Span,
) -> Result<Ast, Diagnostic>
```

Creates a single fixed-arity lambda and its explicit capture expression.

This common path is used by source `fn` and synthesized `try` thunks.

### `Analyzer::analyze_try`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 724–749](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L724-L749)

```rust
pub(crate) fn analyze_try(&mut self, args: &[SForm], span: Span) -> Result<Ast, Diagnostic>
```

Lowers `try`, its `catch` clauses, and optional `finally` into thunks.

Body, handler, and cleanup become capture-aware lambdas passed to
`Prim::Try`. The clauses become one handler that selects by host class
and rethrows when none matches (see `catch_handler`).

### `Analyzer::analyze_with_open`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 754–798](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L754-L798)

```rust
pub(crate) fn analyze_with_open(
    &mut self,
    args: &[SForm],
    span: Span,
) -> Result<Ast, Diagnostic>
```

Lowers `with-open` to nested bindings and `try/finally` cleanup.

Resources close in reverse acquisition order, including exceptional exit.

### `Analyzer::analyze_fn`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 804–830](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L804-L830)

```rust
pub(crate) fn analyze_fn(&mut self, args: &[SForm], span: Span) -> Result<Ast, Diagnostic>
```

Analyzes named, anonymous, single-, or multi-arity function syntax.

The result is a generated lambda function plus `Ast::MakeFn` containing
capture expressions evaluated in the enclosing frame.
