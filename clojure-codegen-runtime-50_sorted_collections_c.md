# `src/compiler/clojure-codegen/runtime/50_sorted_collections.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [50_sorted_collections.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c) · **Language:** C · **Lines:** 251 · **Functions:** 30 (21 documented)

## Overview

Persistent sorted maps and sets implemented as LLRB trees.

The current total order is fixnums, strings, keywords, then other Values.
Fixnums compare numerically, strings and keywords lexicographically, and
unequal remaining values use stable identity order. Updates path-copy and
rebalance O(log n) nodes.

## At a glance

- **Defines:** 30 c function
- **Entry points** (public or exported): `cljn_compare`, `cljn_sorted_map_empty`, `cljn_sorted_set_empty`, `cljn_sorted_assoc`, `cljn_sorted_set_conj`, `cljn_sorted_get`, `cljn_sorted_contains`, `cljn_sorted_first`, `cljn_sorted_dissoc`
- **Used by:** [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (9), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (7), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (6), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (4), [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (4)
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (15), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (6), [00_types.c](clojure-codegen-runtime-00_types_c) (3), [30_vector.c](clojure-codegen-runtime-30_vector_c) (3), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (2), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (1), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (1)
- **Exercised by tests in:** [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (9), [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (9)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L9) | c function | `cmp_bytes` | Persistent sorted maps and sets implemented as LLRB trees. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L16) | c function | `compare_class` | Ordering class: fixnum 0, string 1, keyword 2, symbol 3, vector 4, other 5. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L35) | c function | `compare_vectors` | Order two persistent vectors as the JVM `APersistentVector.compareTo` does. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L47) | c function | `compare_raw` | *undocumented* |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L64) | c function | `cljn_compare` | Compare two Values and return tagged fixnum -1, 0, or 1; does not allocate. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L67) | c function | `cljn_vec_pair` | Build a two-element map-entry vector inside an existing no-GC context. |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L76) | c function | `tn_red` | *undocumented* |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L77) | c function | `tn_alloc` | *undocumented* |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L82) | c function | `tn_copy` | *undocumented* |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L86) | c function | `tn_rot_left` | LLRB rotations and color flip require the caller's no-GC region. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L91) | c function | `tn_rot_right` | *undocumented* |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L96) | c function | `tn_flip` | *undocumented* |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L102) | c function | `tn_fixup` | *undocumented* |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L110) | c function | `tn_insert` | Insert or update (key, value), returning a rebalanced copied subtree. |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L119) | c function | `tn_get` | *undocumented* |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L133) | c function | `tn_walk_desc` | Traverse descending while prepending onto the rooted accumulator at gc_sp - 1, yielding an ascending final list of keys (mode 0), values (1) or entries (2). |
| [148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L148) | c function | `sorted_alloc` | *undocumented* |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L154) | c function | `cljn_sorted_map_empty` | Allocate an empty persistent sorted map. |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L156) | c function | `cljn_sorted_set_empty` | Allocate an empty persistent sorted set. |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L159) | c function | `cljn_sorted_assoc` | Associate a key/value pair and return a persistent sorted collection. |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L173) | c function | `cljn_sorted_set_conj` | Add `x` to a sorted set by storing x as both key and value. |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L175) | c function | `cljn_sorted_get` | Return the value for `k`, or NIL when absent. |
| [180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L180) | c function | `cljn_sorted_contains` | Return tagged boolean key membership. |
| [184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L184) | c function | `cljn_sorted_first` | Return the least set item or [key value] map entry. |
| [193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L193) | c function | `sorted_seq` | Materialize ascending keys, values, or entries into a rooted list. |
| [201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L201) | c function | `tn_all_in` | Test whether every tree key belongs to another set representation. |
| [209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L209) | c function | `tn_map_subset` | Test whether every tree entry is present and equal in another map. |
| [218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L218) | c function | `tn_push_spread` | Push ascending set items or map-entry vectors for apply/spread. |
| [229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L229) | c function | `tn_reassoc_walk` | Rebuild by reinserting every entry except `skip`, avoiding LLRB deletion. |
| [240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L240) | c function | `cljn_sorted_dissoc` | Remove key `k` by rebuilding the map; missing keys return `m`. |

