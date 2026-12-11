# `src/compiler/clojure-analyzer/src/prim_values.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [prim_values.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs) · **Language:** Rust · **Lines:** 167 · **Functions:** 7 (7 documented)

## Overview

Variadic primitives used as first-class values (issue #233).

A primitive in call position lowers to an inline operation with the call's own
arity. As a value (`(apply + 1 [2 3])`, `(map str xs ys)`), a variadic primitive
stands for a fixed multi-arity function whose source is listed here: the
two-argument method calls the primitive directly, as the previous fixed-arity
wrapper did, and the other arities fold with `clojure.core/reduce` or loop over
the arguments, as on the JVM. Comparisons loop instead of applying themselves,
so no source refers to its own primitive as a value. The `print` family keeps
its E0100 diagnostic: its spacing and nil printing differ from `str`. A
fixed-arity primitive used as a value becomes a lambda calling it directly.

## At a glance

- **Defines:** 4 fn, 3 method
- **Used by:** [analysis.rs](clojure-analyzer-src-analysis_rs) (5)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (10), [lib.rs](clojure-span-src-lib_rs) (9), [lib.rs](clojure-syntax-src-lib_rs) (6), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (2), [lib.rs](clojure-diagnostics-src-lib_rs) (2), [analysis.rs](clojure-analyzer-src-analysis_rs) (1), [lib.rs](clojure-reader-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) (5)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L21) | fn | `variadic_value_source` | The Clojure source of the function that stands for `prim` as a value, or `None` when the primitive keeps its fixed-arity wrapper or has no value form. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L47) | fn | `calls_variadic_comparison` | Whether a direct call of `prim` with `argc` arguments calls the variadic value function (#644): only the chained comparisons `=`, `<`, `<=`, `>` and `>=`, with… |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L56) | fn | `conj_call_form` | The form that `(conj args...)` stands for when `args` are not exactly a collection and one item (#381), as on the JVM: `[]` without arguments, the collection i… |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L68) | fn | `respan` | Returns `form` with every node's span replaced by `span`, so diagnostics of generated code point at the primitive's use site. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L91) | method | `crate::analysis::Analyzer::analyze_prim_value` | Analyzes the value form of a variadic primitive used at `span`. |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L113) | method | `crate::analysis::Analyzer::comparison_call` | Lowers a direct comparison call (`=`, `<`, `<=`, `>`, `>=`) with one or three or more arguments to a call of the comparison's variadic value function (#644), s… |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L135) | method | `crate::analysis::Analyzer::prim_value_lambda` | Returns a closure over a new lambda of `arity` parameters that calls the fixed-arity `prim` with them, registering the lambda as `__prim_<n>`. |

## Items

### `variadic_value_source`

**fn** · `pub(crate)` · [lines 21–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L21-L41)

```rust
pub(crate) fn variadic_value_source(prim: Prim) -> Option<&'static str>
```

The Clojure source of the function that stands for `prim` as a value, or
`None` when the primitive keeps its fixed-arity wrapper or has no value form.

**Used by** (2): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L225)), `comparison_call` in [prim_values.rs](clojure-analyzer-src-prim_values_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L122))  
**Calls** (1): [`Prim`](clojure-analyzer-src-ast_rs)  
**Exercised by tests** (2): `every_variadic_source_reads_as_one_fn_form` in [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L24)), `conj_outside_arity_two_rewrites_to_binary_calls` in [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L59))  

### `calls_variadic_comparison`

**fn** · `pub(in ::prim_values)` · [lines 47–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L47-L50)

```rust
fn calls_variadic_comparison(prim: Prim, argc: usize) -> bool
```

Whether a direct call of `prim` with `argc` arguments calls the variadic
value function (#644): only the chained comparisons `=`, `<`, `<=`, `>`
and `>=`, with one or three or more arguments. Two arguments stay the
inline primitive, and none keeps the arity diagnostic, as on the JVM.

**Used by** (1): `comparison_call` in [prim_values.rs](clojure-analyzer-src-prim_values_rs) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L119))  
**Calls** (1): [`Prim`](clojure-analyzer-src-ast_rs)  
**Exercised by tests** (1): `only_chained_comparisons_outside_arity_two_call_the_variadic_function` in [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L66))  

### `conj_call_form`

**fn** · `pub(crate)` · [lines 56–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L56-L64)

```rust
pub(crate) fn conj_call_form(args: &[SForm], span: Span) -> SForm
```

The form that `(conj args...)` stands for when `args` are not exactly a
collection and one item (#381), as on the JVM: `[]` without arguments, the
collection itself with one, and nested two-argument `conj` calls, left to
right, with several items.

**Used by** (1): `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L464))  
**Calls** (5): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `conj_outside_arity_two_rewrites_to_binary_calls` in [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L51))  

### `respan`

**fn** · `pub(in ::prim_values)` · [lines 68–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L68-L82)

```rust
fn respan(form: SForm, span: Span) -> SForm
```

Returns `form` with every node's span replaced by `span`, so diagnostics of
generated code point at the primitive's use site.

**Used by** (1): `analyze_prim_value` in [prim_values.rs](clojure-analyzer-src-prim_values_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L100))  
**Calls** (6): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `respan_moves_every_node_to_the_use_site` in [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L39))  

### `crate::analysis::Analyzer::analyze_prim_value`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 91–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L91-L101)

```rust
pub(crate) fn analyze_prim_value(
    &mut self,
    source: &str,
    span: Span,
) -> Result<Ast, Diagnostic>
```

Analyzes the value form of a variadic primitive used at `span`.

#### Errors

Propagates analysis errors of the generated function, which the fixed
sources above do not produce.

**Used by** (2): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L226)), `comparison_call` in [prim_values.rs](clojure-analyzer-src-prim_values_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L125))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`respan`](clojure-analyzer-src-prim_values_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `crate::analysis::Analyzer::comparison_call`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 113–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L113-L131)

```rust
pub(crate) fn comparison_call(
    &mut self,
    prim: Prim,
    args: &[SForm],
    span: Span,
) -> Result<Option<Ast>, Diagnostic>
```

Lowers a direct comparison call (`=`, `<`, `<=`, `>`, `>=`) with one or
three or more arguments to a call of the comparison's variadic value
function (#644), so each argument is evaluated once, left to right, and
the adjacent pairs are compared as on the JVM. Returns `None` for any
other primitive, for two arguments (the inline primitive) and for none
(the arity diagnostic).

#### Errors

Propagates argument analysis failures.

**Used by** (1): `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L467))  
**Calls** (10): [`analyze_seq`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`analyze_prim_value`](clojure-analyzer-src-prim_values_rs), [`calls_variadic_comparison`](clojure-analyzer-src-prim_values_rs), [`variadic_value_source`](clojure-analyzer-src-prim_values_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::analysis::Analyzer::prim_value_lambda`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 135–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L135-L161)

```rust
pub(crate) fn prim_value_lambda(&mut self, prim: Prim, arity: usize) -> Ast
```

Returns a closure over a new lambda of `arity` parameters that calls the
fixed-arity `prim` with them, registering the lambda as `__prim_<n>`.

**Used by** (1): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L230))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Dispatch`](clojure-analyzer-src-ast_rs), [`MethodOptimization`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`map`](clojure-span-src-lib_rs)
