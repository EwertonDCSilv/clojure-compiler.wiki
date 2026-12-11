# `src/compiler/clojure-codegen/runtime/50_sorted_collections.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [50_sorted_collections.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c) · **Language:** C · **Lines:** 251 · **Functions:** 30 (21 documented)

## Overview

Persistent sorted maps and sets implemented as LLRB trees.

The current total order is fixnums, strings, keywords, then other Values.
Fixnums compare numerically, strings and keywords lexicographically, and
unequal remaining values use stable identity order. Updates path-copy and
rebalance O(log n) nodes.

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

### `compare_class`

**c function** · `static` · [lines 16–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L16-L27)

```c
static int compare_class(Value v)
```

Ordering class: fixnum 0, string 1, keyword 2, symbol 3, vector 4, other 5.

### `compare_vectors`

**c function** · `static` · [lines 35–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L35-L46)

```c
static int compare_vectors(PVec *a, PVec *b)
```

Order two persistent vectors as the JVM `APersistentVector.compareTo` does.

The shorter vector precedes; equal lengths compare element by element. Does
not allocate. O(n) element comparisons, recursive for nested vectors.

### `compare_raw`

**c function** · `static` · [lines 47–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L47-L62)

```c
static int compare_raw(Value a, Value b)
```

*undocumented.*

### `cljn_compare`

**c function** · `extern` · [lines 64–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L64)

```c
Value cljn_compare(Value a, Value b)
```

Compare two Values and return tagged fixnum -1, 0, or 1; does not allocate.

### `cljn_vec_pair`

**c function** · `static` · [lines 67–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L67-L74)

```c
static Value cljn_vec_pair(Value k, Value v)
```

Build a two-element map-entry vector inside an existing no-GC context.

### `tn_red`

**c function** · `static` · [lines 76–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L76)

```c
static int tn_red(Value n)
```

*undocumented.*

### `tn_alloc`

**c function** · `static` · [lines 77–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L77-L81)

```c
static TNode *tn_alloc(Value key, Value val, Value left, Value right, int red)
```

*undocumented.*

### `tn_copy`

**c function** · `static` · [lines 82–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L82-L84)

```c
static TNode *tn_copy(TNode *o, Value left, Value right)
```

*undocumented.*

### `tn_rot_left`

**c function** · `static` · [lines 86–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L86-L90)

```c
static Value tn_rot_left(TNode *h)
```

LLRB rotations and color flip require the caller's no-GC region.

### `tn_rot_right`

**c function** · `static` · [lines 91–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L91-L95)

```c
static Value tn_rot_right(TNode *h)
```

*undocumented.*

### `tn_flip`

**c function** · `static` · [lines 96–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L96-L101)

```c
static Value tn_flip(TNode *h)
```

*undocumented.*

### `tn_fixup`

**c function** · `static` · [lines 102–108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L102-L108)

```c
static Value tn_fixup(Value hv)
```

*undocumented.*

### `tn_insert`

**c function** · `static` · [lines 110–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L110-L118)

```c
static Value tn_insert(Value hv, Value key, Value val, int *added)
```

Insert or update (key, value), returning a rebalanced copied subtree.

### `tn_get`

**c function** · `static` · [lines 119–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L119-L127)

```c
static Value tn_get(Value hv, Value key)
```

*undocumented.*

### `tn_walk_desc`

**c function** · `static` · [lines 133–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L133-L146)

```c
static void tn_walk_desc(Value hv, int mode)
```

Traverse descending while prepending onto the rooted accumulator at gc_sp - 1,
yielding an ascending final list of keys (mode 0), values (1) or entries (2).
GC: a fresh `[k v]` entry is rooted while its cell is allocated (#316).

### `sorted_alloc`

**c function** · `static` · [lines 148–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L148-L152)

```c
static Value sorted_alloc(int type)
```

*undocumented.*

### `cljn_sorted_map_empty`

**c function** · `extern` · [lines 154–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L154)

```c
Value cljn_sorted_map_empty(void)
```

Allocate an empty persistent sorted map. O(1).

### `cljn_sorted_set_empty`

**c function** · `extern` · [lines 156–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L156)

```c
Value cljn_sorted_set_empty(void)
```

Allocate an empty persistent sorted set. O(1).

### `cljn_sorted_assoc`

**c function** · `extern` · [lines 159–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L159-L171)

```c
Value cljn_sorted_assoc(Value m, Value k, Value v)
```

Associate a key/value pair and return a persistent sorted collection. O(log n).

### `cljn_sorted_set_conj`

**c function** · `extern` · [lines 173–173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L173)

```c
Value cljn_sorted_set_conj(Value s, Value x)
```

Add `x` to a sorted set by storing x as both key and value. O(log n).

### `cljn_sorted_get`

**c function** · `extern` · [lines 175–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L175-L178)

```c
Value cljn_sorted_get(Value m, Value k)
```

Return the value for `k`, or NIL when absent. O(log n), no allocation.

### `cljn_sorted_contains`

**c function** · `extern` · [lines 180–182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L180-L182)

```c
Value cljn_sorted_contains(Value m, Value k)
```

Return tagged boolean key membership. O(log n), no allocation.

### `cljn_sorted_first`

**c function** · `extern` · [lines 184–191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L184-L191)

```c
Value cljn_sorted_first(Value m)
```

Return the least set item or [key value] map entry. O(log n).

### `sorted_seq`

**c function** · `static` · [lines 193–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L193-L199)

```c
static Value sorted_seq(Value m, int mode)
```

Materialize ascending keys, values, or entries into a rooted list.

### `tn_all_in`

**c function** · `static` · [lines 201–207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L201-L207)

```c
static int tn_all_in(Value node, Value other)
```

Test whether every tree key belongs to another set representation.

### `tn_map_subset`

**c function** · `static` · [lines 209–216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L209-L216)

```c
static int tn_map_subset(Value node, Value other)
```

Test whether every tree entry is present and equal in another map.

### `tn_push_spread`

**c function** · `static` · [lines 218–227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L218-L227)

```c
static int64_t tn_push_spread(Value node, int entries)
```

Push ascending set items or map-entry vectors for apply/spread.

### `tn_reassoc_walk`

**c function** · `static` · [lines 229–238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L229-L238)

```c
static void tn_reassoc_walk(Value node, Value skip)
```

Rebuild by reinserting every entry except `skip`, avoiding LLRB deletion.

### `cljn_sorted_dissoc`

**c function** · `extern` · [lines 240–250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L240-L250)

```c
Value cljn_sorted_dissoc(Value m, Value k)
```

Remove key `k` by rebuilding the map; missing keys return `m`. O(n log n).
