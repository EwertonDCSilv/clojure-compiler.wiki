# `src/compiler/clojure-interp/src/destructure.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [destructure.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs) · **Language:** Rust · **Lines:** 406 · **Functions:** 17 (17 documented)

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
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L30) | type | `Bound` | Scope extended by a binding, or the failure. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L34) | enum | `Element` | One element of a vector pattern, in source order. |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L45) | enum | `Key` | Where a map-pattern read finds its key. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L54) | struct | `Read` | One read of a map pattern: the binding target and the key it reads. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L63) | struct | `MapPattern` | A parsed map pattern. |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L73) | fn | `invalid` | A `destructuring:` error at `span`. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L78) | fn | `simple_name` | Name of an unqualified symbol form. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L86) | fn | `keyword_named` | Name of an unqualified keyword form. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L100) | fn | `vector_elements` | Splits a vector pattern into its elements, validating the `&`/`:as` grammar. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L122) | fn | `operand` | The form after the `&` or `:as` marker `at`. |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L132) | fn | `named_read` | Builds the key and local symbol of one `:keys`/`:strs`/`:syms` entry. |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L150) | fn | `map_option` | Parses one keyword option (`:keys`, `:strs`, `:syms`, `:as`, `:or`) into `pattern`. |
| [197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L197) | fn | `map_pattern` | Parses the entries of a map pattern. |
| [230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L230) | fn | `keyword_arguments` | Returns `value` as the map a map pattern reads. |
| [247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L247) | fn | `lookup` | The value at `key` in `map`, or `None` when the key is absent. |
| [252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L252) | fn | `remaining` | The remaining items after `index`, as a list, or nil when none remain. |
| [264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L264) | struct | `ParameterPatterns` | Rewrites destructured `fn` parameters into generated simple parameters. |
| [273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L273) | method | `ParameterPatterns::name` | Returns the parameter name for `param`, recording it when it is a pattern. |
| [284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L284) | method | `ParameterPatterns::wrap` | Returns `body`, wrapped in a destructuring `let*` when a pattern was recorded. |
| [308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L308) | method | `crate::Interp::bind_pattern` | Binds `pattern` to `value`, returning `env` extended with each bound name. |
| [330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L330) | method | `crate::Interp::bind_vector` | Binds a vector pattern to a sequential value: positional items (nil past the end), the `&` rest and the `:as` whole. |
| [360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L360) | method | `crate::Interp::bind_map` | Binds a map pattern. |
| [388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L388) | method | `crate::Interp::default_for` | Evaluates the `:or` default of a simple-symbol `target`, or returns nil. |

## Items

### `Bound`

**type** · `pub(in ::destructure)` · [lines 30–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L30)

```rust
type Bound = Result<Option<Rc<Scope>>, Control>;
```

Scope extended by a binding, or the failure.

**Calls** (2): [`Control`](clojure-interp-src-lib_rs), [`Scope`](clojure-value-src-lib_rs)  

### `Element`

**enum** · `pub(crate)` · [lines 34–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L34-L41)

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

**enum** · `pub(crate)` · [lines 45–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L45-L50)

```rust
pub(crate) enum Key<'f>
```

Where a map-pattern read finds its key.

**Used by** (4): `Read` in [destructure.rs](clojure-interp-src-destructure_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L58)), `named_read` in [destructure.rs](clojure-interp-src-destructure_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L145)), `map_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L215)), `bind_map` in [destructure.rs](clojure-interp-src-destructure_rs) ([L375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L375))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `map_pattern_collects_named_reads_defaults_and_whole_name` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L58))  

| Member | Description |
| --- | --- |
| `Literal` | A key built from a `:keys`/`:strs`/`:syms` entry. |
| `Form` | An explicit `binding key` entry; the key form is evaluated. |

### `Read`

**struct** · `pub(crate)` · [lines 54–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L54-L59)

```rust
pub(crate) struct Read<'f>
```

One read of a map pattern: the binding target and the key it reads.

**Used by** (3): `MapPattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L69)), `named_read` in [destructure.rs](clojure-interp-src-destructure_rs) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L132)), `map_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L213))  
**Calls** (2): [`Key`](clojure-interp-src-destructure_rs), [`SForm`](clojure-syntax-src-lib_rs)  

| Member | Description |
| --- | --- |
| `target` | The simple symbol or nested pattern receiving the value. |
| `key` | The looked-up key. |

### `MapPattern`

**struct** · `pub(crate)` · [lines 63–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L63-L70)

```rust
pub(crate) struct MapPattern<'f>
```

A parsed map pattern.

**Used by** (2): `map_option` in [destructure.rs](clojure-interp-src-destructure_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L153)), `map_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L197))  
**Calls** (2): [`Read`](clojure-interp-src-destructure_rs), [`SForm`](clojure-syntax-src-lib_rs)  

