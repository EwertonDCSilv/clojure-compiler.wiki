# `src/compiler/clojure-interp/src/primitives.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [primitives.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs) · **Language:** Rust · **Lines:** 766 · **Functions:** 35 (4 documented)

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
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L14) | enum | `Num` | Internal numeric classification for mixed integer/float arithmetic. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L19) | fn | `as_num` | *undocumented* |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L27) | fn | `num_val` | *undocumented* |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L34) | fn | `to_f` | *undocumented* |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L41) | fn | `install_fn` | *undocumented* |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L49) | fn | `install` | *undocumented* |
| [393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L393) | fn | `one` | *undocumented* |
| [396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L396) | fn | `two` | *undocumented* |
| [403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L403) | fn | `int1` | *undocumented* |
| [412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L412) | fn | `add` | *undocumented* |
| [418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L418) | fn | `sub` | *undocumented* |
| [424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L424) | fn | `mul` | *undocumented* |
| [430](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L430) | fn | `div` | *undocumented* |
| [445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L445) | fn | `neg` | *undocumented* |
| [452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L452) | fn | `fold_arith` | *undocumented* |
| [464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L464) | fn | `int_binop` | *undocumented* |
| [473](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L473) | fn | `fold_cmp` | *undocumented* |
| [492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L492) | fn | `num_chain` | *undocumented* |
| [504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L504) | fn | `all_eq` | *undocumented* |
| [510](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L510) | fn | `is_empty` | *undocumented* |
| [522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L522) | fn | `count` | *undocumented* |
| [534](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L534) | fn | `first` | *undocumented* |
| [544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L544) | fn | `rest` | *undocumented* |
| [555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L555) | fn | `cons` | *undocumented* |
| [569](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L569) | fn | `conj` | *undocumented* |
| [605](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L605) | fn | `nth` | *undocumented* |
| [621](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L621) | fn | `get` | Performs bootstrap lookup by map key, vector index, or set member. |
| [644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L644) | fn | `dissoc` | `(dissoc m & ks)`: `m` without the keys `ks`; nil stays nil. |
| [667](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L667) | fn | `hash_map_of` | Builds a map from alternating keys and values; a later key wins. |
| [676](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L676) | fn | `contains` | Whether `key` is present in a map or set, or is a valid vector index. |
| [685](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L685) | fn | `assoc_into` | *undocumented* |
| [693](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L693) | fn | `assoc` | *undocumented* |
| [726](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L726) | fn | `range` | *undocumented* |
| [745](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L745) | fn | `int_of` | *undocumented* |
| [752](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L752) | fn | `seq_or_err` | *undocumented* |
| [756](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L756) | fn | `seq_items_opt` | *undocumented* |

## Items

### `Num`

**enum** · `pub(in ::primitives)` · [lines 14–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L14-L17)

```rust
enum Num
```

Internal numeric classification for mixed integer/float arithmetic.

