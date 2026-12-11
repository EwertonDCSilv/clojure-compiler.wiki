# `src/compiler/clojure-codegen/runtime/110_multimethods.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [110_multimethods.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c) · **Language:** C · **Lines:** 129 · **Functions:** 8 (6 documented)

## Overview

Multimethod registration and invocation.

Dispatch functions are process-lifetime entries keyed by raw method ID.
Implementations reuse the protocol method table with structural dispatch
values, falling back to the cached :default keyword.
GC: dispatch functions and :default are permanent roots.

## At a glance

- **Defines:** 8 c function, 1 struct
- **Entry points** (public or exported): `cljn_multi_register`, `cljn_multi_call`
- **Used by:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (2), [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (2)
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (6), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (4), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (4), [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) (2), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (2), [90_print.c](clojure-codegen-runtime-90_print_c) (2), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (1), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (1)
- **Exercised by tests in:** [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L10) | struct | `MultiEntry` | Multimethod registration and invocation. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L22) | c function | `cljn_multi_register` | Register the dispatch function `fn` for raw multimethod ID `mid`. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L29) | c function | `multi_dispatch_fn` | *undocumented* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L35) | c function | `multi_class_entry_p` | Whether method-table entry `e` is a class method of multimethod `mid` that class name symbol `dv` reaches through the class hierarchy. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L43) | c function | `multi_ambiguous` | Throw `{:kind :ambiguous-dispatch :dispatch-value dv}` when several class methods match `dv` and none is more specific (#417), where the JVM throws IllegalArgu… |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L61) | c function | `multi_class_method` | The method of `mid` for the most specific class that class name symbol `dv` descends from (#417), as `isa?` selects among class dispatch values on the JVM; jav… |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L89) | c function | `multi_fallback` | The implementation of `mid` for dispatch value `dv` that has no exact one: the method of the most specific class `dv` descends from, when `dv` is a class name… |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L105) | c function | `cljn_multi_call` | Dispatch and invoke a multimethod with raw argc and rooted argv pointer. |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L125) | c function | `gc_mark_multi` | *undocumented* |

## Items

### `MultiEntry`

**struct** · [lines 10–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L10)

```c
typedef struct MultiEntry { int64_t mid; Value fn; struct MultiEntry *next; } MultiEntry;
```

Multimethod registration and invocation.

Dispatch functions are process-lifetime entries keyed by raw method ID.
Implementations reuse the protocol method table with structural dispatch
values, falling back to the cached :default keyword.
GC: dispatch functions and :default are permanent roots.

**Used by** (4): `(top level)` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L11)), `cljn_multi_register` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L26)), `multi_dispatch_fn` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L30)), `gc_mark_multi` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L126))  

### `cljn_multi_register`

**c function** · `extern` · [lines 22–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L22-L28)

```c
void cljn_multi_register(Value mid, Value fn)
```

Register the dispatch function `fn` for raw multimethod ID `mid`. A keyword,
symbol or collection dispatch function, such as `(defmulti area :shape)`, is
stored as its cljn_as_fn wrapper (#317); other non-functions are kept and
rejected when called.
GC: `fn` must be rooted by the caller; it is rooted while a wrapper is
allocated, and the stored function becomes a permanent root.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L493))  
**Calls** (6): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`MultiEntry`](clojure-codegen-runtime-110_multimethods_c), [`cljn_as_fn`](clojure-codegen-runtime-20_values_and_functions_c), [`lookup_callable`](clojure-codegen-runtime-20_values_and_functions_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L89)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L411))  

### `multi_dispatch_fn`

**c function** · `static` · [lines 29–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L29-L32)

```c
static Value multi_dispatch_fn(int64_t mid)
```

*undocumented.*

**Used by** (1): `cljn_multi_call` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L108))  
**Calls** (1): [`MultiEntry`](clojure-codegen-runtime-110_multimethods_c)  

### `multi_class_entry_p`

**c function** · `static` · [lines 35–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L35-L37)

```c
static int multi_class_entry_p(const MethodEntry *e, int64_t mid, Value dv)
```

Whether method-table entry `e` is a class method of multimethod `mid` that
class name symbol `dv` reaches through the class hierarchy. Does not allocate.

**Used by** (1): `multi_class_method` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L64))  
**Calls** (2): [`class_symbol_isa`](clojure-codegen-runtime-105_class_hierarchy_c), [`MethodEntry`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `multi_ambiguous`

**c function** · `static` · [lines 43–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L43-L51)

```c
static void multi_ambiguous(Value dv)
```

Throw `{:kind :ambiguous-dispatch :dispatch-value dv}` when several class
methods match `dv` and none is more specific (#417), where the JVM throws
IllegalArgumentException. GC: `dv` must be rooted by the caller; the map is
allocated with collection disabled. Does not return.

**Used by** (1): `multi_class_method` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L76))  
**Calls** (5): [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c)  

### `multi_class_method`

**c function** · `static` · [lines 61–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L61-L80)

```c
static Value multi_class_method(int64_t mid, Value dv)
```

The method of `mid` for the most specific class that class name symbol `dv`
descends from (#417), as `isa?` selects among class dispatch values on the
JVM; java.lang.Object (#365) is an ancestor of every class name. NIL when no
class method matches. Throws through multi_ambiguous when the matches have no
single most specific class. O(methods * hierarchy).
GC: `dv` must be rooted by the caller.

**Used by** (1): `multi_fallback` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L90))  
**Calls** (5): [`class_symbol_isa`](clojure-codegen-runtime-105_class_hierarchy_c), [`multi_ambiguous`](clojure-codegen-runtime-110_multimethods_c), [`multi_class_entry_p`](clojure-codegen-runtime-110_multimethods_c), [`MethodEntry`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `multi_fallback`

**c function** · `static` · [lines 89–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L89-L98)

```c
static Value multi_fallback(int64_t mid, Value dv)
```

The implementation of `mid` for dispatch value `dv` that has no exact one: the
method of the most specific class `dv` descends from, when `dv` is a class
name symbol (#365, #417); then the `:default` method. NIL when neither exists.
Allocates the cached :default keyword once.
GC: `dv` must be rooted by the caller; the cached keyword is a permanent root.

**Used by** (1): `cljn_multi_call` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L114))  
**Calls** (3): [`multi_class_method`](clojure-codegen-runtime-110_multimethods_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_lookup_method`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `cljn_multi_call`

**c function** · `extern` · [lines 105–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L105-L124)

```c
Value cljn_multi_call(Value mid, Value argc, Value argv_)
```

Dispatch and invoke a multimethod with raw argc and rooted argv pointer.

Missing dispatch functions or implementations terminate with Portuguese
diagnostics. The dispatch value is rooted across lookup/default allocation.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L494))  
**Calls** (6): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`multi_dispatch_fn`](clojure-codegen-runtime-110_multimethods_c), [`multi_fallback`](clojure-codegen-runtime-110_multimethods_c), [`cljn_lookup_method`](clojure-codegen-runtime-60_records_and_dispatch_c), [`sb_init`](clojure-codegen-runtime-90_print_c), [`write_native`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L90)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L414))  

### `gc_mark_multi`

**c function** · `static` · [lines 125–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L125-L128)

```c
static void gc_mark_multi(void)
```

*undocumented.*

**Used by** (2): `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L391)), `gc_collect` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L398](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L398))  
**Calls** (2): [`gc_mark`](clojure-codegen-runtime-10_gc_c), [`MultiEntry`](clojure-codegen-runtime-110_multimethods_c)
