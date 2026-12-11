# `src/compiler/clojure-codegen/runtime/120_test_introspection.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [120_test_introspection.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/120_test_introspection.c) · **Language:** C · **Lines:** 12 · **Functions:** 2 (2 documented)

## Overview

Test-only GC introspection ABI.

These functions expose collector state to the C harness and are not emitted
as language primitives.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/120_test_introspection.c#L9) | c function | `cljn_gc_live_objects` | Return the raw number of objects currently linked in the heap. |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/120_test_introspection.c#L11) | c function | `cljn_gc_force` | Force a complete collection immediately. |

## Items

### `cljn_gc_live_objects`

**c function** · `extern` · [lines 9–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/120_test_introspection.c#L9)

```c
long cljn_gc_live_objects(void)
```

Return the raw number of objects currently linked in the heap. O(live).

### `cljn_gc_force`

**c function** · `extern` · [lines 11–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/120_test_introspection.c#L11)

```c
void cljn_gc_force(void)
```

Force a complete collection immediately.
