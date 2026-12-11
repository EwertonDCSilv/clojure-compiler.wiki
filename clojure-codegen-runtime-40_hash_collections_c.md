# `src/compiler/clojure-codegen/runtime/40_hash_collections.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [40_hash_collections.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c) · **Language:** C · **Lines:** 554 · **Functions:** 31 (31 documented)

## Overview

Hash sets and maps.

Small collections use insertion-ordered flat arrays. Maps and sets promote
after MAP_ARRAY_MAX entries to a persistent bitmap-indexed HAMT with explicit
collision nodes. Updates path-copy affected nodes.

GC: callers root input Values; multi-allocation updates use bounded no-GC
regions or keep the current accumulator at the shadow-stack top.

## At a glance

- **Defines:** 31 c function
- **Entry points** (public or exported): `cljn_set_alloc`, `cljn_set_add`, `cljn_set_conj`, `cljn_set_contains`, `cljn_hash`, `cljn_map_alloc`, `cljn_map_set`, `cljn_map_get`, `cljn_map_contains`, `cljn_map_assoc`, `cljn_map_dissoc`, `hmap_dissoc_walk`, `cljn_map_keys`, `cljn_map_vals`
- **Used by:** [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (11), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (10), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (8), [150_http.c](clojure-codegen-runtime-150_http_c) (7), [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (7), [130_io.c](clojure-codegen-runtime-130_io_c) (6), [140_reader.c](clojure-codegen-runtime-140_reader_c) (4), [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) (4), [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) (2), [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) (2), [160_server.c](clojure-codegen-runtime-160_server_c) (2), [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) (2) and 1 more files
- **Depends on:** [00_types.c](clojure-codegen-runtime-00_types_c) (52), [10_gc.c](clojure-codegen-runtime-10_gc_c) (47), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (10), [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) (7), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (3), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (1)
- **Exercised by tests in:** [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (23), [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (17), [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L12) | c function | `cljn_set_alloc` | Allocate flat set storage with raw capacity `n`; construction-only. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L20) | c function | `set_member` | Whether flat set `s` holds an element equal to `x`. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L25) | c function | `cljn_set_add` | Add `x` to construction-time flat set storage; does not allocate. |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L31) | c function | `hset_node_assoc` | Add `x` to the HAMT `root` of a hash set of `count` elements, stored as both key and value; returns the new root and sets `*out_count`. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L38) | c function | `cljn_set_conj` | Return a persistent set containing `x`, promoting to HAMT as needed. |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L85) | c function | `cljn_set_contains` | Return tagged boolean membership. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L91) | c function | `hash_bytes` | Hash one Value consistently with cljn_equal_raw; does not allocate. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L101) | c function | `cljn_hash` | Return the 32-bit structural hash used by HAMT navigation. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L122) | c function | `mnode_alloc` | HAMT node lookup descends five hash bits per level. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L126) | c function | `node_get` | Value of `key` in the HAMT subtree `node` at hash level `shift`, or MNOTFOUND. |
| [144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L144) | c function | `merge_two` | Smallest subtree holding two distinct keys: bitmap nodes while their hash fragments at `shift` coincide, and a two-pair collision node once all 32 hash bits ar… |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L167) | c function | `node_assoc` | Path-copy the HAMT subtree `node` at hash level `shift` with `key` mapped to `val`. |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L219) | c function | `hmap_cons_item` | Cons the key (mode 0), the value (1) or a fresh `[k v]` vector (2, #316) of one pair onto the rooted accumulator at gc_sp - 1. |
| [228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L228) | c function | `hmap_cons_walk` | Cons every HAMT key, value or entry (see hmap_cons_item) into the rooted accumulator at gc_sp - 1. |
| [252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L252) | c function | `map_entry_seq` | The entries of map or record `coll` as a fresh list of `[k v]` vectors, in the order `keys` uses, or EMPTY (issue #316). |
| [272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L272) | c function | `hnode_all_in` | Test whether every HAMT key belongs to `other`. |
| [290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L290) | c function | `hnode_push_keys` | Push every HAMT key for apply/spread and return the number pushed. |
| [308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L308) | c function | `cljn_map_alloc` | Allocate a flat map with raw pair count `n`; fields are filled separately. |
| [316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L316) | c function | `cljn_map_set` | Set construction-time pair `i`; does not allocate or validate bounds. |
| [324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L324) | c function | `map_index` | Index of the pair whose key equals `k` in array-map `m`, or -1. |
| [335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L335) | c function | `hmap_from_arraymap` | Promote flat map `o` plus the new pair (`k`, `v`) to a T_HMAP, inserting the existing pairs in order and the new one last. |
| [360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L360) | c function | `cljn_map_get` | Look up key `k`, returning NIL when absent; does not allocate. |
| [372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L372) | c function | `cljn_map_contains` | Return a tagged boolean indicating whether key `k` is present. |
| [383](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L383) | c function | `cljn_map_assoc` | Return a persistent map associating `k` with `v`. |
| [414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L414) | c function | `require_map` | Abort with `message` unless `map` uses a native map representation. |
| [421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L421) | c function | `empty_as_nil` | The empty list becomes nil, as `keys`/`vals` return on the JVM. |
| [430](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L430) | c function | `cljn_map_dissoc` | Return a persistent map without key `k`. |
| [467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L467) | c function | `hmap_dissoc_walk` | Reassociate all HAMT entries except `skip` into the rooted accumulator. |
| [492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L492) | c function | `cljn_map_keys` | Materialize map or record keys as a list, or nil for nil and empty maps. |
| [512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L512) | c function | `hmap_node_subset` | Test whether every HAMT entry is present and equal in `other`. |
| [535](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L535) | c function | `cljn_map_vals` | Materialize map or record values as a list, or nil for nil and empty maps. |

## Items

### `cljn_set_alloc`

**c function** · `extern` · [lines 12–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L12-L18)

```c
Value cljn_set_alloc(Value n)
```

Allocate flat set storage with raw capacity `n`; construction-only.

**Used by** (2): `rs_set` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L251)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L477))  
**Calls** (2): [`Vec`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L63)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L248)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L613](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L613))  

