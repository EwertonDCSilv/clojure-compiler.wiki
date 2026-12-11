# `src/compiler/clojure-codegen/runtime/40_hash_collections.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [40_hash_collections.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c) · **Language:** C · **Lines:** 539 · **Functions:** 31 (25 documented)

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
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (47), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (10), [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) (7), [00_types.c](clojure-codegen-runtime-00_types_c) (3), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (3), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (1)
- **Exercised by tests in:** [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (23), [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (17), [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L12) | c function | `cljn_set_alloc` | Allocate flat set storage with raw capacity `n`; construction-only. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L19) | c function | `set_member` | *undocumented* |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L24) | c function | `cljn_set_add` | Add `x` to construction-time flat set storage; does not allocate. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L28) | c function | `hset_node_assoc` | *undocumented* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L35) | c function | `cljn_set_conj` | Return a persistent set containing `x`, promoting to HAMT as needed. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L82) | c function | `cljn_set_contains` | Return tagged boolean membership. |
| [88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L88) | c function | `hash_bytes` | Hash one Value consistently with cljn_equal_raw; does not allocate. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L98) | c function | `cljn_hash` | Return the 32-bit structural hash used by HAMT navigation. |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L119) | c function | `mnode_alloc` | HAMT node lookup descends five hash bits per level. |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L120) | c function | `node_get` | *undocumented* |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L135) | c function | `merge_two` | *undocumented* |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L155) | c function | `node_assoc` | *undocumented* |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L207) | c function | `hmap_cons_item` | Cons the key (mode 0), the value (1) or a fresh `[k v]` vector (2, #316) of one pair onto the rooted accumulator at gc_sp - 1. |
| [216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L216) | c function | `hmap_cons_walk` | Cons every HAMT key, value or entry (see hmap_cons_item) into the rooted accumulator at gc_sp - 1. |
| [240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L240) | c function | `map_entry_seq` | The entries of map or record `coll` as a fresh list of `[k v]` vectors, in the order `keys` uses, or EMPTY (issue #316). |
| [260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L260) | c function | `hnode_all_in` | Test whether every HAMT key belongs to `other`. |
| [278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L278) | c function | `hnode_push_keys` | Push every HAMT key for apply/spread and return the number pushed. |
| [296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L296) | c function | `cljn_map_alloc` | Allocate a flat map with raw pair count `n`; fields are filled separately. |
| [304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L304) | c function | `cljn_map_set` | Set construction-time pair `i`; does not allocate or validate bounds. |
| [312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L312) | c function | `map_index` | Index of the pair whose key equals `k` in array-map `m`, or -1. |
| [320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L320) | c function | `hmap_from_arraymap` | *undocumented* |
| [345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L345) | c function | `cljn_map_get` | Look up key `k`, returning NIL when absent; does not allocate. |
| [357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L357) | c function | `cljn_map_contains` | Return a tagged boolean indicating whether key `k` is present. |
| [368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L368) | c function | `cljn_map_assoc` | Return a persistent map associating `k` with `v`. |
| [399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L399) | c function | `require_map` | Abort with `message` unless `map` uses a native map representation. |
| [406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L406) | c function | `empty_as_nil` | The empty list becomes nil, as `keys`/`vals` return on the JVM. |
| [415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L415) | c function | `cljn_map_dissoc` | Return a persistent map without key `k`. |
| [452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L452) | c function | `hmap_dissoc_walk` | Reassociate all HAMT entries except `skip` into the rooted accumulator. |
| [477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L477) | c function | `cljn_map_keys` | Materialize map or record keys as a list, or nil for nil and empty maps. |
| [497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L497) | c function | `hmap_node_subset` | Test whether every HAMT entry is present and equal in `other`. |
| [520](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L520) | c function | `cljn_map_vals` | Materialize map or record values as a list, or nil for nil and empty maps. |

## Items

### `cljn_set_alloc`

**c function** · `extern` · [lines 12–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L12-L18)

```c
Value cljn_set_alloc(Value n)
```

Allocate flat set storage with raw capacity `n`; construction-only.

**Used by** (2): `rs_set` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L233)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L463))  
**Calls** (1): [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L63)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L248)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L613](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L613))  

