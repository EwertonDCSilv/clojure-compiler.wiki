# `src/compiler/clojure-codegen/runtime/00_types.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [00_types.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c) · **Language:** C · **Lines:** 170 · **Functions:** 11 (3 documented)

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
- **Used by:** [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (37), [10_gc.c](clojure-codegen-runtime-10_gc_c) (8), [90_print.c](clojure-codegen-runtime-90_print_c) (8), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (6), [130_io.c](clojure-codegen-runtime-130_io_c) (4), [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) (3), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (3), [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) (3), [95_strings.c](clojure-codegen-runtime-95_strings_c) (3), [85_writers.c](clojure-codegen-runtime-85_writers_c) (2), [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) (2), [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) (2) and 6 more files
- **Depends on:** [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L30) | macro | `IS_FIX` | *undocumented* |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L32) | macro | `MK_FIX` | Shift through unsigned arithmetic to avoid signed-negative shift UB. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L33) | macro | `FIX` | *undocumented* |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L34) | macro | `IS_PTR` | *undocumented* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L37) | macro | `IS_CHAR` | Characters are immediate Unicode scalar values and are invisible to GC. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L38) | macro | `MK_CHAR` | *undocumented* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L39) | macro | `CHAR_CP` | *undocumented* |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L49) | macro | `IS_BYTE` | *undocumented* |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L50) | macro | `MK_BYTE` | *undocumented* |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L51) | macro | `BYTE_VAL` | *undocumented* |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L54) | c function | `num_unbyte` | `v` with a Byte replaced by the fixnum of the same value, as Clojure widens a Byte operand to long; every other Value is returned unchanged. |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L60) | enum | `(anonymous)` | *undocumented* |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L67) | struct | `Obj` | *undocumented* |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L77) | struct | `(anonymous)` | Text object for T_STR, T_SYM and T_KW. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L78) | struct | `(anonymous)` | *undocumented* |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L80) | struct | `(anonymous)` | First-class function: entry address, canonical arity, and captured Values. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L82) | struct | `(anonymous)` | Small immutable collections stored as flat arrays. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L83) | struct | `(anonymous)` | typedef struct { Obj h; int64_t len; Value items[]; } Vec;    /* set (array simples) |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L84) | struct | `(anonymous)` | typedef struct { Obj h; int64_t n; Value kv[]; } Map;         /* array-map: kv[2n] (mantém ordem, <=8) |
| [88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L88) | struct | `(anonymous)` | *undocumented* |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L89) | struct | `(anonymous)` | *undocumented* |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L90) | struct | `(anonymous)` | typedef struct { Obj h; uint32_t bitmap; Value arr[]; } MNode; /* 2*popcount slots |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L95) | struct | `(anonymous)` | Persistent left-leaning red-black tree. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L96) | struct | `(anonymous)` | *undocumented* |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L99) | struct | `(anonymous)` | Structural vector transients own editable trie nodes through a unique token. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L101) | enum | `(anonymous)` | Writer destination for standard streams, string capture, or FILE*. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L102) | struct | `(anonymous)` | *undocumented* |
| [104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L104) | enum | `(anonymous)` | Reader source for stdin, an in-memory Str cursor, or FILE*. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L106) | struct | `(anonymous)` | `pushback` holds one unread immediate Char (or NIL); `closed` gates further I/O. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L109) | struct | `(anonymous)` | Binary array, mutable only through `aset` (#452). |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L111) | struct | `(anonymous)` | Boxed IEEE-754 double. |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L115) | struct | `(anonymous)` | java.lang.StringBuilder (#324): owned WTF-8 buffer `buf[0..len)` of `cap` bytes, `units` UTF-16 units of content and the JVM logical `capacity`. |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L120) | struct | `(anonymous)` | *undocumented* |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L125) | struct | `(anonymous)` | JVM object handle (ADR-0024, #459): owns one opaque JNI global reference. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L129) | struct | `JvmBridgeHooks` | Bridge entry points installed by jvm_bridge.c before main; all NULL in a program without interop, which then never loads libjvm. |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L154) | struct | `(anonymous)` | *undocumented* |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L155) | struct | `(anonymous)` | *undocumented* |
| [158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L158) | struct | `(anonymous)` | T_REF: atom (kind 0), volatile (1), pending delay holding its thunk (2) or realized delay holding its value (3) (issue #280). |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L165) | struct | `(anonymous)` | *undocumented* |
| [166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L166) | struct | `(anonymous)` | *undocumented* |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L168) | struct | `(anonymous)` | Transient vector extends the PVec field prefix with its ownership token. |

## Items

### `IS_FIX`

**macro** · [lines 30–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L30)

```c
#define IS_FIX(v)  ((v) & 1)
```

*undocumented.*

**Used by** (43): `jb_to_java` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L297)), `cljn_bytes_of_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L312)), `cljn_bget` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L380)), `cljn_read_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L398](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L398)), `cljn_read_block` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L434)), `http_resp_read` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L323)), `http_port_of` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L124)), `cljn_vec_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L184)), `cljn_hash` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L100)), `compare_class` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L17)), `compare_raw` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L50)), `cljn_type_key` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L34)) and 31 more  
**Exercised by tests** (1): `test_tagged_values_and_truthiness` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L26))  

### `MK_FIX`

**macro** · [lines 32–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L32)

```c
#define MK_FIX(n)  ((Value)(((uintptr_t)(intptr_t)(n) << 1) | 1u))
```

Shift through unsigned arithmetic to avoid signed-negative shift UB.

### `FIX`

**macro** · [lines 33–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L33)

```c
#define FIX(v)     ((intptr_t)(v) >> 1)
```

*undocumented.*

### `IS_PTR`

**macro** · [lines 34–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L34)

```c
#define IS_PTR(v)  (((v) & 7) == 0)
```

*undocumented.*

**Used by** (3): `obj_type` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L87)), `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L192)), `print_hooked` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L394))  

### `IS_CHAR`

**macro** · [lines 37–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L37)

```c
#define IS_CHAR(v)  (((v) & 7) == 4)
```

Characters are immediate Unicode scalar values and are invisible to GC.

**Used by** (7): `jb_to_java` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L300)), `cljn_char` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L242)), `cljn_int` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L251)), `cljn_charp` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L258)), `cljn_unread_char_to` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L329)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L439)), `cljn_str_split` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L592](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L592))  

### `MK_CHAR`

**macro** · [lines 38–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L38)

```c
#define MK_CHAR(cp) ((Value)(((uintptr_t)(uint32_t)(cp) << 3) | 4u))
```

*undocumented.*

### `CHAR_CP`

**macro** · [lines 39–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L39)

```c
#define CHAR_CP(v)  ((uint32_t)((uintptr_t)(v) >> 3))
```

*undocumented.*

**Used by** (5): `jb_to_java` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L300)), `cljn_int` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L251)), `cljn_read_line_from` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L290)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L439)), `cljn_str_split` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L593))  

### `IS_BYTE`

**macro** · [lines 49–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L49)

```c
#define IS_BYTE(v)  ((((uintptr_t)(v)) & ~(uintptr_t)BYTE_PAYLOAD_MASK) == BYTE_TAG)
```

*undocumented.*

**Used by** (5): `num_unbyte` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L54)), `cljn_type_key` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L35)), `num_to_double` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L36)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L167)), `cljn_intp` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L269))  

### `MK_BYTE`

**macro** · [lines 50–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L50)

```c
#define MK_BYTE(n)  ((Value)(((uintptr_t)(uint8_t)(n) << 4) | BYTE_TAG))
```

*undocumented.*

**Used by** (3): `cljn_unchecked_byte` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L282)), `bytes_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L355)), `bytes_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L367))  

### `BYTE_VAL`

**macro** · [lines 51–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L51)

```c
#define BYTE_VAL(v) ((intptr_t)(int8_t)(uint8_t)(((uintptr_t)(v)) >> 4))
```

*undocumented.*

**Used by** (2): `num_unbyte` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L54)), `num_to_double` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L36))  

### `num_unbyte`

**c function** · `static` · [lines 54–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L54)

```c
static inline Value num_unbyte(Value v)
```

`v` with a Byte replaced by the fixnum of the same value, as Clojure widens a
Byte operand to long; every other Value is returned unchanged. Pure.

**Used by** (13): `cljn_hash` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L99)), `compare_raw` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L48)), `need_fix` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L11)), `cljn_add` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L42)), `cljn_sub` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L49)), `cljn_mul` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L56)), `cljn_div` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L63)), `cljn_inc` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L86)), `cljn_dec` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L92)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L167)), `cljn_char` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L241)), `cljn_int` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L250)) and 1 more  
**Calls** (2): [`BYTE_VAL`](clojure-codegen-runtime-00_types_c), [`IS_BYTE`](clojure-codegen-runtime-00_types_c)  

### `(anonymous)`

**enum** · [lines 60–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L60-L65)

```c
enum { T_STR = 1, T_CONS = 2, T_FN = 3, T_KW = 4, T_VEC = 5, T_MAP = 6, T_SET = 7, T_RECORD = 8,
```

*undocumented.*

### `Obj`

**struct** · [lines 67–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L67-L73)

```c
typedef struct Obj
```

*undocumented.*

**Used by** (9): `(anonymous)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L77)), `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L44)), `obj_type` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L87)), `obj_alloc` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L138)), `gc_mark` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L193)), `gc_finalize` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L283)), `gc_sweep` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L317)), `cljn_gc_live_objects` in [120_test_introspection.c](clojure-codegen-runtime-120_test_introspection_c) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/120_test_introspection.c#L9)), `cljn_hash` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L112))  

### `(anonymous)`

**struct** · [lines 77–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L77)

```c
typedef struct { Obj h; size_t len; char *data; } Str;
```

Text object for T_STR, T_SYM and T_KW. `data` points just past the header
when the text is at most STR_INLINE_MAX bytes (#479); otherwise it is an owned
buffer that the sweep frees. INVARIANT: `data` never changes after creation.

**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  

### `(anonymous)`

**struct** · [lines 78–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L78)

```c
typedef struct { Obj h; Value head; Value tail; } Cons;
```

*undocumented.*

### `(anonymous)`

**struct** · [lines 80–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L80)

```c
typedef struct { Obj h; void *code; int64_t arity; int64_t nfree; Value freev[]; } Fn;
```

First-class function: entry address, canonical arity, and captured Values.

### `(anonymous)`

**struct** · [lines 82–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L82)

```c
typedef struct { Obj h; int64_t len; Value items[]; } Vec;    /* set (array simples) */
```

Small immutable collections stored as flat arrays.

### `(anonymous)`

**struct** · [lines 83–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L83)

```c
typedef struct { Obj h; int64_t n; Value kv[]; } Map;         /* array-map: kv[2n] (mantém ordem, <=8) */
```

typedef struct { Obj h; int64_t len; Value items[]; } Vec;    /* set (array simples)

### `(anonymous)`

**struct** · [lines 84–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L84)

```c
typedef struct { Obj h; Value type_name; Value map; } Record; /* defrecord: nome + mapa */
```

typedef struct { Obj h; int64_t n; Value kv[]; } Map;         /* array-map: kv[2n] (mantém ordem, <=8)

### `(anonymous)`

**struct** · [lines 88–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L88)

```c
typedef struct { Obj h; int64_t count; Value root; } HMap;
```

*undocumented.*

### `(anonymous)`

**struct** · [lines 89–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L89)

```c
typedef struct { Obj h; uint32_t bitmap; Value arr[]; } MNode; /* 2*popcount slots */
```

*undocumented.*

### `(anonymous)`

**struct** · [lines 90–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L90)

```c
typedef struct { Obj h; uint32_t hash; int64_t n; Value pairs[]; } MColl; /* 2n */
```

typedef struct { Obj h; uint32_t bitmap; Value arr[]; } MNode; /* 2*popcount slots

### `(anonymous)`

**struct** · [lines 95–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L95)

```c
typedef struct { Obj h; Value key; Value val; Value left; Value right; int64_t red; } TNode;
```

Persistent left-leaning red-black tree. Sorted sets store value == key and
ordering is defined by cljn_compare.

### `(anonymous)`

**struct** · [lines 96–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L96)

```c
typedef struct { Obj h; int64_t count; Value root; } Sorted; /* T_SMAP / T_SSET */
```

*undocumented.*

### `(anonymous)`

**struct** · [lines 99–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L99)

```c
typedef struct { Obj h; } Edit;
```

Structural vector transients own editable trie nodes through a unique token.
Map/set transients are mutable boxes around persistent values.

### `(anonymous)`

**enum** · [lines 101–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L101)

```c
enum { WR_STDOUT = 0, WR_STDERR = 1, WR_STRING = 2, WR_FILE = 3, WR_BYTES = 4 };
```

Writer destination for standard streams, string capture, or FILE*.

### `(anonymous)`

**struct** · [lines 102–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L102)

```c
typedef struct { Obj h; int64_t kind; char *buf; size_t len; size_t cap; void *fp; int64_t closed; } Writer; /* T_WRITER; fp=FILE* p/ WR_FILE */
```

*undocumented.*

### `(anonymous)`

**enum** · [lines 104–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L104)

```c
enum { RD_STDIN = 0, RD_STRING = 1, RD_FILE = 2, RD_BYTES = 3 };
```

Reader source for stdin, an in-memory Str cursor, or FILE*.

### `(anonymous)`

**struct** · [lines 106–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L106)

```c
typedef struct { Obj h; int64_t kind; Value src; int64_t pos; void *fp; Value pushback; int64_t closed; } Reader; /* T_READER; fp=FILE* p/ RD_FILE */
```

`pushback` holds one unread immediate Char (or NIL); `closed` gates further I/O.

### `(anonymous)`

**struct** · [lines 109–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L109)

```c
typedef struct { Obj h; int64_t len; uint8_t *data; } Bytes; /* T_BYTES */
```

Binary array, mutable only through `aset` (#452). GC treats it as a leaf and
sweep frees `data`.

### `(anonymous)`

**struct** · [lines 111–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L111)

```c
typedef struct { Obj h; double d; } Float; /* T_FLOAT */
```

Boxed IEEE-754 double. GC leaf; arithmetic promotes fixnums to this.

### `(anonymous)`

**struct** · [lines 115–115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L115)

```c
typedef struct { Obj h; char *buf; size_t len; size_t cap; int64_t units; int64_t capacity; } StrBuilder; /* T_SBUILDER */
```

java.lang.StringBuilder (#324): owned WTF-8 buffer `buf[0..len)` of `cap`
bytes, `units` UTF-16 units of content and the JVM logical `capacity`. GC leaf;
sweep frees `buf`.

### `(anonymous)`

**struct** · [lines 120–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L120)

```c
typedef struct { Obj h; Value cls; Value slots[HOST_SLOTS]; } HostObject; /* T_HOST */
```

*undocumented.*

### `(anonymous)`

**struct** · [lines 125–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L125)

```c
typedef struct { Obj h; void *ref; } JavaHandle; /* T_JAVA */
```

JVM object handle (ADR-0024, #459): owns one opaque JNI global reference.
GC leaf; the sweep releases the reference through jvm_hooks.release. Only a
program built with --jvm-interop links the bridge fragment (jvm_bridge.c),
which installs the hooks and is the only creator of handles.

### `JvmBridgeHooks`

**struct** · [lines 129–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L129-L133)

```c
typedef struct
```

Bridge entry points installed by jvm_bridge.c before main; all NULL in a
program without interop, which then never loads libjvm. `write` renders a
handle into a print buffer (an `SB *`) in print mode `mode`.

**Used by** (1): `(top level)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L134))  