### `set_member`

**c function** · `static` · [lines 20–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L20-L23)

```c
static int set_member(Vec *s, Value x)
```

Whether flat set `s` holds an element equal to `x`. O(n); does not allocate.

**Used by** (4): `cljn_set_add` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L27)), `cljn_set_conj` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L51)), `cljn_set_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L87)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L127))  
**Calls** (2): [`Vec`](clojure-codegen-runtime-00_types_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_set_add`

**c function** · `extern` · [lines 25–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L25-L28)

```c
void cljn_set_add(Value set, Value x)
```

Add `x` to construction-time flat set storage; does not allocate.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L478](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L478))  
**Calls** (2): [`Vec`](clojure-codegen-runtime-00_types_c), [`set_member`](clojure-codegen-runtime-40_hash_collections_c)  

### `hset_node_assoc`

**c function** · `static` · [lines 31–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L31-L36)

```c
static Value hset_node_assoc(Value root, int64_t count, Value x, int64_t *out_count)
```

Add `x` to the HAMT `root` of a hash set of `count` elements, stored as both
key and value; returns the new root and sets `*out_count`.

**Used by** (1): `cljn_set_conj` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L45))  
**Calls** (2): [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`node_assoc`](clojure-codegen-runtime-40_hash_collections_c)  

### `cljn_set_conj`

**c function** · `extern` · [lines 38–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L38-L83)

```c
Value cljn_set_conj(Value set, Value x)
```

Return a persistent set containing `x`, promoting to HAMT as needed.

**Used by** (1): `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L182))  
**Calls** (11): [`HMap`](clojure-codegen-runtime-00_types_c), [`MNode`](clojure-codegen-runtime-00_types_c), [`Vec`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`hset_node_assoc`](clojure-codegen-runtime-40_hash_collections_c), [`mnode_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`set_member`](clojure-codegen-runtime-40_hash_collections_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L64)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L251)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L615](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L615))  

### `cljn_set_contains`

