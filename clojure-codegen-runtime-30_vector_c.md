# `src/compiler/clojure-codegen/runtime/30_vector.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [30_vector.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c) · **Language:** C · **Lines:** 207 · **Functions:** 19 (8 documented)

## Overview

Persistent and transient 32-way bitmapped vector tries.

Persistent updates path-copy O(log32 n) nodes and share the remainder.
Transient helpers mutate nodes carrying the caller's unique edit token.
GC: compound operations enter bounded no-GC regions because intermediate
nodes are not individually rooted.

## At a glance

- **Defines:** 19 c function
- **Entry points** (public or exported): `cljn_edit_new`, `cljn_vec_empty`, `cljn_vec_of`, `cljn_vec_conj`, `cljn_vec_assoc`, `cljn_vec_count_raw`
- **Used by:** [70_transients.c](clojure-codegen-runtime-70_transients_c) (8), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (5), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (3), [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) (3), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (3), [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (3), [130_io.c](clojure-codegen-runtime-130_io_c) (2), [90_print.c](clojure-codegen-runtime-90_print_c) (2), [00_types.c](clojure-codegen-runtime-00_types_c) (1), [140_reader.c](clojure-codegen-runtime-140_reader_c) (1), [150_http.c](clojure-codegen-runtime-150_http_c) (1), [85_writers.c](clojure-codegen-runtime-85_writers_c) (1) and 2 more files
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (13), [00_types.c](clojure-codegen-runtime-00_types_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (17), [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (14), [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) (2), [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) (1)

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

**Used by** (4): `vnode_new_edit` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L23)), `cljn_vec_empty` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L72)), `new_path` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L110)), `cljn_vec_conj` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L149))  
**Calls** (1): [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `vnode_copy`

**c function** · `static` · [lines 15–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L15-L20)

```c
static VNode *vnode_copy(VNode *src)
```

*undocumented.*

**Used by** (5): `vnode_copy_edit` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L24)), `push_tail` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L116)), `cljn_vec_conj` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L140)), `do_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L167)), `cljn_vec_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L196))  
**Calls** (1): [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `cljn_edit_new`

**c function** · `extern` · [lines 22–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L22)

```c
Value cljn_edit_new(void)
```

Allocate a unique transient ownership token.

**Used by** (1): `cljn_transient` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L19))  
**Calls** (1): [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `vnode_new_edit`

**c function** · `static` · [lines 23–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L23)

```c
static VNode *vnode_new_edit(Value edit)
```

*undocumented.*

**Used by** (2): `new_path_edit` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L31)), `cljn_conj_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L64))  
**Calls** (1): [`vnode_new`](clojure-codegen-runtime-30_vector_c)  

### `vnode_copy_edit`

**c function** · `static` · [lines 24–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L24)

```c
static VNode *vnode_copy_edit(VNode *src, Value edit)
```

*undocumented.*

**Used by** (2): `vnode_editable` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L27)), `cljn_transient` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L25))  
**Calls** (1): [`vnode_copy`](clojure-codegen-runtime-30_vector_c)  

### `vnode_editable`

**c function** · `static` · [lines 26–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L26-L28)

```c
static VNode *vnode_editable(VNode *node, Value edit)
```

Return an owned node or copy it and attach the requested edit token.

**Used by** (4): `tv_push_tail` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L37)), `tv_do_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L51)), `cljn_conj_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L54)), `cljn_assoc_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L104))  
**Calls** (1): [`vnode_copy_edit`](clojure-codegen-runtime-30_vector_c)  

### `new_path_edit`

**c function** · `static` · [lines 29–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L29-L34)

```c
static VNode *new_path_edit(int64_t level, VNode *node, Value edit)
```

*undocumented.*

**Used by** (2): `tv_push_tail` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L45)), `cljn_conj_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L66))  
**Calls** (1): [`vnode_new_edit`](clojure-codegen-runtime-30_vector_c)  

### `tv_push_tail`

**c function** · `static` · [lines 35–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L35-L49)

```c
static VNode *tv_push_tail(int64_t level, VNode *parent, VNode *tailnode, int64_t cnt, Value edit)
```

*undocumented.*

**Used by** (1): `cljn_conj_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L69))  
**Calls** (3): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`new_path_edit`](clojure-codegen-runtime-30_vector_c), [`vnode_editable`](clojure-codegen-runtime-30_vector_c)  

### `tv_do_assoc`

**c function** · `static` · [lines 50–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L50-L59)

```c
static VNode *tv_do_assoc(int64_t level, VNode *node, int64_t i, Value x, Value edit)
```

*undocumented.*

