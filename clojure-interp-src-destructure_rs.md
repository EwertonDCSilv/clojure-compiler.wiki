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

## At a glance

- **Defines:** 2 enum, 11 fn, 6 method, 3 struct, 1 type
- **Used by:** [lib.rs](clojure-interp-src-lib_rs) (3)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (38), [lib.rs](clojure-value-src-lib_rs) (28), [lib.rs](clojure-span-src-lib_rs) (11), [lib.rs](clojure-interp-src-lib_rs) (10), [pattern.rs](clojure-interp-src-pattern_rs) (1), [primitives.rs](clojure-interp-src-primitives_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) (8)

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

**Calls** (2): [`Control`](clojure-interp-src-lib_rs), [`Scope`](clojure-value-src-lib_rs)  

### `Element`

**enum** · `pub(crate)` · [lines 33–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L33-L40)

```rust
pub(crate) enum Element<'f>
```

One element of a vector pattern, in source order.

**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (4): `Read` in [destructure.rs](clojure-interp-src-destructure_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L57)), `named_read` in [destructure.rs](clojure-interp-src-destructure_rs) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L141)), `map_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L211)), `bind_map` in [destructure.rs](clojure-interp-src-destructure_rs) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L367))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `map_pattern_collects_named_reads_defaults_and_whole_name` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L58))  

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

**Used by** (3): `MapPattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L68)), `named_read` in [destructure.rs](clojure-interp-src-destructure_rs) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L128)), `map_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L209))  
**Calls** (2): [`Key`](clojure-interp-src-destructure_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (2): `map_option` in [destructure.rs](clojure-interp-src-destructure_rs) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L149)), `map_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L193))  
**Calls** (2): [`Read`](clojure-interp-src-destructure_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (8): `vector_elements` in [destructure.rs](clojure-interp-src-destructure_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L106)), `operand` in [destructure.rs](clojure-interp-src-destructure_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L124)), `named_read` in [destructure.rs](clojure-interp-src-destructure_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L131)), `map_option` in [destructure.rs](clojure-interp-src-destructure_rs) ([L159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L159)), `map_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L204)), `keyword_arguments` in [destructure.rs](clojure-interp-src-destructure_rs) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L234)), `bind_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L316)), `bind_vector` in [destructure.rs](clojure-interp-src-destructure_rs) ([L333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L333))  
**Calls** (2): [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `simple_name`

**fn** · `pub(in ::destructure)` · [lines 75–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L75-L80)

```rust
fn simple_name(form: &SForm) -> Option<&str>
```

*undocumented.*

**Used by** (4): `vector_elements` in [destructure.rs](clojure-interp-src-destructure_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L101)), `map_option` in [destructure.rs](clojure-interp-src-destructure_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L158)), `name` in [destructure.rs](clojure-interp-src-destructure_rs) ([L270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L270)), `default_for` in [destructure.rs](clojure-interp-src-destructure_rs) ([L387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L387))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `keyword_named`

**fn** · `pub(in ::destructure)` · [lines 82–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L82-L87)

```rust
fn keyword_named(form: &SForm) -> Option<&str>
```

*undocumented.*

**Used by** (1): `vector_elements` in [destructure.rs](clojure-interp-src-destructure_rs) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L103))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `bind_vector` in [destructure.rs](clojure-interp-src-destructure_rs) ([L331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L331))  
**Calls** (7): [`invalid`](clojure-interp-src-destructure_rs), [`keyword_named`](clojure-interp-src-destructure_rs), [`simple_name`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (2): `vector_elements_classify_positions_rest_and_as` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L27)), `vector_elements_reject_missing_operands_and_bindings_after_rest` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L38))  

### `operand`

**fn** · `pub(in ::destructure)` · [lines 118–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L118-L125)

```rust
fn operand<'f>(
    cursor: &mut std::slice::Iter<'f, SForm>,
    at: &SForm,
) -> Result<&'f SForm, EvalError>
```

The form after the `&` or `:as` marker `at`.

