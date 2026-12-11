# `src/compiler/clojure-codegen/runtime/00_types.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [00_types.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c) · **Language:** C · **Lines:** 177 · **Functions:** 11 (11 documented)

## Overview

Native Value ABI, heap layouts, and shared runtime declarations.

A Value is one machine word. Fixnums use `(n << 1) | 1`, aligned heap
pointers have low bits 000, and NIL/TRUE/FALSE/EMPTY are reserved immediates.
Character code points use low bits 100.

ABI: tag numbers, immediate constants, field order, and offsets must match
clojure-codegen/src/lib.rs. All generated callable entries use
`(self, argc, argv) -> Value`.

GC: heap objects begin with Obj and never move. Generated code owns the
precise shadow stack. CLJN_GC_STRESS=1 collects at every allocation to test
rooting contracts.

## At a glance

- **Defines:** 1 c function, 3 enum, 10 macro, 27 struct
- **Used by:** [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (93), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (52), [130_io.c](clojure-codegen-runtime-130_io_c) (41), [90_print.c](clojure-codegen-runtime-90_print_c) (40), [10_gc.c](clojure-codegen-runtime-10_gc_c) (34), [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) (29), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (27), [30_vector.c](clojure-codegen-runtime-30_vector_c) (24), [95_strings.c](clojure-codegen-runtime-95_strings_c) (23), [85_writers.c](clojure-codegen-runtime-85_writers_c) (21), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (17), [70_transients.c](clojure-codegen-runtime-70_transients_c) (16) and 10 more files
- **Depends on:** [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (31), [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L30) | macro | `IS_FIX` | Nonzero when `v` is a fixnum. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L32) | macro | `MK_FIX` | Shift through unsigned arithmetic to avoid signed-negative shift UB. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L33) | macro | `FIX` | Integer of fixnum `v`. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L34) | macro | `IS_PTR` | Heap pointer or the null Value. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L37) | macro | `IS_CHAR` | Characters are immediate Unicode scalar values and are invisible to GC. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L38) | macro | `MK_CHAR` | Char of code point `cp`. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L39) | macro | `CHAR_CP` | Code point of Char `v`. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L49) | macro | `IS_BYTE` | Whether `v` is a Byte. |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L50) | macro | `MK_BYTE` | Byte of the low octet of `n`. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L51) | macro | `BYTE_VAL` | Value of Byte `v`, -128..127. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L54) | c function | `num_unbyte` | `v` with a Byte replaced by the fixnum of the same value, as Clojure widens a Byte operand to long; every other Value is returned unchanged. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L63) | enum | `T_STR…` | Heap object type tags, stored in `Obj.type`. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L74) | struct | `Obj` | Header of every heap object: `type` is its T_* tag, `mark` the mark bit of the running collection, `szc` the size class whose free list recycles it (0 for a di… |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L84) | struct | `Str` | Text object for T_STR, T_SYM and T_KW. |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L85) | struct | `Cons` | T_CONS cell; both fields are GC edges. |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L87) | struct | `Fn` | First-class function: entry address, canonical arity, and captured Values. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L89) | struct | `Vec` | Small immutable collections stored as flat arrays. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L90) | struct | `Map` | array-map: kv[2n] (mantém ordem, <=8) |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L91) | struct | `Record` | defrecord: nome + mapa |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L95) | struct | `HMap` | T_HMAP/T_HSET: count and root MNode. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L96) | struct | `MNode` | 2*popcount slots |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L97) | struct | `MColl` | 2n |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L102) | struct | `TNode` | Persistent left-leaning red-black tree. |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L103) | struct | `Sorted` | T_SMAP / T_SSET |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L106) | struct | `Edit` | Structural vector transients own editable trie nodes through a unique token. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L108) | enum | `WR_STDOUT…` | Writer destination for standard streams, string capture, or FILE*. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L109) | struct | `Writer` | T_WRITER; fp=FILE* p/ WR_FILE |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L111) | enum | `RD_STDIN…` | Reader source for stdin, an in-memory Str cursor, or FILE*. |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L113) | struct | `Reader` | `pushback` holds one unread immediate Char (or NIL); `closed` gates further I/O. |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L116) | struct | `Bytes` | Binary array, mutable only through `aset` (#452). |
| [118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L118) | struct | `Float` | Boxed IEEE-754 double. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L122) | struct | `StrBuilder` | java.lang.StringBuilder (#324): owned WTF-8 buffer `buf[0..len)` of `cap` bytes, `units` UTF-16 units of content and the JVM logical `capacity`. |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L127) | struct | `HostObject` | T_HOST |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L132) | struct | `JavaHandle` | JVM object handle (ADR-0024, #459): owns one opaque JNI global reference. |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L136) | struct | `JvmBridgeHooks` | Bridge entry points installed by jvm_bridge.c before main; all NULL in a program without interop, which then never loads libjvm. |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L159) | struct | `HttpServer` | Loopback HTTP server (T_HTTP_SERVER, ADR-0013 Gate 4): listener, the descriptor of the request being answered (-1 between requests) and the owned connection ta… |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L160) | struct | `TBox` | T_TBOX (mapa/set transiente) |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L163) | struct | `Ref` | T_REF: atom (kind 0), volatile (1), pending delay holding its thunk (2) or realized delay holding its value (3) (issue #280). |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L170) | struct | `VNode` | T_VNODE: children or elements. |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L173) | struct | `PVec` | Persistent vector (T_VEC): element count, bit shift of the root level, root and tail VNodes, and the number of elements held in the tail. |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L175) | struct | `TVec` | Transient vector extends the PVec field prefix with its ownership token. |

## Items

### `IS_FIX`

**macro** · [lines 30–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L30)

```c
#define IS_FIX(v)  ((v) & 1) /* Nonzero when `v` is a fixnum. */
```

Nonzero when `v` is a fixnum.

**Used by** (43): `jb_to_java` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L297)), `cljn_bytes_of_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L312)), `cljn_bget` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L380)), `cljn_read_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L398](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L398)), `cljn_read_block` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L434)), `http_resp_read` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L324)), `http_port_of` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L126)), `cljn_vec_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L204)), `cljn_hash` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L103)), `compare_class` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L18)), `compare_raw` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L54)), `cljn_type_key` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L34)) and 31 more  
**Exercised by tests** (1): `test_tagged_values_and_truthiness` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L26))  

### `MK_FIX`

**macro** · [lines 32–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L32)

```c
#define MK_FIX(n)  ((Value)(((uintptr_t)(intptr_t)(n) << 1) | 1u))
```

Shift through unsigned arithmetic to avoid signed-negative shift UB.

### `FIX`

**macro** · [lines 33–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L33)

```c
#define FIX(v)     ((intptr_t)(v) >> 1) /* Integer of fixnum `v`. */
```

Integer of fixnum `v`.

### `IS_PTR`

**macro** · [lines 34–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L34)

```c
#define IS_PTR(v)  (((v) & 7) == 0) /* Heap pointer or the null Value. */
```

Heap pointer or the null Value.

**Used by** (3): `obj_type` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L93)), `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L218)), `print_hooked` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L403))  