### `(anonymous)`

**struct** · [lines 154–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L154)

```c
typedef struct { Obj h; int listen_fd; int conn_fd; HttpConns *conns; } HttpServer;
```

*undocumented.*

**Calls** (1): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `(anonymous)`

**struct** · [lines 155–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L155)

```c
typedef struct { Obj h; Value inner; } TBox; /* T_TBOX (mapa/set transiente) */
```

*undocumented.*

### `(anonymous)`

**struct** · [lines 158–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L158)

```c
typedef struct { Obj h; int64_t kind; Value value; } Ref;
```

T_REF: atom (kind 0), volatile (1), pending delay holding its thunk (2) or
realized delay holding its value (3) (issue #280). `value` is a GC edge.

### `(anonymous)`

**struct** · [lines 165–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L165)

```c
typedef struct { Obj h; Value edit; Value slots[VWIDTH]; } VNode;
```

*undocumented.*

### `(anonymous)`

**struct** · [lines 166–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L166)

```c
typedef struct { Obj h; int64_t count; int64_t shift; Value root; Value tail; int64_t tail_len; } PVec;
```

*undocumented.*

### `(anonymous)`

**struct** · [lines 168–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L168)

```c
typedef struct { Obj h; int64_t count; int64_t shift; Value root; Value tail; int64_t tail_len; Value edit; } TVec; /* T_TVEC */
```

Transient vector extends the PVec field prefix with its ownership token.
