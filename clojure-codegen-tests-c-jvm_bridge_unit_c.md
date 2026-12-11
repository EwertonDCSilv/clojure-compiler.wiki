# `src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/c](clojure-codegen-tests-c) · **Source:** [jvm_bridge_unit.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c) · **Language:** C · **Lines:** 68 · **Functions:** 3 (1 documented)

## Overview

Unit tests of the JVM bridge fragment (ADR-0024, #459).

One translation unit: the runtime, the prelude the CLI generates, and
jvm_bridge.c, so the static helpers are testable without widening the ABI.
Built only by scripts/test-jvm-bridge.sh, which needs the JDK's JNI headers;
these tests never start a JVM.

## At a glance

- **Defines:** 2 c function, 1 macro, 2 test
- **Entry points** (public or exported): `main`
- **Depends on:** [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L20) | macro | `CHECK` | *undocumented* |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L30) | c function | `round_trip` | Round-trips `text` through UTF-16 and back; returns its unit count. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L37) | test | `test_utf16_conversions` | *test; its name states the checked behavior* |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L55) | test | `test_hooks_installed_before_main` | *test; its name states the checked behavior* |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L62) | c function | `main` | *undocumented* |

## Items

### `CHECK`

**macro** · [lines 20–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L20-L27)

```c
#define CHECK(condition)                                                        \
    do {                                                                        \
        if (!(condition)) {                                                     \
            fprintf(stderr, "CHECK falhou em %s:%d: %s\n", __FILE__, __LINE__, \
                    #condition);                                                \
            return 1;                                                           \
        }                                                                       \
    } while (0)
```

*undocumented.*

### `round_trip`

**c function** · `static` · [lines 30–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L30-L35)

```c
static size_t round_trip(const char *text, char *back, size_t *back_len)
```

Round-trips `text` through UTF-16 and back; returns its unit count.

**Calls** (2): [`jb_utf16_from_wtf8`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`jb_wtf8_from_utf16`](clojure-codegen-jvm_bridge-jvm_bridge_c)  
**Exercised by tests** (1): `test_utf16_conversions` in [jvm_bridge_unit.c](clojure-codegen-tests-c-jvm_bridge_unit_c) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L40))  

### `test_utf16_conversions`

**test** · `static` · [lines 37–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L37-L53)

```c
static int test_utf16_conversions(void)
```

*test; its name states the checked behavior.*

**Calls** (2): [`jb_utf16_from_wtf8`](clojure-codegen-jvm_bridge-jvm_bridge_c), [`round_trip`](clojure-codegen-tests-c-jvm_bridge_unit_c)  

### `test_hooks_installed_before_main`

**test** · `static` · [lines 55–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L55-L60)

```c
static int test_hooks_installed_before_main(void)
```

*test; its name states the checked behavior.*

### `main`

**c function** · `extern` · [lines 62–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/jvm_bridge_unit.c#L62-L67)

```c
int main(void)
```

*undocumented.*