### `IS_CHAR`

**macro** · [lines 37–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L37)

```c
#define IS_CHAR(v)  (((v) & 7) == 4)
```

Characters are immediate Unicode scalar values and are invisible to GC.

**Used by** (7): `jb_to_java` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L300)), `cljn_char` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L247)), `cljn_int` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L256)), `cljn_charp` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L263)), `cljn_unread_char_to` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L338)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L451)), `cljn_str_split` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L604](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L604))  

### `MK_CHAR`

**macro** · [lines 38–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L38)

```c
#define MK_CHAR(cp) ((Value)(((uintptr_t)(uint32_t)(cp) << 3) | 4u)) /* Char of code point `cp`. */
```

Char of code point `cp`.

### `CHAR_CP`

**macro** · [lines 39–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L39)

```c
#define CHAR_CP(v)  ((uint32_t)((uintptr_t)(v) >> 3)) /* Code point of Char `v`. */
```

Code point of Char `v`.

**Used by** (5): `jb_to_java` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L300)), `cljn_int` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L256)), `cljn_read_line_from` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L299)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L451)), `cljn_str_split` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L605](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L605))  

### `IS_BYTE`

**macro** · [lines 49–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L49)

```c
#define IS_BYTE(v)  ((((uintptr_t)(v)) & ~(uintptr_t)BYTE_PAYLOAD_MASK) == BYTE_TAG) /* Whether `v` is a Byte. */
```

