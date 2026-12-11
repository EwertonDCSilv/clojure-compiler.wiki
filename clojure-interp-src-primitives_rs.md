# `src/compiler/clojure-interp/src/primitives.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [primitives.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs) · **Language:** Rust · **Lines:** 797 · **Functions:** 35 (35 documented)

## Overview

Rust primitives installed into the bootstrap `clojure.core`.

This module owns operations that require host arithmetic, collection access,
printing, or constructors. Higher-level functions are evaluated from
`core.clj`. Primitive errors are Portuguese strings; the interpreter adds the
source call-site when it converts them to `EvalError`.

## At a glance

- **Defines:** 1 enum, 35 fn
- **Used by:** [destructure.rs](clojure-interp-src-destructure_rs) (1)
- **Depends on:** [lib.rs](clojure-value-src-lib_rs) (63), [lib.rs](clojure-span-src-lib_rs) (17), [lib.rs](clojure-interp-src-lib_rs) (2), [pattern.rs](clojure-interp-src-pattern_rs) (2), [strings.rs](clojure-interp-src-strings_rs) (2), [lib.rs](clojure-syntax-src-lib_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L14) | enum | `Num` | Internal numeric classification for mixed integer/float arithmetic. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L20) | fn | `as_num` | Numeric view of `v`, or an `esperava número` error. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L29) | fn | `num_val` | Value of a numeric result. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L37) | fn | `to_f` | `n` as a double. |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L45) | fn | `install_fn` | Defines the native `name` in `it`. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L54) | fn | `install` | Installs the arithmetic, comparison, collection, printing and `range` natives. |
| [399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L399) | fn | `one` | The first argument, or an error when there is none. |
| [403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L403) | fn | `two` | Error unless there are at least two arguments. |
| [411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L411) | fn | `int1` | The first argument as an integer. |
| [421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L421) | fn | `add` | Sum with checked integer overflow; a double operand gives a double. |
| [428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L428) | fn | `sub` | Difference, with the overflow and promotion rules of `add`. |
| [435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L435) | fn | `mul` | Product, with the overflow and promotion rules of `add`. |
| [442](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L442) | fn | `div` | Quotient; inexact integer division fails, since ratios are unsupported. |
| [458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L458) | fn | `neg` | Negation. |
| [466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L466) | fn | `fold_arith` | Folds `op` over the arguments from `init`. |
| [479](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L479) | fn | `int_binop` | Applies `op` to the first two arguments, which must be integers. |
| [489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L489) | fn | `fold_cmp` | `max` or `min`: compares as doubles and returns the winning operand unchanged. |
| [509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L509) | fn | `num_chain` | Whether `pred` holds for each adjacent pair, compared as doubles; NaN fails. |
| [522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L522) | fn | `all_eq` | Whether all arguments are equal. |
| [529](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L529) | fn | `is_empty` | Whether `v` is nil or an empty collection or string. |
| [542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L542) | fn | `count` | Item count, or character count of a string; 0 for nil and non-collections. |
| [555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L555) | fn | `first` | First item of a list, vector, set or string; nil otherwise, maps included. |
| [566](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L566) | fn | `rest` | The items after the first, as a list. |
| [578](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L578) | fn | `cons` | A list of `x` followed by the items of `coll`. |
| [593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L593) | fn | `conj` | Adds `x` at the list front, vector end, set (if absent) or map (entry or map). |
| [630](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L630) | fn | `nth` | Item `idx` of a vector, list or string, else `default` or an error. |
| [646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L646) | fn | `get` | Performs bootstrap lookup by map key, vector index, or set member. |
| [669](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L669) | fn | `dissoc` | `(dissoc m & ks)`: `m` without the keys `ks`; nil stays nil. |
| [692](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L692) | fn | `hash_map_of` | Builds a map from alternating keys and values; a later key wins. |
| [701](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L701) | fn | `contains` | Whether `key` is present in a map or set, or is a valid vector index. |
| [711](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L711) | fn | `assoc_into` | Replaces the value of `k`, or appends the pair. |
| [720](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L720) | fn | `assoc` | `assoc` on a map or nil by key, or on a vector by index up to its count. |
| [754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L754) | fn | `range` | Eager `range` as a list; the infinite form is unsupported. |
| [774](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L774) | fn | `int_of` | `v` as an integer. |
| [782](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L782) | fn | `seq_or_err` | Items of a seqable value, or a `não é sequenciável` error. |
| [787](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L787) | fn | `seq_items_opt` | Items of nil, a list, vector, set or string; None otherwise. |

