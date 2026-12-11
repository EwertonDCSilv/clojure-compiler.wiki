# `src/compiler/clojure-analyzer/src/destructure/pattern.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src/destructure](clojure-analyzer-src-destructure) · **Source:** [pattern.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs) · **Language:** Rust · **Lines:** 310 · **Functions:** 21 (11 documented)

## Overview

Binding-pattern grammar and the emitter of simple `let*` pairs.

This is the single definition of the binding-pattern grammar used by both
expansion and analyzer diagnostics: `validate` runs the same `Emitter`
with a discarding name source. Vector patterns are parsed here; map patterns
are planned by `associative` and emitted here. It also holds the small form
builders shared with the parent module's `let`/`loop`/`fn` rewrites.

## At a glance

- **Defines:** 2 enum, 15 fn, 6 method, 1 struct, 1 type
- **Used by:** [destructure.rs](clojure-analyzer-src-destructure_rs) (21), [associative.rs](clojure-analyzer-src-destructure-associative_rs) (9), [comprehension.rs](clojure-analyzer-src-comprehension_rs) (3), [conditional.rs](clojure-analyzer-src-conditional_rs) (3), [loops.rs](clojure-analyzer-src-loops_rs) (3), [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) (2), [letfn.rs](clojure-analyzer-src-letfn_rs) (2), [named_fn.rs](clojure-analyzer-src-named_fn_rs) (2), [reify.rs](clojure-analyzer-src-reify_rs) (2)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (42), [lib.rs](clojure-span-src-lib_rs) (17), [lib.rs](clojure-diagnostics-src-lib_rs) (10)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L16) | type | `Gensym` | Supplies a fresh local name for a prefix; the expander keeps it deterministic. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L19) | enum | `Element` | One element of a vector pattern, in source order. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L30) | enum | `Phase` | Grammar position inside a vector pattern. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L41) | fn | `validate` | Checks one binding pattern against the grammar without emitting code. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L47) | struct | `Emitter` | Accumulates the flat `name value` pairs of one generated `let*`. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L53) | method | `Emitter::new` | *undocumented* |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L61) | method | `Emitter::bind` | Binds `pattern` to `value`, recursing through nested vector patterns. |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L81) | method | `Emitter::bind_vector` | Binds a vector pattern's value once, then each of its elements. |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L107) | method | `Emitter::bind_map` | Binds a map pattern's value once, coerced as on the JVM, then `:as` and each planned read. |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L134) | method | `Emitter::remaining` | Builds the remaining sequence after `skipped` items, or `nil` if empty. |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L159) | method | `Emitter::into_let` | Wraps the accumulated pairs and `body` in `(let* `pairs` body...)`. |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L169) | fn | `parse_vector` | Splits a vector pattern into elements per `[binding* (& binding)? |
| [196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L196) | fn | `rest_operand` | Requires exactly one binding form after `&`. |
| [214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L214) | fn | `as_operand` | Requires a simple symbol after `:as`. |
| [228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L228) | fn | `is_vector` | *undocumented* |
| [232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L232) | fn | `is_symbol` | *undocumented* |
| [237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L237) | fn | `is_local_name` | A simple, unqualified symbol other than `&`, usable as a local name. |
| [241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L241) | fn | `is_amp` | *undocumented* |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L245) | fn | `is_keyword` | *undocumented* |
| [255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L255) | fn | `map_coercion` | The JVM coercion of a value bound to a map pattern (issue #275): `(if (seq? |
| [284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L284) | fn | `malformed` | *undocumented* |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L288) | fn | `symbol` | *undocumented* |
| [292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L292) | fn | `list` | *undocumented* |
| [296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L296) | fn | `with_body` | *undocumented* |
| [301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L301) | fn | `nth` | *undocumented* |

## Items

### `Gensym`

**type** · `pub(crate)` · [lines 16–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L16)

```rust
pub(crate) type Gensym<'a> = dyn FnMut(&str) -> String + 'a;
```

Supplies a fresh local name for a prefix; the expander keeps it deterministic.

**Used by** (23): `(top level)` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L16)), `expand` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L46)), `Builder` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L104)), `(top level)` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L29)), `expand` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L38)), `Builder` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L71)), `(top level)` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L39)), `expand_let` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L52)), `expand_loop` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L77)), `expand_fn` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L123)), `rewrite_methods` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L173)), `rewrite_method` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L207)) and 11 more  

### `Element`

**enum** · `pub(in ::destructure::pattern)` · [lines 19–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L19-L26)

```rust
enum Element<'f>
```

One element of a vector pattern, in source order.

**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

| Member | Description |
| --- | --- |
| `Positional` | A positional binding read with `nth`. |
| `Rest` | The binding after `&`, receiving the remaining sequence or `nil`. |
| `As` | The simple symbol after `:as`, receiving the whole value. |

### `Phase`

**enum** · `pub(in ::destructure::pattern)` · [lines 30–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L30-L34)

