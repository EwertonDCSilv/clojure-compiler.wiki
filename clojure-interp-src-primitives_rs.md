# `src/compiler/clojure-interp/src/primitives.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [primitives.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs) · **Language:** Rust · **Lines:** 766 · **Functions:** 35 (4 documented)

## Overview

Rust primitives installed into the bootstrap `clojure.core`.

This module owns operations that require host arithmetic, collection access,
printing, or constructors. Higher-level functions are evaluated from
`core.clj`. Primitive errors are Portuguese strings; the interpreter adds the
source call-site when it converts them to `EvalError`.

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

### `num_val`

**fn** · `pub(in ::primitives)` · [lines 27–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L27-L32)

```rust
fn num_val(n: Num) -> Value
```

*undocumented.*

### `to_f`

**fn** · `pub(in ::primitives)` · [lines 34–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L34-L39)

```rust
fn to_f(n: Num) -> f64
```

*undocumented.*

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

### `install`

**fn** · `pub(crate)` · [lines 49–389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L49-L389)

```rust
pub(crate) fn install(it: &mut Interp)
```

*undocumented.*

### `one`

**fn** · `pub(in ::primitives)` · [lines 393–395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L393-L395)

```rust
fn one(a: &[Value]) -> Result<&Value, String>
```

*undocumented.*

### `two`

**fn** · `pub(in ::primitives)` · [lines 396–402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L396-L402)

```rust
fn two(a: &[Value]) -> Result<(), String>
```

*undocumented.*

### `int1`

**fn** · `pub(in ::primitives)` · [lines 403–408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L403-L408)

```rust
fn int1(a: &[Value]) -> Result<i64, String>
```

*undocumented.*

### `add`

**fn** · `pub(in ::primitives)` · [lines 412–417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L412-L417)

```rust
fn add(a: Num, b: Num) -> Result<Num, String>
```

*undocumented.*

### `sub`

**fn** · `pub(in ::primitives)` · [lines 418–423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L418-L423)

```rust
fn sub(a: Num, b: Num) -> Result<Num, String>
```

*undocumented.*

### `mul`

**fn** · `pub(in ::primitives)` · [lines 424–429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L424-L429)

```rust
fn mul(a: Num, b: Num) -> Result<Num, String>
```

*undocumented.*

### `div`

**fn** · `pub(in ::primitives)` · [lines 430–444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L430-L444)

```rust
fn div(a: Num, b: Num) -> Result<Num, String>
```

*undocumented.*

### `neg`

**fn** · `pub(in ::primitives)` · [lines 445–450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L445-L450)

```rust
fn neg(a: Num) -> Num
```

*undocumented.*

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

### `int_binop`

**fn** · `pub(in ::primitives)` · [lines 464–471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L464-L471)

```rust
fn int_binop(a: &[Value], op: fn(i64, i64) -> Result<i64, String>) -> Result<Value, String>
```

*undocumented.*

### `fold_cmp`

**fn** · `pub(in ::primitives)` · [lines 473–490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L473-L490)

```rust
fn fold_cmp(a: &[Value], want_max: bool) -> Result<Value, String>
```

*undocumented.*

### `num_chain`

**fn** · `pub(in ::primitives)` · [lines 492–502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L492-L502)

```rust
fn num_chain(a: &[Value], pred: fn(std::cmp::Ordering) -> bool) -> Result<Value, String>
```

*undocumented.*

### `all_eq`

**fn** · `pub(in ::primitives)` · [lines 504–506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L504-L506)

```rust
fn all_eq(a: &[Value]) -> bool
```

*undocumented.*

### `is_empty`

**fn** · `pub(in ::primitives)` · [lines 510–520](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L510-L520)

```rust
fn is_empty(v: &Value) -> bool
```

*undocumented.*

### `count`

**fn** · `pub(in ::primitives)` · [lines 522–532](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L522-L532)

```rust
fn count(v: &Value) -> usize
```

*undocumented.*

### `first`

**fn** · `pub(in ::primitives)` · [lines 534–542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L534-L542)

```rust
fn first(v: &Value) -> Value
```

*undocumented.*

### `rest`

**fn** · `pub(in ::primitives)` · [lines 544–553](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L544-L553)

```rust
fn rest(v: &Value) -> Value
```

*undocumented.*

### `cons`

**fn** · `pub(in ::primitives)` · [lines 555–567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L555-L567)

```rust
fn cons(x: Value, coll: &Value) -> Value
```

*undocumented.*

### `conj`

**fn** · `pub(in ::primitives)` · [lines 569–603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L569-L603)

```rust
fn conj(coll: Value, x: Value) -> Value
```

*undocumented.*

### `nth`

**fn** · `pub(in ::primitives)` · [lines 605–618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L605-L618)

```rust
fn nth(v: &Value, idx: i64, default: Option<Value>) -> Result<Value, String>
```

*undocumented.*

### `get`

**fn** · `pub(crate)` · [lines 621–641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L621-L641)

```rust
pub(crate) fn get(coll: &Value, key: &Value) -> Value
```

Performs bootstrap lookup by map key, vector index, or set member.

### `dissoc`

**fn** · `pub(in ::primitives)` · [lines 644–662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L644-L662)

```rust
fn dissoc(a: &[Value]) -> Result<Value, String>
```

`(dissoc m & ks)`: `m` without the keys `ks`; nil stays nil.

### `hash_map_of`

**fn** · `pub(crate)` · [lines 667–673](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L667-L673)

```rust
pub(crate) fn hash_map_of(items: &[Value]) -> Value
```

Builds a map from alternating keys and values; a later key wins.

A trailing key without a value is ignored; callers check the length.

### `contains`

**fn** · `pub(crate)` · [lines 676–683](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L676-L683)

```rust
pub(crate) fn contains(coll: &Value, key: &Value) -> bool
```

Whether `key` is present in a map or set, or is a valid vector index.

### `assoc_into`

**fn** · `pub(in ::primitives)` · [lines 685–691](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L685-L691)

```rust
fn assoc_into(pairs: &mut Vec<(Value, Value)>, k: Value, v: Value)
```

*undocumented.*

### `assoc`

**fn** · `pub(in ::primitives)` · [lines 693–724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L693-L724)

```rust
fn assoc(a: &[Value]) -> Result<Value, String>
```

*undocumented.*

### `range`

**fn** · `pub(in ::primitives)` · [lines 726–743](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L726-L743)

```rust
fn range(a: &[Value]) -> Result<Value, String>
```

*undocumented.*

### `int_of`

**fn** · `pub(in ::primitives)` · [lines 745–750](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L745-L750)

```rust
fn int_of(v: &Value) -> Result<i64, String>
```

*undocumented.*

### `seq_or_err`

**fn** · `pub(in ::primitives)` · [lines 752–754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L752-L754)

```rust
fn seq_or_err(v: &Value) -> Result<Vec<Value>, String>
```

*undocumented.*

### `seq_items_opt`

**fn** · `pub(in ::primitives)` · [lines 756–765](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L756-L765)

```rust
fn seq_items_opt(v: &Value) -> Option<Vec<Value>>
```

*undocumented.*
