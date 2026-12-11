# `src/compiler/clojure-codegen/runtime/50_sorted_collections.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [50_sorted_collections.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c) · **Language:** C · **Lines:** 267 · **Functions:** 30 (30 documented)

## Overview

Persistent sorted maps and sets implemented as LLRB trees.

The current total order is fixnums, strings, keywords, symbols, vectors, then
other Values. Fixnums compare numerically; strings, keywords and symbols
bytewise; vectors by length and then element by element; unequal remaining
values use stable identity order. Updates path-copy and
rebalance O(log n) nodes.

## At a glance

- **Defines:** 30 c function
- **Entry points** (public or exported): `cljn_compare`, `cljn_sorted_map_empty`, `cljn_sorted_set_empty`, `cljn_sorted_assoc`, `cljn_sorted_set_conj`, `cljn_sorted_get`, `cljn_sorted_contains`, `cljn_sorted_first`, `cljn_sorted_dissoc`
- **Used by:** [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (9), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (7), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (6), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (4), [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (4)
- **Depends on:** [00_types.c](clojure-codegen-runtime-00_types_c) (29), [10_gc.c](clojure-codegen-runtime-10_gc_c) (15), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (6), [30_vector.c](clojure-codegen-runtime-30_vector_c) (3), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (2), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (1), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (1)
- **Exercised by tests in:** [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (9), [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (9)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L10) | c function | `cmp_bytes` | Persistent sorted maps and sets implemented as LLRB trees. |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L17) | c function | `compare_class` | Ordering class: fixnum 0, string 1, keyword 2, symbol 3, vector 4, other 5. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L36) | c function | `compare_vectors` | Order two persistent vectors as the JVM `APersistentVector.compareTo` does. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L51) | c function | `compare_raw` | Three-way comparison (-1, 0 or 1) behind `compare` and the sorted collections, in the order described in the file header. |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L68) | c function | `cljn_compare` | Compare two Values and return tagged fixnum -1, 0, or 1; does not allocate. |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L71) | c function | `cljn_vec_pair` | Build a two-element map-entry vector inside an existing no-GC context. |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L81) | c function | `tn_red` | Whether `n` is a red node; NIL leaves are black. |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L84) | c function | `tn_alloc` | Allocate a tree node. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L90) | c function | `tn_copy` | Copy node `o` with new children, keeping its key, value and color. |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L94) | c function | `tn_rot_left` | LLRB rotations and color flip require the caller's no-GC region. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L100) | c function | `tn_rot_right` | Right rotation of `h` as a new subtree; the mirror of tn_rot_left. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L106) | c function | `tn_flip` | Color flip: new copies of `h` and both children with inverted colors. |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L115) | c function | `tn_fixup` | Restore the left-leaning red-black invariants at `hv` after an insertion: rotate a right-leaning red link left, rotate two consecutive left reds right, then fl… |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L123) | c function | `tn_insert` | Insert or update (key, value), returning a rebalanced copied subtree. |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L134) | c function | `tn_get` | Value stored under `key` in the tree `hv`, or MNOTFOUND. |
| [148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L148) | c function | `tn_walk_desc` | Traverse descending while prepending onto the rooted accumulator at gc_sp - 1, yielding an ascending final list of keys (mode 0), values (1) or entries (2). |
| [164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L164) | c function | `sorted_alloc` | Allocate an empty sorted collection of type T_SMAP or T_SSET. |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L170) | c function | `cljn_sorted_map_empty` | Allocate an empty persistent sorted map. |
| [172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L172) | c function | `cljn_sorted_set_empty` | Allocate an empty persistent sorted set. |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L175) | c function | `cljn_sorted_assoc` | Associate a key/value pair and return a persistent sorted collection. |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L189) | c function | `cljn_sorted_set_conj` | Add `x` to a sorted set by storing x as both key and value. |
| [191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L191) | c function | `cljn_sorted_get` | Return the value for `k`, or NIL when absent. |
| [196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L196) | c function | `cljn_sorted_contains` | Return tagged boolean key membership. |
| [200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L200) | c function | `cljn_sorted_first` | Return the least set item or [key value] map entry. |
| [209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L209) | c function | `sorted_seq` | Materialize ascending keys, values, or entries into a rooted list. |
| [217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L217) | c function | `tn_all_in` | Test whether every tree key belongs to another set representation. |
| [225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L225) | c function | `tn_map_subset` | Test whether every tree entry is present and equal in another map. |
| [234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L234) | c function | `tn_push_spread` | Push ascending set items or map-entry vectors for apply/spread. |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L245) | c function | `tn_reassoc_walk` | Rebuild by reinserting every entry except `skip`, avoiding LLRB deletion. |
| [256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L256) | c function | `cljn_sorted_dissoc` | Remove key `k` by rebuilding the map; missing keys return `m`. |

