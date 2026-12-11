# `src/compiler/clojure-codegen/runtime/110_multimethods.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [110_multimethods.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c) · **Language:** C · **Lines:** 132 · **Functions:** 8 (8 documented)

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
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L10) | struct | `MultiEntry` | Multimethod registration and invocation. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L22) | c function | `cljn_multi_register` | Register the dispatch function `fn` for raw multimethod ID `mid`. |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L31) | c function | `multi_dispatch_fn` | Dispatch function registered for multimethod `mid`, or NIL. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L37) | c function | `multi_class_entry_p` | Whether method-table entry `e` is a class method of multimethod `mid` that class name symbol `dv` reaches through the class hierarchy. |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L45) | c function | `multi_ambiguous` | Throw `{:kind :ambiguous-dispatch :dispatch-value dv}` when several class methods match `dv` and none is more specific (#417), where the JVM throws IllegalArgu… |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L63) | c function | `multi_class_method` | The method of `mid` for the most specific class that class name symbol `dv` descends from (#417), as `isa?` selects among class dispatch values on the JVM; jav… |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L91) | c function | `multi_fallback` | The implementation of `mid` for dispatch value `dv` that has no exact one: the method of the most specific class `dv` descends from, when `dv` is a class name… |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L107) | c function | `cljn_multi_call` | Dispatch and invoke a multimethod with raw argc and rooted argv pointer. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L128) | c function | `gc_mark_multi` | Mark every registered dispatch function and the cached `:default` keyword. |

## Items

### `MultiEntry`

**struct** · [lines 10–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L10)

```c
typedef struct MultiEntry { … } MultiEntry;
```

Multimethod registration and invocation.

Dispatch functions are process-lifetime entries keyed by raw method ID.
Implementations reuse the protocol method table with structural dispatch
values, falling back to the cached :default keyword.
GC: dispatch functions and :default are permanent roots.

**Used by** (4): `(top level)` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L11)), `cljn_multi_register` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L26)), `multi_dispatch_fn` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L32)), `gc_mark_multi` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L129))  

### `cljn_multi_register`

**c function** · `extern` · [lines 22–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L22-L28)

```c
void cljn_multi_register(Value mid, Value fn)
```

Register the dispatch function `fn` for raw multimethod ID `mid`. A keyword,
symbol or collection dispatch function, such as `(defmulti area :shape)`, is
stored as its cljn_as_fn wrapper (#317); other non-functions are kept and
rejected when called.
GC: `fn` must be rooted by the caller; it is rooted while a wrapper is
allocated, and the stored function becomes a permanent root.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L507))  
**Calls** (6): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`MultiEntry`](clojure-codegen-runtime-110_multimethods_c), [`cljn_as_fn`](clojure-codegen-runtime-20_values_and_functions_c), [`lookup_callable`](clojure-codegen-runtime-20_values_and_functions_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L89)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L411))  

### `multi_dispatch_fn`

**c function** · `static` · [lines 31–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L31-L34)

```c
static Value multi_dispatch_fn(int64_t mid)
```

Dispatch function registered for multimethod `mid`, or NIL. O(number of
multimethods); does not allocate.

**Used by** (1): `cljn_multi_call` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L110))  
**Calls** (1): [`MultiEntry`](clojure-codegen-runtime-110_multimethods_c)  

### `multi_class_entry_p`

**c function** · `static` · [lines 37–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L37-L39)

```c
static int multi_class_entry_p(const MethodEntry *e, int64_t mid, Value dv)
```

Whether method-table entry `e` is a class method of multimethod `mid` that
class name symbol `dv` reaches through the class hierarchy. Does not allocate.

**Used by** (1): `multi_class_method` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L66))  
**Calls** (2): [`class_symbol_isa`](clojure-codegen-runtime-105_class_hierarchy_c), [`MethodEntry`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `multi_ambiguous`

**c function** · `static` · [lines 45–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L45-L53)

```c
static void multi_ambiguous(Value dv)
```

Throw `{:kind :ambiguous-dispatch :dispatch-value dv}` when several class
methods match `dv` and none is more specific (#417), where the JVM throws
IllegalArgumentException. GC: `dv` must be rooted by the caller; the map is
allocated with collection disabled. Does not return.

**Used by** (1): `multi_class_method` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L78))  
**Calls** (5): [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c)  

### `multi_class_method`

**c function** · `static` · [lines 63–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L63-L82)

```c
static Value multi_class_method(int64_t mid, Value dv)
```

The method of `mid` for the most specific class that class name symbol `dv`
descends from (#417), as `isa?` selects among class dispatch values on the
JVM; java.lang.Object (#365) is an ancestor of every class name. NIL when no
class method matches. Throws through multi_ambiguous when the matches have no
single most specific class. O(methods * hierarchy).
GC: `dv` must be rooted by the caller.

**Used by** (1): `multi_fallback` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L92))  
**Calls** (5): [`class_symbol_isa`](clojure-codegen-runtime-105_class_hierarchy_c), [`multi_ambiguous`](clojure-codegen-runtime-110_multimethods_c), [`multi_class_entry_p`](clojure-codegen-runtime-110_multimethods_c), [`MethodEntry`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  

### `multi_fallback`

**c function** · `static` · [lines 91–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L91-L100)

```c
static Value multi_fallback(int64_t mid, Value dv)
```

The implementation of `mid` for dispatch value `dv` that has no exact one: the
method of the most specific class `dv` descends from, when `dv` is a class
name symbol (#365, #417); then the `:default` method. NIL when neither exists.
Allocates the cached :default keyword once.
GC: `dv` must be rooted by the caller; the cached keyword is a permanent root.

**Used by** (1): `cljn_multi_call` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L116))  
**Calls** (3): [`multi_class_method`](clojure-codegen-runtime-110_multimethods_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_lookup_method`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `cljn_multi_call`

**c function** · `extern` · [lines 107–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L107-L126)

```c
Value cljn_multi_call(Value mid, Value argc, Value argv_)
```

Dispatch and invoke a multimethod with raw argc and rooted argv pointer.

Missing dispatch functions or implementations terminate with Portuguese
diagnostics. The dispatch value is rooted across lookup/default allocation.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L508](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L508))  
**Calls** (6): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`multi_dispatch_fn`](clojure-codegen-runtime-110_multimethods_c), [`multi_fallback`](clojure-codegen-runtime-110_multimethods_c), [`cljn_lookup_method`](clojure-codegen-runtime-60_records_and_dispatch_c), [`sb_init`](clojure-codegen-runtime-90_print_c), [`write_native`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L90)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L414))  

### `gc_mark_multi`

**c function** · `static` · [lines 128–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L128-L131)

```c
static void gc_mark_multi(void)
```

Mark every registered dispatch function and the cached `:default` keyword.

**Used by** (2): `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L422)), `gc_collect` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L433))  
**Calls** (2): [`gc_mark`](clojure-codegen-runtime-10_gc_c), [`MultiEntry`](clojure-codegen-runtime-110_multimethods_c)