### `set_member`

**c function** · `static` · [lines 19–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L19-L22)

```c
static int set_member(Vec *s, Value x)
```

*undocumented.*

**Used by** (4): `cljn_set_add` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L26)), `cljn_set_conj` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L48)), `cljn_set_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L84)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L126))  
**Calls** (1): [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_set_add`

**c function** · `extern` · [lines 24–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L24-L27)

```c
void cljn_set_add(Value set, Value x)
```

Add `x` to construction-time flat set storage; does not allocate.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L464))  
**Calls** (1): [`set_member`](clojure-codegen-runtime-40_hash_collections_c)  

### `hset_node_assoc`

**c function** · `static` · [lines 28–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L28-L33)

```c
static Value hset_node_assoc(Value root, int64_t count, Value x, int64_t *out_count)
```

*undocumented.*

**Used by** (1): `cljn_set_conj` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L42))  
**Calls** (2): [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`node_assoc`](clojure-codegen-runtime-40_hash_collections_c)  

### `cljn_set_conj`

**c function** · `extern` · [lines 35–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L35-L80)

```c
Value cljn_set_conj(Value set, Value x)
```

Return a persistent set containing `x`, promoting to HAMT as needed.

**Used by** (1): `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L181))  
**Calls** (8): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`hset_node_assoc`](clojure-codegen-runtime-40_hash_collections_c), [`mnode_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`set_member`](clojure-codegen-runtime-40_hash_collections_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L64)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L251)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L615](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L615))  

### `cljn_set_contains`

**c function** · `extern` · [lines 82–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L82-L85)

```c
Value cljn_set_contains(Value set, Value x)
```

Return tagged boolean membership. Expected O(1), worst-case O(n) collisions.

**Used by** (1): `cljn_contains` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L144))  
**Calls** (5): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`node_get`](clojure-codegen-runtime-40_hash_collections_c), [`set_member`](clojure-codegen-runtime-40_hash_collections_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `hash_bytes`

**c function** · `static` · [lines 88–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L88-L92)

```c
static uint32_t hash_bytes(const char *p, size_t n)
```

Hash one Value consistently with cljn_equal_raw; does not allocate.

**Used by** (4): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L292)), `kw_intern_find` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L298)), `cljn_kw` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L367)), `cljn_hash` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L111))  

### `cljn_hash`

**c function** · `extern` · [lines 98–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L98-L116)

```c
uint32_t cljn_hash(Value v)
```

Return the 32-bit structural hash used by HAMT navigation.

Composite keys currently share a fallback hash; equality resolves collisions.

**Used by** (10): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L230)), `hset_node_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L30)), `cljn_set_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L83)), `node_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L188)), `hmap_from_arraymap` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L330)), `cljn_map_get` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L347)), `cljn_map_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L358)), `cljn_map_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L375)), `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L423)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L127))  
**Calls** (5): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`Obj`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`hash_bytes`](clojure-codegen-runtime-40_hash_collections_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L121)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L662))  

### `mnode_alloc`

**c function** · `static` · [lines 119–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L119)

```c
static MNode *mnode_alloc(int slots)
```

HAMT node lookup descends five hash bits per level.

**Used by** (5): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L227)), `cljn_set_conj` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L52)), `merge_two` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L145)), `node_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L179)), `hmap_from_arraymap` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L322))  
**Calls** (1): [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `node_get`

**c function** · `static` · [lines 120–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L120-L134)

```c
static Value node_get(Value node, uint32_t shift, uint32_t hash, Value key)
```

*undocumented.*

**Used by** (6): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L228)), `cljn_set_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L83)), `cljn_map_get` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L347)), `cljn_map_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L358)), `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L423)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L127))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `merge_two`