| Member | Description |
| --- | --- |
| `whole` | The `:as` name, bound first to the (coerced) whole map. |
| `defaults` | The `:or` entries: local name and default form. |
| `reads` | The reads, in source order. |

### `invalid`

**fn** · `pub(in ::destructure)` · [lines 73–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L73-L75)

```rust
fn invalid(message: impl Into<String>, span: Span) -> EvalError
```

A `destructuring:` error at `span`.

**Used by** (8): `vector_elements` in [destructure.rs](clojure-interp-src-destructure_rs) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L110)), `operand` in [destructure.rs](clojure-interp-src-destructure_rs) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L128)), `named_read` in [destructure.rs](clojure-interp-src-destructure_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L135)), `map_option` in [destructure.rs](clojure-interp-src-destructure_rs) ([L163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L163)), `map_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L208)), `keyword_arguments` in [destructure.rs](clojure-interp-src-destructure_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L238)), `bind_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L320)), `bind_vector` in [destructure.rs](clojure-interp-src-destructure_rs) ([L339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L339))  
**Calls** (2): [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `simple_name`

**fn** · `pub(in ::destructure)` · [lines 78–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L78-L83)

```rust
fn simple_name(form: &SForm) -> Option<&str>
```

Name of an unqualified symbol form.

**Used by** (4): `vector_elements` in [destructure.rs](clojure-interp-src-destructure_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L105)), `map_option` in [destructure.rs](clojure-interp-src-destructure_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L162)), `name` in [destructure.rs](clojure-interp-src-destructure_rs) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L274)), `default_for` in [destructure.rs](clojure-interp-src-destructure_rs) ([L395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L395))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `keyword_named`

**fn** · `pub(in ::destructure)` · [lines 86–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L86-L91)

```rust
fn keyword_named(form: &SForm) -> Option<&str>
```

Name of an unqualified keyword form.

**Used by** (1): `vector_elements` in [destructure.rs](clojure-interp-src-destructure_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L107))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `vector_elements`

**fn** · `pub(crate)` · [lines 100–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L100-L119)

```rust
pub(crate) fn vector_elements(items: &[SForm]) -> Result<Vec<Element<'_>>, EvalError>
```

Splits a vector pattern into its elements, validating the `&`/`:as` grammar.

#### Errors

Returns a `destructuring:` error at the offending element when `&` or `:as`
lacks its operand, `:as` names no simple symbol, or a positional binding or a
second `&` follows the rest binding.

**Used by** (1): `bind_vector` in [destructure.rs](clojure-interp-src-destructure_rs) ([L337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L337))  
**Calls** (7): [`invalid`](clojure-interp-src-destructure_rs), [`keyword_named`](clojure-interp-src-destructure_rs), [`simple_name`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (2): `vector_elements_classify_positions_rest_and_as` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L27)), `vector_elements_reject_missing_operands_and_bindings_after_rest` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L38))  

### `operand`

**fn** · `pub(in ::destructure)` · [lines 122–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L122-L129)

```rust
fn operand<'f>(
    cursor: &mut std::slice::Iter<'f, SForm>,
    at: &SForm,
) -> Result<&'f SForm, EvalError>
```

The form after the `&` or `:as` marker `at`.