## Items

### `cmp_bytes`

**c function** · `static` · [lines 9–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L9-L14)

```c
static int cmp_bytes(const char *a, size_t la, const char *b, size_t lb)
```

Persistent sorted maps and sets implemented as LLRB trees.

The current total order is fixnums, strings, keywords, then other Values.
Fixnums compare numerically, strings and keywords lexicographically, and
unequal remaining values use stable identity order. Updates path-copy and
rebalance O(log n) nodes.

**Used by** (1): `compare_raw` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L55))  

### `compare_class`

**c function** · `static` · [lines 16–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L16-L27)

```c
static int compare_class(Value v)
```

Ordering class: fixnum 0, string 1, keyword 2, symbol 3, vector 4, other 5.

**Used by** (1): `compare_raw` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L52))  
**Calls** (2): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `compare_vectors`

**c function** · `static` · [lines 35–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L35-L46)

```c
static int compare_vectors(PVec *a, PVec *b)
```

Order two persistent vectors as the JVM `APersistentVector.compareTo` does.

The shorter vector precedes; equal lengths compare element by element. Does
not allocate. O(n) element comparisons, recursive for nested vectors.

**Used by** (1): `compare_raw` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L57))  
**Calls** (2): [`pv_nth`](clojure-codegen-runtime-30_vector_c), [`compare_raw`](clojure-codegen-runtime-50_sorted_collections_c)  

### `compare_raw`

**c function** · `static` · [lines 47–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L47-L62)

```c
static int compare_raw(Value a, Value b)
```

*undocumented.*

**Used by** (5): `(top level)` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L28)), `compare_vectors` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L40)), `cljn_compare` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L64)), `tn_insert` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L113)), `tn_get` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L122))  
**Calls** (6): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`cmp_bytes`](clojure-codegen-runtime-50_sorted_collections_c), [`compare_class`](clojure-codegen-runtime-50_sorted_collections_c), [`compare_vectors`](clojure-codegen-runtime-50_sorted_collections_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `llrb_black_height` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L349))  

### `cljn_compare`

**c function** · `extern` · [lines 64–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L64)

```c
Value cljn_compare(Value a, Value b)
```

Compare two Values and return tagged fixnum -1, 0, or 1; does not allocate.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L490))  
**Calls** (1): [`compare_raw`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L42)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L208)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L659](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L659))  

### `cljn_vec_pair`

**c function** · `static` · [lines 67–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L67-L74)

```c
static Value cljn_vec_pair(Value k, Value v)
```

Build a two-element map-entry vector inside an existing no-GC context.

**Used by** (5): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L233)), `hmap_cons_item` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L208)), `tn_walk_desc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L140)), `cljn_sorted_first` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L190)), `tn_push_spread` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L222))  
**Calls** (2): [`cljn_vec_conj`](clojure-codegen-runtime-30_vector_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c)  

### `tn_red`

**c function** · `static` · [lines 76–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L76)

```c
static int tn_red(Value n)
```

*undocumented.*

**Used by** (1): `tn_fixup` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L104))  
**Exercised by tests** (2): `llrb_black_height` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L344)), `test_sorted_map_llrb_invariants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L368))  

### `tn_alloc`

**c function** · `static` · [lines 77–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L77-L81)

```c
static TNode *tn_alloc(Value key, Value val, Value left, Value right, int red)
```

*undocumented.*