Whether `v` is a Byte.

**Used by** (5): `num_unbyte` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L54)), `cljn_type_key` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L35)), `num_to_double` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L36)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L172)), `cljn_intp` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L274))  

### `MK_BYTE`

**macro** · [lines 50–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L50)

```c
#define MK_BYTE(n)  ((Value)(((uintptr_t)(uint8_t)(n) << 4) | BYTE_TAG)) /* Byte of the low octet of `n`. */
```

Byte of the low octet of `n`.

**Used by** (3): `cljn_unchecked_byte` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L287)), `bytes_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L360)), `bytes_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L372))  

### `BYTE_VAL`

**macro** · [lines 51–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L51)

```c
#define BYTE_VAL(v) ((intptr_t)(int8_t)(uint8_t)(((uintptr_t)(v)) >> 4)) /* Value of Byte `v`, -128..127. */
```

Value of Byte `v`, -128..127.

**Used by** (2): `num_unbyte` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L54)), `num_to_double` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L36))  

### `num_unbyte`

**c function** · `static` · [lines 54–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L54)

```c
static inline Value num_unbyte(Value v)
```

`v` with a Byte replaced by the fixnum of the same value, as Clojure widens a
Byte operand to long; every other Value is returned unchanged. Pure.

**Used by** (13): `cljn_hash` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L102)), `compare_raw` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L52)), `need_fix` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L11)), `cljn_add` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L42)), `cljn_sub` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L49)), `cljn_mul` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L56)), `cljn_div` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L63)), `cljn_inc` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L86)), `cljn_dec` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L92)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L172)), `cljn_char` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L246)), `cljn_int` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L255)) and 1 more  
**Calls** (2): [`BYTE_VAL`](clojure-codegen-runtime-00_types_c), [`IS_BYTE`](clojure-codegen-runtime-00_types_c)  

### `T_STR…`

**enum** · [lines 63–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L63-L68)

```c
enum { … }
```

Heap object type tags, stored in `Obj.type`. Tag 0 is never used, so obj_type
returns 0 for immediates. ABI: the Rust backend mirrors the tags it tests
inline (`T_VEC`, `T_HOST`) in clojure-codegen/src/constants.rs.

### `Obj`

**struct** · [lines 74–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L74-L80)

```c
typedef struct Obj { … } Obj;
```

Header of every heap object: `type` is its T_* tag, `mark` the mark bit of the
running collection, `szc` the size class whose free list recycles it (0 for a
direct allocation), `hash` the cached text hash of a keyword, and `next_all`
links all allocated objects for the sweep.

**Used by** (33): `Str` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L84)), `Cons` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L85)), `Fn` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L87)), `Vec` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L89)), `Map` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L90)), `Record` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L91)), `HMap` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L95)), `MNode` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L96)), `MColl` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L97)), `TNode` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L102)), `Sorted` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L103)), `Edit` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L106)) and 21 more  

### `Str`

**struct** · [lines 84–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L84)

```c
typedef struct { … } Str;
```

