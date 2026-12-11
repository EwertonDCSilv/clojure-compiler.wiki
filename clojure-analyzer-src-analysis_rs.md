# `src/compiler/clojure-analyzer/src/analysis.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [analysis.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs) · **Language:** Rust · **Lines:** 872 · **Functions:** 22 (22 documented)

## Overview

Scope, capture, and expression analysis: the `Frame`/`Analyzer` core
that resolves lexical locals and captures, assigns closure-conversion
frame slots, and validates call/`recur` arities. Kept as one cohesive
module rather than split further across private-field boundaries.

## At a glance

- **Defines:** 1 fn, 21 method, 2 struct
- **Used by:** [binding.rs](clojure-analyzer-src-binding_rs) (3), [protocol_interop.rs](clojure-analyzer-src-protocol_interop_rs) (3), [top_level.rs](clojure-analyzer-src-top_level_rs) (3), [prim_values.rs](clojure-analyzer-src-prim_values_rs) (2), [interop.rs](clojure-analyzer-src-interop_rs) (1), [queries.rs](clojure-analyzer-src-queries_rs) (1), [record_fields.rs](clojure-analyzer-src-record_fields_rs) (1), [refers.rs](clojure-analyzer-src-refers_rs) (1), [reflection.rs](clojure-analyzer-src-reflection_rs) (1), [type_names.rs](clojure-analyzer-src-type_names_rs) (1), [var_objects.rs](clojure-analyzer-src-var_objects_rs) (1)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (34), [lib.rs](clojure-span-src-lib_rs) (31), [lib.rs](clojure-diagnostics-src-lib_rs) (30), [lib.rs](clojure-syntax-src-lib_rs) (25), [primitives.rs](clojure-analyzer-src-primitives_rs) (6), [top_level.rs](clojure-analyzer-src-top_level_rs) (6), [interop.rs](clojure-analyzer-src-interop_rs) (5), [prim_values.rs](clojure-analyzer-src-prim_values_rs) (5), [destructure.rs](clojure-analyzer-src-destructure_rs) (4), [refers.rs](clojure-analyzer-src-refers_rs) (4), [core_names.rs](clojure-analyzer-src-core_names_rs) (3), [binding.rs](clojure-analyzer-src-binding_rs) (2) and 10 more files

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L19) | struct | `Frame` | Lexical frame for one function or lambda analysis. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L32) | method | `Frame::new` | An empty frame; `is_lambda` marks a closure body, whose free locals become captures. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L51) | struct | `Analyzer` | Expression analyzer for one top-level form. |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L75) | fn | `arity_accepts` | Returns whether any declared arity accepts `n` arguments. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L83) | method | `Analyzer::top` | The innermost frame. |
| [88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L88) | method | `Analyzer::push_local` | Binds `name` to the next slot of the innermost frame and returns that slot. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L101) | method | `Analyzer::resolve_from` | Resolves `name` in frame `i` as a local, capture, or missing value. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L122) | method | `Analyzer::resolve` | Resolves `name` from the innermost frame, as `resolve_from` does. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L129) | method | `Analyzer::analyze_body` | Analyzes a body; only its last form keeps the `tail` position. |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L154) | method | `Analyzer::analyze` | Analyzes one form. |
| [198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L198) | method | `Analyzer::analyze_symbol_value` | Resolves a symbol in value position to a local, capture, or function ref. |
| [272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L272) | method | `Analyzer::analyze_list` | Analyzes a call form. |
| [403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L403) | method | `Analyzer::resolve_top` | Resolves a top-level reference to its mangled linker symbol (ADR-0013). |
| [446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L446) | method | `Analyzer::core_extremum_call` | Lowers a binary `max`/`min` call to `Prim::Max`/`Prim::Min` (#471) when the name means the `clojure.core` function: neither a local nor a global of another nam… |
| [471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L471) | method | `Analyzer::resolve_call` | Resolves a call operator: primitive, local/capture (indirect), top-level function, or a `def` global holding a callable. |
| [542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L542) | method | `Analyzer::analyze_seq` | Analyzes `forms` in order, none in tail position. |
| [549](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L549) | method | `Analyzer::analyze_let` | `let`/`let*` with simple-symbol bindings, since patterns were expanded earlier. |
| [590](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L590) | method | `Analyzer::analyze_loop` | `loop`/`loop*` as `analyze_let`. |
| [639](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L639) | method | `Analyzer::analyze_recur` | `recur`: E0107 outside a loop or fn, E0108 outside tail position and E0109 for an arity mismatch. |
| [669](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L669) | method | `Analyzer::analyze_methods` | Analyzes function arities in a dedicated lexical frame. |
| [722](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L722) | method | `Analyzer::make_lambda` | Creates a single fixed-arity lambda and its explicit capture expression. |
| [752](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L752) | method | `Analyzer::analyze_try` | Lowers `try`, its `catch` clauses, and optional `finally` into thunks. |
| [782](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L782) | method | `Analyzer::analyze_with_open` | Lowers `with-open` to nested bindings and `try/finally` cleanup. |
| [832](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L832) | method | `Analyzer::analyze_fn` | Analyzes named, anonymous, single-, or multi-arity function syntax. |

## Items

### `Frame`

**struct** · `pub(crate)` · [lines 19–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L19-L27)

```rust
pub(crate) struct Frame
```

Lexical frame for one function or lambda analysis.

**Used by** (6): `(top level)` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L29)), `new` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L33)), `Analyzer` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L67)), `top` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L83)), `analyze_methods` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L675](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L675)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L157))  
**Calls** (1): [`Ast`](clojure-analyzer-src-ast_rs)  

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

