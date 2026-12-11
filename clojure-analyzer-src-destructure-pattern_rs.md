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

### `Element`

**enum** · `pub(in ::destructure::pattern)` · [lines 19–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L19-L26)

```rust
enum Element<'f>
```

One element of a vector pattern, in source order.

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

### `Emitter`

**struct** · `pub(in ::destructure)` · [lines 47–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L47-L50)

```rust
pub(super) struct Emitter<'g, 'a>
```

Accumulates the flat `name value` pairs of one generated `let*`.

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

### `Emitter::bind`

**method** · `pub(in ::destructure)` · in `impl Emitter` · [lines 61–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L61-L78)

```rust
pub(super) fn bind(&mut self, pattern: &SForm, value: SForm) -> Result<(), Diagnostic>
```

Binds `pattern` to `value`, recursing through nested vector patterns.

### `Emitter::bind_vector`

**method** · `pub(in ::destructure::pattern)` · in `impl Emitter` · [lines 81–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L81-L100)

```rust
fn bind_vector(&mut self, span: Span, items: &[SForm], value: SForm) -> Result<(), Diagnostic>
```

Binds a vector pattern's value once, then each of its elements.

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

### `Emitter::remaining`

**method** · `pub(in ::destructure::pattern)` · in `impl Emitter` · [lines 134–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L134-L156)

```rust
fn remaining(&mut self, whole: &SForm, skipped: i64, span: Span) -> SForm
```

Builds the remaining sequence after `skipped` items, or `nil` if empty.

With nothing skipped, the value itself is re-consed so that a vector
becomes a sequence, as `nthnext` would return on the JVM.

### `Emitter::into_let`

**method** · `pub(in ::destructure)` · in `impl Emitter` · [lines 159–162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L159-L162)

```rust
pub(super) fn into_let(self, bindings_span: Span, body: &[SForm], span: Span) -> SForm
```

Wraps the accumulated pairs and `body` in `(let* `pairs` body...)`.

### `parse_vector`

**fn** · `pub(in ::destructure::pattern)` · [lines 169–193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L169-L193)

```rust
fn parse_vector(items: &[SForm]) -> Result<Vec<Element<'_>>, Diagnostic>
```

Splits a vector pattern into elements per `[binding* (& binding)? (:as name)?]`.

Errors point at the element that violates the grammar, or at the marker
when its operand is missing. Nested patterns are checked by the caller.

### `rest_operand`

**fn** · `pub(in ::destructure)` · [lines 196–211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L196-L211)

```rust
pub(super) fn rest_operand<'f>(
    marker: &SForm,
    operand: Option<&'f SForm>,
) -> Result<&'f SForm, Diagnostic>
```

Requires exactly one binding form after `&`.

### `as_operand`

**fn** · `pub(in ::destructure::pattern)` · [lines 214–226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L214-L226)

```rust
fn as_operand<'f>(marker: &SForm, operand: Option<&'f SForm>) -> Result<&'f SForm, Diagnostic>
```

Requires a simple symbol after `:as`.

### `is_vector`

**fn** · `pub(in ::destructure)` · [lines 228–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L228-L230)

```rust
pub(super) fn is_vector(form: &SForm) -> bool
```

*undocumented.*

### `is_symbol`

**fn** · `pub(in ::destructure)` · [lines 232–234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L232-L234)

```rust
pub(super) fn is_symbol(form: &SForm) -> bool
```

*undocumented.*

### `is_local_name`

**fn** · `pub(in ::destructure)` · [lines 237–239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L237-L239)

```rust
pub(super) fn is_local_name(form: &SForm) -> bool
```

A simple, unqualified symbol other than `&`, usable as a local name.

### `is_amp`

**fn** · `pub(in ::destructure)` · [lines 241–243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L241-L243)

```rust
pub(super) fn is_amp(form: &SForm) -> bool
```

*undocumented.*

### `is_keyword`

**fn** · `pub(in ::destructure)` · [lines 245–247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L245-L247)

```rust
pub(super) fn is_keyword(form: &SForm, name: &str) -> bool
```

*undocumented.*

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

### `malformed`

**fn** · `pub(in ::destructure)` · [lines 284–286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L284-L286)

```rust
pub(super) fn malformed(at: &SForm, detail: impl Display) -> Diagnostic
```

*undocumented.*

### `symbol`

**fn** · `pub(in ::destructure)` · [lines 288–290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L288-L290)

```rust
pub(super) fn symbol(name: &str, span: Span) -> SForm
```

*undocumented.*

### `list`

**fn** · `pub(in ::destructure)` · [lines 292–294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L292-L294)

```rust
pub(super) fn list(items: Vec<SForm>, span: Span) -> SForm
```

*undocumented.*

### `with_body`

**fn** · `pub(in ::destructure)` · [lines 296–299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L296-L299)

```rust
pub(super) fn with_body(mut head: Vec<SForm>, body: &[SForm], span: Span) -> SForm
```

*undocumented.*

### `nth`

**fn** · `pub(in ::destructure::pattern)` · [lines 301–309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L301-L309)

```rust
fn nth(whole: &SForm, index: i64, span: Span) -> SForm
```

*undocumented.*