Text object for T_STR, T_SYM and T_KW. `data` points just past the header
when the text is at most STR_INLINE_MAX bytes (#479); otherwise it is an owned
buffer that the sweep frees. INVARIANT: `data` never changes after creation.

**Used by** (90): `jb_string` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L268)), `class_symbol_isa` in [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L205)), `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L191)), `str_text_inline` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L193)), `str_obj_alloc` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L201)), `gc_finalize` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L313)), `io_cstr` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L19)), `cljn_spit` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L89)), `cljn_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L289)), `cljn_read_block` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L440)), `cljn_path_join` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L515)), `cljn_file_name` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L531)) and 78 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (14): `test_dialect_table_matches_the_analyzer` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L138)), `render` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L162)), `str_equals` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L206)), `test_string_utf16_units` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L443)), `test_to_str_reuses_an_existing_string` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L494)), `test_str_concat_joins_surrogates_at_the_seam` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L513](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L513)), `test_server_open_collects_startup_garbage` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L675](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L675)), `test_const_cache_keeps_sparse_registered_constants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L696](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L696)), `http_test_error_kind` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L799](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L799)), `http_test_header_throws` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L858](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L858)), `test_short_text_is_stored_inline` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1027](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1027)), `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1087](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1087)) and 2 more  

### `Cons`

**struct** · [lines 85–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L85)

```c
typedef struct { … } Cons;
```

T_CONS cell; both fields are GC edges.

**Used by** (11): `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L223)), `rs_list` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L297)), `cljn_cons` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L64)), `cljn_spread_args` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L216)), `nth_builtin` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L251)), `seq_nth` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L151)), `seq_len` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L159)), `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L396)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L435)), `cljn_count` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L497)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L464))  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (2): `test_gc_marks_cycles_and_reclaims_them` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L206)), `test_string_utf16_units` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L468))  

### `Fn`

**struct** · [lines 87–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L87)

```c
typedef struct { … } Fn;
```

First-class function: entry address, canonical arity, and captured Values.

**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `Vec`

**struct** · [lines 89–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L89)

```c
typedef struct { … } Vec;
```

Small immutable collections stored as flat arrays.

**Used by** (14): `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L230)), `cljn_spread_args` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L207)), `cljn_set_alloc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L14)), `set_member` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L20)), `cljn_set_add` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L26)), `cljn_set_conj` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L50)), `cljn_set_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L87)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L127)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L195)), `cljn_emptyp` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L345)), `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L397)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L449)) and 2 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `Map`

**struct** · [lines 90–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L90)

```c
typedef struct { … } Map;
```

array-map: kv[2n] (mantém ordem, <=8)

**Used by** (19): `(top level)` in [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L59)), `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L244)), `HttpResp` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L224)), `http_resp_read_headers` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L295)), `map_entry_seq` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L261)), `cljn_map_alloc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L310)), `cljn_map_set` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L317)), `map_index` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L324)), `hmap_from_arraymap` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L335)), `cljn_map_get` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L367)), `cljn_map_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L375)), `cljn_map_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L395)) and 7 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (2): `test_hamt_promotion_update_and_demotion` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L316)), `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1260))  

### `Record`

**struct** · [lines 91–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L91)

```c
typedef struct { … } Record;
```

defrecord: nome + mapa

**Used by** (14): `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L280)), `map_entry_seq` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L253)), `cljn_map_keys` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L496](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L496)), `cljn_map_vals` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L539)), `cljn_make_record` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L12)), `cljn_record_type` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L18)), `cljn_record_map` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L20)), `cljn_type_key` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L50)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L120)), `cljn_contains` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L143)), `cljn_assoc` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L219)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L227)) and 2 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `HMap`

**struct** · [lines 95–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L95)

```c
typedef struct { … } HMap;
```

T_HMAP/T_HSET: count and root MNode.