**Calls** (3): [`invalid`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `named_read`

**fn** · `pub(in ::destructure)` · [lines 132–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L132-L147)

```rust
fn named_read<'f>(option: &str, entry: &SForm) -> Result<Read<'f>, EvalError>
```

Builds the key and local symbol of one `:keys`/`:strs`/`:syms` entry.

**Used by** (1): `map_option` in [destructure.rs](clojure-interp-src-destructure_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L158))  
**Calls** (12): [`Key`](clojure-interp-src-destructure_rs), [`Read`](clojure-interp-src-destructure_rs), [`invalid`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `map_option`

**fn** · `pub(in ::destructure)` · [lines 150–189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L150-L189)

```rust
fn map_option<'f>(
    option: &str,
    value: &'f SForm,
    pattern: &mut MapPattern<'f>,
) -> Result<(), EvalError>
```

Parses one keyword option (`:keys`, `:strs`, `:syms`, `:as`, `:or`) into `pattern`.

**Used by** (1): `map_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L201))  
**Calls** (8): [`MapPattern`](clojure-interp-src-destructure_rs), [`invalid`](clojure-interp-src-destructure_rs), [`named_read`](clojure-interp-src-destructure_rs), [`simple_name`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `map_pattern`

**fn** · `pub(crate)` · [lines 197–219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L197-L219)

```rust
pub(crate) fn map_pattern(entries: &[(SForm, SForm)]) -> Result<MapPattern<'_>, EvalError>
```

Parses the entries of a map pattern.

#### Errors

Returns a `destructuring:` error for a malformed option, an unsupported
keyword option, or a binding target that is neither a symbol nor a pattern.

**Used by** (1): `bind_map` in [destructure.rs](clojure-interp-src-destructure_rs) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L367))  
**Calls** (9): [`Key`](clojure-interp-src-destructure_rs), [`MapPattern`](clojure-interp-src-destructure_rs), [`Read`](clojure-interp-src-destructure_rs), [`invalid`](clojure-interp-src-destructure_rs), [`map_option`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (2): `map_pattern_collects_named_reads_defaults_and_whole_name` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L50)), `map_pattern_rejects_malformed_options_and_targets` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L79))  

### `keyword_arguments`

**fn** · `pub(crate)` · [lines 230–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L230-L244)

```rust
pub(crate) fn keyword_arguments(value: Value, span: Span) -> Result<Value, EvalError>
```

Returns `value` as the map a map pattern reads.

A list (a rest parameter) of keyword arguments becomes a map, later keys
winning; a one-item list yields its item, an empty list an empty map. Other
values are returned unchanged.

#### Errors

Returns an error naming the last key when the list has an odd length.

**Used by** (1): `bind_map` in [destructure.rs](clojure-interp-src-destructure_rs) ([L368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L368))  
**Calls** (9): [`invalid`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`hash_map_of`](clojure-interp-src-primitives_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `keyword_arguments_coerce_lists_and_keep_other_values` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L94))  

### `lookup`

**fn** · `pub(in ::destructure)` · [lines 247–249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L247-L249)

```rust
fn lookup(map: &Value, key: &Value) -> Option<Value>
```

The value at `key` in `map`, or `None` when the key is absent.

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `remaining`

**fn** · `pub(in ::destructure)` · [lines 252–257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L252-L257)

```rust
fn remaining(items: &[Value], index: usize) -> Value
```

The remaining items after `index`, as a list, or nil when none remain.

**Calls** (3): [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs)  

### `ParameterPatterns`

**struct** · `pub(crate)` · [lines 264–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L264-L266)

```rust
pub(crate) struct ParameterPatterns
```

Rewrites destructured `fn` parameters into generated simple parameters.

Each pattern parameter is replaced by a generated name; `Self::wrap` then
destructures every generated name in a `let*` around the method body.

**Used by** (2): `(top level)` in [destructure.rs](clojure-interp-src-destructure_rs) ([L268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L268)), `parse_method` in [lib.rs](clojure-interp-src-lib_rs) ([L820](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L820))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `parameter_patterns_wrap_only_when_a_pattern_was_seen` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L113))  

| Member | Description |
| --- | --- |
| `bindings` | — |

### `ParameterPatterns::name`

**method** · `pub(crate)` · in `impl ParameterPatterns` · [lines 273–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L273-L281)

```rust
pub(crate) fn name(&mut self, param: &SForm) -> String
```

Returns the parameter name for `param`, recording it when it is a pattern.

INVARIANT: generated names contain a space, so no symbol the reader
produces can capture or shadow them.

**Calls** (7): [`simple_name`](clojure-interp-src-destructure_rs), [`Spanned`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `ParameterPatterns::wrap`

**method** · `pub(crate)` · in `impl ParameterPatterns` · [lines 284–294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L284-L294)

```rust
pub(crate) fn wrap(self, body: &[SForm], span: Span) -> Vec<SForm>
```

Returns `body`, wrapped in a destructuring `let*` when a pattern was recorded.

**Used by** (1): `parse_method` in [lib.rs](clojure-interp-src-lib_rs) ([L836](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L836))  
**Calls** (6): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `parameter_patterns_wrap_only_when_a_pattern_was_seen` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L115))  

### `crate::Interp::bind_pattern`

**method** · `pub(crate)` · in `impl crate::Interp` · [lines 308–326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L308-L326)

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

**Used by** (3): `bind_vector` in [destructure.rs](clojure-interp-src-destructure_rs) ([L347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L347)), `bind_map` in [destructure.rs](clojure-interp-src-destructure_rs) ([L382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L382)), `sf_let` in [lib.rs](clojure-interp-src-lib_rs) ([L384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L384))  
**Calls** (7): [`invalid`](clojure-interp-src-destructure_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`child`](clojure-value-src-lib_rs)  

### `crate::Interp::bind_vector`

**method** · `pub(in ::destructure)` · in `impl crate::Interp` · [lines 330–356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L330-L356)

```rust
fn bind_vector(
    &mut self,
    items: &[SForm],
    value: Value,
    env: Option<Rc<Scope>>,
    span: Span,
) -> Bound
```

Binds a vector pattern to a sequential value: positional items (nil past the
end), the `&` rest and the `:as` whole.

**Calls** (10): [`bind_pattern`](clojure-interp-src-destructure_rs), [`invalid`](clojure-interp-src-destructure_rs), [`vector_elements`](clojure-interp-src-destructure_rs), [`seq_items`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`child`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `crate::Interp::bind_map`

**method** · `pub(in ::destructure)` · in `impl crate::Interp` · [lines 360–385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L360-L385)

```rust
fn bind_map(
    &mut self,
    entries: &[(SForm, SForm)],
    value: Value,
    env: Option<Rc<Scope>>,
    span: Span,
) -> Bound
```

Binds a map pattern. The value is first coerced from keyword arguments; `:as`
binds before the reads, and a missing key takes its `:or` default or nil.

**Calls** (11): [`Key`](clojure-interp-src-destructure_rs), [`bind_pattern`](clojure-interp-src-destructure_rs), [`default_for`](clojure-interp-src-destructure_rs), [`keyword_arguments`](clojure-interp-src-destructure_rs), [`map_pattern`](clojure-interp-src-destructure_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`child`](clojure-value-src-lib_rs)  

### `crate::Interp::default_for`

**method** · `pub(in ::destructure)` · in `impl crate::Interp` · [lines 388–400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L388-L400)

```rust
fn default_for(
    &mut self,
    target: &SForm,
    defaults: &[(String, &SForm)],
    env: &Option<Rc<Scope>>,
) -> Result<Value, Control>
```

Evaluates the `:or` default of a simple-symbol `target`, or returns nil.

**Used by** (1): `bind_map` in [destructure.rs](clojure-interp-src-destructure_rs) ([L380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L380))  
**Calls** (7): [`simple_name`](clojure-interp-src-destructure_rs), [`Control`](clojure-interp-src-lib_rs), [`find`](clojure-interp-src-pattern_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)
