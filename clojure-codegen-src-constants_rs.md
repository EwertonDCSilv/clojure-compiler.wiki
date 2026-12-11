# `src/compiler/clojure-codegen/src/constants.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [constants.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs) · **Language:** Rust · **Lines:** 262 · **Functions:** 9 (9 documented)

## Overview

ABI tag constants shared with the C runtime, and collection of the
literal string/keyword constants a program references (materialized as
local object data by `compile_object_with_options_and_stats`).

## At a glance

- **Defines:** 20 const, 1 enum, 6 fn, 3 method, 2 struct
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (47), [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) (8), [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) (6), [symbols.rs](clojure-codegen-src-symbols_rs) (5), [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) (4), [function_constants.rs](clojure-codegen-src-function_constants_rs) (1)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (5)
- **Exercised by tests in:** [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) (24), [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L13) | const | `NIL` | Tagged `nil` immediate. |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L15) | const | `FALSEV` | Tagged `false` immediate. |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L17) | const | `TRUEV` | Tagged `true` immediate. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L20) | const | `T_VEC` | Object type tag of a persistent vector (`PVec`), read from the object header by inline `vector?` tests and vector fast paths. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L23) | const | `MAP_TYPES` | ABI: map type tags `T_MAP`, `T_HMAP` and `T_SMAP` in runtime/00_types.c, the types `cljn_mapp` accepts. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L25) | const | `T_HOST` | ABI: host-object type tag `T_HOST` in runtime/00_types.c. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L30) | fn | `type_test_tags` | The object type tags an inline type-test primitive accepts, or `None` for a primitive that is not one (#484). |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L39) | const | `GC_STACK_CAP` | ABI: shadow-stack capacity in slots; matches `GC_STACK_CAP` in runtime/10_gc.c. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L43) | const | `CONST_CACHE_MAX` | Number of slots in the runtime constant cache `cljn_const_cache`, which keeps keyword and symbol literals built once per program. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L49) | const | `PV_COUNT` | Byte offset of `PVec.count`, the element count, read by inline `count` and indexing fast paths. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L51) | const | `PV_SHIFT` | Byte offset of `PVec.shift`, the bit shift of the trie root level. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L53) | const | `PV_ROOT` | Byte offset of `PVec.root`, the root `VNode` of the 32-way trie. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L55) | const | `PV_TAIL` | Byte offset of `PVec.tail`, the node holding the last up to 32 elements. |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L57) | const | `PV_TAILLEN` | Byte offset of `PVec.tail_len`, the number of live elements in the tail. |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L60) | const | `VNODE_SLOTS` | Byte offset of `VNode.slots`: the 16-byte object header followed by the 8-byte `edit` ownership token. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L63) | const | `FIX_MIN` | Smallest fixnum payload, `-2^62`. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L65) | const | `FIX_MAX` | Largest fixnum payload, `2^62 - 1`. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L67) | const | `MAX_CODE_POINT` | Largest Unicode code point; character literals never exceed it. |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L73) | fn | `char_immediate` | The tagged immediate of the character with code point `cp`, or `None` outside `0..=0x10FFFF` (#481). |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L80) | fn | `char_literal` | The immediate of `(char n)` when its single argument is a literal code point, which is how the analyzer lowers a `\c` literal; `None` sends the call to the run… |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L89) | const | `BYTE_TAG` | ABI: `BYTE_TAG` in runtime/00_types.c; `MK_BYTE(n)` is `((uint8_t)n << BYTE_PAYLOAD_SHIFT) \| BYTE_TAG`. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L91) | const | `BYTE_PAYLOAD_SHIFT` | ABI: payload shift of `MK_BYTE` in runtime/00_types.c. |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L97) | struct | `FixnumLiteralEquals` | The tagged immediates that Clojure `=` treats as equal to a fixnum literal (#652): the fixnum itself and, inside `-128..=127`, the Byte of the same value. |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L111) | fn | `fixnum_literal_equals` | The values equal to the fixnum literal `n`, or `None` when `n` is outside the fixnum range. |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L131) | const | `CALLBACK_ONLY_CORE_FNS` | Compiled-core functions that only call their function argument (#480). |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L141) | fn | `hides_function_argument` | Whether the direct callee `name` never exposes its function argument (#480). |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L147) | enum | `NamedKind` | The kind of a named literal that shares a constant-cache slot (#472). |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L163) | struct | `ConstSites` | Program-wide allocation of `cljn_const_cache` slots. |
| [171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L171) | method | `ConstSites::fresh` | Reserves a fresh slot, or returns `None` when the cache is full. |
| [182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L182) | method | `ConstSites::named` | Returns the slot shared by every literal of `kind` spelled `name`, reserving it on first use; `None` when the cache is full. |
| [194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L194) | method | `ConstSites::function` | Returns the slot of the capture-free function value of the generated function `name`, shared by every use (#480); `None` when the cache is full. |
| [209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L209) | fn | `collect_strings` | Appends every string, keyword and symbol literal reachable from `ast` to `out`, in traversal order and with duplicates. |

## Items

### `NIL`

**const** · `pub(crate)` · [lines 13–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L13)

```rust
pub(crate) const NIL: i64
```

Tagged `nil` immediate.

ABI: `NIL` in runtime/00_types.c; low bits `010` mark a non-pointer immediate.

**Used by** (11): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L74)), `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1139)), `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1215)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1447](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1447)), `if_condition` in [lib.rs](clojure-codegen-src-lib_rs) ([L2041](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2041)), `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2233)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2917](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2917)), `gen_print` in [lib.rs](clojure-codegen-src-lib_rs) ([L3162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3162)), `gen_str` in [lib.rs](clojure-codegen-src-lib_rs) ([L3169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3169)), `(top level)` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L19)), `clear_slots` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L64))  

### `FALSEV`

**const** · `pub(crate)` · [lines 15–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L15)

```rust
pub(crate) const FALSEV: i64
```

Tagged `false` immediate. ABI: `FALSEV` in runtime/00_types.c.

**Used by** (10): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L74)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1449)), `if_condition` in [lib.rs](clojure-codegen-src-lib_rs) ([L2037](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2037)), `gen_fix_cmp` in [lib.rs](clojure-codegen-src-lib_rs) ([L2467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2467)), `gen_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2792](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2792)), `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2891](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2891)), `(top level)` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L15)), `equal_to_fixnum_literal` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L56)), `(top level)` in [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L19)), `gen_type_test` in [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L38))  

### `TRUEV`

**const** · `pub(crate)` · [lines 17–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L17)

```rust
pub(crate) const TRUEV: i64
```

Tagged `true` immediate. ABI: `TRUEV` in runtime/00_types.c.

**Used by** (9): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L75)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1449)), `gen_fix_cmp` in [lib.rs](clojure-codegen-src-lib_rs) ([L2466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2466)), `gen_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2791](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2791)), `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2890](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2890)), `(top level)` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L15)), `equal_to_fixnum_literal` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L55)), `(top level)` in [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L19)), `gen_type_test` in [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L37))  

### `T_VEC`

**const** · `pub(crate)` · [lines 20–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L20)

```rust
pub(crate) const T_VEC: i64
```

Object type tag of a persistent vector (`PVec`), read from the object header by
inline `vector?` tests and vector fast paths. ABI: `T_VEC` in runtime/00_types.c.

**Used by** (3): `type_test_tags` in [constants.rs](clojure-codegen-src-constants_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L32)), `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L75)), `gen_nth_fast` in [lib.rs](clojure-codegen-src-lib_rs) ([L1763](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1763))  
**Exercised by tests** (1): `type_test_tags_cover_exactly_the_inline_type_tests` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L51))  