**Used by** (1): `cljn_assoc_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L108))  
**Calls** (1): [`vnode_editable`](clojure-codegen-runtime-30_vector_c)  

### `cljn_vec_empty`

**c function** · `extern` · [lines 66–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L66-L77)

```c
Value cljn_vec_empty(void)
```

Allocate an empty persistent vector.

GC: performs one safepoint before allocating the wrapper, root, and tail in a
bounded no-GC region. Complexity: O(1).

**Used by** (10): `cljn_list_dir` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L206)), `cljn_bytes_to_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L326)), `rs_vector` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L222)), `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L245)), `cljn_vec_of` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L94)), `cljn_vec_pair` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L69)), `cljn_set_args` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L154)), `cljn_str_split` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L598)), `rxm_result` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L388)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L458))  
**Calls** (3): [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`vnode_new`](clojure-codegen-runtime-30_vector_c)  
**Exercised by tests** (17): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L48)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L175)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L332)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L452)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L624)), `test_jvm_handle_tests_without_bridge` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L641)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L676](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L676)), `(top level)` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L13)), `main` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L31)), `test_vector_trie_boundaries_and_persistence` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L220)), `test_vec_of_fills_one_tail` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L290)), `http_test_cookie_vector` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L863](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L863)) and 5 more  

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

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L335))  
**Calls** (2): [`die`](clojure-codegen-runtime-10_gc_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c)  
**Exercised by tests** (1): `test_vec_of_fills_one_tail` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L274))  

### `pv_tailoff`

**c function** · `static` · [lines 100–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L100)

```c
static int64_t pv_tailoff(PVec *v)
```

*undocumented.*

**Used by** (2): `pv_nth` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L102)), `cljn_vec_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L195))  

### `pv_nth`

**c function** · `static` · [lines 101–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L101-L107)

```c
static Value pv_nth(PVec *v, int64_t i)
```

*undocumented.*

**Used by** (11): `(top level)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L169)), `http_header_line` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L246)), `cljn_spread_args` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L205)), `compare_vectors` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L40)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L123)), `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L192)), `nth_builtin` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L244)), `seq_nth` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L145)), `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L400)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L448)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L459))  
**Calls** (1): [`pv_tailoff`](clojure-codegen-runtime-30_vector_c)  
**Exercised by tests** (2): `test_vector_trie_boundaries_and_persistence` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L242)), `test_vec_of_fills_one_tail` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L279))  

### `new_path`

**c function** · `static` · [lines 108–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L108-L113)

```c
static VNode *new_path(int64_t level, VNode *node)
```

*undocumented.*

**Used by** (2): `push_tail` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L124)), `cljn_vec_conj` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L151))  
**Calls** (1): [`vnode_new`](clojure-codegen-runtime-30_vector_c)  

### `push_tail`

**c function** · `static` · [lines 114–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L114-L128)

```c
static VNode *push_tail(int64_t level, VNode *parent, VNode *tailnode, int64_t cnt)
```

*undocumented.*

**Used by** (1): `cljn_vec_conj` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L154))  
**Calls** (3): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`new_path`](clojure-codegen-runtime-30_vector_c), [`vnode_copy`](clojure-codegen-runtime-30_vector_c)  

### `cljn_vec_conj`

**c function** · `extern` · [lines 131–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L131-L165)

```c
Value cljn_vec_conj(Value vec, Value x)
```

Return `vec` with `x` appended using structural sharing.
GC: vec and x are rooted by the caller. Complexity: amortized O(1).

**Used by** (6): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L244)), `cljn_vec_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L186)), `cljn_vec_pair` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L70)), `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L178)), `host_queue_conj` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L158)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L461))  
**Calls** (6): [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`new_path`](clojure-codegen-runtime-30_vector_c), [`push_tail`](clojure-codegen-runtime-30_vector_c), [`vnode_copy`](clojure-codegen-runtime-30_vector_c), [`vnode_new`](clojure-codegen-runtime-30_vector_c)  
**Exercised by tests** (12): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L49)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L178)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L334)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L454)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L626](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L626)), `test_jvm_handle_tests_without_bridge` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L641)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L676](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L676)), `test_vector_trie_boundaries_and_persistence` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L226)), `test_vec_of_fills_one_tail` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L284)), `http_test_cookie_vector` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L867](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L867)), `test_http_response_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L880](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L880)), `test_http_response_rejects_invalid_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L910](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L910))  

### `do_assoc`

**c function** · `static` · [lines 166–175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L166-L175)

```c
static VNode *do_assoc(int64_t level, VNode *node, int64_t i, Value x)
```

*undocumented.*

**Used by** (1): `cljn_vec_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L200))  
**Calls** (1): [`vnode_copy`](clojure-codegen-runtime-30_vector_c)  

### `cljn_vec_assoc`

**c function** · `extern` · [lines 182–204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L182-L204)

```c
Value cljn_vec_assoc(Value vec, Value idx, Value x)
```

Return `vec` with tagged fixnum `idx` associated to `x`.

An index equal to count appends; other out-of-range indices are fatal.
GC: vec and x are rooted by the caller. Complexity: O(log32 n).

**Used by** (1): `cljn_assoc` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L227))  
**Calls** (8): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`cljn_vec_conj`](clojure-codegen-runtime-30_vector_c), [`do_assoc`](clojure-codegen-runtime-30_vector_c), [`pv_tailoff`](clojure-codegen-runtime-30_vector_c), [`vnode_copy`](clojure-codegen-runtime-30_vector_c)  
**Exercised by tests** (1): `test_vector_trie_boundaries_and_persistence` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L249))  

### `cljn_vec_count_raw`

**c function** · `extern` · [lines 206–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L206)

```c
int64_t cljn_vec_count_raw(Value v)
```

Return the vector count as an untagged integer; does not allocate.

**Exercised by tests** (1): `render` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L156))