## Items

### `cmp_bytes`

**c function** · `static` · [lines 10–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L10-L15)

```c
static int cmp_bytes(const char *a, size_t la, const char *b, size_t lb)
```

Persistent sorted maps and sets implemented as LLRB trees.

The current total order is fixnums, strings, keywords, symbols, vectors, then
other Values. Fixnums compare numerically; strings, keywords and symbols
bytewise; vectors by length and then element by element; unequal remaining
values use stable identity order. Updates path-copy and
rebalance O(log n) nodes.

**Used by** (1): `compare_raw` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L59))  

### `compare_class`

**c function** · `static` · [lines 17–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L17-L28)

```c
static int compare_class(Value v)
```

Ordering class: fixnum 0, string 1, keyword 2, symbol 3, vector 4, other 5.

**Used by** (1): `compare_raw` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L56))  
**Calls** (2): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `compare_vectors`

**c function** · `static` · [lines 36–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L36-L47)

```c
static int compare_vectors(PVec *a, PVec *b)
```

Order two persistent vectors as the JVM `APersistentVector.compareTo` does.

The shorter vector precedes; equal lengths compare element by element. Does
not allocate. O(n) element comparisons, recursive for nested vectors.

**Used by** (1): `compare_raw` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L61))  
**Calls** (3): [`PVec`](clojure-codegen-runtime-00_types_c), [`pv_nth`](clojure-codegen-runtime-30_vector_c), [`compare_raw`](clojure-codegen-runtime-50_sorted_collections_c)  

### `compare_raw`

**c function** · `static` · [lines 51–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L51-L66)

```c
static int compare_raw(Value a, Value b)
```

Three-way comparison (-1, 0 or 1) behind `compare` and the sorted collections,
in the order described in the file header. Bytes compare as the equal Longs.
Does not allocate.

**Used by** (5): `(top level)` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L29)), `compare_vectors` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L41)), `cljn_compare` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L68)), `tn_insert` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L126)), `tn_get` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L137))  
**Calls** (8): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`cmp_bytes`](clojure-codegen-runtime-50_sorted_collections_c), [`compare_class`](clojure-codegen-runtime-50_sorted_collections_c), [`compare_vectors`](clojure-codegen-runtime-50_sorted_collections_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `llrb_black_height` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L349))  

### `cljn_compare`

**c function** · `extern` · [lines 68–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L68)

```c
Value cljn_compare(Value a, Value b)
```

Compare two Values and return tagged fixnum -1, 0, or 1; does not allocate.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L504))  
**Calls** (1): [`compare_raw`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L42)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L208)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L659](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L659))  

### `cljn_vec_pair`

**c function** · `static` · [lines 71–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L71-L78)

```c
static Value cljn_vec_pair(Value k, Value v)
```

Build a two-element map-entry vector inside an existing no-GC context.

**Used by** (5): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L233)), `hmap_cons_item` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L220)), `tn_walk_desc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L155)), `cljn_sorted_first` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L206)), `tn_push_spread` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L238))  
**Calls** (2): [`cljn_vec_conj`](clojure-codegen-runtime-30_vector_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c)  

### `tn_red`

**c function** · `static` · [lines 81–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L81)

```c
static int tn_red(Value n)
```

Whether `n` is a red node; NIL leaves are black.

**Used by** (1): `tn_fixup` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L117))  
**Calls** (1): [`TNode`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (2): `llrb_black_height` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L344)), `test_sorted_map_llrb_invariants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L368))  

### `tn_alloc`

**c function** · `static` · [lines 84–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L84-L88)

```c
static TNode *tn_alloc(Value key, Value val, Value left, Value right, int red)
```

Allocate a tree node. GC: a safepoint unless the caller's no-GC region is
active.

