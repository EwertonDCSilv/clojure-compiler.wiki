# `src/compiler/clojure-codegen/runtime/30_vector.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [30_vector.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c) · **Language:** C · **Lines:** 227 · **Functions:** 19 (19 documented)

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
- **Depends on:** [00_types.c](clojure-codegen-runtime-00_types_c) (24), [10_gc.c](clojure-codegen-runtime-10_gc_c) (13)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (17), [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (14), [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) (2), [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L11) | c function | `vnode_new` | Allocate a persistent trie node with every slot NIL. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L19) | c function | `vnode_copy` | Allocate a persistent node with the slots of `src`. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L26) | c function | `cljn_edit_new` | Allocate a unique transient ownership token. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L28) | c function | `vnode_new_edit` | vnode_new owned by the transient token `edit`. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L30) | c function | `vnode_copy_edit` | vnode_copy owned by the transient token `edit`. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L32) | c function | `vnode_editable` | Return an owned node or copy it and attach the requested edit token. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L36) | c function | `new_path_edit` | new_path for a transient: the new nodes are owned by `edit`. |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L44) | c function | `tv_push_tail` | push_tail for a transient: nodes owned by `edit` are updated in place and the others are copied and adopted. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L61) | c function | `tv_do_assoc` | do_assoc for a transient: nodes owned by `edit` are updated in place and the others are copied and adopted. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L77) | c function | `cljn_vec_empty` | Allocate an empty persistent vector. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L101) | c function | `cljn_vec_of` | Build a persistent vector holding `items[0..n)` in order, for 0 <= n <= VWIDTH (#654): one wrapper, an empty root and a single tail node, instead of an empty v… |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L112) | c function | `pv_tailoff` | Index of the first element held in the tail. |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L115) | c function | `pv_nth` | Element `i` of `v`, from the tail or by descending the trie five index bits per level. |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L124) | c function | `new_path` | Wrap `node` in fresh single-child nodes up to `level`: the new rightmost path of a trie that grows a level or lacks the subtree. |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L133) | c function | `push_tail` | Path-copy the trie from `parent` at `level` and place the full tail node `tailnode` as the leaf ending at element count `cnt`, creating a missing subtree with… |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L150) | c function | `cljn_vec_conj` | Return `vec` with `x` appended using structural sharing. |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L186) | c function | `do_assoc` | Path-copy the trie from `node` at `level` with element `i` set to `x`. |
| [202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L202) | c function | `cljn_vec_assoc` | Return `vec` with tagged fixnum `idx` associated to `x`. |
| [226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L226) | c function | `cljn_vec_count_raw` | Return the vector count as an untagged integer; does not allocate. |

## Items

### `vnode_new`

**c function** · `static` · [lines 11–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L11-L16)

```c
static VNode *vnode_new(void)
```

Allocate a persistent trie node with every slot NIL. GC: a safepoint.

**Used by** (4): `vnode_new_edit` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L28)), `cljn_vec_empty` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L83)), `new_path` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L126)), `cljn_vec_conj` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L168))  
**Calls** (2): [`VNode`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `vnode_copy`

**c function** · `static` · [lines 19–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L19-L24)

```c
static VNode *vnode_copy(VNode *src)
```

Allocate a persistent node with the slots of `src`.
GC: a safepoint unless the caller's no-GC region is active.

**Used by** (5): `vnode_copy_edit` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L30)), `push_tail` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L135)), `cljn_vec_conj` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L159)), `do_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L187)), `cljn_vec_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L216))  
**Calls** (2): [`VNode`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `cljn_edit_new`

**c function** · `extern` · [lines 26–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L26)

```c
Value cljn_edit_new(void)
```

Allocate a unique transient ownership token.

**Used by** (1): `cljn_transient` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L19))  
**Calls** (2): [`Edit`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `vnode_new_edit`

**c function** · `static` · [lines 28–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L28)

```c
static VNode *vnode_new_edit(Value edit)
```

vnode_new owned by the transient token `edit`.

**Used by** (2): `new_path_edit` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L38)), `cljn_conj_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L66))  
**Calls** (2): [`VNode`](clojure-codegen-runtime-00_types_c), [`vnode_new`](clojure-codegen-runtime-30_vector_c)  

### `vnode_copy_edit`

**c function** · `static` · [lines 30–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L30)

```c
static VNode *vnode_copy_edit(VNode *src, Value edit)
```

vnode_copy owned by the transient token `edit`.

**Used by** (2): `vnode_editable` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L33)), `cljn_transient` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L25))  
**Calls** (2): [`VNode`](clojure-codegen-runtime-00_types_c), [`vnode_copy`](clojure-codegen-runtime-30_vector_c)  

### `vnode_editable`

**c function** · `static` · [lines 32–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L32-L34)

```c
static VNode *vnode_editable(VNode *node, Value edit)
```

Return an owned node or copy it and attach the requested edit token.

**Used by** (4): `tv_push_tail` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L46)), `tv_do_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L62)), `cljn_conj_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L56)), `cljn_assoc_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L106))  
**Calls** (2): [`VNode`](clojure-codegen-runtime-00_types_c), [`vnode_copy_edit`](clojure-codegen-runtime-30_vector_c)  