**Calls** (3): [`invalid`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `named_read`

**fn** · `pub(in ::destructure)` · [lines 128–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L128-L143)

```rust
fn named_read<'f>(option: &str, entry: &SForm) -> Result<Read<'f>, EvalError>
```

Builds the key and local symbol of one `:keys`/`:strs`/`:syms` entry.

**Used by** (1): `map_option` in [destructure.rs](clojure-interp-src-destructure_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L154))  
**Calls** (12): [`Key`](clojure-interp-src-destructure_rs), [`Read`](clojure-interp-src-destructure_rs), [`invalid`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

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

**Used by** (1): `map_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L197))  
**Calls** (8): [`MapPattern`](clojure-interp-src-destructure_rs), [`invalid`](clojure-interp-src-destructure_rs), [`named_read`](clojure-interp-src-destructure_rs), [`simple_name`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `map_pattern`

**fn** · `pub(crate)` · [lines 193–215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L193-L215)

```rust
pub(crate) fn map_pattern(entries: &[(SForm, SForm)]) -> Result<MapPattern<'_>, EvalError>
```

Parses the entries of a map pattern.

#### Errors

Returns a `destructuring:` error for a malformed option, an unsupported
keyword option, or a binding target that is neither a symbol nor a pattern.

**Used by** (1): `bind_map` in [destructure.rs](clojure-interp-src-destructure_rs) ([L359](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L359))  
**Calls** (9): [`Key`](clojure-interp-src-destructure_rs), [`MapPattern`](clojure-interp-src-destructure_rs), [`Read`](clojure-interp-src-destructure_rs), [`invalid`](clojure-interp-src-destructure_rs), [`map_option`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (2): `map_pattern_collects_named_reads_defaults_and_whole_name` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L50)), `map_pattern_rejects_malformed_options_and_targets` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L79))  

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

**Used by** (1): `bind_map` in [destructure.rs](clojure-interp-src-destructure_rs) ([L360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L360))  
**Calls** (9): [`invalid`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`hash_map_of`](clojure-interp-src-primitives_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `keyword_arguments_coerce_lists_and_keep_other_values` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L94))  

### `lookup`

**fn** · `pub(in ::destructure)` · [lines 243–245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L243-L245)

```rust
fn lookup(map: &Value, key: &Value) -> Option<Value>
```

The value at `key` in `map`, or `None` when the key is absent.

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `remaining`

**fn** · `pub(in ::destructure)` · [lines 248–253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L248-L253)

```rust
fn remaining(items: &[Value], index: usize) -> Value
```

The remaining items after `index`, as a list, or nil when none remain.

**Calls** (3): [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs)  

### `ParameterPatterns`

**struct** · `pub(crate)` · [lines 260–262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L260-L262)

```rust
pub(crate) struct ParameterPatterns
```

Rewrites destructured `fn` parameters into generated simple parameters.

Each pattern parameter is replaced by a generated name; `Self::wrap` then
destructures every generated name in a `let*` around the method body.

**Used by** (2): `(top level)` in [destructure.rs](clojure-interp-src-destructure_rs) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L264)), `parse_method` in [lib.rs](clojure-interp-src-lib_rs) ([L786](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L786))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `parameter_patterns_wrap_only_when_a_pattern_was_seen` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L113))  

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

**Calls** (7): [`simple_name`](clojure-interp-src-destructure_rs), [`Spanned`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `ParameterPatterns::wrap`

**method** · `pub(crate)` · in `impl ParameterPatterns` · [lines 280–290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L280-L290)

```rust
pub(crate) fn wrap(self, body: &[SForm], span: Span) -> Vec<SForm>
```

Returns `body`, wrapped in a destructuring `let*` when a pattern was recorded.

**Used by** (1): `parse_method` in [lib.rs](clojure-interp-src-lib_rs) ([L802](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L802))  
**Calls** (6): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `parameter_patterns_wrap_only_when_a_pattern_was_seen` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L115))  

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

**Used by** (3): `bind_vector` in [destructure.rs](clojure-interp-src-destructure_rs) ([L341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L341)), `bind_map` in [destructure.rs](clojure-interp-src-destructure_rs) ([L374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L374)), `sf_let` in [lib.rs](clojure-interp-src-lib_rs) ([L368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L368))  
**Calls** (7): [`invalid`](clojure-interp-src-destructure_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`child`](clojure-value-src-lib_rs)  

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

**Calls** (10): [`bind_pattern`](clojure-interp-src-destructure_rs), [`invalid`](clojure-interp-src-destructure_rs), [`vector_elements`](clojure-interp-src-destructure_rs), [`seq_items`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`child`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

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

**Calls** (11): [`Key`](clojure-interp-src-destructure_rs), [`bind_pattern`](clojure-interp-src-destructure_rs), [`default_for`](clojure-interp-src-destructure_rs), [`keyword_arguments`](clojure-interp-src-destructure_rs), [`map_pattern`](clojure-interp-src-destructure_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`child`](clojure-value-src-lib_rs)  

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

**Used by** (1): `bind_map` in [destructure.rs](clojure-interp-src-destructure_rs) ([L372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L372))  
**Calls** (7): [`simple_name`](clojure-interp-src-destructure_rs), [`Control`](clojure-interp-src-lib_rs), [`find`](clojure-interp-src-pattern_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)
