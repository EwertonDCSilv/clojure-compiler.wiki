# `src/compiler/clojure-codegen/tests/c/runtime_errors.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/c](clojure-codegen-tests-c) · **Source:** [runtime_errors.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_errors.c) · **Language:** C · **Lines:** 44 · **Functions:** 2 (0 documented)

## Overview

*This file has no file-level documentation comment.*

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L8) | macro | `MK_FIX` | *undocumented* |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L18) | c function | `main` | *undocumented* |

## Items

### `MK_FIX`

**macro** · [lines 8–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L8)

```c
#define MK_FIX(n) ((Value)(((uintptr_t)(intptr_t)(n) << 1) | 1u))
```

*undocumented.*

### `main`

**c function** · `extern` · [lines 18–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L18-L43)

```c
int main(int argc, char **argv)
```

*undocumented.*