## Items

### `Num`

**enum** · `pub(in ::primitives)` · [lines 14–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L14-L17)

```rust
enum Num
```

Internal numeric classification for mixed integer/float arithmetic.

**Used by** (10): `as_num` in [primitives.rs](clojure-interp-src-primitives_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L20)), `num_val` in [primitives.rs](clojure-interp-src-primitives_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L29)), `to_f` in [primitives.rs](clojure-interp-src-primitives_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L37)), `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L56)), `add` in [primitives.rs](clojure-interp-src-primitives_rs) ([L421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L421)), `sub` in [primitives.rs](clojure-interp-src-primitives_rs) ([L428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L428)), `mul` in [primitives.rs](clojure-interp-src-primitives_rs) ([L435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L435)), `div` in [primitives.rs](clojure-interp-src-primitives_rs) ([L442](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L442)), `neg` in [primitives.rs](clojure-interp-src-primitives_rs) ([L458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L458)), `fold_arith` in [primitives.rs](clojure-interp-src-primitives_rs) ([L468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L468))  

| Member | Description |
| --- | --- |
| `I` | — |
| `F` | — |

### `as_num`

**fn** · `pub(in ::primitives)` · [lines 20–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L20-L26)

```rust
fn as_num(v: &Value) -> Result<Num, String>
```

Numeric view of `v`, or an `esperava número` error.

**Used by** (4): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L60)), `fold_arith` in [primitives.rs](clojure-interp-src-primitives_rs) ([L473](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L473)), `fold_cmp` in [primitives.rs](clojure-interp-src-primitives_rs) ([L493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L493)), `num_chain` in [primitives.rs](clojure-interp-src-primitives_rs) ([L511](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L511))  
**Calls** (3): [`Num`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `num_val`

**fn** · `pub(in ::primitives)` · [lines 29–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L29-L34)

```rust
fn num_val(n: Num) -> Value
```

Value of a numeric result.

**Used by** (3): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L60)), `fold_arith` in [primitives.rs](clojure-interp-src-primitives_rs) ([L475](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L475)), `fold_cmp` in [primitives.rs](clojure-interp-src-primitives_rs) ([L505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L505))  
**Calls** (2): [`Num`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs)  

### `to_f`

**fn** · `pub(in ::primitives)` · [lines 37–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L37-L42)

```rust
fn to_f(n: Num) -> f64
```

`n` as a double.

**Used by** (7): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L157)), `add` in [primitives.rs](clojure-interp-src-primitives_rs) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L424)), `sub` in [primitives.rs](clojure-interp-src-primitives_rs) ([L431](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L431)), `mul` in [primitives.rs](clojure-interp-src-primitives_rs) ([L438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L438)), `div` in [primitives.rs](clojure-interp-src-primitives_rs) ([L454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L454)), `fold_cmp` in [primitives.rs](clojure-interp-src-primitives_rs) ([L497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L497)), `num_chain` in [primitives.rs](clojure-interp-src-primitives_rs) ([L511](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L511))  
**Calls** (1): [`Num`](clojure-interp-src-primitives_rs)  

### `install_fn`

**fn** · `pub(in ::primitives)` · [lines 45–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L45-L51)

```rust
fn install_fn(
    it: &mut Interp,
    name: &'static str,
    f: impl Fn(&[Value]) -> Result<Value, String> + 'static,
)
```

Defines the native `name` in `it`.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L56))  
**Calls** (4): [`Interp`](clojure-interp-src-lib_rs), [`Native`](clojure-interp-src-strings_rs), [`NativeFn`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `install`

**fn** · `pub(crate)` · [lines 54–394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L54-L394)

```rust
pub(crate) fn install(it: &mut Interp)
```

Installs the arithmetic, comparison, collection, printing and `range` natives.

**Calls** (38): [`Interp`](clojure-interp-src-lib_rs), [`Num`](clojure-interp-src-primitives_rs), [`all_eq`](clojure-interp-src-primitives_rs), [`as_num`](clojure-interp-src-primitives_rs), [`assoc`](clojure-interp-src-primitives_rs), [`conj`](clojure-interp-src-primitives_rs), [`dissoc`](clojure-interp-src-primitives_rs), [`div`](clojure-interp-src-primitives_rs), [`first`](clojure-interp-src-primitives_rs), [`fold_arith`](clojure-interp-src-primitives_rs), [`fold_cmp`](clojure-interp-src-primitives_rs), [`hash_map_of`](clojure-interp-src-primitives_rs), [`install_fn`](clojure-interp-src-primitives_rs), [`int1`](clojure-interp-src-primitives_rs), [`int_binop`](clojure-interp-src-primitives_rs), [`neg`](clojure-interp-src-primitives_rs), [`num_chain`](clojure-interp-src-primitives_rs), [`num_val`](clojure-interp-src-primitives_rs), [`range`](clojure-interp-src-primitives_rs), [`rest`](clojure-interp-src-primitives_rs) and 18 more  

### `one`

**fn** · `pub(in ::primitives)` · [lines 399–401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L399-L401)

```rust
fn one(a: &[Value]) -> Result<&Value, String>
```

The first argument, or an error when there is none.

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `two`

**fn** · `pub(in ::primitives)` · [lines 403–409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L403-L409)

```rust
fn two(a: &[Value]) -> Result<(), String>
```

Error unless there are at least two arguments.

**Used by** (2): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L298)), `int_binop` in [primitives.rs](clojure-interp-src-primitives_rs) ([L480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L480))  
**Calls** (2): [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `int1`

**fn** · `pub(in ::primitives)` · [lines 411–416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L411-L416)

```rust
fn int1(a: &[Value]) -> Result<i64, String>
```

The first argument as an integer.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L162))  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `add`

**fn** · `pub(in ::primitives)` · [lines 421–426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L421-L426)

```rust
fn add(a: Num, b: Num) -> Result<Num, String>
```

Sum with checked integer overflow; a double operand gives a double.

**Calls** (2): [`Num`](clojure-interp-src-primitives_rs), [`to_f`](clojure-interp-src-primitives_rs)  

### `sub`

**fn** · `pub(in ::primitives)` · [lines 428–433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L428-L433)

```rust
fn sub(a: Num, b: Num) -> Result<Num, String>
```

Difference, with the overflow and promotion rules of `add`.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L64))  
**Calls** (2): [`Num`](clojure-interp-src-primitives_rs), [`to_f`](clojure-interp-src-primitives_rs)  

### `mul`

**fn** · `pub(in ::primitives)` · [lines 435–440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L435-L440)

```rust
fn mul(a: Num, b: Num) -> Result<Num, String>
```

Product, with the overflow and promotion rules of `add`.

**Calls** (2): [`Num`](clojure-interp-src-primitives_rs), [`to_f`](clojure-interp-src-primitives_rs)  

### `div`

**fn** · `pub(in ::primitives)` · [lines 442–456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L442-L456)

```rust
fn div(a: Num, b: Num) -> Result<Num, String>
```

Quotient; inexact integer division fails, since ratios are unsupported.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L75))  
**Calls** (2): [`Num`](clojure-interp-src-primitives_rs), [`to_f`](clojure-interp-src-primitives_rs)  

### `neg`

**fn** · `pub(in ::primitives)` · [lines 458–463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L458-L463)

```rust
fn neg(a: Num) -> Num
```

Negation.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L60))  
**Calls** (1): [`Num`](clojure-interp-src-primitives_rs)  

### `fold_arith`

**fn** · `pub(in ::primitives)` · [lines 466–476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L466-L476)

```rust
fn fold_arith(
    a: &[Value],
    init: Num,
    op: fn(Num, Num) -> Result<Num, String>,
) -> Result<Value, String>
```

Folds `op` over the arguments from `init`.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L56))  
**Calls** (4): [`Num`](clojure-interp-src-primitives_rs), [`as_num`](clojure-interp-src-primitives_rs), [`num_val`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs)  

### `int_binop`

**fn** · `pub(in ::primitives)` · [lines 479–486](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L479-L486)

```rust
fn int_binop(a: &[Value], op: fn(i64, i64) -> Result<i64, String>) -> Result<Value, String>
```

Applies `op` to the first two arguments, which must be integers.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L86))  
**Calls** (2): [`two`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs)  

### `fold_cmp`

**fn** · `pub(in ::primitives)` · [lines 489–506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L489-L506)

```rust
fn fold_cmp(a: &[Value], want_max: bool) -> Result<Value, String>
```

`max` or `min`: compares as doubles and returns the winning operand unchanged.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L112))  
**Calls** (4): [`as_num`](clojure-interp-src-primitives_rs), [`num_val`](clojure-interp-src-primitives_rs), [`to_f`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs)  

### `num_chain`

**fn** · `pub(in ::primitives)` · [lines 509–519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L509-L519)

```rust
fn num_chain(a: &[Value], pred: fn(std::cmp::Ordering) -> bool) -> Result<Value, String>
```

Whether `pred` holds for each adjacent pair, compared as doubles; NaN fails.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L123))  
**Calls** (3): [`as_num`](clojure-interp-src-primitives_rs), [`to_f`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs)  

### `all_eq`

**fn** · `pub(in ::primitives)` · [lines 522–524](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L522-L524)

```rust
fn all_eq(a: &[Value]) -> bool
```

Whether all arguments are equal.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L120))  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `is_empty`

**fn** · `pub(in ::primitives)` · [lines 529–539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L529-L539)

```rust
fn is_empty(v: &Value) -> bool
```

Whether `v` is nil or an empty collection or string.

**Calls** (2): [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `count`

**fn** · `pub(in ::primitives)` · [lines 542–552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L542-L552)

```rust
fn count(v: &Value) -> usize
```

Item count, or character count of a string; 0 for nil and non-collections.

**Calls** (3): [`len`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `first`

**fn** · `pub(in ::primitives)` · [lines 555–563](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L555-L563)

```rust
fn first(v: &Value) -> Value
```

First item of a list, vector, set or string; nil otherwise, maps included.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L315))  
**Calls** (4): [`map`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `rest`

**fn** · `pub(in ::primitives)` · [lines 566–575](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L566-L575)

```rust
fn rest(v: &Value) -> Value
```

The items after the first, as a list.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L316))  
**Calls** (5): [`map`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `cons`

**fn** · `pub(in ::primitives)` · [lines 578–590](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L578-L590)

```rust
fn cons(x: Value, coll: &Value) -> Value
```

A list of `x` followed by the items of `coll`.

**Calls** (5): [`seq_items_opt`](clojure-interp-src-primitives_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`empty`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs)  

### `conj`

**fn** · `pub(in ::primitives)` · [lines 593–627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L593-L627)

```rust
fn conj(coll: Value, x: Value) -> Value
```

Adds `x` at the list front, vector end, set (if absent) or map (entry or map).

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L325](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L325))  
**Calls** (7): [`assoc_into`](clojure-interp-src-primitives_rs), [`as_ref`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`empty`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `nth`

**fn** · `pub(in ::primitives)` · [lines 630–643](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L630-L643)

```rust
fn nth(v: &Value, idx: i64, default: Option<Value>) -> Result<Value, String>
```

Item `idx` of a vector, list or string, else `default` or an error.

**Calls** (4): [`map`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `get`

**fn** · `pub(crate)` · [lines 646–666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L646-L666)

```rust
pub(crate) fn get(coll: &Value, key: &Value) -> Value
```

Performs bootstrap lookup by map key, vector index, or set member.

**Calls** (4): [`find`](clojure-interp-src-pattern_rs), [`map`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `dissoc`

**fn** · `pub(in ::primitives)` · [lines 669–687](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L669-L687)

```rust
fn dissoc(a: &[Value]) -> Result<Value, String>
```

`(dissoc m & ks)`: `m` without the keys `ks`; nil stays nil.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L310))  
**Calls** (3): [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `hash_map_of`

**fn** · `pub(crate)` · [lines 692–698](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L692-L698)

```rust
pub(crate) fn hash_map_of(items: &[Value]) -> Value
```

Builds a map from alternating keys and values; a later key wins.

A trailing key without a value is ignored; callers check the length.

**Used by** (2): `keyword_arguments` in [destructure.rs](clojure-interp-src-destructure_rs) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L242)), `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L286))  
**Calls** (2): [`assoc_into`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs)  