### `new_path_edit`

**c function** · `static` · [lines 36–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L36-L41)

```c
static VNode *new_path_edit(int64_t level, VNode *node, Value edit)
```

new_path for a transient: the new nodes are owned by `edit`.

**Used by** (2): `tv_push_tail` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L54)), `cljn_conj_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L68))  
**Calls** (2): [`VNode`](clojure-codegen-runtime-00_types_c), [`vnode_new_edit`](clojure-codegen-runtime-30_vector_c)  

### `tv_push_tail`

**c function** · `static` · [lines 44–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L44-L58)

```c
static VNode *tv_push_tail(int64_t level, VNode *parent, VNode *tailnode, int64_t cnt, Value edit)
```

push_tail for a transient: nodes owned by `edit` are updated in place and
the others are copied and adopted.

**Used by** (1): `cljn_conj_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L71))  
**Calls** (4): [`VNode`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`new_path_edit`](clojure-codegen-runtime-30_vector_c), [`vnode_editable`](clojure-codegen-runtime-30_vector_c)  

### `tv_do_assoc`

**c function** · `static` · [lines 61–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L61-L70)

```c
static VNode *tv_do_assoc(int64_t level, VNode *node, int64_t i, Value x, Value edit)
```

do_assoc for a transient: nodes owned by `edit` are updated in place and the
others are copied and adopted.

**Used by** (1): `cljn_assoc_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L110))  
**Calls** (2): [`VNode`](clojure-codegen-runtime-00_types_c), [`vnode_editable`](clojure-codegen-runtime-30_vector_c)  

### `cljn_vec_empty`

**c function** · `extern` · [lines 77–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L77-L88)

```c
Value cljn_vec_empty(void)
```

Allocate an empty persistent vector.

GC: performs one safepoint before allocating the wrapper, root, and tail in a
bounded no-GC region. Complexity: O(1).

**Used by** (10): `cljn_list_dir` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L206)), `cljn_bytes_to_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L326)), `rs_vector` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L238)), `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L245)), `cljn_vec_of` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L105)), `cljn_vec_pair` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L73)), `cljn_set_args` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L163)), `cljn_str_split` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L610)), `rxm_result` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L388)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L472](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L472))  
**Calls** (4): [`PVec`](clojure-codegen-runtime-00_types_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`vnode_new`](clojure-codegen-runtime-30_vector_c)  
**Exercised by tests** (17): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L48)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L175)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L332)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L452)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L624)), `test_jvm_handle_tests_without_bridge` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L641)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L676](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L676)), `(top level)` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L13)), `main` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L31)), `test_vector_trie_boundaries_and_persistence` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L220)), `test_vec_of_fills_one_tail` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L290)), `http_test_cookie_vector` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L863](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L863)) and 5 more  

### `cljn_vec_of`

**c function** · `extern` · [lines 101–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L101-L110)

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

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L349))  
**Calls** (4): [`PVec`](clojure-codegen-runtime-00_types_c), [`VNode`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c)  
**Exercised by tests** (1): `test_vec_of_fills_one_tail` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L274))  

### `pv_tailoff`

**c function** · `static` · [lines 112–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L112)

```c
static int64_t pv_tailoff(PVec *v)
```

Index of the first element held in the tail.

**Used by** (2): `pv_nth` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L116)), `cljn_vec_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L215))  
**Calls** (1): [`PVec`](clojure-codegen-runtime-00_types_c)  

### `pv_nth`

**c function** · `static` · [lines 115–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L115-L121)

```c
static Value pv_nth(PVec *v, int64_t i)
```

Element `i` of `v`, from the tail or by descending the trie five index bits
per level. Precondition: 0 <= i < count. O(log32 n); does not allocate.

