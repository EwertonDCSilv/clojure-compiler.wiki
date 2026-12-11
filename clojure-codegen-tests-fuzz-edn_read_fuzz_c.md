# `src/compiler/clojure-codegen/tests/fuzz/edn_read_fuzz.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/fuzz](clojure-codegen-tests-fuzz) · **Source:** [edn_read_fuzz.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/fuzz/edn_read_fuzz.c) · **Language:** C · **Lines:** 31 · **Functions:** 1 (0 documented)

## Overview

libFuzzer entry point for the runtime EDN reader behind read-string (#89).

Feeds arbitrary bytes, including invalid UTF-8, to cljn_read_string inside an
exception handler, so a {:kind :invalid-input} throw unwinds normally and the
handler restores the shadow stack and the no-GC depth. The runtime is included
as one translation unit for access to the internal handler stack. Build and run
with `scripts/fuzz-runtime-reader.sh` under ASan and UBSan; the deterministic
cases live in `tests/c/runtime_unit.c`.

## At a glance

- **Defines:** 1 c function
- **Entry points** (public or exported): `LLVMFuzzerTestOneInput`
- **Depends on:** [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (1), [140_reader.c](clojure-codegen-runtime-140_reader_c) (1), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/fuzz/edn_read_fuzz.c#L13) | c function | `LLVMFuzzerTestOneInput` | *undocumented* |

## Items

### `LLVMFuzzerTestOneInput`

**c function** · `extern` · [lines 13–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/fuzz/edn_read_fuzz.c#L13-L30)

```c
int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)
```

*undocumented.*

**Calls** (3): [`Handler`](clojure-codegen-runtime-100_exceptions_c), [`cljn_read_string`](clojure-codegen-runtime-140_reader_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)