### `MAP_TYPES`

**const** · `pub(crate)` · [lines 23–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L23)

```rust
pub(crate) const MAP_TYPES: [i64; 3]
```

ABI: map type tags `T_MAP`, `T_HMAP` and `T_SMAP` in runtime/00_types.c, the
types `cljn_mapp` accepts.

**Used by** (1): `type_test_tags` in [constants.rs](clojure-codegen-src-constants_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L34))  
**Exercised by tests** (1): `type_test_tags_cover_exactly_the_inline_type_tests` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L53))  

### `T_HOST`

**const** · `pub(crate)` · [lines 25–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L25)

```rust
pub(crate) const T_HOST: i64
```

ABI: host-object type tag `T_HOST` in runtime/00_types.c.

**Used by** (1): `type_test_tags` in [constants.rs](clojure-codegen-src-constants_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L33))  
**Exercised by tests** (1): `type_test_tags_cover_exactly_the_inline_type_tests` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L56))  

### `type_test_tags`

**fn** · `pub(crate)` · [lines 30–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L30-L37)

```rust
pub(crate) fn type_test_tags(prim: Prim) -> Option<&'static [i64]>
```

The object type tags an inline type-test primitive accepts, or `None` for a
primitive that is not one (#484). ABI: `map?` accepts the types of
`cljn_mapp`; see `runtime_calls/type_tests.rs`.

**Used by** (2): `gen_type_test` in [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L35)), `type_test_condition` in [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L56))  
**Calls** (6): [`HostObjectOp`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`QueryOp`](clojure-analyzer-src-ast_rs), [`MAP_TYPES`](clojure-codegen-src-constants_rs), [`T_HOST`](clojure-codegen-src-constants_rs), [`T_VEC`](clojure-codegen-src-constants_rs)  
**Exercised by tests** (1): `type_test_tags_cover_exactly_the_inline_type_tests` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L50))  

