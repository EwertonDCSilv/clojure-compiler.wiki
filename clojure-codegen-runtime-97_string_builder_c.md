# `src/compiler/clojure-codegen/runtime/97_string_builder.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [97_string_builder.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c) · **Language:** C · **Lines:** 147 · **Functions:** 11 (11 documented)

## Overview

Mutable string builders backing `java.lang.StringBuilder` (ADR-0021, #324).

A T_SBUILDER object owns a malloc'd WTF-8 buffer that grows geometrically, so
`append` is amortized O(appended bytes). Lengths visible to Clojure count UTF-16
units, as for strings. The logical capacity follows the JVM rule (initial 16, n
or 16 + length; on overflow max(needed, 2 * old + 2)) and is reported by
`.capacity`; it is bookkeeping only and never sizes the byte buffer, so a large
requested capacity does not allocate.

INVARIANT: the buffer holds no adjacent high/low surrogate pair; a high half
ending the content joins a low half starting the appended text, as in
cljn_str_concat (#322).

Ownership: the builder owns `buf`; gc_sweep frees it. The GC treats the builder
as a leaf: it references no Value. GC: only the constructor and toString
allocate GC objects; append reallocates malloc memory and is not a safepoint.
ABI: counterparts in clojure-codegen/src/runtime_abi.rs (`sb_*` fields).

## At a glance

- **Defines:** 11 c function, 1 enum
- **Entry points** (public or exported): `cljn_sb_new`, `cljn_sb_append`, `cljn_sb_to_string`, `cljn_sb_length`, `cljn_sb_capacity`, `cljn_sbp`
- **Used by:** [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (6)
- **Depends on:** [00_types.c](clojure-codegen-runtime-00_types_c) (8), [10_gc.c](clojure-codegen-runtime-10_gc_c) (6), [95_strings.c](clojure-codegen-runtime-95_strings_c) (3), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (1), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (7)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L23) | enum | `SBUILDER_DEFAULT_CAPACITY…` | Initial capacity of `(StringBuilder.)` and the extra room of `(StringBuilder. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L26) | c function | `sbuilder_require` | Abort unless `v` is a string builder; generated callers guarantee the type. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L35) | c function | `sbuilder_units` | Number of UTF-16 units of WTF-8 bytes `data[0..len)`. |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L45) | c function | `sbuilder_next_capacity` | JVM logical capacity after content grows to `units` from capacity `old`: unchanged when it fits, else max(units, 2 * old + 2). |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L55) | c function | `sbuilder_reserve` | Ensure `b->buf` has room for `extra` more bytes, doubling its byte size. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L77) | c function | `sbuilder_append_bytes` | Append `n` WTF-8 bytes to `b`, joining a surrogate pair across the boundary. |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L95) | c function | `cljn_sb_new` | `(StringBuilder. |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L114) | c function | `cljn_sb_append` | `(.append sb s)` for string `s`: append its text to builder `sb` and return `sb`. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L126) | c function | `cljn_sb_to_string` | `(.toString sb)`: a fresh runtime string with the current content of builder `sb`. |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L133) | c function | `cljn_sb_length` | `(.length sb)`: the content length of builder `sb` in UTF-16 units, as a fixnum. |
| [139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L139) | c function | `cljn_sb_capacity` | `(.capacity sb)`: the JVM logical capacity of builder `sb`, as a fixnum. |
| [144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L144) | c function | `cljn_sbp` | Whether `x` is a string builder, as a boolean Value. |

## Items

### `SBUILDER_DEFAULT_CAPACITY…`

**enum** · [lines 23–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L23)

```c
enum { … }
```

Initial capacity of `(StringBuilder.)` and the extra room of
`(StringBuilder. s)` on the JVM.

### `sbuilder_require`

**c function** · `static` · [lines 26–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L26-L32)

```c
static StrBuilder *sbuilder_require(Value v)
```

Abort unless `v` is a string builder; generated callers guarantee the type.

**Used by** (4): `cljn_sb_append` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L115)), `cljn_sb_to_string` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L127)), `cljn_sb_length` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L134)), `cljn_sb_capacity` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L140))  
**Calls** (3): [`StrBuilder`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `sbuilder_units`

**c function** · `static` · [lines 35–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L35-L41)

```c
static int64_t sbuilder_units(const char *data, size_t len)
```

Number of UTF-16 units of WTF-8 bytes `data[0..len)`. Pure. O(len).

**Used by** (1): `sbuilder_append_bytes` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L83))  
**Calls** (1): [`str_lead_units`](clojure-codegen-runtime-95_strings_c)  

### `sbuilder_next_capacity`

**c function** · `static` · [lines 45–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L45-L51)

```c
static int64_t sbuilder_next_capacity(int64_t old, int64_t units)
```

