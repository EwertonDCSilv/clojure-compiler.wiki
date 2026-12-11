# `src/compiler/clojure-codegen/runtime/98_host_objects.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [98_host_objects.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c) · **Language:** C · **Lines:** 204 · **Functions:** 13 (13 documented)

## Overview

Instances of registered host classes without a dedicated runtime type
(ADR-0021): the Throwable family and java.lang.StackTraceElement (#325),
java.util.concurrent.atomic.AtomicLong (#326), java.lang.Thread (#358) and
clojure.lang.PersistentQueue (#363), whose slot 0 holds its items as a
persistent vector, front first, so `conj` appends and the sequence primitives
read the vector, clojure.lang.Repeat (#415), the infinite `(repeat x)` whose
slot 0 is `x`, and java.net.URL (#409), an embedded resource whose slots are
its name and content, which `slurp` returns.

A T_HOST object holds its fully qualified class name symbol and HOST_SLOTS
Values. The compiled core assigns the slots per class (Throwable: message,
cause, data; StackTraceElement: class, method, file and line; AtomicLong: its
value) and dispatches host members on the class symbol, which is also the
object's type key, so `type` returns it. Only mutable classes such as AtomicLong
write slots after construction (single-threaded runtime: no atomicity is
needed). Objects compare by identity.

GC: the class symbol and every slot are edges (gc_mark); only the constructor
allocates. The collector is non-moving and non-generational, so a slot write
needs no barrier. ABI: counterparts in clojure-codegen/src/runtime_abi.rs
(`host_object_*` fields).

## At a glance

- **Defines:** 13 c function, 1 enum
- **Entry points** (public or exported): `cljn_host_object_new`, `cljn_host_object_class`, `cljn_host_object_slot`, `cljn_host_object_set`, `cljn_jvm`
- **Used by:** [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (13), [00_types.c](clojure-codegen-runtime-00_types_c) (5), [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (5), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (2), [130_io.c](clojure-codegen-runtime-130_io_c) (1), [90_print.c](clojure-codegen-runtime-90_print_c) (1)
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (12), [00_types.c](clojure-codegen-runtime-00_types_c) (11), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (4), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (3), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (3), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (2), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (2), [30_vector.c](clojure-codegen-runtime-30_vector_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (10), [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L26) | c function | `host_object_require` | Abort unless `v` is a host object; generated callers guarantee the type. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L42) | c function | `cljn_host_object_new` | Allocate an instance of class `cls` (a symbol) whose slots are the items of vector `fields`, in order; missing slots are nil. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L66) | c function | `cljn_host_object_class` | The class name symbol of host object `v`, or nil for any other value. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L72) | c function | `cljn_host_object_slot` | Slot `index` (a fixnum in [0, HOST_SLOTS)) of host object `v`. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L83) | c function | `cljn_host_object_set` | Store `value` in slot `index` (a fixnum in [0, HOST_SLOTS)) of host object `v` and return `value`; backs mutable classes such as AtomicLong. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L100) | c function | `host_class_p` | Whether `v` is a host object of class `name` (a NUL-terminated qualified class name). |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L111) | c function | `host_queue_p` | Whether `v` is a PersistentQueue host object. |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L121) | c function | `host_repeat_p` | Whether `v` is an infinite `(repeat x)` sequence (#415): a clojure.lang.Repeat host object whose slot 0 is `x`; its first item is `x` and its rest is itself. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L128) | c function | `host_repeat_infinite` | Throw `{:kind :infinite-sequence :operation <operation>}` for an operation that would never end on an infinite repeat (#415), where the JVM does not terminate. |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L141) | c function | `host_url_p` | Whether `v` is an embedded resource: a java.net.URL host object whose slot 0 is its resource name and slot 1 its UTF-8 content string (#409), built by the comp… |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L146) | c function | `host_queue_items` | The item vector of PersistentQueue `q`. |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L155) | c function | `host_queue_conj` | A new PersistentQueue holding the items of `q` followed by `x`; `q` is unchanged. |
| [174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L174) | enum | `JVM_OP_HANDLE_P…` | Opcodes of `__cljn-jvm` that the analyzer emits (clojure-analyzer jvm_interop.rs). |
| [187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L187) | c function | `cljn_jvm` | `(__cljn-jvm opcode subject payload)`: one generic JVM-bridge operation. |

## Items

### `host_object_require`

**c function** · `static` · [lines 26–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L26-L32)

```c
static HostObject *host_object_require(Value v)
```

Abort unless `v` is a host object; generated callers guarantee the type.

**Used by** (2): `cljn_host_object_slot` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L73)), `cljn_host_object_set` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L84))  
**Calls** (3): [`HostObject`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_host_object_new`

**c function** · `extern` · [lines 42–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L42-L62)

```c
Value cljn_host_object_new(Value cls, Value fields)
```

Allocate an instance of class `cls` (a symbol) whose slots are the items of
vector `fields`, in order; missing slots are nil. At most HOST_SLOTS fields.

GC: roots `cls` and `fields` across the allocation; every slot is initialized
before any later allocation. Fatal for a non-symbol class or a field vector
that is not a vector of at most HOST_SLOTS items. O(HOST_SLOTS).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L447](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L447))  
**Calls** (8): [`HostObject`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_count`](clojure-codegen-runtime-80_core_operations_c), [`cljn_truthy`](clojure-codegen-runtime-80_core_operations_c), [`cljn_vectorp`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `host_object_from` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1163))  