**c function** · `static` · [lines 135–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L135-L154)

```c
static Value merge_two(uint32_t shift, uint32_t h1, Value k1, Value v1, uint32_t h2, Value k2, Value v2)
```

*undocumented.*

**Used by** (1): `node_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L188))  
**Calls** (2): [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`mnode_alloc`](clojure-codegen-runtime-40_hash_collections_c)  

### `node_assoc`

**c function** · `static` · [lines 155–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L155-L200)

```c
static Value node_assoc(Value node, uint32_t shift, uint32_t hash, Value key, Value val, int *added)
```

*undocumented.*

**Used by** (4): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L229)), `hset_node_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L30)), `hmap_from_arraymap` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L330)), `cljn_map_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L375))  
**Calls** (6): [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`merge_two`](clojure-codegen-runtime-40_hash_collections_c), [`mnode_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `hmap_cons_item`

**c function** · `static` · [lines 207–213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L207-L213)

```c
static void hmap_cons_item(Value k, Value v, int mode)
```

Cons the key (mode 0), the value (1) or a fresh `[k v]` vector (2, #316) of one
pair onto the rooted accumulator at gc_sp - 1.
GC: `k` and `v` are reachable from a map rooted by the caller; a fresh entry is
rooted while its cell is allocated.

**Used by** (2): `hmap_cons_walk` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L220)), `map_entry_seq` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L251))  
**Calls** (4): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_pair`](clojure-codegen-runtime-50_sorted_collections_c)  

### `hmap_cons_walk`

**c function** · `static` · [lines 216–234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L216-L234)

```c
static void hmap_cons_walk(Value node, int mode)
```

Cons every HAMT key, value or entry (see hmap_cons_item) into the rooted
accumulator at gc_sp - 1.

**Used by** (6): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L231)), `map_entry_seq` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L247)), `cljn_map_keys` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L487)), `cljn_map_vals` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L530)), `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L395)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L433))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`hmap_cons_item`](clojure-codegen-runtime-40_hash_collections_c)  

### `map_entry_seq`

**c function** · `static` · [lines 240–257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L240-L257)

```c
static Value map_entry_seq(Value coll)
```

The entries of map or record `coll` as a fresh list of `[k v]` vectors, in the
order `keys` uses, or EMPTY (issue #316).
GC: `coll` must be rooted by the caller. Allocates n vectors and n cells. O(n).

**Used by** (3): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L232)), `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L407)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L458))  
**Calls** (6): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`hmap_cons_item`](clojure-codegen-runtime-40_hash_collections_c), [`hmap_cons_walk`](clojure-codegen-runtime-40_hash_collections_c), [`sorted_seq`](clojure-codegen-runtime-50_sorted_collections_c)  

### `hnode_all_in`

**c function** · `static` · [lines 260–275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L260-L275)

```c
static int hnode_all_in(Value node, Value other)
```

Test whether every HAMT key belongs to `other`.

**Used by** (1): `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L194))  
**Calls** (3): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_contains`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_truthy`](clojure-codegen-runtime-80_core_operations_c)  

### `hnode_push_keys`

**c function** · `static` · [lines 278–293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L278-L293)

```c
static int64_t hnode_push_keys(Value node)
```

Push every HAMT key for apply/spread and return the number pushed.