**Used by** (5): `tn_copy` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L83)), `tn_rot_left` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L88)), `tn_rot_right` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L93)), `tn_flip` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L98)), `tn_insert` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L111))  
**Calls** (1): [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `tn_copy`

**c function** · `static` · [lines 82–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L82-L84)

```c
static TNode *tn_copy(TNode *o, Value left, Value right)
```

*undocumented.*

**Used by** (1): `tn_insert` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L114))  
**Calls** (1): [`tn_alloc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_rot_left`

**c function** · `static` · [lines 86–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L86-L90)

```c
static Value tn_rot_left(TNode *h)
```

LLRB rotations and color flip require the caller's no-GC region.

**Used by** (1): `tn_fixup` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L104))  
**Calls** (1): [`tn_alloc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_rot_right`

**c function** · `static` · [lines 91–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L91-L95)

```c
static Value tn_rot_right(TNode *h)
```

*undocumented.*

**Used by** (1): `tn_fixup` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L105))  
**Calls** (1): [`tn_alloc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_flip`

**c function** · `static` · [lines 96–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L96-L101)

```c
static Value tn_flip(TNode *h)
```

*undocumented.*

**Used by** (1): `tn_fixup` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L106))  
**Calls** (1): [`tn_alloc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_fixup`

**c function** · `static` · [lines 102–108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L102-L108)

```c
static Value tn_fixup(Value hv)
```

*undocumented.*

**Used by** (1): `tn_insert` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L117))  
**Calls** (4): [`tn_flip`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_red`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_rot_left`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_rot_right`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_insert`

**c function** · `static` · [lines 110–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L110-L118)

```c
static Value tn_insert(Value hv, Value key, Value val, int *added)
```

Insert or update (key, value), returning a rebalanced copied subtree.

**Used by** (1): `cljn_sorted_assoc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L164))  
**Calls** (4): [`compare_raw`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_alloc`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_copy`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_fixup`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_get`

**c function** · `static` · [lines 119–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L119-L127)

```c
static Value tn_get(Value hv, Value key)
```

*undocumented.*

**Used by** (4): `cljn_sorted_get` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L176)), `cljn_sorted_contains` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L181)), `cljn_sorted_dissoc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L242)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L129))  
**Calls** (1): [`compare_raw`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_walk_desc`

**c function** · `static` · [lines 133–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L133-L146)

```c
static void tn_walk_desc(Value hv, int mode)
```

Traverse descending while prepending onto the rooted accumulator at gc_sp - 1,
yielding an ascending final list of keys (mode 0), values (1) or entries (2).
GC: a fresh `[k v]` entry is rooted while its cell is allocated (#316).

**Used by** (1): `sorted_seq` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L195))  
**Calls** (4): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_pair`](clojure-codegen-runtime-50_sorted_collections_c)  

### `sorted_alloc`

**c function** · `static` · [lines 148–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L148-L152)

```c
static Value sorted_alloc(int type)
```

*undocumented.*

**Used by** (2): `cljn_sorted_map_empty` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L154)), `cljn_sorted_set_empty` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L156))  
**Calls** (1): [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `cljn_sorted_map_empty`

**c function** · `extern` · [lines 154–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L154)

```c
Value cljn_sorted_map_empty(void)
```

Allocate an empty persistent sorted map. O(1).

**Used by** (2): `cljn_sorted_dissoc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L244)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L480))  
**Calls** (1): [`sorted_alloc`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (4): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L66)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L262)), `test_sorted_map_llrb_invariants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L359](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L359)), `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1274))  

### `cljn_sorted_set_empty`

**c function** · `extern` · [lines 156–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L156)

```c
Value cljn_sorted_set_empty(void)
```

Allocate an empty persistent sorted set. O(1).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L486](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L486))  
**Calls** (1): [`sorted_alloc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `cljn_sorted_assoc`

**c function** · `extern` · [lines 159–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L159-L171)

```c
Value cljn_sorted_assoc(Value m, Value k, Value v)
```

Associate a key/value pair and return a persistent sorted collection. O(log n).

**Used by** (5): `cljn_sorted_set_conj` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L173)), `tn_reassoc_walk` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L234)), `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L197)), `cljn_assoc` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L226)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L489))  
**Calls** (4): [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`tn_insert`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L67)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L265)), `test_sorted_map_llrb_invariants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L364))  

