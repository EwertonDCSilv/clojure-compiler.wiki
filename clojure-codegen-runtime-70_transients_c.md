# `src/compiler/clojure-codegen/runtime/70_transients.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [70_transients.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c) · **Language:** C · **Lines:** 158 · **Functions:** 6 (5 documented)

## Overview

Batched mutation through transient collections.

A transient vector shares the persistent trie and mutates only nodes carrying
its unique edit token; other nodes copy on first write. Map/set transients are
mutable boxes around persistent values. persistent! invalidates vector
ownership and returns a wrapper sharing the frozen trie.

INVARIANT: mutation after vector persistent! is rejected. The analyzer only
threads transient receivers along uniqueness-proven paths.

## At a glance

- **Defines:** 6 c function
- **Entry points** (public or exported): `cljn_transient`, `cljn_conj_bang`, `cljn_assoc_bang`, `cljn_dissoc_bang`, `cljn_persistent_bang`
- **Used by:** [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (5), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (4)
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (17), [30_vector.c](clojure-codegen-runtime-30_vector_c) (8), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (2), [00_types.c](clojure-codegen-runtime-00_types_c) (1), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (1)
- **Exercised by tests in:** [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (8)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L14) | c function | `cljn_transient` | Convert a persistent collection to its transient representation. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L38) | c function | `tv_check` | *undocumented* |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L47) | c function | `cljn_conj_bang` | Mutate transient `t` by adjoining `x` and return the same transient. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L92) | c function | `cljn_assoc_bang` | Mutate one transient association and return the same transient. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L122) | c function | `cljn_dissoc_bang` | Remove a key from a boxed transient map and return the same box. |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L137) | c function | `cljn_persistent_bang` | Freeze a transient and return its persistent value. |

## Items

### `cljn_transient`

**c function** · `extern` · [lines 14–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L14-L37)

```c
Value cljn_transient(Value coll)
```

Convert a persistent collection to its transient representation. O(1).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L618))  
**Calls** (7): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_edit_new`](clojure-codegen-runtime-30_vector_c), [`vnode_copy_edit`](clojure-codegen-runtime-30_vector_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L92)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L339))  

### `tv_check`

**c function** · `static` · [lines 38–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L38-L40)

```c
static void tv_check(TVec *tv, const char *op)
```

*undocumented.*

**Used by** (3): `cljn_conj_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L50)), `cljn_assoc_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L95)), `cljn_persistent_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L141))  

### `cljn_conj_bang`

**c function** · `extern` · [lines 47–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L47-L89)

```c
Value cljn_conj_bang(Value t, Value x)
```

Mutate transient `t` by adjoining `x` and return the same transient.

Complexity: amortized O(1) for vectors. Invalid receivers or invalidated
vector tokens terminate through the fatal path.

**Used by** (4): `(top level)` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L168)), `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L180)), `cljn_assoc_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L98)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L620](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L620))  
**Calls** (9): [`die`](clojure-codegen-runtime-10_gc_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`new_path_edit`](clojure-codegen-runtime-30_vector_c), [`tv_push_tail`](clojure-codegen-runtime-30_vector_c), [`vnode_editable`](clojure-codegen-runtime-30_vector_c), [`vnode_new_edit`](clojure-codegen-runtime-30_vector_c), [`cljn_conj`](clojure-codegen-runtime-60_records_and_dispatch_c), [`tv_check`](clojure-codegen-runtime-70_transients_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L93)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L341))  

### `cljn_assoc_bang`

**c function** · `extern` · [lines 92–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L92-L120)

```c
Value cljn_assoc_bang(Value t, Value k, Value v)
```

Mutate one transient association and return the same transient. O(log32 n)
for vectors; boxed collections delegate to persistent association.

**Used by** (3): `(top level)` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L169)), `cljn_assoc` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L228)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L621](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L621))  
**Calls** (9): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`tv_do_assoc`](clojure-codegen-runtime-30_vector_c), [`vnode_editable`](clojure-codegen-runtime-30_vector_c), [`cljn_assoc`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_conj_bang`](clojure-codegen-runtime-70_transients_c), [`tv_check`](clojure-codegen-runtime-70_transients_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L94)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L342))  

### `cljn_dissoc_bang`

**c function** · `extern` · [lines 122–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L122-L130)

```c
Value cljn_dissoc_bang(Value t, Value k)
```

Remove a key from a boxed transient map and return the same box.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L622](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L622))  
**Calls** (3): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_map_dissoc`](clojure-codegen-runtime-40_hash_collections_c)  

### `cljn_persistent_bang`

**c function** · `extern` · [lines 137–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L137-L157)

```c
Value cljn_persistent_bang(Value t)
```

Freeze a transient and return its persistent value.

Vector freezing is O(1) and invalidates the edit token. Boxed map/set
transients return their inner persistent collection.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L619))  
**Calls** (5): [`die`](clojure-codegen-runtime-10_gc_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`tv_check`](clojure-codegen-runtime-70_transients_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L95)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L343))