### `contains`

**fn** · `pub(crate)` · [lines 701–708](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L701-L708)

```rust
pub(crate) fn contains(coll: &Value, key: &Value) -> bool
```

Whether `key` is present in a map or set, or is a valid vector index.

**Calls** (3): [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `assoc_into`

**fn** · `pub(in ::primitives)` · [lines 711–717](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L711-L717)

```rust
fn assoc_into(pairs: &mut Vec<(Value, Value)>, k: Value, v: Value)
```

Replaces the value of `k`, or appends the pair.

**Used by** (3): `conj` in [primitives.rs](clojure-interp-src-primitives_rs) ([L614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L614)), `hash_map_of` in [primitives.rs](clojure-interp-src-primitives_rs) ([L695](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L695)), `assoc` in [primitives.rs](clojure-interp-src-primitives_rs) ([L728](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L728))  
**Calls** (2): [`find`](clojure-interp-src-pattern_rs), [`Value`](clojure-value-src-lib_rs)  

### `assoc`

**fn** · `pub(in ::primitives)` · [lines 720–751](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L720-L751)

```rust
fn assoc(a: &[Value]) -> Result<Value, String>
```

`assoc` on a map or nil by key, or on a vector by index up to its count.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L350))  
**Calls** (5): [`assoc_into`](clojure-interp-src-primitives_rs), [`as_ref`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `range`

**fn** · `pub(in ::primitives)` · [lines 754–771](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L754-L771)

```rust
fn range(a: &[Value]) -> Result<Value, String>
```

Eager `range` as a list; the infinite form is unsupported.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L393))  
**Calls** (5): [`int_of`](clojure-interp-src-primitives_rs), [`len`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs)  

### `int_of`

**fn** · `pub(in ::primitives)` · [lines 774–779](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L774-L779)

```rust
fn int_of(v: &Value) -> Result<i64, String>
```

`v` as an integer.

**Used by** (1): `range` in [primitives.rs](clojure-interp-src-primitives_rs) ([L757](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L757))  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `seq_or_err`

**fn** · `pub(in ::primitives)` · [lines 782–784](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L782-L784)

```rust
fn seq_or_err(v: &Value) -> Result<Vec<Value>, String>
```

Items of a seqable value, or a `não é sequenciável` error.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L255))  
**Calls** (3): [`seq_items_opt`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `seq_items_opt`

**fn** · `pub(in ::primitives)` · [lines 787–796](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L787-L796)

```rust
fn seq_items_opt(v: &Value) -> Option<Vec<Value>>
```

Items of nil, a list, vector, set or string; None otherwise.

**Used by** (2): `cons` in [primitives.rs](clojure-interp-src-primitives_rs) ([L584](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L584)), `seq_or_err` in [primitives.rs](clojure-interp-src-primitives_rs) ([L783](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L783))  
**Calls** (5): [`as_ref`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)