**Used by** (19): `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L248)), `cljn_spread_args` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L210)), `cljn_set_conj` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L43)), `cljn_set_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L86)), `map_entry_seq` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L259)), `hmap_from_arraymap` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L338)), `cljn_map_get` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L362)), `cljn_map_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L373)), `cljn_map_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L388)), `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L437](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L437)), `cljn_map_keys` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L502)), `cljn_map_vals` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L545)) and 7 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (1): `test_hamt_promotion_update_and_demotion` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L318))  

### `MNode`

**struct** · [lines 96–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L96)

```c
typedef struct { … } MNode;
```

2*popcount slots

**Used by** (15): `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L271)), `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L227)), `cljn_set_conj` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L55)), `mnode_alloc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L122)), `node_get` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L132)), `merge_two` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L154)), `node_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L185)), `hmap_cons_walk` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L236)), `hnode_all_in` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L279)), `hnode_push_keys` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L297)), `hmap_from_arraymap` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L337)), `hmap_dissoc_walk` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L476)) and 3 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `MColl`

**struct** · [lines 97–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L97)

```c
typedef struct { … } MColl;
```

2n

**Used by** (11): `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L276)), `node_get` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L128)), `merge_two` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L146)), `node_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L169)), `hmap_cons_walk` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L230)), `hnode_all_in` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L274)), `hnode_push_keys` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L293)), `hmap_dissoc_walk` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L469](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L469)), `hmap_node_subset` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L514)), `sb_write_hmap` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L64)), `sb_write_hset` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L92))  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `TNode`

**struct** · [lines 102–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L102)

```c
typedef struct { … } TNode;
```

Persistent left-leaning red-black tree. Sorted sets store value == key and
ordering is defined by cljn_compare.

**Used by** (18): `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L265)), `tn_red` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L81)), `tn_alloc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L84)), `tn_copy` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L90)), `tn_rot_left` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L94)), `tn_rot_right` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L100)), `tn_flip` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L106)), `tn_fixup` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L116)), `tn_insert` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L125)), `tn_get` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L136)), `tn_walk_desc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L150)), `cljn_sorted_assoc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L182)) and 6 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (1): `llrb_black_height` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L342))  

### `Sorted`

**struct** · [lines 103–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L103)

```c
typedef struct { … } Sorted;
```

T_SMAP / T_SSET

**Used by** (15): `(top level)` in [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L108)), `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L251)), `cljn_spread_args` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L212)), `sorted_alloc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L165)), `cljn_sorted_assoc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L178)), `cljn_sorted_get` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L192)), `cljn_sorted_contains` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L197)), `cljn_sorted_first` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L201)), `sorted_seq` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L211)), `cljn_sorted_dissoc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L257)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L130)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L195)) and 3 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (1): `test_sorted_map_llrb_invariants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L367))  

### `Edit`

**struct** · [lines 106–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L106)

```c
typedef struct { … } Edit;
```

Structural vector transients own editable trie nodes through a unique token.
Map/set transients are mutable boxes around persistent values.

**Used by** (1): `cljn_edit_new` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L26))  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `WR_STDOUT…`

**enum** · [lines 108–108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L108)

```c
enum { … }
```

Writer destination for standard streams, string capture, or FILE*.

### `Writer`

**struct** · [lines 109–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L109)

```c
typedef struct { … } Writer;
```

T_WRITER; fp=FILE* p/ WR_FILE

