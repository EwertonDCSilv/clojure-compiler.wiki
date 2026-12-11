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

### `set_member`

**c function** · `static` · [lines 19–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L19-L22)

```c
static int set_member(Vec *s, Value x)
```

*undocumented.*

### `cljn_set_add`

**c function** · `extern` · [lines 24–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L24-L27)

```c
void cljn_set_add(Value set, Value x)
```

Add `x` to construction-time flat set storage; does not allocate.

### `hset_node_assoc`

**c function** · `static` · [lines 28–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L28-L33)

```c
static Value hset_node_assoc(Value root, int64_t count, Value x, int64_t *out_count)
```

*undocumented.*

### `cljn_set_conj`

**c function** · `extern` · [lines 35–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L35-L80)

```c
Value cljn_set_conj(Value set, Value x)
```

Return a persistent set containing `x`, promoting to HAMT as needed.

### `cljn_set_contains`

**c function** · `extern` · [lines 82–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L82-L85)

```c
Value cljn_set_contains(Value set, Value x)
```

Return tagged boolean membership. Expected O(1), worst-case O(n) collisions.

### `hash_bytes`

**c function** · `static` · [lines 88–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L88-L92)

```c
static uint32_t hash_bytes(const char *p, size_t n)
```

Hash one Value consistently with cljn_equal_raw; does not allocate.

### `cljn_hash`

**c function** · `extern` · [lines 98–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L98-L116)

```c
uint32_t cljn_hash(Value v)
```

Return the 32-bit structural hash used by HAMT navigation.

Composite keys currently share a fallback hash; equality resolves collisions.

### `mnode_alloc`

**c function** · `static` · [lines 119–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L119)

```c
static MNode *mnode_alloc(int slots)
```

HAMT node lookup descends five hash bits per level.

### `node_get`

**c function** · `static` · [lines 120–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L120-L134)

```c
static Value node_get(Value node, uint32_t shift, uint32_t hash, Value key)
```

*undocumented.*

### `merge_two`

**c function** · `static` · [lines 135–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L135-L154)

```c
static Value merge_two(uint32_t shift, uint32_t h1, Value k1, Value v1, uint32_t h2, Value k2, Value v2)
```

*undocumented.*

### `node_assoc`

**c function** · `static` · [lines 155–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L155-L200)

```c
static Value node_assoc(Value node, uint32_t shift, uint32_t hash, Value key, Value val, int *added)
```

*undocumented.*

### `hmap_cons_item`

**c function** · `static` · [lines 207–213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L207-L213)

```c
static void hmap_cons_item(Value k, Value v, int mode)
```

Cons the key (mode 0), the value (1) or a fresh `[k v]` vector (2, #316) of one
pair onto the rooted accumulator at gc_sp - 1.
GC: `k` and `v` are reachable from a map rooted by the caller; a fresh entry is
rooted while its cell is allocated.

### `hmap_cons_walk`

**c function** · `static` · [lines 216–234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L216-L234)

```c
static void hmap_cons_walk(Value node, int mode)
```

Cons every HAMT key, value or entry (see hmap_cons_item) into the rooted
accumulator at gc_sp - 1.

### `map_entry_seq`

**c function** · `static` · [lines 240–257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L240-L257)

```c
static Value map_entry_seq(Value coll)
```

The entries of map or record `coll` as a fresh list of `[k v]` vectors, in the
order `keys` uses, or EMPTY (issue #316).
GC: `coll` must be rooted by the caller. Allocates n vectors and n cells. O(n).

### `hnode_all_in`

**c function** · `static` · [lines 260–275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L260-L275)

```c
static int hnode_all_in(Value node, Value other)
```

Test whether every HAMT key belongs to `other`.

### `hnode_push_keys`

**c function** · `static` · [lines 278–293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L278-L293)

```c
static int64_t hnode_push_keys(Value node)
```

Push every HAMT key for apply/spread and return the number pushed.

### `cljn_map_alloc`

**c function** · `extern` · [lines 296–302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L296-L302)

```c
Value cljn_map_alloc(Value n)
```

Allocate a flat map with raw pair count `n`; fields are filled separately.

### `cljn_map_set`

**c function** · `extern` · [lines 304–309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L304-L309)

```c
void cljn_map_set(Value map, Value i, Value k, Value v)
```

Set construction-time pair `i`; does not allocate or validate bounds.

### `map_index`

**c function** · `static` · [lines 312–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L312-L319)

```c
static int64_t map_index(Map *m, Value k)
```

Index of the pair whose key equals `k` in array-map `m`, or -1. An interned
keyword (#478) is found by pointer alone. Pure; O(n).

### `hmap_from_arraymap`

**c function** · `static` · [lines 320–343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L320-L343)

```c
static Value hmap_from_arraymap(Map *o, Value k, Value v)
```

*undocumented.*

### `cljn_map_get`

**c function** · `extern` · [lines 345–355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L345-L355)

```c
Value cljn_map_get(Value map, Value k)
```

Look up key `k`, returning NIL when absent; does not allocate.

### `cljn_map_contains`

**c function** · `extern` · [lines 357–361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L357-L361)

```c
Value cljn_map_contains(Value map, Value k)
```

Return a tagged boolean indicating whether key `k` is present.

### `cljn_map_assoc`

**c function** · `extern` · [lines 368–397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L368-L397)

```c
Value cljn_map_assoc(Value map, Value k, Value v)
```

Return a persistent map associating `k` with `v`.

Promotes a flat map to HAMT past MAP_ARRAY_MAX. Expected O(1); flat-map and
collision paths are O(n). GC: all inputs are rooted by the caller.

### `require_map`

**c function** · `static` · [lines 399–404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L399-L404)

```c
static void require_map(Value map, const char *message)
```

Abort with `message` unless `map` uses a native map representation.

### `empty_as_nil`

**c function** · `static` · [lines 406–408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L406-L408)

```c
static Value empty_as_nil(Value seq)
```

The empty list becomes nil, as `keys`/`vals` return on the JVM.

### `cljn_map_dissoc`

**c function** · `extern` · [lines 415–450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L415-L450)

```c
Value cljn_map_dissoc(Value map, Value k)
```

Return a persistent map without key `k`.

HAMT removal currently rebuilds through association. Missing keys return the
original map. GC: rebuild keeps its accumulator rooted.

### `hmap_dissoc_walk`

**c function** · `extern` · [lines 452–471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L452-L471)

```c
void hmap_dissoc_walk(Value node, Value skip)
```

Reassociate all HAMT entries except `skip` into the rooted accumulator.

### `cljn_map_keys`

**c function** · `extern` · [lines 477–495](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L477-L495)

```c
Value cljn_map_keys(Value map)
```

Materialize map or record keys as a list, or nil for nil and empty maps.

Non-map receivers are fatal. O(n), allocates n cons cells; `map` must be rooted.

### `hmap_node_subset`

**c function** · `static` · [lines 497–514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L497-L514)

```c
static int hmap_node_subset(Value node, Value other)
```

Test whether every HAMT entry is present and equal in `other`.

### `cljn_map_vals`

**c function** · `extern` · [lines 520–538](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L520-L538)

```c
Value cljn_map_vals(Value map)
```

Materialize map or record values as a list, or nil for nil and empty maps.

Non-map receivers are fatal. O(n), allocates n cons cells; `map` must be rooted.