**method** · `pub(crate)` · in `impl Frame` · [lines 32–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L32-L42)

```rust
pub(crate) fn new(is_lambda: bool) -> Self
```

An empty frame; `is_lambda` marks a closure body, whose free locals become
captures.

**Calls** (1): [`Frame`](clojure-analyzer-src-analysis_rs)  

### `Analyzer`

**struct** · `pub(crate)` · [lines 51–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L51-L72)

```rust
pub(crate) struct Analyzer<'a>
```

Expression analyzer for one top-level form.

It borrows the program tables of the first pass (`sigs`: the `(fixed,
variadic)` arities of each mangled function name; `protos`: each protocol
method's id and arity; `records`: the record names), keeps a stack of lexical
`frames`, and collects the lifted lambdas in `functions`, numbered by `lam`.

**Used by** (12): `(top level)` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L81)), `(top level)` in [binding.rs](clojure-analyzer-src-binding_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/binding.rs#L12)), `(top level)` in [interop.rs](clojure-analyzer-src-interop_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L16)), `(top level)` in [prim_values.rs](clojure-analyzer-src-prim_values_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/prim_values.rs#L13)), `(top level)` in [protocol_interop.rs](clojure-analyzer-src-protocol_interop_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/protocol_interop.rs#L18)), `(top level)` in [queries.rs](clojure-analyzer-src-queries_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/queries.rs#L10)), `(top level)` in [record_fields.rs](clojure-analyzer-src-record_fields_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/record_fields.rs#L13)), `(top level)` in [refers.rs](clojure-analyzer-src-refers_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/refers.rs#L19)), `(top level)` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L21)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L138)), `(top level)` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/type_names.rs#L17)), `(top level)` in [var_objects.rs](clojure-analyzer-src-var_objects_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L24))  
**Calls** (2): [`Frame`](clojure-analyzer-src-analysis_rs), [`NamespaceRefers`](clojure-analyzer-src-refers_rs)  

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

**fn** · `pub(crate)` · [lines 75–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L75-L79)

```rust
pub(crate) fn arity_accepts(arities: &[(usize, bool)], n: usize) -> bool
```

Returns whether any declared arity accepts `n` arguments.

**Used by** (2): `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L516)), `analyze_protocol_interface_call` in [protocol_interop.rs](clojure-analyzer-src-protocol_interop_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/protocol_interop.rs#L82))  

### `Analyzer::top`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 83–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L83-L85)

```rust
pub(crate) fn top(&mut self) -> &mut Frame
```

The innermost frame.

**Used by** (5): `push_local` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L89)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L566](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L566)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L607)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L645](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L645)), `analyze_methods` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L690](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L690))  
**Calls** (1): [`Frame`](clojure-analyzer-src-analysis_rs)  

### `Analyzer::push_local`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 88–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L88-L95)

```rust
pub(crate) fn push_local(&mut self, name: String) -> u32
```

Binds `name` to the next slot of the innermost frame and returns that slot.

**Used by** (3): `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L575](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L575)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L616)), `analyze_methods` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L693](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L693))  
**Calls** (1): [`top`](clojure-analyzer-src-analysis_rs)  

