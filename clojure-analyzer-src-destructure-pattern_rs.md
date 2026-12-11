# `src/compiler/clojure-analyzer/src/destructure/pattern.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src/destructure](clojure-analyzer-src-destructure) · **Source:** [pattern.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs) · **Language:** Rust · **Lines:** 320 · **Functions:** 21 (21 documented)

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
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L16) | type | `Gensym` | Supplies a fresh local name for a prefix; the expander keeps it deterministic. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L19) | enum | `Element` | One element of a vector pattern, in source order. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L30) | enum | `Phase` | Grammar position inside a vector pattern. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L41) | fn | `validate` | Checks one binding pattern against the grammar without emitting code. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L47) | struct | `Emitter` | Accumulates the flat `name value` pairs of one generated `let*`. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L54) | method | `Emitter::new` | An emitter with no bindings yet, drawing fresh names from `gensym`. |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L62) | method | `Emitter::bind` | Binds `pattern` to `value`, recursing through nested vector patterns. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L82) | method | `Emitter::bind_vector` | Binds a vector pattern's value once, then each of its elements. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L108) | method | `Emitter::bind_map` | Binds a map pattern's value once, coerced as on the JVM, then `:as` and each planned read. |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L135) | method | `Emitter::remaining` | Builds the remaining sequence after `skipped` items, or `nil` if empty. |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L160) | method | `Emitter::into_let` | Wraps the accumulated pairs and `body` in `(let* `pairs` body...)`. |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L170) | fn | `parse_vector` | Splits a vector pattern into elements per `[binding* (& binding)? |
| [197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L197) | fn | `rest_operand` | Requires exactly one binding form after `&`. |
| [215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L215) | fn | `as_operand` | Requires a simple symbol after `:as`. |
| [230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L230) | fn | `is_vector` | Whether `form` is a vector. |
| [235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L235) | fn | `is_symbol` | Whether `form` is a symbol. |
| [240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L240) | fn | `is_local_name` | A simple, unqualified symbol other than `&`, usable as a local name. |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L245) | fn | `is_amp` | Whether `form` is the `&` marker. |
| [250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L250) | fn | `is_keyword` | Whether `form` is the unqualified keyword `name`. |
| [260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L260) | fn | `map_coercion` | The JVM coercion of a value bound to a map pattern (issue #275): `(if (seq? |
| [290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L290) | fn | `malformed` | E0110 `destructuring:` diagnostic at `at`. |
| [295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L295) | fn | `symbol` | Unqualified symbol at `span`. |
| [300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L300) | fn | `list` | List form at `span`. |
| [305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L305) | fn | `with_body` | List of `head` followed by `body`. |
| [311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L311) | fn | `nth` | `(nth whole index nil)`: a positional read that is nil past the end. |

## Items

### `Gensym`

**type** · `pub(crate)` · [lines 16–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L16)

```rust
pub(crate) type Gensym<'a> = dyn FnMut(&str) -> String + 'a;
```

Supplies a fresh local name for a prefix; the expander keeps it deterministic.

**Used by** (23): `(top level)` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L16)), `expand` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L46)), `Builder` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L104)), `(top level)` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L29)), `expand` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L38)), `Builder` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L71)), `(top level)` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L39)), `expand_let` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L52)), `expand_loop` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L77)), `expand_fn` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L123)), `rewrite_methods` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L173)), `rewrite_method` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L207)) and 11 more  

### `Element`

**enum** · `pub(in ::destructure::pattern)` · [lines 19–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L19-L26)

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

**enum** · `pub(in ::destructure::pattern)` · [lines 30–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L30-L34)

```rust
enum Phase
```

Grammar position inside a vector pattern.

