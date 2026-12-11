# `src/compiler/clojure-codegen/runtime/30_vector.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [30_vector.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c) · **Language:** C · **Lines:** 207 · **Functions:** 19 (8 documented)

## Overview

Persistent and transient 32-way bitmapped vector tries.

Persistent updates path-copy O(log32 n) nodes and share the remainder.
Transient helpers mutate nodes carrying the caller's unique edit token.
GC: compound operations enter bounded no-GC regions because intermediate
nodes are not individually rooted.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L9) | c function | `vnode_new` | Persistent and transient 32-way bitmapped vector tries. |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L15) | c function | `vnode_copy` | *undocumented* |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L22) | c function | `cljn_edit_new` | Allocate a unique transient ownership token. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L23) | c function | `vnode_new_edit` | *undocumented* |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L24) | c function | `vnode_copy_edit` | *undocumented* |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L26) | c function | `vnode_editable` | Return an owned node or copy it and attach the requested edit token. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L29) | c function | `new_path_edit` | *undocumented* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L35) | c function | `tv_push_tail` | *undocumented* |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L50) | c function | `tv_do_assoc` | *undocumented* |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L66) | c function | `cljn_vec_empty` | Allocate an empty persistent vector. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L90) | c function | `cljn_vec_of` | Build a persistent vector holding `items[0..n)` in order, for 0 <= n <= VWIDTH (#654): one wrapper, an empty root and a single tail node, instead of an empty v… |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L100) | c function | `pv_tailoff` | *undocumented* |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L101) | c function | `pv_nth` | *undocumented* |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L108) | c function | `new_path` | *undocumented* |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L114) | c function | `push_tail` | *undocumented* |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L131) | c function | `cljn_vec_conj` | Return `vec` with `x` appended using structural sharing. |
| [166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L166) | c function | `do_assoc` | *undocumented* |
| [182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L182) | c function | `cljn_vec_assoc` | Return `vec` with tagged fixnum `idx` associated to `x`. |
| [206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L206) | c function | `cljn_vec_count_raw` | Return the vector count as an untagged integer; does not allocate. |

## Items

### `vnode_new`

**c function** · `static` · [lines 9–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L9-L14)

```c
static VNode *vnode_new(void)
```

Persistent and transient 32-way bitmapped vector tries.

Persistent updates path-copy O(log32 n) nodes and share the remainder.
Transient helpers mutate nodes carrying the caller's unique edit token.
GC: compound operations enter bounded no-GC regions because intermediate
nodes are not individually rooted.

### `vnode_copy`

**c function** · `static` · [lines 15–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L15-L20)

```c
static VNode *vnode_copy(VNode *src)
```

*undocumented.*

### `cljn_edit_new`

**c function** · `extern` · [lines 22–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L22)

```c
Value cljn_edit_new(void)
```

Allocate a unique transient ownership token.

### `vnode_new_edit`

**c function** · `static` · [lines 23–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L23)

```c
static VNode *vnode_new_edit(Value edit)
```

*undocumented.*

### `vnode_copy_edit`

**c function** · `static` · [lines 24–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L24)

```c
static VNode *vnode_copy_edit(VNode *src, Value edit)
```

*undocumented.*

### `vnode_editable`

**c function** · `static` · [lines 26–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L26-L28)

```c
static VNode *vnode_editable(VNode *node, Value edit)
```

Return an owned node or copy it and attach the requested edit token.

### `new_path_edit`

**c function** · `static` · [lines 29–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L29-L34)

```c
static VNode *new_path_edit(int64_t level, VNode *node, Value edit)
```

*undocumented.*

### `tv_push_tail`

**c function** · `static` · [lines 35–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L35-L49)

```c
static VNode *tv_push_tail(int64_t level, VNode *parent, VNode *tailnode, int64_t cnt, Value edit)
```

*undocumented.*

### `tv_do_assoc`

**c function** · `static` · [lines 50–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L50-L59)

```c
static VNode *tv_do_assoc(int64_t level, VNode *node, int64_t i, Value x, Value edit)
```

*undocumented.*

### `cljn_vec_empty`

**c function** · `extern` · [lines 66–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L66-L77)

```c
Value cljn_vec_empty(void)
```

Allocate an empty persistent vector.

GC: performs one safepoint before allocating the wrapper, root, and tail in a
bounded no-GC region. Complexity: O(1).

### `cljn_vec_of`

**c function** · `extern` · [lines 90–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L90-L99)

```c
Value cljn_vec_of(const Value *items, int64_t n)
```

Build a persistent vector holding `items[0..n)` in order, for 0 <= n <=
VWIDTH (#654): one wrapper, an empty root and a single tail node, instead of
an empty vector followed by one persistent conj copy per item.

Accepts: `items` points to `n` Values rooted by the caller (generated code
passes its spilled shadow-stack slots, which never move); any other `n` is an
internal error and fatal. GC: cljn_vec_empty performs the only safepoint, and
the items are copied into its fresh, unshared tail afterwards without
allocating. Returns a new vector the caller must root. Complexity: O(n).
ABI: counterpart `vec_of` in clojure-codegen/src/runtime_abi.rs.

### `pv_tailoff`

**c function** · `static` · [lines 100–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L100)

```c
static int64_t pv_tailoff(PVec *v)
```

*undocumented.*

### `pv_nth`

**c function** · `static` · [lines 101–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L101-L107)

```c
static Value pv_nth(PVec *v, int64_t i)
```

*undocumented.*

### `new_path`

**c function** · `static` · [lines 108–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L108-L113)

```c
static VNode *new_path(int64_t level, VNode *node)
```

*undocumented.*

### `push_tail`

**c function** · `static` · [lines 114–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L114-L128)

```c
static VNode *push_tail(int64_t level, VNode *parent, VNode *tailnode, int64_t cnt)
```

*undocumented.*

### `cljn_vec_conj`

**c function** · `extern` · [lines 131–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L131-L165)

```c
Value cljn_vec_conj(Value vec, Value x)
```

Return `vec` with `x` appended using structural sharing.
GC: vec and x are rooted by the caller. Complexity: amortized O(1).

### `do_assoc`

**c function** · `static` · [lines 166–175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L166-L175)

```c
static VNode *do_assoc(int64_t level, VNode *node, int64_t i, Value x)
```

*undocumented.*

### `cljn_vec_assoc`

**c function** · `extern` · [lines 182–204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L182-L204)

```c
Value cljn_vec_assoc(Value vec, Value idx, Value x)
```

Return `vec` with tagged fixnum `idx` associated to `x`.

An index equal to count appends; other out-of-range indices are fatal.
GC: vec and x are rooted by the caller. Complexity: O(log32 n).

### `cljn_vec_count_raw`

**c function** · `extern` · [lines 206–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L206)

```c
int64_t cljn_vec_count_raw(Value v)
```

Return the vector count as an untagged integer; does not allocate.