### `Analyzer::resolve_from`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 101–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L101-L119)

```rust
pub(crate) fn resolve_from(&mut self, i: usize, name: &str) -> Option<Ast>
```

Resolves `name` in frame `i` as a local, capture, or missing value.

Crossing lambda boundaries records transitive captures in deterministic
first-use order.

**Used by** (1): `resolve` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L124))  
**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`len`](clojure-span-src-lib_rs)  

### `Analyzer::resolve`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 122–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L122-L125)

```rust
pub(crate) fn resolve(&mut self, name: &str) -> Option<Ast>
```

Resolves `name` from the innermost frame, as `resolve_from` does.

**Calls** (3): [`resolve_from`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`len`](clojure-span-src-lib_rs)  

### `Analyzer::analyze_body`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 129–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L129-L148)

```rust
pub(crate) fn analyze_body(
    &mut self,
    body: &[SForm],
    _span: Span,
    tail: bool,
) -> Result<Ast, Diagnostic>
```

Analyzes a body; only its last form keeps the `tail` position. An empty body
is nil and a single form is returned without a `Do` node.

**Used by** (6): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L324)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L578](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L578)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L623](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L623)), `analyze_methods` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L700](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L700)), `analyze_with_open` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L824](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L824)), `analyze_binding` in [binding.rs](clojure-analyzer-src-binding_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/binding.rs#L69))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Analyzer::analyze`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 154–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L154-L195)

```rust
pub(crate) fn analyze(&mut self, f: &SForm, tail: bool) -> Result<Ast, Diagnostic>
```

Analyzes one form. Literals become constant nodes (a character becomes a
`char` call), symbols resolve to locals, captures or globals, collection
literals analyze their items, lists go through `analyze_list`, and a regex is
checked against the ADR-0022 dialect. `recur` is allowed only where `tail`.

**Calls** (15): [`analyze_list`](clojure-analyzer-src-analysis_rs), [`analyze_symbol_value`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`unsupported_literal`](clojure-analyzer-src-primitives_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`literal_form`](clojure-analyzer-src-regex_dialect_rs), [`keyword_text`](clojure-analyzer-src-top_level_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Analyzer::analyze_symbol_value`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 198–267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L198-L267)

```rust
pub(crate) fn analyze_symbol_value(
    &mut self,
    ns: &Option<String>,
    name: &str,
    span: Span,
) -> Result<Ast, Diagnostic>
```

Resolves a symbol in value position to a local, capture, or function ref.

**Used by** (1): `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L169))  
**Calls** (19): [`resolve_top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`dyn_var_id`](clojure-analyzer-src-ast_rs), [`is_core`](clojure-analyzer-src-core_names_rs), [`analyze_static_field`](clojure-analyzer-src-interop_rs), [`analyze_prim_value`](clojure-analyzer-src-prim_values_rs), [`prim_value_lambda`](clojure-analyzer-src-prim_values_rs), [`variadic_value_source`](clojure-analyzer-src-prim_values_rs), [`prim_of`](clojure-analyzer-src-primitives_rs), [`prim_value_arity`](clojure-analyzer-src-primitives_rs), [`unresolved_message`](clojure-analyzer-src-refers_rs), [`analyze_class_value`](clojure-analyzer-src-type_names_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `Analyzer::analyze_list`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 272–395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L272-L395)

```rust
pub(crate) fn analyze_list(
    &mut self,
    items: &[SForm],
    span: Span,
    tail: bool,
) -> Result<Ast, Diagnostic>
```

Analyzes a call form. A keyword head becomes `get`; special forms and the
supported macros dispatch to their analyzers; any other head resolves to a
primitive, a direct top-level call or an indirect call.

**Used by** (1): `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L189))  
**Calls** (33): [`analyze_body`](clojure-analyzer-src-analysis_rs), [`analyze_fn`](clojure-analyzer-src-analysis_rs), [`analyze_let`](clojure-analyzer-src-analysis_rs), [`analyze_loop`](clojure-analyzer-src-analysis_rs), [`analyze_recur`](clojure-analyzer-src-analysis_rs), [`analyze_seq`](clojure-analyzer-src-analysis_rs), [`analyze_try`](clojure-analyzer-src-analysis_rs), [`analyze_with_open`](clojure-analyzer-src-analysis_rs), [`make_lambda`](clojure-analyzer-src-analysis_rs), [`resolve_call`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`analyze_binding`](clojure-analyzer-src-binding_rs), [`analyze_set_global`](clojure-analyzer-src-binding_rs), [`is_core`](clojure-analyzer-src-core_names_rs), [`definition_error`](clojure-analyzer-src-destructure_rs), [`analyze_satisfies`](clojure-analyzer-src-queries_rs), [`quote_operands`](clojure-analyzer-src-quote_rs), [`analyze_reflection`](clojure-analyzer-src-reflection_rs) and 13 more  