### `GC_STACK_CAP`

**const** · `pub(crate)` · [lines 39–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L39)

```rust
pub(crate) const GC_STACK_CAP: i64
```

ABI: shadow-stack capacity in slots; matches `GC_STACK_CAP` in runtime/10_gc.c.

**Used by** (2): `(top level)` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L19)), `inline_gc_enter` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L39))  

### `CONST_CACHE_MAX`

**const** · `pub(crate)` · [lines 43–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L43)

```rust
pub(crate) const CONST_CACHE_MAX: usize
```

Number of slots in the runtime constant cache `cljn_const_cache`, which keeps
keyword and symbol literals built once per program. Literal sites beyond this
limit are built on every evaluation. ABI: `CONST_MAX` in runtime/10_gc.c.

**Used by** (1): `fresh` in [constants.rs](clojure-codegen-src-constants_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L173))  
**Exercised by tests** (1): `a_full_cache_reserves_no_slot` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L21))  

### `PV_COUNT`

**const** · `pub(crate)` · [lines 49–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L49)

```rust
pub(crate) const PV_COUNT: i32
```

Byte offset of `PVec.count`, the element count, read by inline `count` and
indexing fast paths.

ABI: the `PV_*` and `VNODE_SLOTS` offsets assume the 16-byte `Obj` header and
match the `PVec` and `VNode` layouts in runtime/00_types.c.

**Used by** (2): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L74)), `gen_nth_fast` in [lib.rs](clojure-codegen-src-lib_rs) ([L1773](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1773))  

### `PV_SHIFT`

**const** · `pub(crate)` · [lines 51–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L51)

```rust
pub(crate) const PV_SHIFT: i32
```

Byte offset of `PVec.shift`, the bit shift of the trie root level.

**Used by** (2): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L75)), `gen_nth_fast` in [lib.rs](clojure-codegen-src-lib_rs) ([L1822](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1822))  

### `PV_ROOT`

**const** · `pub(crate)` · [lines 53–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L53)

```rust
pub(crate) const PV_ROOT: i32
```

Byte offset of `PVec.root`, the root `VNode` of the 32-way trie.

**Used by** (2): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L75)), `gen_nth_fast` in [lib.rs](clojure-codegen-src-lib_rs) ([L1818](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1818))  

### `PV_TAIL`

**const** · `pub(crate)` · [lines 55–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L55)

```rust
pub(crate) const PV_TAIL: i32
```

Byte offset of `PVec.tail`, the node holding the last up to 32 elements.