**Used by** (5): `tn_copy` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L91)), `tn_rot_left` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L96)), `tn_rot_right` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L102)), `tn_flip` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L108)), `tn_insert` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L124))  
**Calls** (2): [`TNode`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `tn_copy`

**c function** · `static` · [lines 90–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L90-L92)

```c
static TNode *tn_copy(TNode *o, Value left, Value right)
```

Copy node `o` with new children, keeping its key, value and color.

**Used by** (1): `tn_insert` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L127))  
**Calls** (2): [`TNode`](clojure-codegen-runtime-00_types_c), [`tn_alloc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_rot_left`

**c function** · `static` · [lines 94–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L94-L98)

```c
static Value tn_rot_left(TNode *h)
```

LLRB rotations and color flip require the caller's no-GC region.

**Used by** (1): `tn_fixup` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L117))  
**Calls** (2): [`TNode`](clojure-codegen-runtime-00_types_c), [`tn_alloc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_rot_right`

**c function** · `static` · [lines 100–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L100-L104)

```c
static Value tn_rot_right(TNode *h)
```

Right rotation of `h` as a new subtree; the mirror of tn_rot_left.

**Used by** (1): `tn_fixup` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L118))  
**Calls** (2): [`TNode`](clojure-codegen-runtime-00_types_c), [`tn_alloc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_flip`

**c function** · `static` · [lines 106–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L106-L111)

```c
static Value tn_flip(TNode *h)
```

Color flip: new copies of `h` and both children with inverted colors.

**Used by** (1): `tn_fixup` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L119))  
**Calls** (2): [`TNode`](clojure-codegen-runtime-00_types_c), [`tn_alloc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_fixup`

**c function** · `static` · [lines 115–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L115-L121)

```c
static Value tn_fixup(Value hv)
```

Restore the left-leaning red-black invariants at `hv` after an insertion:
rotate a right-leaning red link left, rotate two consecutive left reds right,
then flip a node whose children are both red.

**Used by** (1): `tn_insert` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L130))  
**Calls** (5): [`TNode`](clojure-codegen-runtime-00_types_c), [`tn_flip`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_red`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_rot_left`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_rot_right`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_insert`

**c function** · `static` · [lines 123–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L123-L131)

```c
static Value tn_insert(Value hv, Value key, Value val, int *added)
```

Insert or update (key, value), returning a rebalanced copied subtree.

**Used by** (1): `cljn_sorted_assoc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L180))  
**Calls** (5): [`TNode`](clojure-codegen-runtime-00_types_c), [`compare_raw`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_alloc`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_copy`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_fixup`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_get`

**c function** · `static` · [lines 134–142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L134-L142)

```c
static Value tn_get(Value hv, Value key)
```

Value stored under `key` in the tree `hv`, or MNOTFOUND. O(log n); does not
allocate.

**Used by** (4): `cljn_sorted_get` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L192)), `cljn_sorted_contains` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L197)), `cljn_sorted_dissoc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L258)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L130))  
**Calls** (2): [`TNode`](clojure-codegen-runtime-00_types_c), [`compare_raw`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_walk_desc`

**c function** · `static` · [lines 148–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L148-L161)

```c
static void tn_walk_desc(Value hv, int mode)
```

Traverse descending while prepending onto the rooted accumulator at gc_sp - 1,
yielding an ascending final list of keys (mode 0), values (1) or entries (2).
GC: a fresh `[k v]` entry is rooted while its cell is allocated (#316).

**Used by** (1): `sorted_seq` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L211))  
**Calls** (5): [`TNode`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_pair`](clojure-codegen-runtime-50_sorted_collections_c)  

### `sorted_alloc`

**c function** · `static` · [lines 164–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L164-L168)

```c
static Value sorted_alloc(int type)
```

Allocate an empty sorted collection of type T_SMAP or T_SSET.

**Used by** (2): `cljn_sorted_map_empty` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L170)), `cljn_sorted_set_empty` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L172))  
**Calls** (2): [`Sorted`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `cljn_sorted_map_empty`

**c function** · `extern` · [lines 170–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L170)

```c
Value cljn_sorted_map_empty(void)
```

Allocate an empty persistent sorted map. O(1).

**Used by** (2): `cljn_sorted_dissoc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L260)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L494))  
**Calls** (1): [`sorted_alloc`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (4): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L66)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L262)), `test_sorted_map_llrb_invariants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L359](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L359)), `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1274))  

### `cljn_sorted_set_empty`

**c function** · `extern` · [lines 172–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L172)

```c
Value cljn_sorted_set_empty(void)
```

Allocate an empty persistent sorted set. O(1).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L500](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L500))  
**Calls** (1): [`sorted_alloc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `cljn_sorted_assoc`

**c function** · `extern` · [lines 175–187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L175-L187)

```c
Value cljn_sorted_assoc(Value m, Value k, Value v)
```

Associate a key/value pair and return a persistent sorted collection. O(log n).

**Used by** (5): `cljn_sorted_set_conj` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L189)), `tn_reassoc_walk` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L250)), `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L198)), `cljn_assoc` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L227)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L503))  
**Calls** (6): [`Sorted`](clojure-codegen-runtime-00_types_c), [`TNode`](clojure-codegen-runtime-00_types_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`tn_insert`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L67)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L265)), `test_sorted_map_llrb_invariants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L364))  

