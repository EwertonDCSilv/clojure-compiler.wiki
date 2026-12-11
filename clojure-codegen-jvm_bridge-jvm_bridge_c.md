# `src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/jvm_bridge](clojure-codegen-jvm_bridge) · **Source:** [jvm_bridge.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c) · **Language:** C · **Lines:** 480 · **Functions:** 26 (26 documented)

## Overview

Generic JVM bridge (ADR-0024 amendment, #459).

`build --jvm-interop` appends this fragment to the runtime translation unit
(it is not part of RUNTIME_C), after a prelude that defines:
- `cljn_bridge_class` and `cljn_bridge_class_len`: the bytes of
  cljn/bridge/Invoke.class;
- `cljn_jvm_classpath`: the classpath recorded by --jvm-classpath.

Before main, the fragment installs `jvm_hooks` (00_types.c). The JVM is
loaded with dlopen and created only by the first bridge operation:
- libjvm: $CLJN_JVM_LIB, else $JAVA_HOME/lib/server/libjvm.so;
- classpath: $CLJN_JVM_CLASSPATH, else the recorded one.

Values: nil, booleans, fixnums, doubles, characters and strings are copied; a
T_JAVA handle passes its reference; any other native value is the catchable
error :jvm-unsupported-value. A Java result other than those scalars becomes a
new handle. A Java throwable is rethrown natively as a handle of itself.
Failures to find or start the JVM throw :jvm-unavailable.

GC: a handle owns one JNI global reference, released by the sweep
(jb_release). Arguments are rooted by the generated caller; each operation
allocates at most one native value after its Java work is done. Local
references live in one JNI local frame per operation, popped before any
native throw (longjmp) leaves it. ABI: single-threaded (ADR-0023); only the
thread that created the JVM uses `jb.env`.

## At a glance

- **Defines:** 26 c function, 2 enum
- **Depends on:** [00_types.c](clojure-codegen-runtime-00_types_c) (8), [10_gc.c](clojure-codegen-runtime-10_gc_c) (6), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (3), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (3), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (2), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (2), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (2), [90_print.c](clojure-codegen-runtime-90_print_c) (2)
- **Exercised by tests in:** [jvm_bridge_unit.c](clojure-codegen-tests-c-jvm_bridge_unit_c) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L32) | enum | `JB_LOCAL_FRAME…` | JNI local references one operation may hold at once. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L54) | c function | `jb_utf16_from_wtf8` | Decode WTF-8 `p[0..len)` into UTF-16 units at `out` and return the unit count. |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L81) | c function | `jb_code_point` | The code point at units[*i], joining a surrogate pair; advances *i past it. |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L97) | c function | `jb_wtf8_from_utf16` | Encode UTF-16 `units[0..n)` as WTF-8 at `out` and return the byte count. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L122) | c function | `jb_throw` | Throw {:kind kind :message message}. |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L133) | c function | `jb_class` | A global reference to class `name`, or NULL with a pending exception. |
| [139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L139) | c function | `jb_cache_classes` | Cache the classes the conversions test; false when one is missing. |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L155) | c function | `jb_cache_boxing` | Cache the boxing and unboxing methods; false on a pending exception. |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L169) | c function | `jb_invoke_method` | The static method `name` of cljn.bridge.Invoke with JNI signature `sig`. |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L175) | c function | `jb_define_invoke` | Define cljn.bridge.Invoke in the system class loader and cache its methods; false on a pending exception. |
| [200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L200) | c function | `jb_load_libjvm` | JNI_CreateJavaVM from libjvm; throws :jvm-unavailable. |
| [226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L226) | c function | `jb_create_vm` | Create the JVM with the classpath option `classpath_option` ("" for none); throws :jvm-unavailable. |
| [243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L243) | c function | `jb_start` | Load and create the JVM on first use, then define the bridge class. |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L267) | c function | `jb_string` | A local Java String with the text of native string `s`. |
| [278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L278) | c function | `jb_text` | A malloc'ed WTF-8 copy of Java string `s`; its length goes to `*len`. |
| [289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L289) | c function | `jb_to_java` | A local Java reference for native `v`; sets `*bad` for a value without a Java counterpart. |
| [318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L318) | c function | `jb_args` | Object[] of payload items from index `from`; sets `*bad` on an item without a Java counterpart. |
| [329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L329) | c function | `jb_handle` | A new handle owning a global reference to `o`. |
| [336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L336) | c function | `jb_integral` | Whether `o` is a boxed integral number (Long, Integer, Short, Byte). |
| [344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L344) | c function | `jb_to_native` | The native value of Java result `o`: nil, a copied scalar or string, or a new handle (also for longs outside the fixnum range). |
| [375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L375) | c function | `jb_name` | A local Java String for native string `v`, or NULL when `v` is not one. |
| [381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L381) | enum | `JB_NEW…` | Opcodes of `__cljn-jvm` served here. |
| [385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L385) | c function | `jb_member` | Run member operation `opcode` (0–3) in the current local frame and return its Java result. |
| [406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L406) | c function | `jb_instance` | `(instance? |
| [413](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L413) | c function | `jb_rethrow_pending` | Rethrow the pending Java throwable as its handle, after popping the frame. |
| [428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L428) | c function | `jb_op` | jvm_hooks.op: bridge operation `opcode` (0–4, or 6 on a handle) for cljn_jvm. |
| [449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L449) | c function | `jb_release` | jvm_hooks.release: drop the global reference of a swept handle. |
| [457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L457) | c function | `jb_write` | jvm_hooks.write: the `str` (toString) or `#object[...]` text of a handle into print buffer `sb`. |

