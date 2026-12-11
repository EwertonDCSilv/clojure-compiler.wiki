# `src/compiler/clojure-interp/src/destructure.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [destructure.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs) · **Language:** Rust · **Lines:** 398 · **Functions:** 17 (12 documented)

## Overview

Vector and map destructuring for the bootstrap interpreter (issue #245).

`let*` binds patterns through `Interp::bind_pattern` while evaluating, and
`fn` rewrites each pattern parameter into a generated parameter destructured
by a `let*` around the body (`ParameterPatterns`). Build-time user macros
therefore accept parameters such as `[path [term rest] & body]` and keyword
arguments `[label & {:keys [in noun]}]`.

The grammar follows Clojure 1.12.5 `destructure`: vector patterns
`[binding* (& binding)? (:as name)?]` read positions with `nth` semantics (a
missing position is nil); map patterns take `:keys`, `:strs`, `:syms`, `:as`,
`:or` and explicit `binding key` entries, nested to any depth. An `:or` default
is evaluated only when the key is absent. A list value bound to a map pattern
(a rest parameter) is read as keyword arguments, or as its single map.

The analyzer's compiled-pipeline expansion (`clojure-analyzer` `destructure`)
implements the same grammar syntactically and still rejects keyword arguments;
this module evaluates patterns directly because the interpreter holds values.
Differences from the JVM: malformed patterns fail when evaluated rather than
when compiled, qualified `:ns/keys` options are not supported, and an odd
keyword-argument list reports the key without a value.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L29) | type | `Bound` | *undocumented* |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L33) | enum | `Element` | One element of a vector pattern, in source order. |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L44) | enum | `Key` | Where a map-pattern read finds its key. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L53) | struct | `Read` | One read of a map pattern: the binding target and the key it reads. |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L62) | struct | `MapPattern` | A parsed map pattern. |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L71) | fn | `invalid` | *undocumented* |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L75) | fn | `simple_name` | *undocumented* |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L82) | fn | `keyword_named` | *undocumented* |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L96) | fn | `vector_elements` | Splits a vector pattern into its elements, validating the `&`/`:as` grammar. |
| [118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L118) | fn | `operand` | The form after the `&` or `:as` marker `at`. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L128) | fn | `named_read` | Builds the key and local symbol of one `:keys`/`:strs`/`:syms` entry. |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L146) | fn | `map_option` | Parses one keyword option (`:keys`, `:strs`, `:syms`, `:as`, `:or`) into `pattern`. |
| [193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L193) | fn | `map_pattern` | Parses the entries of a map pattern. |
| [226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L226) | fn | `keyword_arguments` | Returns `value` as the map a map pattern reads. |
| [243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L243) | fn | `lookup` | The value at `key` in `map`, or `None` when the key is absent. |
| [248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L248) | fn | `remaining` | The remaining items after `index`, as a list, or nil when none remain. |
| [260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L260) | struct | `ParameterPatterns` | Rewrites destructured `fn` parameters into generated simple parameters. |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L269) | method | `ParameterPatterns::name` | Returns the parameter name for `param`, recording it when it is a pattern. |
| [280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L280) | method | `ParameterPatterns::wrap` | Returns `body`, wrapped in a destructuring `let*` when a pattern was recorded. |
| [304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L304) | method | `crate::Interp::bind_pattern` | Binds `pattern` to `value`, returning `env` extended with each bound name. |
| [324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L324) | method | `crate::Interp::bind_vector` | *undocumented* |
| [352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L352) | method | `crate::Interp::bind_map` | *undocumented* |
| [380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L380) | method | `crate::Interp::default_for` | Evaluates the `:or` default of a simple-symbol `target`, or returns nil. |

## Items

### `Bound`

**type** · `pub(in ::destructure)` · [lines 29–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L29)

```rust
type Bound = Result<Option<Rc<Scope>>, Control>;
```

*undocumented.*

### `Element`