**Used by** (2): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L75)), `gen_nth_fast` in [lib.rs](clojure-codegen-src-lib_rs) ([L1802](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1802))  

### `PV_TAILLEN`

**const** · `pub(crate)` · [lines 57–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L57)

```rust
pub(crate) const PV_TAILLEN: i32
```

Byte offset of `PVec.tail_len`, the number of live elements in the tail.

**Used by** (2): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L75)), `gen_nth_fast` in [lib.rs](clojure-codegen-src-lib_rs) ([L1788](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1788))  

### `VNODE_SLOTS`

**const** · `pub(crate)` · [lines 60–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L60)

```rust
pub(crate) const VNODE_SLOTS: i32
```

Byte offset of `VNode.slots`: the 16-byte object header followed by the 8-byte
`edit` ownership token.

**Used by** (2): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L75)), `gen_nth_fast` in [lib.rs](clojure-codegen-src-lib_rs) ([L1809](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1809))  

### `FIX_MIN`

**const** · `pub(crate)` · [lines 63–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L63)

```rust
pub(crate) const FIX_MIN: i64
```

Smallest fixnum payload, `-2^62`. Inline arithmetic falls back to the runtime
when a result leaves `FIX_MIN..=FIX_MAX`. ABI: `FIXNUM_MIN` in runtime/00_types.c.

**Used by** (3): `fixnum_literal_equals` in [constants.rs](clojure-codegen-src-constants_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L112)), `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L74)), `fix_in_range` in [lib.rs](clojure-codegen-src-lib_rs) ([L2267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2267))  
**Exercised by tests** (1): `integer_outside_the_fixnum_range_is_not_a_literal` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L137))  

### `FIX_MAX`

**const** · `pub(crate)` · [lines 65–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L65)

```rust
pub(crate) const FIX_MAX: i64
```

Largest fixnum payload, `2^62 - 1`. ABI: `FIXNUM_MAX` in runtime/00_types.c.

**Used by** (3): `fixnum_literal_equals` in [constants.rs](clojure-codegen-src-constants_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L112)), `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L74)), `fix_in_range` in [lib.rs](clojure-codegen-src-lib_rs) ([L2271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2271))  
**Exercised by tests** (2): `fixnum_literal_outside_the_byte_range_has_no_byte` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L129)), `integer_outside_the_fixnum_range_is_not_a_literal` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L136))  

### `MAX_CODE_POINT`

**const** · `pub(in ::constants)` · [lines 67–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L67)

```rust
const MAX_CODE_POINT: i64
```

Largest Unicode code point; character literals never exceed it.

**Used by** (1): `char_immediate` in [constants.rs](clojure-codegen-src-constants_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L74))  

### `char_immediate`

**fn** · `pub(crate)` · [lines 73–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L73-L75)

```rust
pub(crate) fn char_immediate(cp: i64) -> Option<i64>
```

The tagged immediate of the character with code point `cp`, or `None`
outside `0..=0x10FFFF` (#481).

ABI: matches `MK_CHAR(cp)` in runtime/00_types.c, `(cp << 3) | 4`.

**Used by** (1): `char_literal` in [constants.rs](clojure-codegen-src-constants_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L82))  
**Calls** (1): [`MAX_CODE_POINT`](clojure-codegen-src-constants_rs)  
**Exercised by tests** (1): `char_immediate_matches_the_runtime_tagging` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L31))  

### `char_literal`

**fn** · `pub(crate)` · [lines 80–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L80-L85)

```rust
pub(crate) fn char_literal(args: &[Ast]) -> Option<i64>
```

The immediate of `(char n)` when its single argument is a literal code point,
which is how the analyzer lowers a `\c` literal; `None` sends the call to the
runtime's `cljn_char` (#481).

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L3034](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3034))  
**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`char_immediate`](clojure-codegen-src-constants_rs)  
**Exercised by tests** (1): `char_literal_folds_only_a_single_literal_code_point` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L40))  

### `BYTE_TAG`

**const** · `pub(in ::constants)` · [lines 89–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L89)

