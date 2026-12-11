# `src/compiler/clojure-analyzer/src/analysis.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [analysis.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs) · **Language:** Rust · **Lines:** 844 · **Functions:** 22 (11 documented)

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

**Used by** (6): `(top level)` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L29)), `new` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L31)), `Analyzer` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L59)), `top` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L74)), `analyze_methods` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L647](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L647)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L153))  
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

**method** · `pub(crate)` · in `impl Frame` · [lines 30–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L30-L40)

```rust
pub(crate) fn new(is_lambda: bool) -> Self
```

*undocumented.*

**Calls** (1): [`Frame`](clojure-analyzer-src-analysis_rs)  

### `Analyzer`

**struct** · `pub(crate)` · [lines 43–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L43-L64)

```rust
pub(crate) struct Analyzer<'a>
```

*undocumented.*

**Used by** (12): `(top level)` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L73)), `(top level)` in [binding.rs](clojure-analyzer-src-binding_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L12)), `(top level)` in [interop.rs](clojure-analyzer-src-interop_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L16)), `(top level)` in [prim_values.rs](clojure-analyzer-src-prim_values_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L13)), `(top level)` in [protocol_interop.rs](clojure-analyzer-src-protocol_interop_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interop.rs#L18)), `(top level)` in [queries.rs](clojure-analyzer-src-queries_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/queries.rs#L10)), `(top level)` in [record_fields.rs](clojure-analyzer-src-record_fields_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/record_fields.rs#L13)), `(top level)` in [refers.rs](clojure-analyzer-src-refers_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L19)), `(top level)` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L21)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L134)), `(top level)` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L17)), `(top level)` in [var_objects.rs](clojure-analyzer-src-var_objects_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/var_objects.rs#L24))  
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

**fn** · `pub(crate)` · [lines 67–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L67-L71)

```rust
pub(crate) fn arity_accepts(arities: &[(usize, bool)], n: usize) -> bool
```

Returns whether any declared arity accepts `n` arguments.

**Used by** (2): `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L496](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L496)), `analyze_protocol_interface_call` in [protocol_interop.rs](clojure-analyzer-src-protocol_interop_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interop.rs#L82))  

### `Analyzer::top`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 74–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L74-L76)

```rust
pub(crate) fn top(&mut self) -> &mut Frame
```

*undocumented.*

**Used by** (5): `push_local` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L79)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L542)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L581)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L617](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L617)), `analyze_methods` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L662))  
**Calls** (1): [`Frame`](clojure-analyzer-src-analysis_rs)  

### `Analyzer::push_local`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 78–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L78-L85)

```rust
pub(crate) fn push_local(&mut self, name: String) -> u32
```

*undocumented.*

**Used by** (3): `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L551)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L590](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L590)), `analyze_methods` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L665))  
**Calls** (1): [`top`](clojure-analyzer-src-analysis_rs)  

### `Analyzer::resolve_from`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 91–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L91-L109)

```rust
pub(crate) fn resolve_from(&mut self, i: usize, name: &str) -> Option<Ast>
```

Resolves `name` in frame `i` as a local, capture, or missing value.

Crossing lambda boundaries records transitive captures in deterministic
first-use order.

**Used by** (1): `resolve` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L113))  
**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`len`](clojure-span-src-lib_rs)  

### `Analyzer::resolve`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 111–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L111-L114)

```rust
pub(crate) fn resolve(&mut self, name: &str) -> Option<Ast>
```

*undocumented.*

**Calls** (3): [`resolve_from`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`len`](clojure-span-src-lib_rs)  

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

**Used by** (6): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L304)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L554](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L554)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L597](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L597)), `analyze_methods` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L672](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L672)), `analyze_with_open` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L796](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L796)), `analyze_binding` in [binding.rs](clojure-analyzer-src-binding_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L69))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Analyzer::analyze`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 137–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L137-L178)

```rust
pub(crate) fn analyze(&mut self, f: &SForm, tail: bool) -> Result<Ast, Diagnostic>
```

*undocumented.*

**Calls** (15): [`analyze_list`](clojure-analyzer-src-analysis_rs), [`analyze_symbol_value`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`unsupported_literal`](clojure-analyzer-src-primitives_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`literal_form`](clojure-analyzer-src-regex_dialect_rs), [`keyword_text`](clojure-analyzer-src-top_level_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L152))  
**Calls** (19): [`resolve_top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`dyn_var_id`](clojure-analyzer-src-ast_rs), [`is_core`](clojure-analyzer-src-core_names_rs), [`analyze_static_field`](clojure-analyzer-src-interop_rs), [`analyze_prim_value`](clojure-analyzer-src-prim_values_rs), [`prim_value_lambda`](clojure-analyzer-src-prim_values_rs), [`variadic_value_source`](clojure-analyzer-src-prim_values_rs), [`prim_of`](clojure-analyzer-src-primitives_rs), [`prim_value_arity`](clojure-analyzer-src-primitives_rs), [`unresolved_message`](clojure-analyzer-src-refers_rs), [`analyze_class_value`](clojure-analyzer-src-type_names_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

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

**Used by** (1): `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L172))  
**Calls** (33): [`analyze_body`](clojure-analyzer-src-analysis_rs), [`analyze_fn`](clojure-analyzer-src-analysis_rs), [`analyze_let`](clojure-analyzer-src-analysis_rs), [`analyze_loop`](clojure-analyzer-src-analysis_rs), [`analyze_recur`](clojure-analyzer-src-analysis_rs), [`analyze_seq`](clojure-analyzer-src-analysis_rs), [`analyze_try`](clojure-analyzer-src-analysis_rs), [`analyze_with_open`](clojure-analyzer-src-analysis_rs), [`make_lambda`](clojure-analyzer-src-analysis_rs), [`resolve_call`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`analyze_binding`](clojure-analyzer-src-binding_rs), [`analyze_set_global`](clojure-analyzer-src-binding_rs), [`is_core`](clojure-analyzer-src-core_names_rs), [`definition_error`](clojure-analyzer-src-destructure_rs), [`analyze_satisfies`](clojure-analyzer-src-queries_rs), [`quote_operands`](clojure-analyzer-src-quote_rs), [`analyze_reflection`](clojure-analyzer-src-reflection_rs) and 13 more  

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

**Used by** (4): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L201)), `core_extremum_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L437](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L437)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L486](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L486)), `global_index` in [binding.rs](clojure-analyzer-src-binding_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L147))  
**Calls** (2): [`referred`](clojure-analyzer-src-refers_rs), [`mangle`](clojure-analyzer-src-top_level_rs)  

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