**enum** · `pub(crate)` · [lines 33–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L33-L40)

```rust
pub(crate) enum Element<'f>
```

One element of a vector pattern, in source order.

| Member | Description |
| --- | --- |
| `Positional` | A positional binding, read by index. |
| `Rest` | The binding after `&`: the remaining items as a list, or nil. |
| `As` | The simple name after `:as`: the whole value. |

### `Key`

**enum** · `pub(crate)` · [lines 44–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L44-L49)

```rust
pub(crate) enum Key<'f>
```

Where a map-pattern read finds its key.

| Member | Description |
| --- | --- |
| `Literal` | A key built from a `:keys`/`:strs`/`:syms` entry. |
| `Form` | An explicit `binding key` entry; the key form is evaluated. |

### `Read`

**struct** · `pub(crate)` · [lines 53–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L53-L58)

```rust
pub(crate) struct Read<'f>
```

One read of a map pattern: the binding target and the key it reads.

| Member | Description |
| --- | --- |
| `target` | The simple symbol or nested pattern receiving the value. |
| `key` | The looked-up key. |

### `MapPattern`

**struct** · `pub(crate)` · [lines 62–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L62-L69)

```rust
pub(crate) struct MapPattern<'f>
```

A parsed map pattern.

| Member | Description |
| --- | --- |
| `whole` | The `:as` name, bound first to the (coerced) whole map. |
| `defaults` | The `:or` entries: local name and default form. |
| `reads` | The reads, in source order. |

### `invalid`

**fn** · `pub(in ::destructure)` · [lines 71–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L71-L73)

```rust
fn invalid(message: impl Into<String>, span: Span) -> EvalError
```

*undocumented.*

### `simple_name`

**fn** · `pub(in ::destructure)` · [lines 75–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L75-L80)

```rust
fn simple_name(form: &SForm) -> Option<&str>
```

*undocumented.*

### `keyword_named`

**fn** · `pub(in ::destructure)` · [lines 82–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L82-L87)

```rust
fn keyword_named(form: &SForm) -> Option<&str>
```

*undocumented.*

### `vector_elements`

**fn** · `pub(crate)` · [lines 96–115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L96-L115)

```rust
pub(crate) fn vector_elements(items: &[SForm]) -> Result<Vec<Element<'_>>, EvalError>
```

Splits a vector pattern into its elements, validating the `&`/`:as` grammar.

#### Errors

Returns a `destructuring:` error at the offending element when `&` or `:as`
lacks its operand, `:as` names no simple symbol, or a positional binding or a
second `&` follows the rest binding.

### `operand`

**fn** · `pub(in ::destructure)` · [lines 118–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L118-L125)

```rust
fn operand<'f>(
    cursor: &mut std::slice::Iter<'f, SForm>,
    at: &SForm,
) -> Result<&'f SForm, EvalError>
```

The form after the `&` or `:as` marker `at`.

### `named_read`

**fn** · `pub(in ::destructure)` · [lines 128–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L128-L143)

```rust
fn named_read<'f>(option: &str, entry: &SForm) -> Result<Read<'f>, EvalError>
```

Builds the key and local symbol of one `:keys`/`:strs`/`:syms` entry.

### `map_option`

**fn** · `pub(in ::destructure)` · [lines 146–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L146-L185)

```rust
fn map_option<'f>(
    option: &str,
    value: &'f SForm,
    pattern: &mut MapPattern<'f>,
) -> Result<(), EvalError>
```

Parses one keyword option (`:keys`, `:strs`, `:syms`, `:as`, `:or`) into `pattern`.

### `map_pattern`

**fn** · `pub(crate)` · [lines 193–215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L193-L215)

```rust
pub(crate) fn map_pattern(entries: &[(SForm, SForm)]) -> Result<MapPattern<'_>, EvalError>
```

Parses the entries of a map pattern.

#### Errors

Returns a `destructuring:` error for a malformed option, an unsupported
keyword option, or a binding target that is neither a symbol nor a pattern.