**c function** · `extern` · [lines 85–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L85-L88)

```c
Value cljn_set_contains(Value set, Value x)
```

Return tagged boolean membership. Expected O(1), worst-case O(n) collisions.

**Used by** (1): `cljn_contains` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L145))  
**Calls** (7): [`HMap`](clojure-codegen-runtime-00_types_c), [`Vec`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`node_get`](clojure-codegen-runtime-40_hash_collections_c), [`set_member`](clojure-codegen-runtime-40_hash_collections_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `hash_bytes`

**c function** · `static` · [lines 91–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L91-L95)

```c
static uint32_t hash_bytes(const char *p, size_t n)
```

Hash one Value consistently with cljn_equal_raw; does not allocate.

**Used by** (4): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L294)), `kw_intern_find` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L300)), `cljn_kw` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L369)), `cljn_hash` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L114))  

### `cljn_hash`

**c function** · `extern` · [lines 101–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L101-L119)

```c
uint32_t cljn_hash(Value v)
```

Return the 32-bit structural hash used by HAMT navigation.

Composite keys currently share a fallback hash; equality resolves collisions.

**Used by** (10): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L230)), `hset_node_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L33)), `cljn_set_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L86)), `node_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L200)), `hmap_from_arraymap` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L345)), `cljn_map_get` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L362)), `cljn_map_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L373)), `cljn_map_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L390)), `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L438)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L128))  
**Calls** (6): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`Obj`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`hash_bytes`](clojure-codegen-runtime-40_hash_collections_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L121)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L662))  

### `mnode_alloc`

**c function** · `static` · [lines 122–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L122)

```c
static MNode *mnode_alloc(int slots)
```

HAMT node lookup descends five hash bits per level.

**Used by** (5): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L227)), `cljn_set_conj` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L55)), `merge_two` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L154)), `node_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L191)), `hmap_from_arraymap` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L337))  
**Calls** (2): [`MNode`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `node_get`

**c function** · `static` · [lines 126–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L126-L140)

```c
static Value node_get(Value node, uint32_t shift, uint32_t hash, Value key)
```

Value of `key` in the HAMT subtree `node` at hash level `shift`, or MNOTFOUND.
Descends through MNODEKEY slots and scans collision nodes linearly. Does not
allocate.

**Used by** (6): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L228)), `cljn_set_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L86)), `cljn_map_get` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L362)), `cljn_map_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L373)), `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L438)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L128))  
**Calls** (4): [`MColl`](clojure-codegen-runtime-00_types_c), [`MNode`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `merge_two`

**c function** · `static` · [lines 144–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L144-L163)

```c
static Value merge_two(uint32_t shift, uint32_t h1, Value k1, Value v1, uint32_t h2, Value k2, Value v2)
```

Smallest subtree holding two distinct keys: bitmap nodes while their hash
fragments at `shift` coincide, and a two-pair collision node once all 32 hash
bits are equal.

**Used by** (1): `node_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L200))  
**Calls** (4): [`MColl`](clojure-codegen-runtime-00_types_c), [`MNode`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`mnode_alloc`](clojure-codegen-runtime-40_hash_collections_c)  

### `node_assoc`

**c function** · `static` · [lines 167–212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L167-L212)

```c
static Value node_assoc(Value node, uint32_t shift, uint32_t hash, Value key, Value val, int *added)
```

Path-copy the HAMT subtree `node` at hash level `shift` with `key` mapped to
`val`. Sets `*added` to 1 for a new key and 0 when a value was replaced; a
collision node is copied with the pair replaced or appended.

**Used by** (4): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L229)), `hset_node_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L33)), `hmap_from_arraymap` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L345)), `cljn_map_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L390))  
**Calls** (8): [`MColl`](clojure-codegen-runtime-00_types_c), [`MNode`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`merge_two`](clojure-codegen-runtime-40_hash_collections_c), [`mnode_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `hmap_cons_item`

**c function** · `static` · [lines 219–225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L219-L225)

```c
static void hmap_cons_item(Value k, Value v, int mode)
```

