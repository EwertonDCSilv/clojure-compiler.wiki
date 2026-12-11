# `src/compiler/clojure-codegen/runtime/105_class_hierarchy.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [105_class_hierarchy.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c) · **Language:** C · **Lines:** 245 · **Functions:** 6 (6 documented)

## Overview

JVM class hierarchy of native values (#417).

Native values are not JVM objects, but `type` and `class` name them by the
JVM class of the corresponding Clojure value, and multimethod dispatch and a
run-time `instance?` compare those class name symbols as `isa?` compares
classes. This fragment owns the read-only parent table of those classes and
the class code that distinguishes the concrete map and set classes.

The table lists the superclass and the directly implemented interfaces of each
class reachable from the classes `type` reports, including the java.io stream
views (#413), generated from Clojure 1.12.5 on JDK 21 with
`Class.getSuperclass`/`getInterfaces`. Classes without
parents are omitted, and so is java.lang.Object: every class name descends from
it, as every JVM class and the native seq and function names do.

Ownership: static constant data; nothing here allocates.
ABI: cljn_class_code and cljn_class_isa back the compiled-core primitives
`__cljn-class-code` and `__cljn-class-isa?`; counterparts `class_code` and
`class_isa` in clojure-codegen/src/runtime_abi.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L28) | enum | `(anonymous)` | Class codes beyond cljn_type_key's, for the concrete classes of maps and sets and for the byte streams. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L39) | c function | `class_code_of_stream` | The class code of byte stream `v` (#413), or 0 for any other Value. |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L50) | struct | `ClassParents` | One class and its space-separated parent class names. |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L165) | c function | `class_parents_of` | The parent list of the class named by the `len` bytes at `name`, or NULL for a class without listed parents. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L179) | c function | `class_isa_text` | Whether the class named `child` is the class named `ancestor` or descends from it through the parent table; every class descends from java.lang.Object. |
| [201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L201) | c function | `class_symbol_isa` | Whether class name symbol `child` isa class name symbol `ancestor`; false when either is not a symbol. |
| [217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L217) | c function | `cljn_class_isa` | `(__cljn-class-isa? |
| [229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L229) | c function | `cljn_class_code` | `(__cljn-class-code x)`: cljn_type_key of `x`, except for the concrete map and set classes the JVM distinguishes and the byte streams (#413): a hash or sorted… |

## Items

### `(anonymous)`

**enum** · [lines 28–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L28-L34)

```c
enum
```

Class codes beyond cljn_type_key's, for the concrete classes of maps and
sets and for the byte streams. ABI: must match `builtin-type` in the
compiled core.

### `class_code_of_stream`

**c function** · `static` · [lines 39–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L39-L47)

```c
static int64_t class_code_of_stream(Value v)
```

The class code of byte stream `v` (#413), or 0 for any other Value. Byte
input streams are RD_BYTES readers and byte output streams WR_BYTES writers.
Does not allocate.

### `ClassParents`

**struct** · [lines 50–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L50-L53)

```c
typedef struct
```

One class and its space-separated parent class names.

### `class_parents_of`

**c function** · `static` · [lines 165–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L165-L174)

```c
static const char *class_parents_of(const char *name, size_t len)
```

The parent list of the class named by the `len` bytes at `name`, or NULL for
a class without listed parents. O(table size); does not allocate.

### `class_isa_text`

**c function** · `static` · [lines 179–197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L179-L197)

```c
static int class_isa_text(const char *child, size_t child_len, const char *ancestor,
                          size_t ancestor_len)
```

Whether the class named `child` is the class named `ancestor` or descends from
it through the parent table; every class descends from java.lang.Object.
Recursion is bounded by the depth of the acyclic table. Does not allocate.

### `class_symbol_isa`

**c function** · `static` · [lines 201–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L201-L208)

```c
static int class_symbol_isa(Value child, Value ancestor)
```

Whether class name symbol `child` isa class name symbol `ancestor`; false when
either is not a symbol. Does not allocate.

### `cljn_class_isa`

**c function** · `extern` · [lines 217–219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L217-L219)

```c
Value cljn_class_isa(Value child, Value ancestor)
```

`(__cljn-class-isa? child ancestor)`: tagged true when class name symbol
`child` is `ancestor` or one of its JVM superclasses or interfaces, as
`(isa? child ancestor)` on classes. Any Value is accepted; non-symbols are
false. Does not allocate or throw. O(table size * depth).
ABI: counterpart `class_isa` in clojure-codegen/src/runtime_abi.rs.

### `cljn_class_code`

**c function** · `extern` · [lines 229–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L229-L244)

```c
Value cljn_class_code(Value v)
```

`(__cljn-class-code x)`: cljn_type_key of `x`, except for the concrete map and
set classes the JVM distinguishes and the byte streams (#413): a hash or
sorted map, a sorted set and a byte input or output stream get their
CLASS_CODE_* code, while array maps and hash sets keep the 1006/1007 keys.
Any Value is accepted; does not allocate or throw.
ABI: counterpart `class_code` in clojure-codegen/src/runtime_abi.rs.