```rust
const BYTE_TAG: i64
```

ABI: `BYTE_TAG` in runtime/00_types.c; `MK_BYTE(n)` is
`((uint8_t)n << BYTE_PAYLOAD_SHIFT) | BYTE_TAG`.

**Used by** (1): `fixnum_literal_equals` in [constants.rs](clojure-codegen-src-constants_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L117))  

### `BYTE_PAYLOAD_SHIFT`

**const** · `pub(in ::constants)` · [lines 91–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L91)

```rust
const BYTE_PAYLOAD_SHIFT: i64
```

ABI: payload shift of `MK_BYTE` in runtime/00_types.c.

**Used by** (1): `fixnum_literal_equals` in [constants.rs](clojure-codegen-src-constants_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L117))  

### `FixnumLiteralEquals`

**struct** · `pub(crate)` · [lines 97–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L97-L102)

```rust
pub(crate) struct FixnumLiteralEquals
```

The tagged immediates that Clojure `=` treats as equal to a fixnum literal
(#652): the fixnum itself and, inside `-128..=127`, the Byte of the same
value.

**Used by** (4): `fixnum_literal_equals` in [constants.rs](clojure-codegen-src-constants_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L111)), `(top level)` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L15)), `equal_to_fixnum_literal` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L44)), `literal_equals` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L64))  
**Exercised by tests** (1): `fixnum_literal_equals_its_fixnum_and_its_byte` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L101))  

| Member | Description |
| --- | --- |
| `fixnum` | `MK_FIX(n)`. |
| `byte` | `MK_BYTE(n)`, or `None` when `n` is outside the Byte range. |

### `fixnum_literal_equals`

**fn** · `pub(crate)` · [lines 111–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L111-L122)

```rust
pub(crate) fn fixnum_literal_equals(n: i64) -> Option<FixnumLiteralEquals>
```

The values equal to the fixnum literal `n`, or `None` when `n` is outside
the fixnum range.

INVARIANT: `cljn_equal_raw` returns true for a fixnum and another Value only
when they are identical or the other is the Byte of the same value: floats,
characters, other immediates and every heap object are unequal to a fixnum.
ABI: matches `MK_FIX`, `MK_BYTE` and `cljn_equal_raw` in the C runtime.

**Used by** (1): `literal_equals` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L66))  
**Calls** (5): [`BYTE_PAYLOAD_SHIFT`](clojure-codegen-src-constants_rs), [`BYTE_TAG`](clojure-codegen-src-constants_rs), [`FIX_MAX`](clojure-codegen-src-constants_rs), [`FIX_MIN`](clojure-codegen-src-constants_rs), [`FixnumLiteralEquals`](clojure-codegen-src-constants_rs)  
**Exercised by tests** (3): `fixnum_literal_equals_its_fixnum_and_its_byte` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L100)), `fixnum_literal_outside_the_byte_range_has_no_byte` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L126)), `integer_outside_the_fixnum_range_is_not_a_literal` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L136))  

### `CALLBACK_ONLY_CORE_FNS`

**const** · `pub(in ::constants)` · [lines 131–138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L131-L138)

```rust
const CALLBACK_ONLY_CORE_FNS: [&str; 6]
```

Compiled-core functions that only call their function argument (#480).

INVARIANT: none of them returns, stores or passes on its function argument
except to another function of this list, so a capture-free `fn` literal
passed to one of them can be a shared constant without making its identity
observable. Limit: `reduce` hands its function to a user `IReduceInit`
object's own `reduce` method, which could retain it.

**Used by** (1): `hides_function_argument` in [constants.rs](clojure-codegen-src-constants_rs) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L142))  

### `hides_function_argument`

**fn** · `pub(crate)` · [lines 141–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L141-L143)

```rust
pub(crate) fn hides_function_argument(name: &str) -> bool
```

Whether the direct callee `name` never exposes its function argument (#480).

**Used by** (1): `spill_call_arg` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/function_constants.rs#L43))  
**Calls** (1): [`CALLBACK_ONLY_CORE_FNS`](clojure-codegen-src-constants_rs)  
**Exercised by tests** (1): `only_callback_only_core_functions_hide_their_function_argument` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L73))  