```rust
enum Phase
```

Grammar position inside a vector pattern.

**Used by** (1): `parse_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L171))  

| Member | Description |
| --- | --- |
| `Positional` | — |
| `AfterRest` | — |
| `AfterAs` | — |

### `validate`

**fn** · `pub(crate)` · [lines 41–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L41-L44)

```rust
pub(crate) fn validate(pattern: &SForm) -> Result<(), Diagnostic>
```

Checks one binding pattern against the grammar without emitting code.

#### Errors

Returns E0110 for a malformed pattern and E0100 for an associative one.

**Used by** (3): `expand_loop` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L89)), `binding_error` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L140)), `rewrite_method` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L222))  
**Calls** (5): [`Emitter`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (4): `validate_accepts_the_vector_grammar_with_nesting_and_metadata` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L64)), `validate_reports_the_offending_element` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L95)), `validate_reports_a_repeated_map_directive` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L109)), `keyword_arguments_after_rest_are_accepted_and_coerced` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L296))  

### `Emitter`

**struct** · `pub(in ::destructure)` · [lines 47–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L47-L50)

```rust
pub(super) struct Emitter<'g, 'a>
```

Accumulates the flat `name value` pairs of one generated `let*`.

**Used by** (4): `(top level)` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L36)), `expand_let` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L57)), `validate` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L43)), `(top level)` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L52))  
**Calls** (2): [`Gensym`](clojure-analyzer-src-destructure-pattern_rs), [`SForm`](clojure-syntax-src-lib_rs)  

| Member | Description |
| --- | --- |
| `gensym` | — |
| `pairs` | — |

### `Emitter::new`

**method** · `pub(in ::destructure)` · in `impl Emitter` · [lines 53–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L53-L58)

```rust
pub(super) fn new(gensym: &'g mut Gensym<'a>) -> Self
```

*undocumented.*

**Calls** (1): [`Gensym`](clojure-analyzer-src-destructure-pattern_rs)  

### `Emitter::bind`

**method** · `pub(in ::destructure)` · in `impl Emitter` · [lines 61–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L61-L78)

```rust
pub(super) fn bind(&mut self, pattern: &SForm, value: SForm) -> Result<(), Diagnostic>
```

Binds `pattern` to `value`, recursing through nested vector patterns.

**Calls** (6): [`is_local_name`](clojure-analyzer-src-destructure-pattern_rs), [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Emitter::bind_vector`

**method** · `pub(in ::destructure::pattern)` · in `impl Emitter` · [lines 81–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L81-L100)

```rust
fn bind_vector(&mut self, span: Span, items: &[SForm], value: SForm) -> Result<(), Diagnostic>
```

Binds a vector pattern's value once, then each of its elements.

**Calls** (4): [`parse_vector`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Emitter::bind_map`

**method** · `pub(in ::destructure::pattern)` · in `impl Emitter` · [lines 107–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L107-L128)

```rust
fn bind_map(
    &mut self,
    span: Span,
    entries: &[(SForm, SForm)],
    value: SForm,
) -> Result<(), Diagnostic>
```

Binds a map pattern's value once, coerced as on the JVM, then `:as` and
each planned read.

Every read is `(get whole key)`, or `(get whole key default)` when the
target has an `:or` default.

**Calls** (5): [`map_coercion`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Emitter::remaining`

**method** · `pub(in ::destructure::pattern)` · in `impl Emitter` · [lines 134–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L134-L156)

```rust
fn remaining(&mut self, whole: &SForm, skipped: i64, span: Span) -> SForm
```

Builds the remaining sequence after `skipped` items, or `nil` if empty.

With nothing skipped, the value itself is re-consed so that a vector
becomes a sequence, as `nthnext` would return on the JVM.

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Emitter::into_let`

**method** · `pub(in ::destructure)` · in `impl Emitter` · [lines 159–162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L159-L162)

```rust
pub(super) fn into_let(self, bindings_span: Span, body: &[SForm], span: Span) -> SForm
```

Wraps the accumulated pairs and `body` in `(let* `pairs` body...)`.

**Used by** (1): `expand_let` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L61))  
**Calls** (5): [`with_body`](clojure-analyzer-src-destructure-pattern_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `parse_vector`

**fn** · `pub(in ::destructure::pattern)` · [lines 169–193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L169-L193)

```rust
fn parse_vector(items: &[SForm]) -> Result<Vec<Element<'_>>, Diagnostic>
```

Splits a vector pattern into elements per `[binding* (& binding)? (:as name)?]`.

Errors point at the element that violates the grammar, or at the marker
when its operand is missing. Nested patterns are checked by the caller.

**Used by** (1): `bind_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L82))  
**Calls** (8): [`Phase`](clojure-analyzer-src-destructure-pattern_rs), [`as_operand`](clojure-analyzer-src-destructure-pattern_rs), [`is_amp`](clojure-analyzer-src-destructure-pattern_rs), [`is_keyword`](clojure-analyzer-src-destructure-pattern_rs), [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`rest_operand`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `rest_operand`

**fn** · `pub(in ::destructure)` · [lines 196–211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L196-L211)

```rust
pub(super) fn rest_operand<'f>(
    marker: &SForm,
    operand: Option<&'f SForm>,
) -> Result<&'f SForm, Diagnostic>
```

Requires exactly one binding form after `&`.

**Used by** (2): `check_parameter_grammar` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L243)), `parse_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L186))  
**Calls** (5): [`is_amp`](clojure-analyzer-src-destructure-pattern_rs), [`is_keyword`](clojure-analyzer-src-destructure-pattern_rs), [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `as_operand`

**fn** · `pub(in ::destructure::pattern)` · [lines 214–226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L214-L226)

```rust
fn as_operand<'f>(marker: &SForm, operand: Option<&'f SForm>) -> Result<&'f SForm, Diagnostic>
```

Requires a simple symbol after `:as`.

**Used by** (1): `parse_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L181))  
**Calls** (4): [`is_local_name`](clojure-analyzer-src-destructure-pattern_rs), [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `is_vector`

**fn** · `pub(in ::destructure)` · [lines 228–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L228-L230)

```rust
pub(super) fn is_vector(form: &SForm) -> bool
```

*undocumented.*

**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `is_symbol`

**fn** · `pub(in ::destructure)` · [lines 232–234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L232-L234)

```rust
pub(super) fn is_symbol(form: &SForm) -> bool
```

*undocumented.*

**Used by** (3): `expand_loop` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L85)), `rewrite_method` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L218)), `pattern_bindings` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L276))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `is_local_name`

