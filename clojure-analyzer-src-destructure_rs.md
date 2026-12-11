# `src/compiler/clojure-analyzer/src/destructure.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [destructure.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs) · **Language:** Rust · **Lines:** 295 · **Functions:** 12 (12 documented)

## Overview

Sequential and associative destructuring for the compiled pipeline.

Core-macro expansion calls this module to rewrite vector and map binding
patterns in `let`, `loop`, `fn`, `defn`, and `defn-` into simple-symbol
bindings before semantic analysis. Patterns follow the Clojure 1.12.5
`destructure` grammar, nested to any depth: `[binding* (& binding)? (:as
name)?]` for vectors and `:keys`/`:strs`/`:as`/`:or` plus explicit
`binding key` entries for maps (see `associative`).

Each vector pattern binds its value once to a generated local. Positional
elements read `(nth v i nil)`; the `&` element binds the remaining sequence,
or `nil` when nothing remains; `:as` binds the whole value. The generated
calls use only primitives, which the analyzer resolves before lexical locals,
so user bindings cannot capture them. Bindings keep source order, so a later
name shadows an earlier one as in Clojure. Each map pattern also binds its
value once; `:as` comes first, then every read is `(get m key)` or, with an
`:or` default, `(get m key default)`.

A map pattern coerces its value as the JVM does (issue #275): a seq of keyword
arguments, as after `&`, becomes a map, and a one-item seq yields that item.
`:syms` is rejected with E0100. Malformed patterns are left unexpanded; the
analyzer then calls `binding_error`, `fn_form_error`, or
`definition_error`, which rerun the same grammar and report E0110 at the
offending element. Positional patterns over a string bind its UTF-16 units
(issues #216, #322).

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L49) | fn | `expand_let` | Rewrites a `let` whose bindings contain patterns into one flat `let*`. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L74) | fn | `expand_loop` | Rewrites a destructuring `loop` as Clojure's `loop` macro does. |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L119) | fn | `expand_fn` | Rewrites destructured parameters of `fn`, `defn`, or `defn-`. |
| [139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L139) | fn | `binding_error` | Diagnoses a non-symbol `let`/`loop` binding that expansion did not rewrite. |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L150) | fn | `fn_form_error` | Diagnoses an `fn` whose method list could not be parsed. |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L163) | fn | `definition_error` | Diagnoses a `def`/`defn` that top-level recognition did not accept. |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L170) | fn | `rewrite_methods` | Rewrites each method's parameters; `None` when no parameter is a pattern. |
| [203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L203) | fn | `rewrite_method` | Rewrites one parameter vector and body; `None` when nothing destructures. |
| [236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L236) | fn | `check_parameter_grammar` | Rejects `:as` and malformed `&` placement in a parameter vector. |
| [251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L251) | fn | `first_parameter_error` | Returns the first parameter-pattern diagnostic among `fn`/`defn` methods. |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L269) | fn | `pattern_bindings` | Returns the binding vector when it is well formed and contains a pattern. |
| [281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L281) | fn | `prefix_len` | Counts the leading name, docstring, and attribute-map forms before methods. |

## Items

### `expand_let`

**fn** · `pub(crate)` · [lines 49–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L49-L62)

```rust
pub(crate) fn expand_let(
    args: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Result<Option<SForm>, Diagnostic>
```

Rewrites a `let` whose bindings contain patterns into one flat `let*`.

Returns `Ok(None)` when every binding is already a symbol or the binding
vector is malformed (the analyzer reports E0104).

#### Errors

Returns the E0110/E0100 diagnostic of the first invalid pattern.

### `expand_loop`

**fn** · `pub(crate)` · [lines 74–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L74-L107)

```rust
pub(crate) fn expand_loop(
    args: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Result<Option<SForm>, Diagnostic>
```

Rewrites a destructuring `loop` as Clojure's `loop` macro does.

Initial values are destructured by an outer `let`, so later initializers see
earlier destructured names. `loop*` iterates over one generated local per
pattern, and an inner `let` destructures them again on every iteration. The
`recur` arity therefore stays equal to the number of source bindings.

#### Errors

Returns the E0110/E0100 diagnostic of the first invalid pattern.

### `expand_fn`

**fn** · `pub(crate)` · [lines 119–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L119-L133)

```rust
pub(crate) fn expand_fn(
    head: &str,
    args: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Result<Option<SForm>, Diagnostic>
```

Rewrites destructured parameters of `fn`, `defn`, or `defn-`.

Each pattern parameter becomes a generated parameter destructured by an
inner `let` around the method body; simple parameters and `&` are kept, so
arities are unchanged. The name, docstring, and attribute map are kept.
Metadata on a rewritten parameter vector is dropped; the analyzer ignores it.

#### Errors

Returns the E0110/E0100 diagnostic of the first invalid parameter.

### `binding_error`

**fn** · `pub(crate)` · [lines 139–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L139-L147)

```rust
pub(crate) fn binding_error(form: &str, pattern: &SForm) -> Diagnostic
```

Diagnoses a non-symbol `let`/`loop` binding that expansion did not rewrite.

Invalid patterns report their grammar error. A valid vector pattern can only
reach the analyzer under `let*` or `loop*`, which do not destructure.

### `fn_form_error`

**fn** · `pub(crate)` · [lines 150–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L150-L157)

```rust
pub(crate) fn fn_form_error(methods: &[SForm], span: Span) -> Diagnostic
```

Diagnoses an `fn` whose method list could not be parsed.

### `definition_error`

**fn** · `pub(crate)` · [lines 163–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L163-L167)

```rust
pub(crate) fn definition_error(args: &[SForm], span: Span) -> Diagnostic
```

Diagnoses a `def`/`defn` that top-level recognition did not accept.

An invalid parameter pattern is reported first; otherwise the definition is
misplaced, because a well-formed top-level `defn` never reaches the analyzer.

### `rewrite_methods`

**fn** · `pub(in ::destructure)` · [lines 170–198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L170-L198)

```rust
fn rewrite_methods(
    methods: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Result<Option<Vec<SForm>>, Diagnostic>
```

Rewrites each method's parameters; `None` when no parameter is a pattern.

### `rewrite_method`

**fn** · `pub(in ::destructure)` · [lines 203–233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L203-L233)

```rust
fn rewrite_method(
    params: &SForm,
    body: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Result<Option<(SForm, Vec<SForm>)>, Diagnostic>
```

Rewrites one parameter vector and body; `None` when nothing destructures.

Parameters follow `[binding* (& binding)?]`; `:as` is not allowed here.

### `check_parameter_grammar`

**fn** · `pub(in ::destructure)` · [lines 236–248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L236-L248)

```rust
fn check_parameter_grammar(items: &[SForm]) -> Result<(), Diagnostic>
```

Rejects `:as` and malformed `&` placement in a parameter vector.

### `first_parameter_error`

**fn** · `pub(in ::destructure)` · [lines 251–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L251-L266)

```rust
fn first_parameter_error(methods: &[SForm]) -> Option<Diagnostic>
```

Returns the first parameter-pattern diagnostic among `fn`/`defn` methods.

### `pattern_bindings`

**fn** · `pub(in ::destructure)` · [lines 269–278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L269-L278)

```rust
fn pattern_bindings(args: &[SForm]) -> Option<&[SForm]>
```

Returns the binding vector when it is well formed and contains a pattern.

### `prefix_len`

**fn** · `pub(crate)` · [lines 281–290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L281-L290)

```rust
pub(crate) fn prefix_len(args: &[SForm]) -> usize
```

Counts the leading name, docstring, and attribute-map forms before methods.