## Items

### `JB_LOCAL_FRAME…`

**enum** · [lines 32–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L32)

```c
enum { … }
```

JNI local references one operation may hold at once.

### `jb_utf16_from_wtf8`

**c function** · `static` · [lines 54–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L54-L78)

```c
static size_t jb_utf16_from_wtf8(const unsigned char *p, size_t len, uint16_t *out)
```

Decode WTF-8 `p[0..len)` into UTF-16 units at `out` and return the unit count.
Code points above U+FFFF become surrogate pairs; lone surrogates (WTF-8)
pass through; a truncated final sequence becomes U+FFFD. `out` must hold
`len` units: no sequence yields more units than bytes. Pure; O(len).

**Used by** (1): `jb_string` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L270))  
**Exercised by tests** (2): `round_trip` in [jvm_bridge_unit.c](clojure-codegen-tests-c-jvm_bridge_unit_c) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L32)), `test_utf16_conversions` in [jvm_bridge_unit.c](clojure-codegen-tests-c-jvm_bridge_unit_c) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L50))  

### `jb_code_point`

**c function** · `static` · [lines 81–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L81-L90)

```c
static uint32_t jb_code_point(const uint16_t *units, size_t n, size_t *i)
```

The code point at units[*i], joining a surrogate pair; advances *i past it.

**Used by** (1): `jb_wtf8_from_utf16` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L101))  

### `jb_wtf8_from_utf16`

**c function** · `static` · [lines 97–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L97-L119)

```c
static size_t jb_wtf8_from_utf16(const uint16_t *units, size_t n, char *out)
```

Encode UTF-16 `units[0..n)` as WTF-8 at `out` and return the byte count. A
pair becomes one 4-byte sequence; a lone surrogate stays a 3-byte sequence,
as the runtime's strings allow (#322). `out` must hold 3 * n bytes. Pure; O(n).

**Used by** (1): `jb_text` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L282))  
**Calls** (1): [`jb_code_point`](clojure-codegen-jvm_bridge-jvm_bridge_c)  
**Exercised by tests** (1): `round_trip` in [jvm_bridge_unit.c](clojure-codegen-tests-c-jvm_bridge_unit_c) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L33))  

### `jb_throw`

**c function** · `static` · [lines 122–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L122-L130)

```c
static void jb_throw(const char *kind, const char *message)
```

Throw {:kind kind :message message}. Allocates; never returns.

**Used by** (4): `jb_load_libjvm` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L206)), `jb_create_vm` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L236)), `jb_start` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L261)), `jb_op` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L441](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L441))  
**Calls** (6): [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c)  

### `jb_class`

**c function** · `static` · [lines 133–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L133-L136)

```c
static jclass jb_class(const char *name)
```

A global reference to class `name`, or NULL with a pending exception.

**Used by** (1): `jb_cache_classes` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L140))  

### `jb_cache_classes`