Cons the key (mode 0), the value (1) or a fresh `[k v]` vector (2, #316) of one
pair onto the rooted accumulator at gc_sp - 1.
GC: `k` and `v` are reachable from a map rooted by the caller; a fresh entry is
rooted while its cell is allocated.

**Used by** (2): `hmap_cons_walk` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L232)), `map_entry_seq` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L263))  
**Calls** (4): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_pair`](clojure-codegen-runtime-50_sorted_collections_c)  

### `hmap_cons_walk`

**c function** · `static` · [lines 228–246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L228-L246)

```c
static void hmap_cons_walk(Value node, int mode)
```

Cons every HAMT key, value or entry (see hmap_cons_item) into the rooted
accumulator at gc_sp - 1.

**Used by** (6): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L231)), `map_entry_seq` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L259)), `cljn_map_keys` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L502)), `cljn_map_vals` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L545)), `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L400)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L438))  
**Calls** (4): [`MColl`](clojure-codegen-runtime-00_types_c), [`MNode`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`hmap_cons_item`](clojure-codegen-runtime-40_hash_collections_c)  

### `map_entry_seq`

**c function** · `static` · [lines 252–269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L252-L269)

```c
static Value map_entry_seq(Value coll)
```

The entries of map or record `coll` as a fresh list of `[k v]` vectors, in the
order `keys` uses, or EMPTY (issue #316).
GC: `coll` must be rooted by the caller. Allocates n vectors and n cells. O(n).

**Used by** (3): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L232)), `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L412)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L463))  
**Calls** (9): [`HMap`](clojure-codegen-runtime-00_types_c), [`Map`](clojure-codegen-runtime-00_types_c), [`Record`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`hmap_cons_item`](clojure-codegen-runtime-40_hash_collections_c), [`hmap_cons_walk`](clojure-codegen-runtime-40_hash_collections_c), [`sorted_seq`](clojure-codegen-runtime-50_sorted_collections_c)  

### `hnode_all_in`

**c function** · `static` · [lines 272–287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L272-L287)

```c
static int hnode_all_in(Value node, Value other)
```

Test whether every HAMT key belongs to `other`.

**Used by** (1): `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L199))  
**Calls** (5): [`MColl`](clojure-codegen-runtime-00_types_c), [`MNode`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_contains`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_truthy`](clojure-codegen-runtime-80_core_operations_c)  

### `hnode_push_keys`

**c function** · `static` · [lines 290–305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L290-L305)

```c
static int64_t hnode_push_keys(Value node)
```

Push every HAMT key for apply/spread and return the number pushed.

**Used by** (2): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L196)), `cljn_spread_args` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L210))  
**Calls** (4): [`MColl`](clojure-codegen-runtime-00_types_c), [`MNode`](clojure-codegen-runtime-00_types_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_map_alloc`

**c function** · `extern` · [lines 308–314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L308-L314)

```c
Value cljn_map_alloc(Value n)
```

Allocate a flat map with raw pair count `n`; fields are filled separately.

**Used by** (16): `jb_throw` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L125)), `multi_ambiguous` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L48)), `io_throw` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L39)), `cljn_process_environment` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L131)), `cljn_out_check` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L156)), `rs_fail` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L28)), `rs_map` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L264)), `http_throw` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L27)), `cljn_parse_http_request` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L100)), `http_ser_throw` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L204)), `net_throw` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L91)), `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L441](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L441)) and 4 more  
**Calls** (2): [`Map`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (12): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L54)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L217)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L552)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L595)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L665)), `main` in [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L83)), `http_test_response` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L88)), `test_http_response_render_has_exact_size` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L115)), `test_hamt_promotion_update_and_demotion` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L302)), `http_test_header_throws` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L851](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L851)), `test_http_response_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L877](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L877)), `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1266))  

### `cljn_map_set`

**c function** · `extern` · [lines 316–321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L316-L321)

```c
void cljn_map_set(Value map, Value i, Value k, Value v)
```

Set construction-time pair `i`; does not allocate or validate bounds.