### `cljn_host_object_class`

**c function** · `extern` · [lines 66–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L66-L68)

```c
Value cljn_host_object_class(Value v)
```

The class name symbol of host object `v`, or nil for any other value. Does not
allocate.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L448))  
**Calls** (2): [`HostObject`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (2): `test_host_objects_keep_slots_and_print` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1199)), `test_persistent_queue_conj_and_seq` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1388))  

### `cljn_host_object_slot`

**c function** · `extern` · [lines 72–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L72-L78)

```c
Value cljn_host_object_slot(Value v, Value index)
```

Slot `index` (a fixnum in [0, HOST_SLOTS)) of host object `v`. Fatal for any
other receiver or index. Does not allocate.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L449))  
**Calls** (4): [`HostObject`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`host_object_require`](clojure-codegen-runtime-98_host_objects_c)  
**Exercised by tests** (3): `test_host_objects_keep_slots_and_print` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1195)), `test_embedded_resource_slurps_its_content` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1304)), `test_atomic_long_slot_writes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1318))  

### `cljn_host_object_set`

**c function** · `extern` · [lines 83–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L83-L90)

```c
Value cljn_host_object_set(Value v, Value index, Value value)
```

Store `value` in slot `index` (a fixnum in [0, HOST_SLOTS)) of host object `v`
and return `value`; backs mutable classes such as AtomicLong. Fatal for any
other receiver or index. Does not allocate.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L450))  
**Calls** (4): [`HostObject`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`host_object_require`](clojure-codegen-runtime-98_host_objects_c)  
**Exercised by tests** (1): `test_atomic_long_slot_writes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1319))  

### `host_class_p`

**c function** · `static` · [lines 100–108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L100-L108)

```c
static int host_class_p(Value v, const char *name)
```

Whether `v` is a host object of class `name` (a NUL-terminated qualified class
name). Does not allocate.

**Used by** (3): `host_queue_p` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L112)), `host_repeat_p` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L122)), `host_url_p` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L142))  
**Calls** (3): [`HostObject`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (1): `test_embedded_resource_slurps_its_content` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1305))  

### `host_queue_p`

**c function** · `static` · [lines 111–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L111-L113)

```c
static int host_queue_p(Value v)
```

Whether `v` is a PersistentQueue host object. Does not allocate.