**Used by** (11): `(top level)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L176)), `http_header_line` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L247)), `cljn_spread_args` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L205)), `compare_vectors` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L41)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L124)), `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L193)), `nth_builtin` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L245)), `seq_nth` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L149)), `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L405)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L453)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L471))  
**Calls** (3): [`PVec`](clojure-codegen-runtime-00_types_c), [`VNode`](clojure-codegen-runtime-00_types_c), [`pv_tailoff`](clojure-codegen-runtime-30_vector_c)  
**Exercised by tests** (2): `test_vector_trie_boundaries_and_persistence` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L242)), `test_vec_of_fills_one_tail` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L279))  

### `new_path`

**c function** · `static` · [lines 124–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L124-L129)

```c
static VNode *new_path(int64_t level, VNode *node)
```

Wrap `node` in fresh single-child nodes up to `level`: the new rightmost path
of a trie that grows a level or lacks the subtree.

**Used by** (2): `push_tail` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L143)), `cljn_vec_conj` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L170))  
**Calls** (2): [`VNode`](clojure-codegen-runtime-00_types_c), [`vnode_new`](clojure-codegen-runtime-30_vector_c)  

### `push_tail`

**c function** · `static` · [lines 133–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L133-L147)

```c
static VNode *push_tail(int64_t level, VNode *parent, VNode *tailnode, int64_t cnt)
```

Path-copy the trie from `parent` at `level` and place the full tail node
`tailnode` as the leaf ending at element count `cnt`, creating a missing
subtree with new_path.

**Used by** (1): `cljn_vec_conj` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L173))  
**Calls** (4): [`VNode`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`new_path`](clojure-codegen-runtime-30_vector_c), [`vnode_copy`](clojure-codegen-runtime-30_vector_c)  

### `cljn_vec_conj`

**c function** · `extern` · [lines 150–184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L150-L184)

```c
Value cljn_vec_conj(Value vec, Value x)
```

Return `vec` with `x` appended using structural sharing.
GC: vec and x are rooted by the caller. Complexity: amortized O(1).

**Used by** (6): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L244)), `cljn_vec_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L206)), `cljn_vec_pair` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L74)), `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L179)), `host_queue_conj` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L158)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L475](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L475))  
**Calls** (8): [`PVec`](clojure-codegen-runtime-00_types_c), [`VNode`](clojure-codegen-runtime-00_types_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`new_path`](clojure-codegen-runtime-30_vector_c), [`push_tail`](clojure-codegen-runtime-30_vector_c), [`vnode_copy`](clojure-codegen-runtime-30_vector_c), [`vnode_new`](clojure-codegen-runtime-30_vector_c)  
**Exercised by tests** (12): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L49)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L178)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L334)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L454)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L626](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L626)), `test_jvm_handle_tests_without_bridge` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L641)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L676](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L676)), `test_vector_trie_boundaries_and_persistence` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L226)), `test_vec_of_fills_one_tail` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L284)), `http_test_cookie_vector` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L867](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L867)), `test_http_response_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L880](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L880)), `test_http_response_rejects_invalid_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L910](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L910))  

### `do_assoc`

**c function** · `static` · [lines 186–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L186-L195)

```c
static VNode *do_assoc(int64_t level, VNode *node, int64_t i, Value x)
```

Path-copy the trie from `node` at `level` with element `i` set to `x`.

**Used by** (1): `cljn_vec_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L220))  
**Calls** (2): [`VNode`](clojure-codegen-runtime-00_types_c), [`vnode_copy`](clojure-codegen-runtime-30_vector_c)  

### `cljn_vec_assoc`

**c function** · `extern` · [lines 202–224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L202-L224)

```c
Value cljn_vec_assoc(Value vec, Value idx, Value x)
```

Return `vec` with tagged fixnum `idx` associated to `x`.

An index equal to count appends; other out-of-range indices are fatal.
GC: vec and x are rooted by the caller. Complexity: O(log32 n).

**Used by** (1): `cljn_assoc` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L228))  
**Calls** (10): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`VNode`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`cljn_vec_conj`](clojure-codegen-runtime-30_vector_c), [`do_assoc`](clojure-codegen-runtime-30_vector_c), [`pv_tailoff`](clojure-codegen-runtime-30_vector_c), [`vnode_copy`](clojure-codegen-runtime-30_vector_c)  
**Exercised by tests** (1): `test_vector_trie_boundaries_and_persistence` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L249))  

### `cljn_vec_count_raw`

**c function** · `extern` · [lines 226–226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/30_vector.c#L226)

```c
int64_t cljn_vec_count_raw(Value v)
```

Return the vector count as an untagged integer; does not allocate.

**Calls** (1): [`PVec`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (1): `render` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L156))