JVM logical capacity after content grows to `units` from capacity `old`:
unchanged when it fits, else max(units, 2 * old + 2). Pure.

**Used by** (1): `sbuilder_append_bytes` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L87))  
**Exercised by tests** (1): `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1066](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1066))  

### `sbuilder_reserve`

**c function** · `static` · [lines 55–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L55-L73)

```c
static void sbuilder_reserve(StrBuilder *b, size_t extra)
```

Ensure `b->buf` has room for `extra` more bytes, doubling its byte size.
Ownership: `b` keeps the (re)allocated buffer. Fatal on overflow or OOM.

**Used by** (1): `sbuilder_append_bytes` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L81))  
**Calls** (2): [`StrBuilder`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c)  

### `sbuilder_append_bytes`

**c function** · `static` · [lines 77–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L77-L88)

```c
static void sbuilder_append_bytes(StrBuilder *b, const char *data, size_t n)
```

Append `n` WTF-8 bytes to `b`, joining a surrogate pair across the boundary.
Does not allocate GC objects. O(n) amortized.

**Used by** (1): `cljn_sb_append` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L117))  
**Calls** (5): [`StrBuilder`](clojure-codegen-runtime-00_types_c), [`str_join_surrogates`](clojure-codegen-runtime-95_strings_c), [`sbuilder_next_capacity`](clojure-codegen-runtime-97_string_builder_c), [`sbuilder_reserve`](clojure-codegen-runtime-97_string_builder_c), [`sbuilder_units`](clojure-codegen-runtime-97_string_builder_c)  

### `cljn_sb_new`

**c function** · `extern` · [lines 95–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L95-L106)

```c
Value cljn_sb_new(Value capacity)
```

`(StringBuilder. n)`: allocate an empty builder with logical capacity `capacity`
(a fixnum >= 0, checked by the compiled core). Allocates one GC object and no
byte buffer. Fatal on a non-fixnum or negative argument. O(1).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L441](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L441))  
**Calls** (4): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`StrBuilder`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (1): `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1071](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1071))  

### `cljn_sb_append`

**c function** · `extern` · [lines 114–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L114-L119)

```c
Value cljn_sb_append(Value sb, Value s)
```

`(.append sb s)` for string `s`: append its text to builder `sb` and return
`sb`. Converting other values with `str` is the compiled core's job. Does not
allocate GC objects, so neither argument needs rooting for this call. Fatal on
wrong types or OOM. O(len(s)) amortized.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L442](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L442))  
**Calls** (5): [`Str`](clojure-codegen-runtime-00_types_c), [`StrBuilder`](clojure-codegen-runtime-00_types_c), [`str_require`](clojure-codegen-runtime-95_strings_c), [`sbuilder_append_bytes`](clojure-codegen-runtime-97_string_builder_c), [`sbuilder_require`](clojure-codegen-runtime-97_string_builder_c)  
**Exercised by tests** (1): `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1075](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1075))  

### `cljn_sb_to_string`

**c function** · `extern` · [lines 126–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L126-L129)

```c
Value cljn_sb_to_string(Value sb)
```

`(.toString sb)`: a fresh runtime string with the current content of builder
`sb`. GC: `sb` must be rooted by the caller across the allocation. Fatal on a
non-builder. O(length).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L443))  
**Calls** (3): [`StrBuilder`](clojure-codegen-runtime-00_types_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`sbuilder_require`](clojure-codegen-runtime-97_string_builder_c)  
**Exercised by tests** (1): `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1084](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1084))  

### `cljn_sb_length`

**c function** · `extern` · [lines 133–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L133-L135)

```c
Value cljn_sb_length(Value sb)
```

`(.length sb)`: the content length of builder `sb` in UTF-16 units, as a
fixnum. Does not allocate; fatal on a non-builder. O(1).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L444))  
**Calls** (1): [`sbuilder_require`](clojure-codegen-runtime-97_string_builder_c)  
**Exercised by tests** (1): `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1076](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1076))  

### `cljn_sb_capacity`

**c function** · `extern` · [lines 139–141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L139-L141)

```c
Value cljn_sb_capacity(Value sb)
```

`(.capacity sb)`: the JVM logical capacity of builder `sb`, as a fixnum. Does
not allocate; fatal on a non-builder. O(1).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L445))  
**Calls** (1): [`sbuilder_require`](clojure-codegen-runtime-97_string_builder_c)  
**Exercised by tests** (1): `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1076](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1076))  

### `cljn_sbp`

**c function** · `extern` · [lines 144–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L144-L146)

```c
Value cljn_sbp(Value x)
```

Whether `x` is a string builder, as a boolean Value. Does not allocate. O(1).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L446))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1096](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1096))
