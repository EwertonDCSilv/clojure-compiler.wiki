# `src/compiler/clojure-codegen/runtime/98_host_objects.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [98_host_objects.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c) · **Language:** C · **Lines:** 204 · **Functions:** 13 (13 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L26) | c function | `host_object_require` | Abort unless `v` is a host object; generated callers guarantee the type. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L42) | c function | `cljn_host_object_new` | Allocate an instance of class `cls` (a symbol) whose slots are the items of vector `fields`, in order; missing slots are nil. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L66) | c function | `cljn_host_object_class` | The class name symbol of host object `v`, or nil for any other value. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L72) | c function | `cljn_host_object_slot` | Slot `index` (a fixnum in [0, HOST_SLOTS)) of host object `v`. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L83) | c function | `cljn_host_object_set` | Store `value` in slot `index` (a fixnum in [0, HOST_SLOTS)) of host object `v` and return `value`; backs mutable classes such as AtomicLong. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L100) | c function | `host_class_p` | Whether `v` is a host object of class `name` (a NUL-terminated qualified class name). |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L111) | c function | `host_queue_p` | Whether `v` is a PersistentQueue host object. |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L121) | c function | `host_repeat_p` | Whether `v` is an infinite `(repeat x)` sequence (#415): a clojure.lang.Repeat host object whose slot 0 is `x`; its first item is `x` and its rest is itself. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L128) | c function | `host_repeat_infinite` | Throw `{:kind :infinite-sequence :operation <operation>}` for an operation that would never end on an infinite repeat (#415), where the JVM does not terminate. |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L141) | c function | `host_url_p` | Whether `v` is an embedded resource: a java.net.URL host object whose slot 0 is its resource name and slot 1 its UTF-8 content string (#409), built by the comp… |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L146) | c function | `host_queue_items` | The item vector of PersistentQueue `q`. |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L155) | c function | `host_queue_conj` | A new PersistentQueue holding the items of `q` followed by `x`; `q` is unchanged. |
| [174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L174) | enum | `(anonymous)` | Opcodes of `__cljn-jvm` that the analyzer emits (clojure-analyzer jvm_interop.rs). |
| [187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L187) | c function | `cljn_jvm` | `(__cljn-jvm opcode subject payload)`: one generic JVM-bridge operation. |

## Items

### `host_object_require`

**c function** · `static` · [lines 26–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L26-L32)

```c
static HostObject *host_object_require(Value v)
```

Abort unless `v` is a host object; generated callers guarantee the type.

### `cljn_host_object_new`

**c function** · `extern` · [lines 42–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L42-L62)

```c
Value cljn_host_object_new(Value cls, Value fields)
```

Allocate an instance of class `cls` (a symbol) whose slots are the items of
vector `fields`, in order; missing slots are nil. At most HOST_SLOTS fields.

GC: roots `cls` and `fields` across the allocation; every slot is initialized
before any later allocation. Fatal for a non-symbol class or a field vector
that is not a vector of at most HOST_SLOTS items. O(HOST_SLOTS).

### `cljn_host_object_class`

**c function** · `extern` · [lines 66–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L66-L68)

```c
Value cljn_host_object_class(Value v)
```

The class name symbol of host object `v`, or nil for any other value. Does not
allocate.

### `cljn_host_object_slot`

**c function** · `extern` · [lines 72–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L72-L78)

```c
Value cljn_host_object_slot(Value v, Value index)
```

Slot `index` (a fixnum in [0, HOST_SLOTS)) of host object `v`. Fatal for any
other receiver or index. Does not allocate.

### `cljn_host_object_set`

**c function** · `extern` · [lines 83–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L83-L90)

```c
Value cljn_host_object_set(Value v, Value index, Value value)
```

Store `value` in slot `index` (a fixnum in [0, HOST_SLOTS)) of host object `v`
and return `value`; backs mutable classes such as AtomicLong. Fatal for any
other receiver or index. Does not allocate.

### `host_class_p`

**c function** · `static` · [lines 100–108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L100-L108)

```c
static int host_class_p(Value v, const char *name)
```

Whether `v` is a host object of class `name` (a NUL-terminated qualified class
name). Does not allocate.

### `host_queue_p`

**c function** · `static` · [lines 111–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L111-L113)

```c
static int host_queue_p(Value v)
```

Whether `v` is a PersistentQueue host object. Does not allocate.

### `host_repeat_p`

**c function** · `static` · [lines 121–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L121-L123)

```c
static int host_repeat_p(Value v)
```

Whether `v` is an infinite `(repeat x)` sequence (#415): a clojure.lang.Repeat
host object whose slot 0 is `x`; its first item is `x` and its rest is
itself. Does not allocate.

### `host_repeat_infinite`

**c function** · `static` · [lines 128–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L128-L136)

```c
static void host_repeat_infinite(const char *operation)
```

Throw `{:kind :infinite-sequence :operation <operation>}` for an operation
that would never end on an infinite repeat (#415), where the JVM does not
terminate. GC: allocates the map with collection disabled. Does not return.

### `host_url_p`

**c function** · `static` · [lines 141–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L141-L143)

```c
static int host_url_p(Value v)
```

Whether `v` is an embedded resource: a java.net.URL host object whose slot 0
is its resource name and slot 1 its UTF-8 content string (#409), built by the
compiled core's `__cljn-resource`. Does not allocate.

### `host_queue_items`

**c function** · `static` · [lines 146–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L146-L148)

```c
static Value host_queue_items(Value q)
```

The item vector of PersistentQueue `q`. Does not allocate.

### `host_queue_conj`

**c function** · `static` · [lines 155–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L155-L168)

```c
static Value host_queue_conj(Value q, Value x)
```

A new PersistentQueue holding the items of `q` followed by `x`; `q` is
unchanged. GC: roots `q` and `x` across the vector append and the allocation.
O(log32 n) for the append.

### `(anonymous)`

**enum** · [lines 174–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L174)

```c
enum { JVM_OP_HANDLE_P = 5, JVM_OP_HANDLE_INSTANCE_P = 6 };
```

Opcodes of `__cljn-jvm` that the analyzer emits (clojure-analyzer
jvm_interop.rs). ABI: keep in sync with JvmOp.

### `cljn_jvm`

**c function** · `extern` · [lines 187–203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/98_host_objects.c#L187-L203)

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
