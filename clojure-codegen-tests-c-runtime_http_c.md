# `src/compiler/clojure-codegen/tests/c/runtime_http.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/c](clojure-codegen-tests-c) · **Source:** [runtime_http.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c) · **Language:** C · **Lines:** 108 · **Functions:** 2 (1 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 2 c function
- **Entry points** (public or exported): `main`
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (3), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (3), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (2), [150_http.c](clojure-codegen-runtime-150_http_c) (2), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L13) | c function | `parse_one` | Parse one buffer inside an exception handler so a categorized throw unwinds. |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L31) | c function | `main` | *undocumented* |

## Items

### `parse_one`

**c function** · `static` · [lines 13–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L13-L29)

```c
static void parse_one(const char *buf, long len)
```

Parse one buffer inside an exception handler so a categorized throw unwinds.

**Calls** (3): [`Handler`](clojure-codegen-runtime-100_exceptions_c), [`cljn_parse_http_request`](clojure-codegen-runtime-150_http_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  
**Exercised by tests** (1): `main` in [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L57))  

### `main`

**c function** · `extern` · [lines 31–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L31-L107)

```c
int main(void)
```

*undocumented.*

**Calls** (10): [`Handler`](clojure-codegen-runtime-100_exceptions_c), [`cljn_gc_enter`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_leave`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_set`](clojure-codegen-runtime-10_gc_c), [`cljn_serialize_http_response`](clojure-codegen-runtime-150_http_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c), [`parse_one`](clojure-codegen-tests-c-runtime_http_c)