**Used by** (10): `as_num` in [primitives.rs](clojure-interp-src-primitives_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L19)), `num_val` in [primitives.rs](clojure-interp-src-primitives_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L27)), `to_f` in [primitives.rs](clojure-interp-src-primitives_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L34)), `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L51)), `add` in [primitives.rs](clojure-interp-src-primitives_rs) ([L412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L412)), `sub` in [primitives.rs](clojure-interp-src-primitives_rs) ([L418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L418)), `mul` in [primitives.rs](clojure-interp-src-primitives_rs) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L424)), `div` in [primitives.rs](clojure-interp-src-primitives_rs) ([L430](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L430)), `neg` in [primitives.rs](clojure-interp-src-primitives_rs) ([L445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L445)), `fold_arith` in [primitives.rs](clojure-interp-src-primitives_rs) ([L454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L454))  

| Member | Description |
| --- | --- |
| `I` | — |
| `F` | — |

### `as_num`

**fn** · `pub(in ::primitives)` · [lines 19–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L19-L25)

```rust
fn as_num(v: &Value) -> Result<Num, String>
```

*undocumented.*

**Used by** (4): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L55)), `fold_arith` in [primitives.rs](clojure-interp-src-primitives_rs) ([L459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L459)), `fold_cmp` in [primitives.rs](clojure-interp-src-primitives_rs) ([L477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L477)), `num_chain` in [primitives.rs](clojure-interp-src-primitives_rs) ([L494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L494))  
**Calls** (3): [`Num`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `num_val`

**fn** · `pub(in ::primitives)` · [lines 27–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L27-L32)

```rust
fn num_val(n: Num) -> Value
```

*undocumented.*

**Used by** (3): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L55)), `fold_arith` in [primitives.rs](clojure-interp-src-primitives_rs) ([L461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L461)), `fold_cmp` in [primitives.rs](clojure-interp-src-primitives_rs) ([L489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L489))  
**Calls** (2): [`Num`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs)  

### `to_f`

**fn** · `pub(in ::primitives)` · [lines 34–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L34-L39)

```rust
fn to_f(n: Num) -> f64
```

*undocumented.*

**Used by** (7): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L152)), `add` in [primitives.rs](clojure-interp-src-primitives_rs) ([L415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L415)), `sub` in [primitives.rs](clojure-interp-src-primitives_rs) ([L421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L421)), `mul` in [primitives.rs](clojure-interp-src-primitives_rs) ([L427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L427)), `div` in [primitives.rs](clojure-interp-src-primitives_rs) ([L442](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L442)), `fold_cmp` in [primitives.rs](clojure-interp-src-primitives_rs) ([L481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L481)), `num_chain` in [primitives.rs](clojure-interp-src-primitives_rs) ([L494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L494))  
**Calls** (1): [`Num`](clojure-interp-src-primitives_rs)  

### `install_fn`

**fn** · `pub(in ::primitives)` · [lines 41–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L41-L47)

```rust
fn install_fn(
    it: &mut Interp,
    name: &'static str,
    f: impl Fn(&[Value]) -> Result<Value, String> + 'static,
)
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L51))  
**Calls** (4): [`Interp`](clojure-interp-src-lib_rs), [`Native`](clojure-interp-src-strings_rs), [`NativeFn`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `install`

**fn** · `pub(crate)` · [lines 49–389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L49-L389)

```rust
pub(crate) fn install(it: &mut Interp)
```

*undocumented.*

**Calls** (38): [`Interp`](clojure-interp-src-lib_rs), [`Num`](clojure-interp-src-primitives_rs), [`all_eq`](clojure-interp-src-primitives_rs), [`as_num`](clojure-interp-src-primitives_rs), [`assoc`](clojure-interp-src-primitives_rs), [`conj`](clojure-interp-src-primitives_rs), [`dissoc`](clojure-interp-src-primitives_rs), [`div`](clojure-interp-src-primitives_rs), [`first`](clojure-interp-src-primitives_rs), [`fold_arith`](clojure-interp-src-primitives_rs), [`fold_cmp`](clojure-interp-src-primitives_rs), [`hash_map_of`](clojure-interp-src-primitives_rs), [`install_fn`](clojure-interp-src-primitives_rs), [`int1`](clojure-interp-src-primitives_rs), [`int_binop`](clojure-interp-src-primitives_rs), [`neg`](clojure-interp-src-primitives_rs), [`num_chain`](clojure-interp-src-primitives_rs), [`num_val`](clojure-interp-src-primitives_rs), [`range`](clojure-interp-src-primitives_rs), [`rest`](clojure-interp-src-primitives_rs) and 18 more  

### `one`

**fn** · `pub(in ::primitives)` · [lines 393–395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L393-L395)

```rust
fn one(a: &[Value]) -> Result<&Value, String>
```

*undocumented.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `two`

**fn** · `pub(in ::primitives)` · [lines 396–402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L396-L402)

```rust
fn two(a: &[Value]) -> Result<(), String>
```

*undocumented.*

**Used by** (2): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L293)), `int_binop` in [primitives.rs](clojure-interp-src-primitives_rs) ([L465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L465))  
**Calls** (2): [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `int1`

**fn** · `pub(in ::primitives)` · [lines 403–408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L403-L408)

```rust
fn int1(a: &[Value]) -> Result<i64, String>
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L157))  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `add`

**fn** · `pub(in ::primitives)` · [lines 412–417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L412-L417)

```rust
fn add(a: Num, b: Num) -> Result<Num, String>
```

*undocumented.*

**Calls** (2): [`Num`](clojure-interp-src-primitives_rs), [`to_f`](clojure-interp-src-primitives_rs)  

### `sub`

**fn** · `pub(in ::primitives)` · [lines 418–423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L418-L423)

```rust
fn sub(a: Num, b: Num) -> Result<Num, String>
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L59))  
**Calls** (2): [`Num`](clojure-interp-src-primitives_rs), [`to_f`](clojure-interp-src-primitives_rs)  