**Used by** (1): `parse_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L172))  

| Member | Description |
| --- | --- |
| `Positional` | — |
| `AfterRest` | — |
| `AfterAs` | — |

### `validate`

**fn** · `pub(crate)` · [lines 41–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L41-L44)

```rust
pub(crate) fn validate(pattern: &SForm) -> Result<(), Diagnostic>
```

Checks one binding pattern against the grammar without emitting code.

#### Errors

Returns E0110 for a malformed pattern and E0100 for an associative one.

**Used by** (3): `expand_loop` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L89)), `binding_error` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L140)), `rewrite_method` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L222))  
**Calls** (5): [`Emitter`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (4): `validate_accepts_the_vector_grammar_with_nesting_and_metadata` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L64)), `validate_reports_the_offending_element` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L95)), `validate_reports_a_repeated_map_directive` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L109)), `keyword_arguments_after_rest_are_accepted_and_coerced` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L296))  

### `Emitter`

**struct** · `pub(in ::destructure)` · [lines 47–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L47-L50)

```rust
pub(super) struct Emitter<'g, 'a>
```

Accumulates the flat `name value` pairs of one generated `let*`.

**Used by** (4): `(top level)` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L36)), `expand_let` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L57)), `validate` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L43)), `(top level)` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L52))  
**Calls** (2): [`Gensym`](clojure-analyzer-src-destructure-pattern_rs), [`SForm`](clojure-syntax-src-lib_rs)  

| Member | Description |
| --- | --- |
| `gensym` | — |
| `pairs` | — |

### `Emitter::new`

**method** · `pub(in ::destructure)` · in `impl Emitter` · [lines 54–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L54-L59)

```rust
pub(super) fn new(gensym: &'g mut Gensym<'a>) -> Self
```

An emitter with no bindings yet, drawing fresh names from `gensym`.

**Calls** (1): [`Gensym`](clojure-analyzer-src-destructure-pattern_rs)  

### `Emitter::bind`

**method** · `pub(in ::destructure)` · in `impl Emitter` · [lines 62–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L62-L79)

```rust
pub(super) fn bind(&mut self, pattern: &SForm, value: SForm) -> Result<(), Diagnostic>
```

Binds `pattern` to `value`, recursing through nested vector patterns.

**Calls** (6): [`is_local_name`](clojure-analyzer-src-destructure-pattern_rs), [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Emitter::bind_vector`

**method** · `pub(in ::destructure::pattern)` · in `impl Emitter` · [lines 82–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L82-L101)

```rust
fn bind_vector(&mut self, span: Span, items: &[SForm], value: SForm) -> Result<(), Diagnostic>
```

Binds a vector pattern's value once, then each of its elements.

**Calls** (4): [`parse_vector`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Emitter::bind_map`

**method** · `pub(in ::destructure::pattern)` · in `impl Emitter` · [lines 108–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L108-L129)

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

**method** · `pub(in ::destructure::pattern)` · in `impl Emitter` · [lines 135–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L135-L157)

```rust
fn remaining(&mut self, whole: &SForm, skipped: i64, span: Span) -> SForm
```

Builds the remaining sequence after `skipped` items, or `nil` if empty.

With nothing skipped, the value itself is re-consed so that a vector
becomes a sequence, as `nthnext` would return on the JVM.

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Emitter::into_let`

**method** · `pub(in ::destructure)` · in `impl Emitter` · [lines 160–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L160-L163)

```rust
pub(super) fn into_let(self, bindings_span: Span, body: &[SForm], span: Span) -> SForm
```

Wraps the accumulated pairs and `body` in `(let* `pairs` body...)`.

**Used by** (1): `expand_let` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L61))  
**Calls** (5): [`with_body`](clojure-analyzer-src-destructure-pattern_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `parse_vector`

**fn** · `pub(in ::destructure::pattern)` · [lines 170–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L170-L194)

```rust
fn parse_vector(items: &[SForm]) -> Result<Vec<Element<'_>>, Diagnostic>
```

Splits a vector pattern into elements per `[binding* (& binding)? (:as name)?]`.

Errors point at the element that violates the grammar, or at the marker
when its operand is missing. Nested patterns are checked by the caller.

**Used by** (1): `bind_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L83))  
**Calls** (8): [`Phase`](clojure-analyzer-src-destructure-pattern_rs), [`as_operand`](clojure-analyzer-src-destructure-pattern_rs), [`is_amp`](clojure-analyzer-src-destructure-pattern_rs), [`is_keyword`](clojure-analyzer-src-destructure-pattern_rs), [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`rest_operand`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `rest_operand`

**fn** · `pub(in ::destructure)` · [lines 197–212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L197-L212)

```rust
pub(super) fn rest_operand<'f>(
    marker: &SForm,
    operand: Option<&'f SForm>,
) -> Result<&'f SForm, Diagnostic>
```

Requires exactly one binding form after `&`.

**Used by** (2): `check_parameter_grammar` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L243)), `parse_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L187))  
**Calls** (5): [`is_amp`](clojure-analyzer-src-destructure-pattern_rs), [`is_keyword`](clojure-analyzer-src-destructure-pattern_rs), [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `as_operand`

**fn** · `pub(in ::destructure::pattern)` · [lines 215–227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L215-L227)

```rust
fn as_operand<'f>(marker: &SForm, operand: Option<&'f SForm>) -> Result<&'f SForm, Diagnostic>
```

Requires a simple symbol after `:as`.

**Used by** (1): `parse_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L182))  
**Calls** (4): [`is_local_name`](clojure-analyzer-src-destructure-pattern_rs), [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `is_vector`

**fn** · `pub(in ::destructure)` · [lines 230–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L230-L232)

```rust
pub(super) fn is_vector(form: &SForm) -> bool
```

Whether `form` is a vector.

**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `is_symbol`

**fn** · `pub(in ::destructure)` · [lines 235–237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L235-L237)

```rust
pub(super) fn is_symbol(form: &SForm) -> bool
```

Whether `form` is a symbol.

**Used by** (3): `expand_loop` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L85)), `rewrite_method` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L218)), `pattern_bindings` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L276))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `is_local_name`

**fn** · `pub(in ::destructure)` · [lines 240–242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L240-L242)

```rust
pub(super) fn is_local_name(form: &SForm) -> bool
```

A simple, unqualified symbol other than `&`, usable as a local name.

**Used by** (4): `as_name` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L109)), `or_map` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L126)), `bind` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L64)), `as_operand` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L217))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `is_amp`

**fn** · `pub(in ::destructure)` · [lines 245–247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L245-L247)

```rust
pub(super) fn is_amp(form: &SForm) -> bool
```

Whether `form` is the `&` marker.

**Used by** (2): `parse_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L186)), `rest_operand` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L202))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `is_keyword`

