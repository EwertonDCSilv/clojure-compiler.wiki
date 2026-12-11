# `src/compiler/clojure-codegen/runtime/110_multimethods.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [110_multimethods.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c) · **Language:** C · **Lines:** 129 · **Functions:** 8 (6 documented)

## Overview

Multimethod registration and invocation.

Dispatch functions are process-lifetime entries keyed by raw method ID.
Implementations reuse the protocol method table with structural dispatch
values, falling back to the cached :default keyword.
GC: dispatch functions and :default are permanent roots.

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

### `multi_dispatch_fn`

**c function** · `static` · [lines 29–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L29-L32)

```c
static Value multi_dispatch_fn(int64_t mid)
```

*undocumented.*

### `multi_class_entry_p`

**c function** · `static` · [lines 35–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L35-L37)

```c
static int multi_class_entry_p(const MethodEntry *e, int64_t mid, Value dv)
```

Whether method-table entry `e` is a class method of multimethod `mid` that
class name symbol `dv` reaches through the class hierarchy. Does not allocate.

### `multi_ambiguous`

**c function** · `static` · [lines 43–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L43-L51)

```c
static void multi_ambiguous(Value dv)
```

Throw `{:kind :ambiguous-dispatch :dispatch-value dv}` when several class
methods match `dv` and none is more specific (#417), where the JVM throws
IllegalArgumentException. GC: `dv` must be rooted by the caller; the map is
allocated with collection disabled. Does not return.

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

### `cljn_multi_call`

**c function** · `extern` · [lines 105–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L105-L124)

```c
Value cljn_multi_call(Value mid, Value argc, Value argv_)
```

Dispatch and invoke a multimethod with raw argc and rooted argv pointer.

Missing dispatch functions or implementations terminate with Portuguese
diagnostics. The dispatch value is rooted across lookup/default allocation.

### `gc_mark_multi`

**c function** · `static` · [lines 125–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L125-L128)

```c
static void gc_mark_multi(void)
```

*undocumented.*