**c function** · `static` · [lines 139–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L139-L152)

```c
static int jb_cache_classes(void)
```

Cache the classes the conversions test; false when one is missing.

**Used by** (1): `jb_start` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L258))  
**Calls** (2): [`jb_class`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`Float`](clojure-codegen-runtime-00_types_c)  

### `jb_cache_boxing`

**c function** · `static` · [lines 155–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L155-L166)

```c
static int jb_cache_boxing(void)
```

Cache the boxing and unboxing methods; false on a pending exception.

**Used by** (1): `jb_start` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L258))  

### `jb_invoke_method`

**c function** · `static` · [lines 169–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L169-L171)

```c
static jmethodID jb_invoke_method(const char *name, const char *sig)
```

The static method `name` of cljn.bridge.Invoke with JNI signature `sig`.

**Used by** (1): `jb_define_invoke` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L187))  

### `jb_define_invoke`

**c function** · `static` · [lines 175–197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L175-L197)

```c
static int jb_define_invoke(void)
```

Define cljn.bridge.Invoke in the system class loader and cache its methods;
false on a pending exception.

**Used by** (1): `jb_start` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L258))  
**Calls** (1): [`jb_invoke_method`](clojure-codegen-jvm_bridge-jvm_bridge_c)  

### `jb_load_libjvm`

**c function** · `static` · [lines 200–222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L200-L222)

```c
static JbCreateVm jb_load_libjvm(void)
```

JNI_CreateJavaVM from libjvm; throws :jvm-unavailable.

**Used by** (1): `jb_start` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L247))  
**Calls** (1): [`jb_throw`](clojure-codegen-jvm_bridge-jvm_bridge_c)  

### `jb_create_vm`

**c function** · `static` · [lines 226–239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L226-L239)

```c
static JNIEnv *jb_create_vm(JbCreateVm create, char *classpath_option)
```

Create the JVM with the classpath option `classpath_option` ("" for none);
throws :jvm-unavailable.

**Used by** (1): `jb_start` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L256))  
**Calls** (1): [`jb_throw`](clojure-codegen-jvm_bridge-jvm_bridge_c)  

### `jb_start`

**c function** · `static` · [lines 243–263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L243-L263)

```c
static void jb_start(void)
```

Load and create the JVM on first use, then define the bridge class.
Idempotent; throws :jvm-unavailable.

**Used by** (1): `jb_op` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L429))  
**Calls** (6): [`jb_cache_boxing`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_cache_classes`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_create_vm`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_define_invoke`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_load_libjvm`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_throw`](clojure-codegen-jvm_bridge-jvm_bridge_c)  

### `jb_string`

**c function** · `static` · [lines 267–274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L267-L274)

```c
static jstring jb_string(Value s)
```

A local Java String with the text of native string `s`. Allocates a
temporary unit buffer, freed before return.

**Used by** (2): `jb_to_java` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L305)), `jb_name` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L376))  
**Calls** (3): [`jb_utf16_from_wtf8`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`Str`](clojure-codegen-runtime-00_types_c), [`xalloc`](clojure-codegen-runtime-10_gc_c)  

### `jb_text`

**c function** · `static` · [lines 278–285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L278-L285)

```c
static char *jb_text(jstring s, size_t *len)
```

A malloc'ed WTF-8 copy of Java string `s`; its length goes to `*len`.
The caller frees the result.

**Used by** (2): `jb_to_native` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L351)), `jb_write` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L467))  
**Calls** (2): [`jb_wtf8_from_utf16`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`xalloc`](clojure-codegen-runtime-10_gc_c)  

### `jb_to_java`

**c function** · `static` · [lines 289–314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L289-L314)

```c
static jobject jb_to_java(Value v, int *bad)
```

A local Java reference for native `v`; sets `*bad` for a value without a
Java counterpart.

**Used by** (3): `jb_args` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L322)), `jb_member` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L393)), `jb_instance` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L407))  
**Calls** (7): [`jb_string`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`CHAR_CP`](clojure-codegen-runtime-00_types_c), [`Float`](clojure-codegen-runtime-00_types_c), [`IS_CHAR`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`JavaHandle`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `jb_args`

**c function** · `static` · [lines 318–326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L318-L326)

```c
static jobjectArray jb_args(Value payload, long from, int *bad)
```

Object[] of payload items from index `from`; sets `*bad` on an item without a
Java counterpart. GC: reads `payload` without allocating native values.

**Used by** (1): `jb_member` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L391))  
**Calls** (3): [`jb_to_java`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_count`](clojure-codegen-runtime-80_core_operations_c)  