**Used by** (6): `(top level)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L145)), `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L186)), `cljn_emptyp` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L340)), `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L392)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L432)), `cljn_count` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L480))  
**Calls** (1): [`host_class_p`](clojure-codegen-runtime-98_host_objects_c)  

### `host_repeat_p`

**c function** · `static` · [lines 121–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L121-L123)

```c
static int host_repeat_p(Value v)
```

Whether `v` is an infinite `(repeat x)` sequence (#415): a clojure.lang.Repeat
host object whose slot 0 is `x`; its first item is `x` and its rest is
itself. Does not allocate.

**Used by** (5): `(top level)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L151)), `cljn_seqp` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L297)), `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L389)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L429)), `cljn_count` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L477))  
**Calls** (1): [`host_class_p`](clojure-codegen-runtime-98_host_objects_c)  
**Exercised by tests** (1): `test_infinite_repeat_is_its_own_rest` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1243))  

### `host_repeat_infinite`

**c function** · `static` · [lines 128–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L128-L136)

```c
static void host_repeat_infinite(const char *operation)
```

Throw `{:kind :infinite-sequence :operation <operation>}` for an operation
that would never end on an infinite repeat (#415), where the JVM does not
terminate. GC: allocates the map with collection disabled. Does not return.

**Used by** (3): `(top level)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L152)), `cljn_count` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L478](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L478)), `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L289))  
**Calls** (5): [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c)  

### `host_url_p`

**c function** · `static` · [lines 141–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L141-L143)

```c
static int host_url_p(Value v)
```

Whether `v` is an embedded resource: a java.net.URL host object whose slot 0
is its resource name and slot 1 its UTF-8 content string (#409), built by the
compiled core's `__cljn-resource`. Does not allocate.

**Used by** (1): `cljn_slurp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L54))  
**Calls** (1): [`host_class_p`](clojure-codegen-runtime-98_host_objects_c)  
**Exercised by tests** (1): `test_embedded_resource_slurps_its_content` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1303))  

### `host_queue_items`

**c function** · `static` · [lines 146–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L146-L148)

```c
static Value host_queue_items(Value q)
```

The item vector of PersistentQueue `q`. Does not allocate.

**Used by** (6): `(top level)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L146)), `cljn_emptyp` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L341)), `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L393)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L433)), `cljn_count` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L481)), `host_queue_conj` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L158))  
**Calls** (1): [`HostObject`](clojure-codegen-runtime-00_types_c)  

### `host_queue_conj`

**c function** · `static` · [lines 155–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L155-L168)

```c
static Value host_queue_conj(Value q, Value x)
```

A new PersistentQueue holding the items of `q` followed by `x`; `q` is
unchanged. GC: roots `q` and `x` across the vector append and the allocation.
O(log32 n) for the append.

**Used by** (2): `(top level)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L147)), `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L187))  
**Calls** (4): [`HostObject`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`cljn_vec_conj`](clojure-codegen-runtime-30_vector_c), [`host_queue_items`](clojure-codegen-runtime-98_host_objects_c)  

### `JVM_OP_HANDLE_P…`

**enum** · [lines 174–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L174)

```c
enum { … }
```

Opcodes of `__cljn-jvm` that the analyzer emits (clojure-analyzer
jvm_interop.rs). ABI: keep in sync with JvmOp.

### `cljn_jvm`

**c function** · `extern` · [lines 187–203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L187-L203)

```c
Value cljn_jvm(Value opcode, Value subject, Value payload)
```

`(__cljn-jvm opcode subject payload)`: one generic JVM-bridge operation.

Opcode 5 (is `subject` a Java handle?) and opcode 6 on a non-handle answer
natively, so `catch` and guarded member calls never start the JVM for
native values. Every other operation goes to the bridge fragment; without it
the call throws `{:kind :jvm-interop-disabled}`.

GC: `subject` and `payload` are rooted by the generated caller. Allocation and
rooting of results belong to the bridge. ABI: runtime_abi.rs `jvm` (ternary).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L451))  
**Calls** (7): [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L46)), `test_jvm_handle_tests_without_bridge` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L639](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L639))