**Used by** (2): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L198)), `cljn_spread_args` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L210))  
**Calls** (2): [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_map_alloc`

**c function** · `extern` · [lines 296–302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L296-L302)

```c
Value cljn_map_alloc(Value n)
```

Allocate a flat map with raw pair count `n`; fields are filled separately.

**Used by** (16): `jb_throw` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L125)), `multi_ambiguous` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L46)), `io_throw` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L39)), `cljn_process_environment` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L131)), `cljn_out_check` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L156)), `rs_fail` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L26)), `rs_map` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L244)), `http_throw` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L27)), `cljn_parse_http_request` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L100)), `http_ser_throw` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L203)), `net_throw` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L89)), `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L426)) and 4 more  
**Calls** (1): [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (12): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L54)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L217)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L552)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L595)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L665)), `main` in [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_http.c#L83)), `http_test_response` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L88)), `test_http_response_render_has_exact_size` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L115)), `test_hamt_promotion_update_and_demotion` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L302)), `http_test_header_throws` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L851](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L851)), `test_http_response_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L877](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L877)), `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1266))  

### `cljn_map_set`

**c function** · `extern` · [lines 304–309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L304-L309)

```c
void cljn_map_set(Value map, Value i, Value k, Value v)
```

Set construction-time pair `i`; does not allocate or validate bounds.

**Used by** (12): `jb_throw` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L126)), `multi_ambiguous` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L47)), `io_throw` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L40)), `cljn_out_check` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L157)), `rs_fail` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L27)), `http_throw` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L28)), `cljn_parse_http_request` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L161)), `http_ser_throw` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L204)), `net_throw` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L90)), `host_repeat_infinite` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L132)), `cljn_jvm` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L197)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L466))  
**Exercised by tests** (5): `main` in [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_http.c#L86)), `http_test_response` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L90)), `test_http_response_render_has_exact_size` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L117)), `http_test_header_throws` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L852](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L852)), `test_http_response_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L879](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L879))  

### `map_index`

**c function** · `static` · [lines 312–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L312-L319)

```c
static int64_t map_index(Map *m, Value k)
```

Index of the pair whose key equals `k` in array-map `m`, or -1. An interned
keyword (#478) is found by pointer alone. Pure; O(n).

**Used by** (4): `cljn_map_get` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L353)), `cljn_map_contains` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L360)), `cljn_map_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L381)), `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L436))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `hmap_from_arraymap`

**c function** · `static` · [lines 320–343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L320-L343)

```c
static Value hmap_from_arraymap(Map *o, Value k, Value v)
```

*undocumented.*

**Used by** (1): `cljn_map_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L384))  
**Calls** (6): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`mnode_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`node_assoc`](clojure-codegen-runtime-40_hash_collections_c)  

### `cljn_map_get`

**c function** · `extern` · [lines 345–355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L345-L355)

```c
Value cljn_map_get(Value map, Value k)
```

Look up key `k`, returning NIL when absent; does not allocate.

**Used by** (5): `http_get_named` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L236)), `hmap_node_subset` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L502)), `tn_map_subset` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L214)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L119)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L215))  
**Calls** (5): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`map_index`](clojure-codegen-runtime-40_hash_collections_c), [`node_get`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_sorted_get`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (3): `test_hamt_promotion_update_and_demotion` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L319)), `http_test_error_kind` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L798](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L798)), `http_test_header_throws` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L856](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L856))  

### `cljn_map_contains`

**c function** · `extern` · [lines 357–361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L357-L361)

```c
Value cljn_map_contains(Value map, Value k)
```

Return a tagged boolean indicating whether key `k` is present.

**Used by** (4): `hmap_node_subset` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L501)), `tn_map_subset` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L213)), `cljn_contains` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L142)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L215))  
**Calls** (6): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`map_index`](clojure-codegen-runtime-40_hash_collections_c), [`node_get`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_sorted_contains`](clojure-codegen-runtime-50_sorted_collections_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `test_hamt_promotion_update_and_demotion` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L330))  

### `cljn_map_assoc`

**c function** · `extern` · [lines 368–397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L368-L397)

```c
Value cljn_map_assoc(Value map, Value k, Value v)
```

Return a persistent map associating `k` with `v`.

Promotes a flat map to HAMT past MAP_ARRAY_MAX. Expected O(1); flat-map and
collision paths are O(n). GC: all inputs are rooted by the caller.