### `jb_handle`

**c function** · `static` · [lines 329–333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L329-L333)

```c
static Value jb_handle(jobject o)
```

A new handle owning a global reference to `o`. GC: allocates once.

**Used by** (2): `jb_to_native` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L371)), `jb_rethrow_pending` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L417))  
**Calls** (2): [`JavaHandle`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `jb_integral`

**c function** · `static` · [lines 336–340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L336-L340)

```c
static int jb_integral(jobject o)
```

Whether `o` is a boxed integral number (Long, Integer, Short, Byte).

**Used by** (1): `jb_to_native` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L365))  

### `jb_to_native`

**c function** · `static` · [lines 344–372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L344-L372)

```c
static Value jb_to_native(jobject o)
```

The native value of Java result `o`: nil, a copied scalar or string, or a new
handle (also for longs outside the fixnum range). GC: allocates at most once.

**Used by** (1): `jb_op` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L443))  
**Calls** (5): [`jb_handle`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_integral`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_text`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`mk_float`](clojure-codegen-runtime-80_core_operations_c)  

### `jb_name`

**c function** · `static` · [lines 375–377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L375-L377)

```c
static jstring jb_name(Value v)
```

A local Java String for native string `v`, or NULL when `v` is not one.

**Used by** (2): `jb_member` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L387)), `jb_instance` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L408))  
**Calls** (2): [`jb_string`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `JB_NEW…`

**enum** · [lines 381–381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L381)

```c
enum { … }
```

Opcodes of `__cljn-jvm` served here. ABI: clojure-analyzer jvm_interop.rs
JvmOp; 5 and the non-handle case of 6 are answered by cljn_jvm itself.

### `jb_member`

**c function** · `static` · [lines 385–403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L385-L403)

```c
static jobject jb_member(long opcode, Value subject, Value payload, int *bad)
```

Run member operation `opcode` (0–3) in the current local frame and return its
Java result.

**Used by** (1): `jb_op` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L435))  
**Calls** (4): [`jb_args`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_name`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_to_java`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `jb_instance`

**c function** · `static` · [lines 406–410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L406-L410)

```c
static int jb_instance(Value subject, Value payload, int *bad)
```

`(instance? class x)` through the bridge, for opcodes 4 and 6.

**Used by** (1): `jb_op` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L434))  
**Calls** (3): [`jb_name`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_to_java`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `jb_rethrow_pending`

**c function** · `static` · [lines 413–420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L413-L420)

```c
static void jb_rethrow_pending(void)
```

Rethrow the pending Java throwable as its handle, after popping the frame.

**Used by** (1): `jb_op` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L437](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L437))  
**Calls** (2): [`jb_handle`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c)  

### `jb_op`

**c function** · `static` · [lines 428–446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L428-L446)

```c
static Value jb_op(Value opcode, Value subject, Value payload)
```

jvm_hooks.op: bridge operation `opcode` (0–4, or 6 on a handle) for
cljn_jvm. Starts the JVM on first use. Throws a Java throwable as its handle,
:jvm-unsupported-value for an argument without a Java counterpart, and
:jvm-unavailable when the JVM cannot start. GC: see the fragment header.

**Calls** (6): [`jb_instance`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_member`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_rethrow_pending`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_start`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_throw`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_to_native`](clojure-codegen-jvm_bridge-jvm_bridge_c)  

### `jb_release`

**c function** · `static` · [lines 449–453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L449-L453)

```c
static void jb_release(void *ref)
```

jvm_hooks.release: drop the global reference of a swept handle.

### `jb_write`

**c function** · `static` · [lines 457–472](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L457-L472)

```c
static void jb_write(void *sb, void *ref, int mode)
```

jvm_hooks.write: the `str` (toString) or `#object[...]` text of a handle into
print buffer `sb`. A throwing toString prints #object[?].

**Calls** (3): [`jb_text`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`sb_write`](clojure-codegen-runtime-90_print_c)