**Used by** (17): `class_code_of_stream` in [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L43)), `gc_finalize` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L318)), `cljn_out_check` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L153)), `cljn_output_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L423)), `cljn_byte_output_p` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L464)), `cljn_writer` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L556](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L556)), `cljn_close` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L589](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L589)), `cljn_flush` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L603)), `cljn_truncate_file` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L629](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L629)), `cljn_file_writer_p` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L654](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L654)), `mk_std_writer` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L23)), `writer_write` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L127)) and 5 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `RD_STDIN…`

**enum** · [lines 111–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L111)

```c
enum { … }
```

Reader source for stdin, an in-memory Str cursor, or FILE*.

### `Reader`

**struct** · [lines 113–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L113)

```c
typedef struct { … } Reader;
```

`pushback` holds one unread immediate Char (or NIL); `closed` gates further I/O.

**Used by** (21): `class_code_of_stream` in [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L40)), `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L263)), `gc_finalize` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L324)), `cljn_read_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L399)), `cljn_read_block` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L435)), `cljn_byte_input_p` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L460)), `cljn_reader` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L574](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L574)), `cljn_close` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L593)), `cljn_seek_file` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L614)), `cljn_position_file` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L641)), `cljn_file_reader_p` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L650](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L650)), `cljn_read_from` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L352)) and 9 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `Bytes`

**struct** · [lines 116–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L116)

```c
typedef struct { … } Bytes;
```

Binary array, mutable only through `aset` (#452). GC treats it as a leaf and
sweep frees `data`.

**Used by** (22): `gc_finalize` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L328)), `bytes_alloc` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L280)), `cljn_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L291)), `cljn_bytes_to_string` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L298)), `cljn_bytes_of_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L315)), `cljn_bytes_to_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L327)), `cljn_valid_utf8` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L339)), `cljn_bget` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L382)), `cljn_read_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L400)), `cljn_write_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L416)), `cljn_output_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L426)), `cljn_slurp_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L487)) and 10 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (1): `test_http_response_render_has_exact_size` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L127))  

### `Float`

**struct** · [lines 118–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L118)

```c
typedef struct { … } Float;
```

Boxed IEEE-754 double. GC leaf; arithmetic promotes fixnums to this.

**Used by** (8): `jb_cache_classes` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L150)), `jb_to_java` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L307)), `mk_float` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L22)), `num_to_double` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L37)), `num_is_nan` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L114)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L182)), `cljn_int` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L258)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L498](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L498))  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `StrBuilder`

**struct** · [lines 122–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L122)

```c
typedef struct { … } StrBuilder;
```

java.lang.StringBuilder (#324): owned WTF-8 buffer `buf[0..len)` of `cap`
bytes, `units` UTF-16 units of content and the JVM logical `capacity`. GC leaf;
sweep frees `buf`.

**Used by** (9): `gc_finalize` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L329)), `write_string_builder` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L126)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L506)), `sbuilder_require` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L26)), `sbuilder_reserve` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L55)), `sbuilder_append_bytes` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L77)), `cljn_sb_new` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L99)), `cljn_sb_append` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L115)), `cljn_sb_to_string` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L127))  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (1): `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1083](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1083))  

### `HostObject`

**struct** · [lines 127–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L127)

```c
typedef struct { … } HostObject;
```

T_HOST

**Used by** (20): `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L285)), `cljn_slurp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L55)), `cljn_type_key` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L46)), `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L390)), `write_stack_frame` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L151)), `write_throwable_text` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L183)), `write_throwable_via` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L197)), `throwable_root` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L211)), `write_throwable` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L227)), `write_object_form` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L252)), `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L268)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L507)) and 8 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (4): `test_host_objects_keep_slots_and_print` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1189)), `test_infinite_repeat_is_its_own_rest` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1244)), `test_persistent_queue_conj_and_seq` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1377)), `test_var_prints_its_qualified_name` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1401))  

### `JavaHandle`

**struct** · [lines 132–132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L132)

```c
typedef struct { … } JavaHandle;
```

JVM object handle (ADR-0024, #459): owns one opaque JNI global reference.
GC leaf; the sweep releases the reference through jvm_hooks.release. Only a
program built with --jvm-interop links the bridge fragment (jvm_bridge.c),
which installs the hooks and is the only creator of handles.

**Used by** (4): `jb_to_java` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L309)), `jb_handle` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L330)), `gc_finalize` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L331)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L509))  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `JvmBridgeHooks`

**struct** · [lines 136–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L136-L140)

```c
typedef struct { … } JvmBridgeHooks;
```

Bridge entry points installed by jvm_bridge.c before main; all NULL in a
program without interop, which then never loads libjvm. `write` renders a
handle into a print buffer (an `SB *`) in print mode `mode`.

**Used by** (1): `(top level)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L141))  