**Used by** (4): `cljn_process_environment` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L141)), `hmap_dissoc_walk` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L456)), `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L192)), `cljn_assoc` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L219))  
**Calls** (7): [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`hmap_from_arraymap`](clojure-codegen-runtime-40_hash_collections_c), [`map_index`](clojure-codegen-runtime-40_hash_collections_c), [`node_assoc`](clojure-codegen-runtime-40_hash_collections_c)  
**Exercised by tests** (6): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L55)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L220)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L555)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L597](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L597)), `test_hamt_promotion_update_and_demotion` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L307)), `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1270))  

### `require_map`

**c function** · `static` · [lines 399–404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L399-L404)

```c
static void require_map(Value map, const char *message)
```

Abort with `message` unless `map` uses a native map representation.

**Used by** (3): `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L419)), `cljn_map_keys` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L482](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L482)), `cljn_map_vals` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L525))  
**Calls** (2): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `empty_as_nil`

**c function** · `static` · [lines 406–408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L406-L408)

```c
static Value empty_as_nil(Value seq)
```

The empty list becomes nil, as `keys`/`vals` return on the JVM.

**Used by** (2): `cljn_map_keys` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L483)), `cljn_map_vals` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L526))  

### `cljn_map_dissoc`

**c function** · `extern` · [lines 415–450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L415-L450)

```c
Value cljn_map_dissoc(Value map, Value k)
```

Return a persistent map without key `k`.

HAMT removal currently rebuilds through association. Missing keys return the
original map. GC: rebuild keeps its accumulator rooted.

**Used by** (2): `cljn_dissoc_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L125)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L472](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L472))  
**Calls** (12): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`hmap_dissoc_walk`](clojure-codegen-runtime-40_hash_collections_c), [`map_index`](clojure-codegen-runtime-40_hash_collections_c), [`node_get`](clojure-codegen-runtime-40_hash_collections_c), [`require_map`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_sorted_dissoc`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L56)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L236)), `test_hamt_promotion_update_and_demotion` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L326))  

### `hmap_dissoc_walk`

**c function** · `extern` · [lines 452–471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L452-L471)

```c
void hmap_dissoc_walk(Value node, Value skip)
```

Reassociate all HAMT entries except `skip` into the rooted accumulator.

**Used by** (1): `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L429))  
**Calls** (3): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_map_assoc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_map_keys`

**c function** · `extern` · [lines 477–495](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L477-L495)

```c
Value cljn_map_keys(Value map)
```

Materialize map or record keys as a list, or nil for nil and empty maps.

Non-map receivers are fatal. O(n), allocates n cons cells; `map` must be rooted.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L474](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L474))  
**Calls** (8): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c), [`empty_as_nil`](clojure-codegen-runtime-40_hash_collections_c), [`hmap_cons_walk`](clojure-codegen-runtime-40_hash_collections_c), [`require_map`](clojure-codegen-runtime-40_hash_collections_c), [`sorted_seq`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L57)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L234))  

### `hmap_node_subset`

**c function** · `static` · [lines 497–514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L497-L514)

```c
static int hmap_node_subset(Value node, Value other)
```

Test whether every HAMT entry is present and equal in `other`.

**Used by** (1): `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L210))  
**Calls** (5): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_map_contains`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_get`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c), [`cljn_truthy`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_map_vals`

**c function** · `extern` · [lines 520–538](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L520-L538)

```c
Value cljn_map_vals(Value map)
```

Materialize map or record values as a list, or nil for nil and empty maps.

Non-map receivers are fatal. O(n), allocates n cons cells; `map` must be rooted.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L475](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L475))  
**Calls** (8): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c), [`empty_as_nil`](clojure-codegen-runtime-40_hash_collections_c), [`hmap_cons_walk`](clojure-codegen-runtime-40_hash_collections_c), [`require_map`](clojure-codegen-runtime-40_hash_collections_c), [`sorted_seq`](clojure-codegen-runtime-50_sorted_collections_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L58)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L235))