**Used by** (12): `jb_throw` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L126)), `multi_ambiguous` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L49)), `io_throw` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L40)), `cljn_out_check` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L157)), `rs_fail` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L29)), `http_throw` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L28)), `cljn_parse_http_request` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L161)), `http_ser_throw` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L205)), `net_throw` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L92)), `host_repeat_infinite` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L132)), `cljn_jvm` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L197)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L480))  
**Calls** (1): [`Map`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (5): `main` in [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L86)), `http_test_response` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L90)), `test_http_response_render_has_exact_size` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L117)), `http_test_header_throws` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L852](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L852)), `test_http_response_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L879](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L879))  

### `map_index`

**c function** · `static` · [lines 324–331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L324-L331)

```c
static int64_t map_index(Map *m, Value k)
```

Index of the pair whose key equals `k` in array-map `m`, or -1. An interned
keyword (#478) is found by pointer alone. Pure; O(n).

**Used by** (4): `cljn_map_get` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L368)), `cljn_map_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L375)), `cljn_map_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L396)), `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L451))  
**Calls** (3): [`Map`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `hmap_from_arraymap`

**c function** · `static` · [lines 335–358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L335-L358)

```c
static Value hmap_from_arraymap(Map *o, Value k, Value v)
```

Promote flat map `o` plus the new pair (`k`, `v`) to a T_HMAP, inserting the
existing pairs in order and the new one last. GC: the inputs are rooted by
the caller; the map under construction stays at the shadow-stack top.

**Used by** (1): `cljn_map_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L399))  
**Calls** (9): [`HMap`](clojure-codegen-runtime-00_types_c), [`MNode`](clojure-codegen-runtime-00_types_c), [`Map`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`mnode_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`node_assoc`](clojure-codegen-runtime-40_hash_collections_c)  

### `cljn_map_get`

**c function** · `extern` · [lines 360–370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L360-L370)

```c
Value cljn_map_get(Value map, Value k)
```

Look up key `k`, returning NIL when absent; does not allocate.

**Used by** (5): `http_get_named` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L237)), `hmap_node_subset` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L517)), `tn_map_subset` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L230)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L120)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L220))  
**Calls** (7): [`HMap`](clojure-codegen-runtime-00_types_c), [`Map`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`map_index`](clojure-codegen-runtime-40_hash_collections_c), [`node_get`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_sorted_get`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (3): `test_hamt_promotion_update_and_demotion` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L319)), `http_test_error_kind` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L798](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L798)), `http_test_header_throws` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L856](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L856))  

### `cljn_map_contains`

**c function** · `extern` · [lines 372–376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L372-L376)

```c
Value cljn_map_contains(Value map, Value k)
```

Return a tagged boolean indicating whether key `k` is present.

**Used by** (4): `hmap_node_subset` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L516)), `tn_map_subset` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L229)), `cljn_contains` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L143)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L220))  
**Calls** (8): [`HMap`](clojure-codegen-runtime-00_types_c), [`Map`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`map_index`](clojure-codegen-runtime-40_hash_collections_c), [`node_get`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_sorted_contains`](clojure-codegen-runtime-50_sorted_collections_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `test_hamt_promotion_update_and_demotion` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L330))  

### `cljn_map_assoc`

**c function** · `extern` · [lines 383–412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L383-L412)

```c
Value cljn_map_assoc(Value map, Value k, Value v)
```

Return a persistent map associating `k` with `v`.

Promotes a flat map to HAMT past MAP_ARRAY_MAX. Expected O(1); flat-map and
collision paths are O(n). GC: all inputs are rooted by the caller.

**Used by** (4): `cljn_process_environment` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L141)), `hmap_dissoc_walk` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L471)), `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L193)), `cljn_assoc` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L220))  
**Calls** (9): [`HMap`](clojure-codegen-runtime-00_types_c), [`Map`](clojure-codegen-runtime-00_types_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`hmap_from_arraymap`](clojure-codegen-runtime-40_hash_collections_c), [`map_index`](clojure-codegen-runtime-40_hash_collections_c), [`node_assoc`](clojure-codegen-runtime-40_hash_collections_c)  
**Exercised by tests** (6): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L55)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L220)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L555)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L597](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L597)), `test_hamt_promotion_update_and_demotion` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L307)), `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1270))  

