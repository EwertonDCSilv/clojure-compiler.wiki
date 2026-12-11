# `src/compiler/clojure-codegen/tests/c/runtime_errors.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/c](clojure-codegen-tests-c) · **Source:** [runtime_errors.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c) · **Language:** C · **Lines:** 44 · **Functions:** 2 (0 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 1 c function, 1 macro
- **Entry points** (public or exported): `main`
- **Depends on:** [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (2), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (1), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (1), [30_vector.c](clojure-codegen-runtime-30_vector_c) (1), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L8) | macro | `MK_FIX` | *undocumented* |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L18) | c function | `main` | *undocumented* |

## Items

### `MK_FIX`

**macro** · [lines 8–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L8)

```c
#define MK_FIX(n) ((Value)(((uintptr_t)(intptr_t)(n) << 1) | 1u))
```

*undocumented.*

### `main`

**c function** · `extern` · [lines 18–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L18-L43)

```c
int main(int argc, char **argv)
```

*undocumented.*

**Calls** (6): [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`cljn_check_arity`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_add`](clojure-codegen-runtime-80_core_operations_c), [`cljn_quot`](clojure-codegen-runtime-80_core_operations_c)
