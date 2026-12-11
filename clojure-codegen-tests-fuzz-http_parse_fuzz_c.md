# `src/compiler/clojure-codegen/tests/fuzz/http_parse_fuzz.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/fuzz](clojure-codegen-tests-fuzz) · **Source:** [http_parse_fuzz.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/fuzz/http_parse_fuzz.c) · **Language:** C · **Lines:** 33 · **Functions:** 1 (0 documented)

## Overview

libFuzzer entry point for the strict HTTP request parser (ADR-0013 Gate 4).

Feeds arbitrary bytes to cljn_parse_http_request inside an exception handler so a
categorized throw unwinds normally. The runtime is included as one translation
unit for access to the internal handler stack. Build and run with
`scripts/fuzz-http.sh`. Between calls the shadow stack resets and the periodic
GC sweep reclaims dead request maps, so the working set stays bounded.

The deterministic seed corpus lives in `crates/clojure-codegen/tests/c/
runtime_http.c`, which also runs under the ASan/UBSan gate.

## At a glance

- **Defines:** 1 c function
- **Entry points** (public or exported): `LLVMFuzzerTestOneInput`
- **Depends on:** [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (1), [150_http.c](clojure-codegen-runtime-150_http_c) (1), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/fuzz/http_parse_fuzz.c#L15) | c function | `LLVMFuzzerTestOneInput` | *undocumented* |

## Items

### `LLVMFuzzerTestOneInput`

**c function** · `extern` · [lines 15–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/fuzz/http_parse_fuzz.c#L15-L32)

```c
int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)
```

*undocumented.*

**Calls** (3): [`Handler`](clojure-codegen-runtime-100_exceptions_c), [`cljn_parse_http_request`](clojure-codegen-runtime-150_http_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)