### `require_map`

**c function** · `static` · [lines 414–419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L414-L419)

```c
static void require_map(Value map, const char *message)
```

Abort with `message` unless `map` uses a native map representation.

**Used by** (3): `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L434)), `cljn_map_keys` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L497)), `cljn_map_vals` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L540](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L540))  
**Calls** (2): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `empty_as_nil`

**c function** · `static` · [lines 421–423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L421-L423)

```c
static Value empty_as_nil(Value seq)
```

The empty list becomes nil, as `keys`/`vals` return on the JVM.

**Used by** (2): `cljn_map_keys` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L498](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L498)), `cljn_map_vals` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L541](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L541))  

### `cljn_map_dissoc`

**c function** · `extern` · [lines 430–465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L430-L465)

```c
Value cljn_map_dissoc(Value map, Value k)
```

Return a persistent map without key `k`.

HAMT removal currently rebuilds through association. Missing keys return the
original map. GC: rebuild keeps its accumulator rooted.

**Used by** (2): `cljn_dissoc_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L127)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L486](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L486))  
**Calls** (14): [`HMap`](clojure-codegen-runtime-00_types_c), [`Map`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`hmap_dissoc_walk`](clojure-codegen-runtime-40_hash_collections_c), [`map_index`](clojure-codegen-runtime-40_hash_collections_c), [`node_get`](clojure-codegen-runtime-40_hash_collections_c), [`require_map`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_sorted_dissoc`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L56)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L236)), `test_hamt_promotion_update_and_demotion` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L326))  

### `hmap_dissoc_walk`

**c function** · `extern` · [lines 467–486](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L467-L486)

```c
void hmap_dissoc_walk(Value node, Value skip)
```

Reassociate all HAMT entries except `skip` into the rooted accumulator.

**Used by** (1): `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L444))  
**Calls** (5): [`MColl`](clojure-codegen-runtime-00_types_c), [`MNode`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_map_assoc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_map_keys`

**c function** · `extern` · [lines 492–510](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L492-L510)

```c
Value cljn_map_keys(Value map)
```

Materialize map or record keys as a list, or nil for nil and empty maps.

Non-map receivers are fatal. O(n), allocates n cons cells; `map` must be rooted.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L488))  
**Calls** (11): [`HMap`](clojure-codegen-runtime-00_types_c), [`Map`](clojure-codegen-runtime-00_types_c), [`Record`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c), [`empty_as_nil`](clojure-codegen-runtime-40_hash_collections_c), [`hmap_cons_walk`](clojure-codegen-runtime-40_hash_collections_c), [`require_map`](clojure-codegen-runtime-40_hash_collections_c), [`sorted_seq`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L57)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L234))  

### `hmap_node_subset`

**c function** · `static` · [lines 512–529](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L512-L529)

```c
static int hmap_node_subset(Value node, Value other)
```

Test whether every HAMT entry is present and equal in `other`.

**Used by** (1): `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L215))  
**Calls** (7): [`MColl`](clojure-codegen-runtime-00_types_c), [`MNode`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_map_contains`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_get`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c), [`cljn_truthy`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_map_vals`

**c function** · `extern` · [lines 535–553](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L535-L553)

```c
Value cljn_map_vals(Value map)
```

Materialize map or record values as a list, or nil for nil and empty maps.

Non-map receivers are fatal. O(n), allocates n cons cells; `map` must be rooted.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L489))  
**Calls** (11): [`HMap`](clojure-codegen-runtime-00_types_c), [`Map`](clojure-codegen-runtime-00_types_c), [`Record`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c), [`empty_as_nil`](clojure-codegen-runtime-40_hash_collections_c), [`hmap_cons_walk`](clojure-codegen-runtime-40_hash_collections_c), [`require_map`](clojure-codegen-runtime-40_hash_collections_c), [`sorted_seq`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L58)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L235))