### `NamedKind`

**enum** · `pub(crate)` · [lines 147–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L147-L152)

```rust
pub(crate) enum NamedKind
```

The kind of a named literal that shares a constant-cache slot (#472).

**Used by** (9): `ConstSites` in [constants.rs](clojure-codegen-src-constants_rs) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L165)), `named` in [constants.rs](clojure-codegen-src-constants_rs) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L182)), `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L74)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1565)), `make_kw_value` in [lib.rs](clojure-codegen-src-lib_rs) ([L1909](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1909)), `(top level)` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L11)), `gen_named_constant` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L23)), `named_value` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L34)), `build_named` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L77))  
**Exercised by tests** (3): `named_literals_share_one_slot_per_kind_and_text` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L9)), `a_full_cache_reserves_no_slot` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L25)), `function_values_share_one_slot_per_function` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L93))  

| Member | Description |
| --- | --- |
| `Keyword` | A keyword literal such as `:a` or `:ns/a`. |
| `Symbol` | A symbol literal such as `'a` or `'ns/a`. |

### `ConstSites`

**struct** · `pub(crate)` · [lines 163–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L163-L167)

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

**Used by** (5): `(top level)` in [constants.rs](clojure-codegen-src-constants_rs) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L169)), `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L74)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L297)), `FnGen` in [lib.rs](clojure-codegen-src-lib_rs) ([L480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L480)), `new` in [lib.rs](clojure-codegen-src-lib_rs) ([L500](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L500))  
**Calls** (1): [`NamedKind`](clojure-codegen-src-constants_rs)  
**Exercised by tests** (3): `named_literals_share_one_slot_per_kind_and_text` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L7)), `a_full_cache_reserves_no_slot` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L20)), `function_values_share_one_slot_per_function` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L88))  

| Member | Description |
| --- | --- |
| `next` | — |
| `named` | — |
| `functions` | — |

### `ConstSites::fresh`

**method** · `pub(crate)` · in `impl ConstSites` · [lines 171–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L171-L178)

```rust
pub(crate) fn fresh(&self) -> Option<u32>
```

Reserves a fresh slot, or returns `None` when the cache is full.

**Calls** (1): [`CONST_CACHE_MAX`](clojure-codegen-src-constants_rs)  

### `ConstSites::named`

**method** · `pub(crate)` · in `impl ConstSites` · [lines 182–190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L182-L190)

```rust
pub(crate) fn named(&self, kind: NamedKind, name: &str) -> Option<u32>
```

Returns the slot shared by every literal of `kind` spelled `name`,
reserving it on first use; `None` when the cache is full.

**Used by** (1): `named_value` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L35))  
**Calls** (1): [`NamedKind`](clojure-codegen-src-constants_rs)  
**Exercised by tests** (3): `named_literals_share_one_slot_per_kind_and_text` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L9)), `a_full_cache_reserves_no_slot` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L25)), `function_values_share_one_slot_per_function` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L93))  

### `ConstSites::function`

**method** · `pub(crate)` · in `impl ConstSites` · [lines 194–201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L194-L201)

```rust
pub(crate) fn function(&self, name: &str) -> Option<u32>
```

Returns the slot of the capture-free function value of the generated
function `name`, shared by every use (#480); `None` when the cache is full.

### `collect_strings`

**fn** · `pub(crate)` · [lines 209–257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L209-L257)

```rust
pub(crate) fn collect_strings(ast: &Ast, out: &mut Vec<String>)
```

Appends every string, keyword and symbol literal reachable from `ast` to `out`,
in traversal order and with duplicates.

The caller deduplicates the list and emits each text once as object data, so
generated code can build these values from static UTF-8 bytes.

**Used by** (1): `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L218))  
**Calls** (1): [`Ast`](clojure-analyzer-src-ast_rs)  
**Exercised by tests** (1): `collects_strings_from_every_nested_ast_container` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L69))