### `mul`

**fn** · `pub(in ::primitives)` · [lines 424–429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L424-L429)

```rust
fn mul(a: Num, b: Num) -> Result<Num, String>
```

*undocumented.*

**Calls** (2): [`Num`](clojure-interp-src-primitives_rs), [`to_f`](clojure-interp-src-primitives_rs)  

### `div`

**fn** · `pub(in ::primitives)` · [lines 430–444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L430-L444)

```rust
fn div(a: Num, b: Num) -> Result<Num, String>
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L70))  
**Calls** (2): [`Num`](clojure-interp-src-primitives_rs), [`to_f`](clojure-interp-src-primitives_rs)  

### `neg`

**fn** · `pub(in ::primitives)` · [lines 445–450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L445-L450)

```rust
fn neg(a: Num) -> Num
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L55))  
**Calls** (1): [`Num`](clojure-interp-src-primitives_rs)  

### `fold_arith`

**fn** · `pub(in ::primitives)` · [lines 452–462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L452-L462)

```rust
fn fold_arith(
    a: &[Value],
    init: Num,
    op: fn(Num, Num) -> Result<Num, String>,
) -> Result<Value, String>
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L51))  
**Calls** (4): [`Num`](clojure-interp-src-primitives_rs), [`as_num`](clojure-interp-src-primitives_rs), [`num_val`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs)  

### `int_binop`

**fn** · `pub(in ::primitives)` · [lines 464–471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L464-L471)

```rust
fn int_binop(a: &[Value], op: fn(i64, i64) -> Result<i64, String>) -> Result<Value, String>
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L81))  
**Calls** (2): [`two`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs)  

### `fold_cmp`

**fn** · `pub(in ::primitives)` · [lines 473–490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L473-L490)

```rust
fn fold_cmp(a: &[Value], want_max: bool) -> Result<Value, String>
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L107))  
**Calls** (4): [`as_num`](clojure-interp-src-primitives_rs), [`num_val`](clojure-interp-src-primitives_rs), [`to_f`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs)  

### `num_chain`

**fn** · `pub(in ::primitives)` · [lines 492–502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L492-L502)

```rust
fn num_chain(a: &[Value], pred: fn(std::cmp::Ordering) -> bool) -> Result<Value, String>
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L118))  
**Calls** (3): [`as_num`](clojure-interp-src-primitives_rs), [`to_f`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs)  

### `all_eq`

**fn** · `pub(in ::primitives)` · [lines 504–506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L504-L506)