**fn** · `pub(in ::destructure)` · [lines 237–239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L237-L239)

```rust
pub(super) fn is_local_name(form: &SForm) -> bool
```

A simple, unqualified symbol other than `&`, usable as a local name.

**Used by** (4): `as_name` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/associative.rs#L109)), `or_map` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/associative.rs#L126)), `bind` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L63)), `as_operand` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L216))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `is_amp`

**fn** · `pub(in ::destructure)` · [lines 241–243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L241-L243)

```rust
pub(super) fn is_amp(form: &SForm) -> bool
```

*undocumented.*

**Used by** (2): `parse_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L185)), `rest_operand` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L201))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `is_keyword`

**fn** · `pub(in ::destructure)` · [lines 245–247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L245-L247)

```rust
pub(super) fn is_keyword(form: &SForm, name: &str) -> bool
```

*undocumented.*

**Used by** (4): `check_parameter_grammar` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L237)), `parse` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/associative.rs#L62)), `parse_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L180)), `rest_operand` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L201))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `map_coercion`

**fn** · `pub(in ::destructure::pattern)` · [lines 255–282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L255-L282)

```rust
fn map_coercion(raw: &SForm, span: Span) -> SForm
```

The JVM coercion of a value bound to a map pattern (issue #275):
`(if (seq? v) (if (next v) (apply array-map v) (if (seq v) (first v) {})) v)`.

A seq of keyword arguments becomes a map (later keys win), a one-item seq
yields that item (a trailing map of options), an empty seq `{}`; other values
are used as they are.

**Used by** (1): `bind_map` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L117))  
**Calls** (5): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `malformed`

**fn** · `pub(in ::destructure)` · [lines 284–286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L284-L286)

```rust
pub(super) fn malformed(at: &SForm, detail: impl Display) -> Diagnostic
```

*undocumented.*

**Used by** (14): `parse_catch` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L94)), `split_try` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L144)), `binding_error` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L142)), `check_parameter_grammar` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L238)), `parse` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/associative.rs#L69)), `once` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/associative.rs#L99)), `as_name` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/associative.rs#L112)), `or_map` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/associative.rs#L121)), `named_entries` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/associative.rs#L154)), `named_entry` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/associative.rs#L178)), `bind` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L67)), `parse_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L175)) and 2 more  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `symbol`

**fn** · `pub(in ::destructure)` · [lines 288–290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L288-L290)

```rust
pub(super) fn symbol(name: &str, span: Span) -> SForm
```

*undocumented.*

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `list`

**fn** · `pub(in ::destructure)` · [lines 292–294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L292-L294)

```rust
pub(super) fn list(items: Vec<SForm>, span: Span) -> SForm
```

*undocumented.*

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `with_body`

**fn** · `pub(in ::destructure)` · [lines 296–299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L296-L299)

```rust
pub(super) fn with_body(mut head: Vec<SForm>, body: &[SForm], span: Span) -> SForm
```

*undocumented.*

**Used by** (3): `expand_loop` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L98)), `rewrite_method` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L228)), `into_let` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L161))  
**Calls** (2): [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `nth`

**fn** · `pub(in ::destructure::pattern)` · [lines 301–309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L301-L309)

```rust
fn nth(whole: &SForm, index: i64, span: Span) -> SForm
```

*undocumented.*

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