### `Analyzer::resolve_top`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 403–437](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L403-L437)

```rust
pub(crate) fn resolve_top(&self, ns: Option<&str>, name: &str) -> Option<String>
```

Resolves a top-level reference to its mangled linker symbol (ADR-0013).

Unqualified names try the current namespace's own `def`/`defn`, then a
project-global protocol/multimethod/record name, then the auto-referred
`clojure.core`. Qualified names resolve the alias (or literal namespace) to
its target and mangle there.

**Used by** (4): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L218)), `core_extremum_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L457)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L506)), `global_index` in [binding.rs](clojure-analyzer-src-binding_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/binding.rs#L147))  
**Calls** (2): [`referred`](clojure-analyzer-src-refers_rs), [`mangle`](clojure-analyzer-src-top_level_rs)  

### `Analyzer::core_extremum_call`

**method** · `pub(in ::analysis)` · in `impl Analyzer` · [lines 446–466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L446-L466)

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

**Used by** (1): `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L479](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L479))  
**Calls** (10): [`analyze_seq`](clojure-analyzer-src-analysis_rs), [`resolve_top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`binary_extremum`](clojure-analyzer-src-primitives_rs), [`mangle`](clojure-analyzer-src-top_level_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Analyzer::resolve_call`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 471–539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L471-L539)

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

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L305))  
**Calls** (21): [`analyze_seq`](clojure-analyzer-src-analysis_rs), [`arity_accepts`](clojure-analyzer-src-analysis_rs), [`core_extremum_call`](clojure-analyzer-src-analysis_rs), [`resolve_top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`is_core`](clojure-analyzer-src-core_names_rs), [`analyze_interop`](clojure-analyzer-src-interop_rs), [`comparison_call`](clojure-analyzer-src-prim_values_rs), [`conj_call_form`](clojure-analyzer-src-prim_values_rs), [`check_prim_arity`](clojure-analyzer-src-primitives_rs), [`prim_of`](clojure-analyzer-src-primitives_rs), [`unresolved_message`](clojure-analyzer-src-refers_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs) and 1 more  

### `Analyzer::analyze_seq`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 542–544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L542-L544)

```rust
pub(crate) fn analyze_seq(&mut self, forms: &[SForm]) -> Result<Vec<Ast>, Diagnostic>
```

Analyzes `forms` in order, none in tail position.

**Used by** (6): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L296)), `core_extremum_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L461)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L491)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L662)), `comparison_call` in [prim_values.rs](clojure-analyzer-src-prim_values_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/prim_values.rs#L126)), `analyze_protocol_interface_call` in [protocol_interop.rs](clojure-analyzer-src-protocol_interop_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/protocol_interop.rs#L86))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Analyzer::analyze_let`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 549–586](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L549-L586)

```rust
pub(crate) fn analyze_let(
    &mut self,
    args: &[SForm],
    span: Span,
    tail: bool,
) -> Result<Ast, Diagnostic>
```

`let`/`let*` with simple-symbol bindings, since patterns were expanded
earlier. Each init is analyzed before its name gets a fresh slot; the slots
are released after the body.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L325](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L325))  
**Calls** (14): [`analyze_body`](clojure-analyzer-src-analysis_rs), [`push_local`](clojure-analyzer-src-analysis_rs), [`top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`binding_error`](clojure-analyzer-src-destructure_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Analyzer::analyze_loop`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 590–635](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L590-L635)