```rust
fn all_eq(a: &[Value]) -> bool
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L115))  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `is_empty`

**fn** · `pub(in ::primitives)` · [lines 510–520](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L510-L520)

```rust
fn is_empty(v: &Value) -> bool
```

*undocumented.*

**Calls** (2): [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `count`

**fn** · `pub(in ::primitives)` · [lines 522–532](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L522-L532)

```rust
fn count(v: &Value) -> usize
```

*undocumented.*

**Calls** (3): [`len`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `first`

**fn** · `pub(in ::primitives)` · [lines 534–542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L534-L542)

```rust
fn first(v: &Value) -> Value
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L310))  
**Calls** (4): [`map`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `rest`

**fn** · `pub(in ::primitives)` · [lines 544–553](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L544-L553)

```rust
fn rest(v: &Value) -> Value
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L311))  
**Calls** (5): [`map`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `cons`

**fn** · `pub(in ::primitives)` · [lines 555–567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L555-L567)

```rust
fn cons(x: Value, coll: &Value) -> Value
```

*undocumented.*

**Calls** (5): [`seq_items_opt`](clojure-interp-src-primitives_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`empty`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs)  

### `conj`

**fn** · `pub(in ::primitives)` · [lines 569–603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L569-L603)

```rust
fn conj(coll: Value, x: Value) -> Value
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L320))  
**Calls** (7): [`assoc_into`](clojure-interp-src-primitives_rs), [`as_ref`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`empty`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `nth`

**fn** · `pub(in ::primitives)` · [lines 605–618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L605-L618)

```rust
fn nth(v: &Value, idx: i64, default: Option<Value>) -> Result<Value, String>
```

*undocumented.*

**Calls** (4): [`map`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `get`

**fn** · `pub(crate)` · [lines 621–641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L621-L641)

```rust
pub(crate) fn get(coll: &Value, key: &Value) -> Value
```

Performs bootstrap lookup by map key, vector index, or set member.

**Calls** (4): [`find`](clojure-interp-src-pattern_rs), [`map`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `dissoc`

**fn** · `pub(in ::primitives)` · [lines 644–662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L644-L662)

```rust
fn dissoc(a: &[Value]) -> Result<Value, String>
```

`(dissoc m & ks)`: `m` without the keys `ks`; nil stays nil.

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L305))  
**Calls** (3): [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `hash_map_of`

**fn** · `pub(crate)` · [lines 667–673](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L667-L673)

```rust
pub(crate) fn hash_map_of(items: &[Value]) -> Value
```

Builds a map from alternating keys and values; a later key wins.

A trailing key without a value is ignored; callers check the length.

**Used by** (2): `keyword_arguments` in [destructure.rs](clojure-interp-src-destructure_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L238)), `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L281))  
**Calls** (2): [`assoc_into`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs)  

### `contains`

**fn** · `pub(crate)` · [lines 676–683](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L676-L683)

```rust
pub(crate) fn contains(coll: &Value, key: &Value) -> bool
```

Whether `key` is present in a map or set, or is a valid vector index.

**Calls** (3): [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `assoc_into`

**fn** · `pub(in ::primitives)` · [lines 685–691](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L685-L691)

```rust
fn assoc_into(pairs: &mut Vec<(Value, Value)>, k: Value, v: Value)
```

*undocumented.*

**Used by** (3): `conj` in [primitives.rs](clojure-interp-src-primitives_rs) ([L590](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L590)), `hash_map_of` in [primitives.rs](clojure-interp-src-primitives_rs) ([L670](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L670)), `assoc` in [primitives.rs](clojure-interp-src-primitives_rs) ([L701](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L701))  
**Calls** (2): [`find`](clojure-interp-src-pattern_rs), [`Value`](clojure-value-src-lib_rs)  

### `assoc`

**fn** · `pub(in ::primitives)` · [lines 693–724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L693-L724)

```rust
fn assoc(a: &[Value]) -> Result<Value, String>
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L345))  
**Calls** (5): [`assoc_into`](clojure-interp-src-primitives_rs), [`as_ref`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `range`

**fn** · `pub(in ::primitives)` · [lines 726–743](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L726-L743)

```rust
fn range(a: &[Value]) -> Result<Value, String>
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L388))  
**Calls** (5): [`int_of`](clojure-interp-src-primitives_rs), [`len`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs)  

### `int_of`

**fn** · `pub(in ::primitives)` · [lines 745–750](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L745-L750)

```rust
fn int_of(v: &Value) -> Result<i64, String>
```

*undocumented.*

**Used by** (1): `range` in [primitives.rs](clojure-interp-src-primitives_rs) ([L729](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L729))  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `seq_or_err`

**fn** · `pub(in ::primitives)` · [lines 752–754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L752-L754)

```rust
fn seq_or_err(v: &Value) -> Result<Vec<Value>, String>
```

*undocumented.*

**Used by** (1): `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L250))  
**Calls** (3): [`seq_items_opt`](clojure-interp-src-primitives_rs), [`Value`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `seq_items_opt`

**fn** · `pub(in ::primitives)` · [lines 756–765](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L756-L765)

```rust
fn seq_items_opt(v: &Value) -> Option<Vec<Value>>
```

*undocumented.*

**Used by** (2): `cons` in [primitives.rs](clojure-interp-src-primitives_rs) ([L561](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L561)), `seq_or_err` in [primitives.rs](clojure-interp-src-primitives_rs) ([L753](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L753))  
**Calls** (5): [`as_ref`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)