### `cljn_sorted_set_conj`

**c function** · `extern` · [lines 189–189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L189)

```c
Value cljn_sorted_set_conj(Value s, Value x)
```

Add `x` to a sorted set by storing x as both key and value. O(log n).

**Used by** (1): `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L183))  
**Calls** (1): [`cljn_sorted_assoc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `cljn_sorted_get`

**c function** · `extern` · [lines 191–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L191-L194)

```c
Value cljn_sorted_get(Value m, Value k)
```

Return the value for `k`, or NIL when absent. O(log n), no allocation.

**Used by** (3): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L238)), `cljn_map_get` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L365)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L129))  
**Calls** (2): [`Sorted`](clojure-codegen-runtime-00_types_c), [`tn_get`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L68)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L269)), `test_sorted_map_llrb_invariants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L384))  

### `cljn_sorted_contains`

**c function** · `extern` · [lines 196–198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L196-L198)

```c
Value cljn_sorted_contains(Value m, Value k)
```

Return tagged boolean key membership. O(log n), no allocation.

**Used by** (3): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L239)), `cljn_map_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L374)), `cljn_contains` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L146))  
**Calls** (3): [`Sorted`](clojure-codegen-runtime-00_types_c), [`tn_get`](clojure-codegen-runtime-50_sorted_collections_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `test_sorted_map_llrb_invariants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L385))  

### `cljn_sorted_first`

**c function** · `extern` · [lines 200–207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L200-L207)

```c
Value cljn_sorted_first(Value m)
```

Return the least set item or [key value] map entry. O(log n).

**Used by** (1): `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L406))  
**Calls** (4): [`Sorted`](clojure-codegen-runtime-00_types_c), [`TNode`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_vec_pair`](clojure-codegen-runtime-50_sorted_collections_c)  

### `sorted_seq`

**c function** · `static` · [lines 209–215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L209-L215)

```c
static Value sorted_seq(Value m, int mode)
```

Materialize ascending keys, values, or entries into a rooted list.

**Used by** (5): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L241)), `map_entry_seq` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L255)), `cljn_map_keys` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L498](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L498)), `cljn_map_vals` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L541](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L541)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L444))  
**Calls** (4): [`Sorted`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`tn_walk_desc`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_all_in`

**c function** · `static` · [lines 217–223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L217-L223)

```c
static int tn_all_in(Value node, Value other)
```

Test whether every tree key belongs to another set representation.

**Used by** (2): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L242)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L200))  
**Calls** (3): [`TNode`](clojure-codegen-runtime-00_types_c), [`cljn_contains`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_truthy`](clojure-codegen-runtime-80_core_operations_c)  

### `tn_map_subset`

**c function** · `static` · [lines 225–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L225-L232)

```c
static int tn_map_subset(Value node, Value other)
```

Test whether every tree entry is present and equal in another map.

**Used by** (2): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L243)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L216))  
**Calls** (5): [`TNode`](clojure-codegen-runtime-00_types_c), [`cljn_map_contains`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_get`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c), [`cljn_truthy`](clojure-codegen-runtime-80_core_operations_c)  

### `tn_push_spread`

**c function** · `static` · [lines 234–243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L234-L243)

```c
static int64_t tn_push_spread(Value node, int entries)
```

Push ascending set items or map-entry vectors for apply/spread.

**Used by** (2): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L197)), `cljn_spread_args` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L212))  
**Calls** (3): [`TNode`](clojure-codegen-runtime-00_types_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`cljn_vec_pair`](clojure-codegen-runtime-50_sorted_collections_c)  

### `tn_reassoc_walk`

**c function** · `static` · [lines 245–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L245-L254)

```c
static void tn_reassoc_walk(Value node, Value skip)
```

Rebuild by reinserting every entry except `skip`, avoiding LLRB deletion.

**Used by** (1): `cljn_sorted_dissoc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L262))  
**Calls** (3): [`TNode`](clojure-codegen-runtime-00_types_c), [`cljn_sorted_assoc`](clojure-codegen-runtime-50_sorted_collections_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_sorted_dissoc`

**c function** · `extern` · [lines 256–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L256-L266)

```c
Value cljn_sorted_dissoc(Value m, Value k)
```

Remove key `k` by rebuilding the map; missing keys return `m`. O(n log n).

**Used by** (2): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L237)), `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L435))  
**Calls** (7): [`Sorted`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`cljn_sorted_map_empty`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_get`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_reassoc_walk`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (1): `test_sorted_map_llrb_invariants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L374))