**Used by** (1): `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L459))  
**Calls** (10): [`analyze_seq`](clojure-analyzer-src-analysis_rs), [`resolve_top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`binary_extremum`](clojure-analyzer-src-primitives_rs), [`mangle`](clojure-analyzer-src-top_level_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L285))  
**Calls** (21): [`analyze_seq`](clojure-analyzer-src-analysis_rs), [`arity_accepts`](clojure-analyzer-src-analysis_rs), [`core_extremum_call`](clojure-analyzer-src-analysis_rs), [`resolve_top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`is_core`](clojure-analyzer-src-core_names_rs), [`analyze_interop`](clojure-analyzer-src-interop_rs), [`comparison_call`](clojure-analyzer-src-prim_values_rs), [`conj_call_form`](clojure-analyzer-src-prim_values_rs), [`check_prim_arity`](clojure-analyzer-src-primitives_rs), [`prim_of`](clojure-analyzer-src-primitives_rs), [`unresolved_message`](clojure-analyzer-src-refers_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs) and 1 more  

### `Analyzer::analyze_seq`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 521–523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L521-L523)

```rust
pub(crate) fn analyze_seq(&mut self, forms: &[SForm]) -> Result<Vec<Ast>, Diagnostic>
```

*undocumented.*

**Used by** (6): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L276)), `core_extremum_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L441](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L441)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L471)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L634](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L634)), `comparison_call` in [prim_values.rs](clojure-analyzer-src-prim_values_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L126)), `analyze_protocol_interface_call` in [protocol_interop.rs](clojure-analyzer-src-protocol_interop_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interop.rs#L86))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L305))  
**Calls** (14): [`analyze_body`](clojure-analyzer-src-analysis_rs), [`push_local`](clojure-analyzer-src-analysis_rs), [`top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`binding_error`](clojure-analyzer-src-destructure_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L306))  
**Calls** (14): [`analyze_body`](clojure-analyzer-src-analysis_rs), [`push_local`](clojure-analyzer-src-analysis_rs), [`top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`binding_error`](clojure-analyzer-src-destructure_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L307))  
**Calls** (10): [`analyze_seq`](clojure-analyzer-src-analysis_rs), [`top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (3): `make_lambda` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L702](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L702)), `analyze_fn` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L814](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L814)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L171))  
**Calls** (10): [`Frame`](clojure-analyzer-src-analysis_rs), [`analyze_body`](clojure-analyzer-src-analysis_rs), [`push_local`](clojure-analyzer-src-analysis_rs), [`top`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`MethodOptimization`](clojure-analyzer-src-ast_rs), [`MethodDecl`](clojure-analyzer-src-top_level_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs)  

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

**Used by** (2): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L314)), `analyze_try` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L736](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L736))  
**Calls** (7): [`analyze_methods`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Dispatch`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Analyzer::analyze_try`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 724–749](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L724-L749)

```rust
pub(crate) fn analyze_try(&mut self, args: &[SForm], span: Span) -> Result<Ast, Diagnostic>
```

Lowers `try`, its `catch` clauses, and optional `finally` into thunks.

Body, handler, and cleanup become capture-aware lambdas passed to
`Prim::Try`. The clauses become one handler that selects by host class
and rethrows when none matches (see `catch_handler`).

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L311))  
**Calls** (12): [`make_lambda`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`catch_handler`](clojure-analyzer-src-catch_clauses_rs), [`split_try`](clojure-analyzer-src-catch_clauses_rs), [`JavaNamer`](clojure-analyzer-src-interop_rs), [`host_class`](clojure-analyzer-src-interop_rs), [`java_class_name`](clojure-analyzer-src-interop_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L321))  
**Calls** (8): [`analyze_body`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Analyzer::analyze_fn`

**method** · `pub(crate)` · in `impl Analyzer` · [lines 804–830](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L804-L830)

```rust
pub(crate) fn analyze_fn(&mut self, args: &[SForm], span: Span) -> Result<Ast, Diagnostic>
```

Analyzes named, anonymous, single-, or multi-arity function syntax.

The result is a generated lambda function plus `Ast::MakeFn` containing
capture expressions evaluated in the enclosing frame.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L308))  
**Calls** (12): [`analyze_methods`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Dispatch`](clojure-analyzer-src-ast_rs), [`fn_form_error`](clojure-analyzer-src-destructure_rs), [`parse_methods`](clojure-analyzer-src-top_level_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