### `HttpServer`

**struct** · [lines 159–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L159)

```c
typedef struct { … } HttpServer;
```

Loopback HTTP server (T_HTTP_SERVER, ADR-0013 Gate 4): listener, the descriptor
of the request being answered (-1 between requests) and the owned connection
table of persistent connections (ADR-0025). GC leaf; the sweep closes and frees
all. No Clojure closure or OS address escapes into a Value.

**Used by** (12): `gc_finalize` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L334)), `http_server_listen` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L177)), `cljn_http_server_port` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L202)), `http_accept_one` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L219)), `http_handle_events` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L235)), `http_next_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L254)), `http_drop_unanswered` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L282)), `http_take_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L297)), `cljn_http_server_accept` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L321)), `http_finish_current` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L359](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L359)), `cljn_http_server_respond` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L380)), `cljn_http_server_close` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L411))  
**Calls** (2): [`Obj`](clojure-codegen-runtime-00_types_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  
**Exercised by tests** (4): `test_listener_queues_more_than_sixteen_handshakes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L544)), `test_server_keeps_connections_open` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L631](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L631)), `test_server_drops_truncated_and_skips_idle_clients` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L743](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L743)), `http_test_bound_address` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L773](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L773))  

### `TBox`

**struct** · [lines 160–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L160)

```c
typedef struct { … } TBox;
```

T_TBOX (mapa/set transiente)

**Used by** (9): `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L259)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L132)), `cljn_contains` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L148)), `cljn_transient` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L33)), `cljn_conj_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L85)), `cljn_assoc_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L116)), `cljn_dissoc_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L126)), `cljn_persistent_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L140)), `cljn_count` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L493))  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `Ref`

**struct** · [lines 163–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L163)

```c
typedef struct { … } Ref;
```

T_REF: atom (kind 0), volatile (1), pending delay holding its thunk (2) or
realized delay holding its value (3) (issue #280). `value` is a GC edge.

**Used by** (5): `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L261)), `ref_require` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L644)), `cljn_ref_new` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L654](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L654)), `cljn_ref_put` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L667](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L667)), `cljn_ref_kind` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L675](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L675))  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `VNode`

**struct** · [lines 170–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L170)

```c
typedef struct { … } VNode;
```

T_VNODE: children or elements.

**Used by** (19): `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L234)), `vnode_new` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L11)), `vnode_copy` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L19)), `vnode_new_edit` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L28)), `vnode_copy_edit` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L30)), `vnode_editable` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L32)), `new_path_edit` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L36)), `tv_push_tail` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L44)), `tv_do_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L61)), `cljn_vec_of` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L106)), `pv_nth` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L116)), `new_path` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L124)) and 7 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `PVec`

**struct** · [lines 173–173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L173)

```c
typedef struct { … } PVec;
```

Persistent vector (T_VEC): element count, bit shift of the root level, root
and tail VNodes, and the number of elements held in the tail.

**Used by** (28): `(top level)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L176)), `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L239)), `cljn_bytes_of_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L307)), `http_header_lines` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L242)), `http_header_line` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L247)), `cljn_spread_args` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L204)), `cljn_vec_empty` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L80)), `cljn_vec_of` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L105)), `pv_tailoff` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L112)), `pv_nth` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L115)), `cljn_vec_conj` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L153)), `cljn_vec_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L203)) and 16 more  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (2): `test_vector_trie_boundaries_and_persistence` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L238)), `test_vec_of_fills_one_tail` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L278))  

### `TVec`

**struct** · [lines 175–175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L175)

```c
typedef struct { … } TVec;
```

Transient vector extends the PVec field prefix with its ownership token.

**Used by** (6): `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L254)), `cljn_transient` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L20)), `tv_check` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L40)), `cljn_conj_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L51)), `cljn_assoc_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L96)), `cljn_persistent_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L142))  
**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)
