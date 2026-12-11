# `src/compiler/clojure-codegen/src/constants.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [constants.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs) · **Language:** Rust · **Lines:** 235 · **Functions:** 9 (8 documented)

## Overview

ABI tag constants shared with the C runtime, and collection of the
literal string/keyword constants a program references (materialized as
local object data by `compile_object_with_options_and_stats`).

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L10) | const | `NIL` | *undocumented* |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L11) | const | `FALSEV` | *undocumented* |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L12) | const | `TRUEV` | *undocumented* |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L13) | const | `T_VEC` | *undocumented* |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L16) | const | `MAP_TYPES` | ABI: map type tags `T_MAP`, `T_HMAP` and `T_SMAP` in runtime/00_types.c, the types `cljn_mapp` accepts. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L18) | const | `T_HOST` | ABI: host-object type tag `T_HOST` in runtime/00_types.c. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L23) | fn | `type_test_tags` | The object type tags an inline type-test primitive accepts, or `None` for a primitive that is not one (#484). |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L32) | const | `GC_STACK_CAP` | ABI: shadow-stack capacity in slots; matches `GC_STACK_CAP` in runtime/10_gc.c. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L33) | const | `CONST_CACHE_MAX` | *undocumented* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L35) | const | `PV_COUNT` | *undocumented* |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L36) | const | `PV_SHIFT` | *undocumented* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L37) | const | `PV_ROOT` | *undocumented* |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L38) | const | `PV_TAIL` | *undocumented* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L39) | const | `PV_TAILLEN` | *undocumented* |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L40) | const | `VNODE_SLOTS` | *undocumented* |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L42) | const | `FIX_MIN` | *undocumented* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L43) | const | `FIX_MAX` | *undocumented* |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L45) | const | `MAX_CODE_POINT` | Largest Unicode code point; character literals never exceed it. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L51) | fn | `char_immediate` | The tagged immediate of the character with code point `cp`, or `None` outside `0..=0x10FFFF` (#481). |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L58) | fn | `char_literal` | The immediate of `(char n)` when its single argument is a literal code point, which is how the analyzer lowers a `\c` literal; `None` sends the call to the run… |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L67) | const | `BYTE_TAG` | ABI: `BYTE_TAG` in runtime/00_types.c; `MK_BYTE(n)` is `((uint8_t)n << BYTE_PAYLOAD_SHIFT) \| BYTE_TAG`. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L69) | const | `BYTE_PAYLOAD_SHIFT` | ABI: payload shift of `MK_BYTE` in runtime/00_types.c. |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L75) | struct | `FixnumLiteralEquals` | The tagged immediates that Clojure `=` treats as equal to a fixnum literal (#652): the fixnum itself and, inside `-128..=127`, the Byte of the same value. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L89) | fn | `fixnum_literal_equals` | The values equal to the fixnum literal `n`, or `None` when `n` is outside the fixnum range. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L109) | const | `CALLBACK_ONLY_CORE_FNS` | Compiled-core functions that only call their function argument (#480). |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L119) | fn | `hides_function_argument` | Whether the direct callee `name` never exposes its function argument (#480). |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L125) | enum | `NamedKind` | The kind of a named literal that shares a constant-cache slot (#472). |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L141) | struct | `ConstSites` | Program-wide allocation of `cljn_const_cache` slots. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L149) | method | `ConstSites::fresh` | Reserves a fresh slot, or returns `None` when the cache is full. |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L160) | method | `ConstSites::named` | Returns the slot shared by every literal of `kind` spelled `name`, reserving it on first use; `None` when the cache is full. |
| [172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L172) | method | `ConstSites::function` | Returns the slot of the capture-free function value of the generated function `name`, shared by every use (#480); `None` when the cache is full. |
| [182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L182) | fn | `collect_strings` | *undocumented* |

## Items

### `NIL`

**const** · `pub(crate)` · [lines 10–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L10)

```rust
pub(crate) const NIL: i64
```

*undocumented.*

### `FALSEV`

**const** · `pub(crate)` · [lines 11–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L11)

```rust
pub(crate) const FALSEV: i64
```

*undocumented.*

### `TRUEV`

**const** · `pub(crate)` · [lines 12–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L12)

```rust
pub(crate) const TRUEV: i64
```

*undocumented.*

### `T_VEC`

**const** · `pub(crate)` · [lines 13–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L13)

```rust
pub(crate) const T_VEC: i64
```

*undocumented.*

### `MAP_TYPES`

**const** · `pub(crate)` · [lines 16–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L16)

```rust
pub(crate) const MAP_TYPES: [i64; 3]
```

ABI: map type tags `T_MAP`, `T_HMAP` and `T_SMAP` in runtime/00_types.c, the
types `cljn_mapp` accepts.

### `T_HOST`

**const** · `pub(crate)` · [lines 18–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L18)

```rust
pub(crate) const T_HOST: i64
```

ABI: host-object type tag `T_HOST` in runtime/00_types.c.

### `type_test_tags`

**fn** · `pub(crate)` · [lines 23–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L23-L30)

```rust
pub(crate) fn type_test_tags(prim: Prim) -> Option<&'static [i64]>
```

The object type tags an inline type-test primitive accepts, or `None` for a
primitive that is not one (#484). ABI: `map?` accepts the types of
`cljn_mapp`; see `runtime_calls/type_tests.rs`.

### `GC_STACK_CAP`

**const** · `pub(crate)` · [lines 32–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L32)

```rust
pub(crate) const GC_STACK_CAP: i64
```

ABI: shadow-stack capacity in slots; matches `GC_STACK_CAP` in runtime/10_gc.c.

### `CONST_CACHE_MAX`

**const** · `pub(crate)` · [lines 33–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L33)

```rust
pub(crate) const CONST_CACHE_MAX: usize
```

*undocumented.*

### `PV_COUNT`

**const** · `pub(crate)` · [lines 35–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L35)

```rust
pub(crate) const PV_COUNT: i32
```

*undocumented.*

### `PV_SHIFT`

**const** · `pub(crate)` · [lines 36–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L36)

```rust
pub(crate) const PV_SHIFT: i32
```

*undocumented.*

### `PV_ROOT`

**const** · `pub(crate)` · [lines 37–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L37)

```rust
pub(crate) const PV_ROOT: i32
```

*undocumented.*

### `PV_TAIL`

**const** · `pub(crate)` · [lines 38–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L38)

```rust
pub(crate) const PV_TAIL: i32
```

*undocumented.*

### `PV_TAILLEN`

**const** · `pub(crate)` · [lines 39–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L39)

```rust
pub(crate) const PV_TAILLEN: i32
```

*undocumented.*

### `VNODE_SLOTS`

**const** · `pub(crate)` · [lines 40–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L40)

```rust
pub(crate) const VNODE_SLOTS: i32
```

*undocumented.*

### `FIX_MIN`

**const** · `pub(crate)` · [lines 42–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L42)

```rust
pub(crate) const FIX_MIN: i64
```

*undocumented.*

### `FIX_MAX`

**const** · `pub(crate)` · [lines 43–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L43)

```rust
pub(crate) const FIX_MAX: i64
```

*undocumented.*

### `MAX_CODE_POINT`

**const** · `pub(in ::constants)` · [lines 45–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L45)

```rust
const MAX_CODE_POINT: i64
```

Largest Unicode code point; character literals never exceed it.

### `char_immediate`

**fn** · `pub(crate)` · [lines 51–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L51-L53)

```rust
pub(crate) fn char_immediate(cp: i64) -> Option<i64>
```

The tagged immediate of the character with code point `cp`, or `None`
outside `0..=0x10FFFF` (#481).

ABI: matches `MK_CHAR(cp)` in runtime/00_types.c, `(cp << 3) | 4`.

### `char_literal`

**fn** · `pub(crate)` · [lines 58–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L58-L63)

```rust
pub(crate) fn char_literal(args: &[Ast]) -> Option<i64>
```

The immediate of `(char n)` when its single argument is a literal code point,
which is how the analyzer lowers a `\c` literal; `None` sends the call to the
runtime's `cljn_char` (#481).

### `BYTE_TAG`

**const** · `pub(in ::constants)` · [lines 67–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L67)

```rust
const BYTE_TAG: i64
```

ABI: `BYTE_TAG` in runtime/00_types.c; `MK_BYTE(n)` is
`((uint8_t)n << BYTE_PAYLOAD_SHIFT) | BYTE_TAG`.

### `BYTE_PAYLOAD_SHIFT`

**const** · `pub(in ::constants)` · [lines 69–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L69)

```rust
const BYTE_PAYLOAD_SHIFT: i64
```

ABI: payload shift of `MK_BYTE` in runtime/00_types.c.

### `FixnumLiteralEquals`

**struct** · `pub(crate)` · [lines 75–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L75-L80)

```rust
pub(crate) struct FixnumLiteralEquals
```

The tagged immediates that Clojure `=` treats as equal to a fixnum literal
(#652): the fixnum itself and, inside `-128..=127`, the Byte of the same
value.

| Member | Description |
| --- | --- |
| `fixnum` | `MK_FIX(n)`. |
| `byte` | `MK_BYTE(n)`, or `None` when `n` is outside the Byte range. |

### `fixnum_literal_equals`

**fn** · `pub(crate)` · [lines 89–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L89-L100)

```rust
pub(crate) fn fixnum_literal_equals(n: i64) -> Option<FixnumLiteralEquals>
```

The values equal to the fixnum literal `n`, or `None` when `n` is outside
the fixnum range.

INVARIANT: `cljn_equal_raw` returns true for a fixnum and another Value only
when they are identical or the other is the Byte of the same value: floats,
characters, other immediates and every heap object are unequal to a fixnum.
ABI: matches `MK_FIX`, `MK_BYTE` and `cljn_equal_raw` in the C runtime.

### `CALLBACK_ONLY_CORE_FNS`

**const** · `pub(in ::constants)` · [lines 109–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L109-L116)

```rust
const CALLBACK_ONLY_CORE_FNS: [&str; 6]
```

Compiled-core functions that only call their function argument (#480).

INVARIANT: none of them returns, stores or passes on its function argument
except to another function of this list, so a capture-free `fn` literal
passed to one of them can be a shared constant without making its identity
observable. Limit: `reduce` hands its function to a user `IReduceInit`
object's own `reduce` method, which could retain it.

### `hides_function_argument`

**fn** · `pub(crate)` · [lines 119–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L119-L121)

```rust
pub(crate) fn hides_function_argument(name: &str) -> bool
```

Whether the direct callee `name` never exposes its function argument (#480).

### `NamedKind`

**enum** · `pub(crate)` · [lines 125–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L125-L130)

```rust
pub(crate) enum NamedKind
```

The kind of a named literal that shares a constant-cache slot (#472).

| Member | Description |
| --- | --- |
| `Keyword` | A keyword literal such as `:a` or `:ns/a`. |
| `Symbol` | A symbol literal such as `'a` or `'ns/a`. |

### `ConstSites`

**struct** · `pub(crate)` · [lines 141–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L141-L145)

```rust
pub(crate) struct ConstSites
```

Program-wide allocation of `cljn_const_cache` slots.

Immediate-only vector literals get one slot per site (ADR-0009). Keyword and
symbol literals get one slot per distinct kind and text (#472), so every
evaluation of `:a` anywhere in the program loads the same object, as an
interned JVM keyword. A capture-free function value gets one slot per
generated function (#480). Allocation stops at `CONST_CACHE_MAX`; callers
then build the value at each evaluation instead.

| Member | Description |
| --- | --- |
| `next` | — |
| `named` | — |
| `functions` | — |

### `ConstSites::fresh`

**method** · `pub(crate)` · in `impl ConstSites` · [lines 149–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L149-L156)

```rust
pub(crate) fn fresh(&self) -> Option<u32>
```

Reserves a fresh slot, or returns `None` when the cache is full.

### `ConstSites::named`

**method** · `pub(crate)` · in `impl ConstSites` · [lines 160–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L160-L168)

```rust
pub(crate) fn named(&self, kind: NamedKind, name: &str) -> Option<u32>
```

Returns the slot shared by every literal of `kind` spelled `name`,
reserving it on first use; `None` when the cache is full.

### `ConstSites::function`

**method** · `pub(crate)` · in `impl ConstSites` · [lines 172–179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L172-L179)

```rust
pub(crate) fn function(&self, name: &str) -> Option<u32>
```

Returns the slot of the capture-free function value of the generated
function `name`, shared by every use (#480); `None` when the cache is full.

### `collect_strings`

**fn** · `pub(crate)` · [lines 182–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/constants.rs#L182-L230)

```rust
pub(crate) fn collect_strings(ast: &Ast, out: &mut Vec<String>)
```

*undocumented.*