### `cljn_sorted_set_conj`

**c function** · `extern` · [lines 173–173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L173)

```c
Value cljn_sorted_set_conj(Value s, Value x)
```

Add `x` to a sorted set by storing x as both key and value. O(log n).

**Used by** (1): `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L182))  
**Calls** (1): [`cljn_sorted_assoc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `cljn_sorted_get`

**c function** · `extern` · [lines 175–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L175-L178)

```c
Value cljn_sorted_get(Value m, Value k)
```

Return the value for `k`, or NIL when absent. O(log n), no allocation.

**Used by** (3): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L238)), `cljn_map_get` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L350)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L128))  
**Calls** (1): [`tn_get`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L68)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L269)), `test_sorted_map_llrb_invariants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L384))  

### `cljn_sorted_contains`

**c function** · `extern` · [lines 180–182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L180-L182)

```c
Value cljn_sorted_contains(Value m, Value k)
```

Return tagged boolean key membership. O(log n), no allocation.

**Used by** (3): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L239)), `cljn_map_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L359](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L359)), `cljn_contains` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L145))  
**Calls** (2): [`tn_get`](clojure-codegen-runtime-50_sorted_collections_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `test_sorted_map_llrb_invariants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L385))  

### `cljn_sorted_first`

**c function** · `extern` · [lines 184–191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L184-L191)

```c
Value cljn_sorted_first(Value m)
```

Return the least set item or [key value] map entry. O(log n).

**Used by** (1): `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L401))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_vec_pair`](clojure-codegen-runtime-50_sorted_collections_c)  

### `sorted_seq`

**c function** · `static` · [lines 193–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L193-L199)

```c
static Value sorted_seq(Value m, int mode)
```

Materialize ascending keys, values, or entries into a rooted list.

**Used by** (5): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L241)), `map_entry_seq` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L243)), `cljn_map_keys` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L483)), `cljn_map_vals` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L526)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L439))  
**Calls** (3): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`tn_walk_desc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_all_in`

**c function** · `static` · [lines 201–207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L201-L207)

```c
static int tn_all_in(Value node, Value other)
```

Test whether every tree key belongs to another set representation.

**Used by** (2): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L242)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L195))  
**Calls** (2): [`cljn_contains`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_truthy`](clojure-codegen-runtime-80_core_operations_c)  

### `tn_map_subset`

**c function** · `static` · [lines 209–216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L209-L216)

```c
static int tn_map_subset(Value node, Value other)
```

Test whether every tree entry is present and equal in another map.

**Used by** (2): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L243)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L211))  
**Calls** (4): [`cljn_map_contains`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_get`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c), [`cljn_truthy`](clojure-codegen-runtime-80_core_operations_c)  

### `tn_push_spread`

**c function** · `static` · [lines 218–227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L218-L227)

```c
static int64_t tn_push_spread(Value node, int entries)
```

Push ascending set items or map-entry vectors for apply/spread.

**Used by** (2): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L199)), `cljn_spread_args` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L212))  
**Calls** (2): [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`cljn_vec_pair`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_reassoc_walk`

**c function** · `static` · [lines 229–238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L229-L238)

```c
static void tn_reassoc_walk(Value node, Value skip)
```

Rebuild by reinserting every entry except `skip`, avoiding LLRB deletion.

**Used by** (1): `cljn_sorted_dissoc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L246))  
**Calls** (2): [`cljn_sorted_assoc`](clojure-codegen-runtime-50_sorted_collections_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_sorted_dissoc`

**c function** · `extern` · [lines 240–250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L240-L250)

```c
Value cljn_sorted_dissoc(Value m, Value k)
```

Remove key `k` by rebuilding the map; missing keys return `m`. O(n log n).

**Used by** (2): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L237)), `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L420))  
**Calls** (6): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`cljn_sorted_map_empty`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_get`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_reassoc_walk`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (1): `test_sorted_map_llrb_invariants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L374))