**fn** · `pub(in ::destructure)` · [lines 250–252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L250-L252)

```rust
pub(super) fn is_keyword(form: &SForm, name: &str) -> bool
```

Whether `form` is the unqualified keyword `name`.

**Used by** (4): `check_parameter_grammar` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L237)), `parse` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L62)), `parse_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L181)), `rest_operand` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L202))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `map_coercion`

**fn** · `pub(in ::destructure::pattern)` · [lines 260–287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L260-L287)

```rust
fn map_coercion(raw: &SForm, span: Span) -> SForm
```

The JVM coercion of a value bound to a map pattern (issue #275):
`(if (seq? v) (if (next v) (apply array-map v) (if (seq v) (first v) {})) v)`.

A seq of keyword arguments becomes a map (later keys win), a one-item seq
yields that item (a trailing map of options), an empty seq `{}`; other values
are used as they are.

**Used by** (1): `bind_map` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L118))  
**Calls** (5): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `malformed`

**fn** · `pub(in ::destructure)` · [lines 290–292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L290-L292)

```rust
pub(super) fn malformed(at: &SForm, detail: impl Display) -> Diagnostic
```

E0110 `destructuring:` diagnostic at `at`.

**Used by** (14): `parse_catch` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/catch_clauses.rs#L94)), `split_try` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/catch_clauses.rs#L144)), `binding_error` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L142)), `check_parameter_grammar` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L238)), `parse` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L69)), `once` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L99)), `as_name` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L112)), `or_map` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L121)), `named_entries` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L154)), `named_entry` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L178)), `bind` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L68)), `parse_vector` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L176)) and 2 more  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `symbol`

**fn** · `pub(in ::destructure)` · [lines 295–297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L295-L297)

```rust
pub(super) fn symbol(name: &str, span: Span) -> SForm
```

Unqualified symbol at `span`.

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `list`

**fn** · `pub(in ::destructure)` · [lines 300–302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L300-L302)

```rust
pub(super) fn list(items: Vec<SForm>, span: Span) -> SForm
```

List form at `span`.

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `with_body`

**fn** · `pub(in ::destructure)` · [lines 305–308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L305-L308)

```rust
pub(super) fn with_body(mut head: Vec<SForm>, body: &[SForm], span: Span) -> SForm
```

List of `head` followed by `body`.

**Used by** (3): `expand_loop` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L98)), `rewrite_method` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure.rs#L228)), `into_let` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L162))  
**Calls** (2): [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `nth`

**fn** · `pub(in ::destructure::pattern)` · [lines 311–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L311-L319)

```rust
fn nth(whole: &SForm, index: i64, span: Span) -> SForm
```

`(nth whole index nil)`: a positional read that is nil past the end.

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