### `keyword_arguments`

**fn** · `pub(crate)` · [lines 226–240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L226-L240)

```rust
pub(crate) fn keyword_arguments(value: Value, span: Span) -> Result<Value, EvalError>
```

Returns `value` as the map a map pattern reads.

A list (a rest parameter) of keyword arguments becomes a map, later keys
winning; a one-item list yields its item, an empty list an empty map. Other
values are returned unchanged.

#### Errors

Returns an error naming the last key when the list has an odd length.

### `lookup`

**fn** · `pub(in ::destructure)` · [lines 243–245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L243-L245)

```rust
fn lookup(map: &Value, key: &Value) -> Option<Value>
```

The value at `key` in `map`, or `None` when the key is absent.

### `remaining`

**fn** · `pub(in ::destructure)` · [lines 248–253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L248-L253)

```rust
fn remaining(items: &[Value], index: usize) -> Value
```

The remaining items after `index`, as a list, or nil when none remain.

### `ParameterPatterns`

**struct** · `pub(crate)` · [lines 260–262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L260-L262)

```rust
pub(crate) struct ParameterPatterns
```

Rewrites destructured `fn` parameters into generated simple parameters.

Each pattern parameter is replaced by a generated name; `Self::wrap` then
destructures every generated name in a `let*` around the method body.

| Member | Description |
| --- | --- |
| `bindings` | — |

### `ParameterPatterns::name`

**method** · `pub(crate)` · in `impl ParameterPatterns` · [lines 269–277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L269-L277)

```rust
pub(crate) fn name(&mut self, param: &SForm) -> String
```

Returns the parameter name for `param`, recording it when it is a pattern.

INVARIANT: generated names contain a space, so no symbol the reader
produces can capture or shadow them.

### `ParameterPatterns::wrap`

**method** · `pub(crate)` · in `impl ParameterPatterns` · [lines 280–290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L280-L290)

```rust
pub(crate) fn wrap(self, body: &[SForm], span: Span) -> Vec<SForm>
```

Returns `body`, wrapped in a destructuring `let*` when a pattern was recorded.

### `crate::Interp::bind_pattern`

**method** · `pub(crate)` · in `impl crate::Interp` · [lines 304–322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L304-L322)

```rust
pub(crate) fn bind_pattern(
    &mut self,
    pattern: &SForm,
    value: Value,
    env: Option<Rc<Scope>>,
) -> Bound
```

Binds `pattern` to `value`, returning `env` extended with each bound name.

Names bind in source order, so a later name shadows an earlier one and
`:or` defaults and explicit keys see the names bound before them.

#### Errors

Returns a `destructuring:` error for a malformed pattern, a non-sequential
value under a vector pattern, or odd keyword arguments; evaluation errors
of keys and defaults propagate.

### `crate::Interp::bind_vector`

**method** · `pub(in ::destructure)` · in `impl crate::Interp` · [lines 324–350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L324-L350)

```rust
fn bind_vector(
    &mut self,
    items: &[SForm],
    value: Value,
    env: Option<Rc<Scope>>,
    span: Span,
) -> Bound
```

*undocumented.*

### `crate::Interp::bind_map`

**method** · `pub(in ::destructure)` · in `impl crate::Interp` · [lines 352–377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L352-L377)

```rust
fn bind_map(
    &mut self,
    entries: &[(SForm, SForm)],
    value: Value,
    env: Option<Rc<Scope>>,
    span: Span,
) -> Bound
```

*undocumented.*

### `crate::Interp::default_for`

**method** · `pub(in ::destructure)` · in `impl crate::Interp` · [lines 380–392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L380-L392)

```rust
fn default_for(
    &mut self,
    target: &SForm,
    defaults: &[(String, &SForm)],
    env: &Option<Rc<Scope>>,
) -> Result<Value, Control>
```

Evaluates the `:or` default of a simple-symbol `target`, or returns nil.