```rust
pub(crate) fn analyze_loop(
    &mut self,
    args: &[SForm],
    span: Span,
    tail: bool,
) -> Result<Ast, Diagnostic>
```

`loop`/`loop*` as `analyze_let`. The body is a tail context for a `recur` of
the loop's arity, whatever the position of the loop itself.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L326))  
**Calls** (14): [`analyze_body`](clojure-analyzer-src-analysis_rs), [`push_local`](clojure-analyzer-src-analysis_rs), [`top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`binding_error`](clojure-analyzer-src-destructure_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Analyzer::analyze_recur`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 639–663](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L639-L663)

```rust
pub(crate) fn analyze_recur(
    &mut self,
    args: &[SForm],
    span: Span,
    tail: bool,
) -> Result<Ast, Diagnostic>
```

`recur`: E0107 outside a loop or fn, E0108 outside tail position and E0109
for an arity mismatch.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L327))  
**Calls** (10): [`analyze_seq`](clojure-analyzer-src-analysis_rs), [`top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Analyzer::analyze_methods`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 669–717](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L669-L717)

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

**Used by** (3): `make_lambda` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L730](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L730)), `analyze_fn` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L842](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L842)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L175))  
**Calls** (10): [`Frame`](clojure-analyzer-src-analysis_rs), [`analyze_body`](clojure-analyzer-src-analysis_rs), [`push_local`](clojure-analyzer-src-analysis_rs), [`top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`MethodOptimization`](clojure-analyzer-src-ast_rs), [`MethodDecl`](clojure-analyzer-src-top_level_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs)  

### `Analyzer::make_lambda`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 722–745](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L722-L745)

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

**Used by** (2): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L334)), `analyze_try` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L764](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L764))  
**Calls** (7): [`analyze_methods`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Dispatch`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Analyzer::analyze_try`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 752–777](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L752-L777)

```rust
pub(crate) fn analyze_try(&mut self, args: &[SForm], span: Span) -> Result<Ast, Diagnostic>
```

Lowers `try`, its `catch` clauses, and optional `finally` into thunks.

Body, handler, and cleanup become capture-aware lambdas passed to
`Prim::Try`. The clauses become one handler that selects by host class
and rethrows when none matches (see `catch_handler`).

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L331))  
**Calls** (12): [`make_lambda`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`catch_handler`](clojure-analyzer-src-catch_clauses_rs), [`split_try`](clojure-analyzer-src-catch_clauses_rs), [`JavaNamer`](clojure-analyzer-src-interop_rs), [`host_class`](clojure-analyzer-src-interop_rs), [`java_class_name`](clojure-analyzer-src-interop_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Analyzer::analyze_with_open`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 782–826](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L782-L826)

```rust
pub(crate) fn analyze_with_open(
    &mut self,
    args: &[SForm],
    span: Span,
) -> Result<Ast, Diagnostic>
```

Lowers `with-open` to nested bindings and `try/finally` cleanup.

Resources close in reverse acquisition order, including exceptional exit.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L341))  
**Calls** (8): [`analyze_body`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Analyzer::analyze_fn`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 832–858](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L832-L858)

```rust
pub(crate) fn analyze_fn(&mut self, args: &[SForm], span: Span) -> Result<Ast, Diagnostic>
```

Analyzes named, anonymous, single-, or multi-arity function syntax.

The result is a generated lambda function plus `Ast::MakeFn` containing
capture expressions evaluated in the enclosing frame.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L328))  
**Calls** (12): [`analyze_methods`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Dispatch`](clojure-analyzer-src-ast_rs), [`fn_form_error`](clojure-analyzer-src-destructure_rs), [`parse_methods`](clojure-analyzer-src-top_level_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
