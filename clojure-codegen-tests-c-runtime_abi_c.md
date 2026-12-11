# `src/compiler/clojure-codegen/tests/c/runtime_abi.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/c](clojure-codegen-tests-c) · **Source:** [runtime_abi.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c) · **Language:** C · **Lines:** 763 · **Functions:** 24 (12 documented)

## Overview

*This file has no file-level documentation comment.*

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L10) | macro | `MK_FIX` | *undocumented* |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L11) | macro | `FIX` | *undocumented* |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L13) | macro | `MK_CHAR` | ABI: immediate Char tag, as MK_CHAR in runtime/00_types.c. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L126) | macro | `CHECK` | *undocumented* |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L135) | c function | `test_arithmetic_and_predicates` | *undocumented* |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L155) | c function | `test_heap_values_and_collections` | *undocumented* |
| [330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L330) | c function | `test_transient_round_trip` | *undocumented* |
| [358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L358) | c function | `captured_adder` | *undocumented* |
| [363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L363) | c function | `identity_dispatch` | *undocumented* |
| [369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L369) | c function | `multimethod_implementation` | *undocumented* |
| [375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L375) | c function | `test_functions_protocols_and_multimethods` | *undocumented* |
| [426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L426) | c function | `test_mutable_references` | Mutable references keep their value reachable across collections (#280). |
| [449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L449) | c function | `test_cons_onto_collection_tail` | `cons` onto a vector turns the tail into its seq (issue #287). |
| [475](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L475) | c function | `test_keywords_and_substrings` | Keywords from text and the substring/capitalize string entries (issue #229). |
| [517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L517) | c function | `test_strings_as_character_seqs` | Strings are seqs of characters (#216); maps and records of [k v] entries (#316). |
| [550](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L550) | c function | `test_maps_and_records_as_entry_seqs` | *undocumented* |
| [585](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L585) | c function | `call_entry` | Calls the function object `callable` with `argc` arguments from `argv`. |
| [591](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L591) | c function | `test_callable_keys_and_collections` | Keywords, symbols, maps, sets and vectors are callable through cljn_as_fn (#317). |
| [637](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L637) | c function | `test_jvm_handle_tests_without_bridge` | Without the bridge fragment, the handle tests answer natively: no native value is a Java handle, so `catch` and guarded calls never need the JVM. |
| [648](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L648) | c function | `test_byte_values` | Bytes (#461) are immediates that widen to the Long of the same value in arithmetic, equality, hashing, ordering, map lookup and printing. |
| [674](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L674) | c function | `test_byte_arrays` | Byte arrays (#452) are mutable through cljn_bset and read as seqs of signed Byte immediates, while cljn_bget keeps returning octets 0..255. |
| [706](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L706) | c function | `test_protocol_fallbacks` | Protocol lookup (#462) falls back from a record to `java.util.Map` (1006) and from any non-nil key to `Object` (1020); the exact lookup has no fallback. |
| [725](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L725) | c function | `test_numeric_extremes` | max/min slow paths follow JVM Numbers.max/min(Object, Object) (#471). |
| [744](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L744) | c function | `main` | *undocumented* |

## Items

### `MK_FIX`

**macro** · [lines 10–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L10)

```c
#define MK_FIX(n) ((Value)(((uintptr_t)(intptr_t)(n) << 1) | 1u))
```

*undocumented.*

### `FIX`

**macro** · [lines 11–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L11)

```c
#define FIX(v) ((intptr_t)(v) >> 1)
```

*undocumented.*

### `MK_CHAR`

**macro** · [lines 13–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L13)

```c
#define MK_CHAR(cp) ((Value)(((uintptr_t)(uint32_t)(cp) << 3) | 4u))
```

ABI: immediate Char tag, as MK_CHAR in runtime/00_types.c.

### `CHECK`

**macro** · [lines 126–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L126-L133)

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

### `test_arithmetic_and_predicates`

**c function** · `static` · [lines 135–153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L135-L153)

```c
static int test_arithmetic_and_predicates(void)
```

*undocumented.*

### `test_heap_values_and_collections`

**c function** · `static` · [lines 155–328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L155-L328)

```c
static int test_heap_values_and_collections(void)
```

*undocumented.*

### `test_transient_round_trip`

**c function** · `static` · [lines 330–356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L330-L356)

```c
static int test_transient_round_trip(void)
```

*undocumented.*

### `captured_adder`

**c function** · `static` · [lines 358–361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L358-L361)

```c
static Value captured_adder(Value self, int64_t argc, Value *argv)
```

*undocumented.*

### `identity_dispatch`

**c function** · `static` · [lines 363–367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L363-L367)

```c
static Value identity_dispatch(Value self, int64_t argc, Value *argv)
```

*undocumented.*

### `multimethod_implementation`

**c function** · `static` · [lines 369–373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L369-L373)

```c
static Value multimethod_implementation(Value self, int64_t argc, Value *argv)
```

*undocumented.*

### `test_functions_protocols_and_multimethods`

**c function** · `static` · [lines 375–423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L375-L423)

```c
static int test_functions_protocols_and_multimethods(void)
```

*undocumented.*

### `test_mutable_references`

**c function** · `static` · [lines 426–446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L426-L446)

```c
static int test_mutable_references(void)
```

Mutable references keep their value reachable across collections (#280).

### `test_cons_onto_collection_tail`

**c function** · `static` · [lines 449–472](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L449-L472)

```c
static int test_cons_onto_collection_tail(void)
```

`cons` onto a vector turns the tail into its seq (issue #287).

### `test_keywords_and_substrings`

**c function** · `static` · [lines 475–514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L475-L514)

```c
static int test_keywords_and_substrings(void)
```

Keywords from text and the substring/capitalize string entries (issue #229).

### `test_strings_as_character_seqs`

**c function** · `static` · [lines 517–548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L517-L548)

```c
static int test_strings_as_character_seqs(void)
```

Strings are seqs of characters (#216); maps and records of [k v] entries (#316).

### `test_maps_and_records_as_entry_seqs`

**c function** · `static` · [lines 550–582](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L550-L582)

```c
static int test_maps_and_records_as_entry_seqs(void)
```

*undocumented.*

### `call_entry`

**c function** · `static` · [lines 585–588](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L585-L588)

```c
static Value call_entry(Value callable, int64_t argc, Value *argv)
```

Calls the function object `callable` with `argc` arguments from `argv`.

### `test_callable_keys_and_collections`

**c function** · `static` · [lines 591–633](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L591-L633)

```c
static int test_callable_keys_and_collections(void)
```

Keywords, symbols, maps, sets and vectors are callable through cljn_as_fn (#317).

### `test_jvm_handle_tests_without_bridge`

**c function** · `static` · [lines 637–644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L637-L644)

```c
static int test_jvm_handle_tests_without_bridge(void)
```

Without the bridge fragment, the handle tests answer natively: no native
value is a Java handle, so `catch` and guarded calls never need the JVM.

### `test_byte_values`

**c function** · `static` · [lines 648–670](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L648-L670)

```c
static int test_byte_values(void)
```

Bytes (#461) are immediates that widen to the Long of the same value in
arithmetic, equality, hashing, ordering, map lookup and printing.

### `test_byte_arrays`

**c function** · `static` · [lines 674–702](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L674-L702)

```c
static int test_byte_arrays(void)
```

Byte arrays (#452) are mutable through cljn_bset and read as seqs of signed
Byte immediates, while cljn_bget keeps returning octets 0..255.

### `test_protocol_fallbacks`

**c function** · `static` · [lines 706–722](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L706-L722)

```c
static int test_protocol_fallbacks(void)
```

Protocol lookup (#462) falls back from a record to `java.util.Map` (1006) and
from any non-nil key to `Object` (1020); the exact lookup has no fallback.

### `test_numeric_extremes`

**c function** · `static` · [lines 725–742](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L725-L742)

```c
static int test_numeric_extremes(void)
```

max/min slow paths follow JVM Numbers.max/min(Object, Object) (#471).

### `main`

**c function** · `extern` · [lines 744–762](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L744-L762)

```c
int main(void)
```

*undocumented.*
