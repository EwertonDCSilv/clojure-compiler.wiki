# `src/compiler/clojure-codegen/tests/c/runtime_abi.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/c](clojure-codegen-tests-c) · **Source:** [runtime_abi.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c) · **Language:** C · **Lines:** 763 · **Functions:** 24 (12 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 20 c function, 4 macro
- **Entry points** (public or exported): `main`
- **Depends on:** [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (63), [10_gc.c](clojure-codegen-runtime-10_gc_c) (33), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (31), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (22), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (15), [30_vector.c](clojure-codegen-runtime-30_vector_c) (12), [120_test_introspection.c](clojure-codegen-runtime-120_test_introspection_c) (9), [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) (5), [70_transients.c](clojure-codegen-runtime-70_transients_c) (4), [95_strings.c](clojure-codegen-runtime-95_strings_c) (4), [90_print.c](clojure-codegen-runtime-90_print_c) (3), [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) (2) and 2 more files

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

**Calls** (13): [`cljn_add`](clojure-codegen-runtime-80_core_operations_c), [`cljn_dec`](clojure-codegen-runtime-80_core_operations_c), [`cljn_eq`](clojure-codegen-runtime-80_core_operations_c), [`cljn_ge`](clojure-codegen-runtime-80_core_operations_c), [`cljn_gt`](clojure-codegen-runtime-80_core_operations_c), [`cljn_inc`](clojure-codegen-runtime-80_core_operations_c), [`cljn_le`](clojure-codegen-runtime-80_core_operations_c), [`cljn_lt`](clojure-codegen-runtime-80_core_operations_c), [`cljn_mod`](clojure-codegen-runtime-80_core_operations_c), [`cljn_mul`](clojure-codegen-runtime-80_core_operations_c), [`cljn_quot`](clojure-codegen-runtime-80_core_operations_c), [`cljn_sub`](clojure-codegen-runtime-80_core_operations_c), [`cljn_truthy`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L745](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L745))  

### `test_heap_values_and_collections`

**c function** · `static` · [lines 155–328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L155-L328)

```c
static int test_heap_values_and_collections(void)
```

*undocumented.*

**Calls** (44): [`cljn_gc_enter`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_leave`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_set`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_force`](clojure-codegen-runtime-120_test_introspection_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_empty`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_sym`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_conj`](clojure-codegen-runtime-30_vector_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_assoc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_dissoc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_keys`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_vals`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_set_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_set_conj`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_compare`](clojure-codegen-runtime-50_sorted_collections_c), [`cljn_sorted_assoc`](clojure-codegen-runtime-50_sorted_collections_c) and 24 more  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L746](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L746))  

### `test_transient_round_trip`

**c function** · `static` · [lines 330–356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L330-L356)

```c
static int test_transient_round_trip(void)
```

*undocumented.*

**Calls** (12): [`cljn_gc_enter`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_leave`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_set`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_force`](clojure-codegen-runtime-120_test_introspection_c), [`cljn_vec_conj`](clojure-codegen-runtime-30_vector_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_assoc_bang`](clojure-codegen-runtime-70_transients_c), [`cljn_conj_bang`](clojure-codegen-runtime-70_transients_c), [`cljn_persistent_bang`](clojure-codegen-runtime-70_transients_c), [`cljn_transient`](clojure-codegen-runtime-70_transients_c), [`cljn_count`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L747](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L747))  

### `captured_adder`

**c function** · `static` · [lines 358–361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L358-L361)

```c
static Value captured_adder(Value self, int64_t argc, Value *argv)
```

*undocumented.*

**Calls** (2): [`cljn_fn_free`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_add`](clojure-codegen-runtime-80_core_operations_c)  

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

**Calls** (1): [`cljn_add`](clojure-codegen-runtime-80_core_operations_c)  

### `test_functions_protocols_and_multimethods`

**c function** · `static` · [lines 375–423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L375-L423)

```c
static int test_functions_protocols_and_multimethods(void)
```

*undocumented.*

**Calls** (18): [`cljn_gc_enter`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_leave`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_set`](clojure-codegen-runtime-10_gc_c), [`cljn_multi_call`](clojure-codegen-runtime-110_multimethods_c), [`cljn_multi_register`](clojure-codegen-runtime-110_multimethods_c), [`cljn_gc_force`](clojure-codegen-runtime-120_test_introspection_c), [`cljn_fn_code`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_fn_free`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_fn_set_free`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_make_fn`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_fnp`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_gensym_next`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_lookup_method`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_register_method`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_satisfies`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_setp`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_sortedp`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_type_key`](clojure-codegen-runtime-60_records_and_dispatch_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L748](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L748))  

### `test_mutable_references`

**c function** · `static` · [lines 426–446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L426-L446)

```c
static int test_mutable_references(void)
```

Mutable references keep their value reachable across collections (#280).

**Calls** (10): [`cljn_gc_enter`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_leave`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_set`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_force`](clojure-codegen-runtime-120_test_introspection_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_count`](clojure-codegen-runtime-80_core_operations_c), [`cljn_ref_get`](clojure-codegen-runtime-80_core_operations_c), [`cljn_ref_kind`](clojure-codegen-runtime-80_core_operations_c), [`cljn_ref_new`](clojure-codegen-runtime-80_core_operations_c), [`cljn_ref_put`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L751](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L751))  

### `test_cons_onto_collection_tail`

**c function** · `static` · [lines 449–472](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L449-L472)

```c
static int test_cons_onto_collection_tail(void)
```

`cons` onto a vector turns the tail into its seq (issue #287).

**Calls** (12): [`cljn_gc_enter`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_leave`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_set`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_force`](clojure-codegen-runtime-120_test_introspection_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_conj`](clojure-codegen-runtime-30_vector_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_count`](clojure-codegen-runtime-80_core_operations_c), [`cljn_first`](clojure-codegen-runtime-80_core_operations_c), [`cljn_rest`](clojure-codegen-runtime-80_core_operations_c), [`cljn_seqp`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L750](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L750))  

### `test_keywords_and_substrings`

**c function** · `static` · [lines 475–514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L475-L514)

```c
static int test_keywords_and_substrings(void)
```

Keywords from text and the substring/capitalize string entries (issue #229).

**Calls** (12): [`cljn_gc_enter`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_leave`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_set`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_force`](clojure-codegen-runtime-120_test_introspection_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_count`](clojure-codegen-runtime-80_core_operations_c), [`cljn_eq`](clojure-codegen-runtime-80_core_operations_c), [`cljn_keyword`](clojure-codegen-runtime-80_core_operations_c), [`cljn_keyword2`](clojure-codegen-runtime-80_core_operations_c), [`cljn_str_capitalize`](clojure-codegen-runtime-95_strings_c), [`cljn_str_sub`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L749](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L749))  

### `test_strings_as_character_seqs`

**c function** · `static` · [lines 517–548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L517-L548)

```c
static int test_strings_as_character_seqs(void)
```

Strings are seqs of characters (#216); maps and records of [k v] entries (#316).

**Calls** (14): [`cljn_gc_enter`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_leave`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_set`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_force`](clojure-codegen-runtime-120_test_introspection_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_get`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_get_or`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_nth_or`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_count`](clojure-codegen-runtime-80_core_operations_c), [`cljn_first`](clojure-codegen-runtime-80_core_operations_c), [`cljn_rest`](clojure-codegen-runtime-80_core_operations_c), [`cljn_str_index_of`](clojure-codegen-runtime-95_strings_c), [`cljn_str_sub`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L752](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L752))  

### `test_maps_and_records_as_entry_seqs`

**c function** · `static` · [lines 550–582](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L550-L582)

```c
static int test_maps_and_records_as_entry_seqs(void)
```

*undocumented.*

**Calls** (12): [`cljn_gc_enter`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_leave`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_set`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_force`](clojure-codegen-runtime-120_test_introspection_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_assoc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_make_record`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_count`](clojure-codegen-runtime-80_core_operations_c), [`cljn_first`](clojure-codegen-runtime-80_core_operations_c), [`cljn_rest`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L753](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L753))  

### `call_entry`

**c function** · `static` · [lines 585–588](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L585-L588)

```c
static Value call_entry(Value callable, int64_t argc, Value *argv)
```

Calls the function object `callable` with `argc` arguments from `argv`.

**Calls** (1): [`cljn_fn_code`](clojure-codegen-runtime-20_values_and_functions_c)  
**Exercised by tests** (1): `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L603))  

### `test_callable_keys_and_collections`

**c function** · `static` · [lines 591–633](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L591-L633)

```c
static int test_callable_keys_and_collections(void)
```

Keywords, symbols, maps, sets and vectors are callable through cljn_as_fn (#317).

**Calls** (13): [`cljn_gc_enter`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_leave`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_set`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_force`](clojure-codegen-runtime-120_test_introspection_c), [`cljn_as_fn`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_conj`](clojure-codegen-runtime-30_vector_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_assoc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_set_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_set_conj`](clojure-codegen-runtime-40_hash_collections_c), [`call_entry`](clojure-codegen-tests-c-runtime_abi_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L754))  

### `test_jvm_handle_tests_without_bridge`

**c function** · `static` · [lines 637–644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L637-L644)

```c
static int test_jvm_handle_tests_without_bridge(void)
```

Without the bridge fragment, the handle tests answer natively: no native
value is a Java handle, so `catch` and guarded calls never need the JVM.

**Calls** (4): [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_conj`](clojure-codegen-runtime-30_vector_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_jvm`](clojure-codegen-runtime-98_host_objects_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L755](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L755))  

### `test_byte_values`

**c function** · `static` · [lines 648–670](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L648-L670)

```c
static int test_byte_values(void)
```

Bytes (#461) are immediates that widen to the Long of the same value in
arithmetic, equality, hashing, ordering, map lookup and printing.

**Calls** (16): [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_compare`](clojure-codegen-runtime-50_sorted_collections_c), [`cljn_assoc`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_get`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_type_key`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_add`](clojure-codegen-runtime-80_core_operations_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c), [`cljn_inc`](clojure-codegen-runtime-80_core_operations_c), [`cljn_int`](clojure-codegen-runtime-80_core_operations_c), [`cljn_intp`](clojure-codegen-runtime-80_core_operations_c), [`cljn_lt`](clojure-codegen-runtime-80_core_operations_c), [`cljn_quot`](clojure-codegen-runtime-80_core_operations_c), [`cljn_unchecked_byte`](clojure-codegen-runtime-80_core_operations_c), [`cljn_to_str`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L756](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L756))  

### `test_byte_arrays`

**c function** · `static` · [lines 674–702](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L674-L702)

```c
static int test_byte_arrays(void)
```

Byte arrays (#452) are mutable through cljn_bset and read as seqs of signed
Byte immediates, while cljn_bget keeps returning octets 0..255.

**Calls** (13): [`cljn_gc_enter`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_leave`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_set`](clojure-codegen-runtime-10_gc_c), [`cljn_bget`](clojure-codegen-runtime-130_io_c), [`cljn_bytes_of_vec`](clojure-codegen-runtime-130_io_c), [`cljn_vec_conj`](clojure-codegen-runtime-30_vector_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_bset`](clojure-codegen-runtime-80_core_operations_c), [`cljn_count`](clojure-codegen-runtime-80_core_operations_c), [`cljn_emptyp`](clojure-codegen-runtime-80_core_operations_c), [`cljn_first`](clojure-codegen-runtime-80_core_operations_c), [`cljn_rest`](clojure-codegen-runtime-80_core_operations_c), [`cljn_unchecked_byte`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L757](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L757))  

### `test_protocol_fallbacks`

**c function** · `static` · [lines 706–722](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L706-L722)

```c
static int test_protocol_fallbacks(void)
```

Protocol lookup (#462) falls back from a record to `java.util.Map` (1006) and
from any non-nil key to `Object` (1020); the exact lookup has no fallback.

**Calls** (4): [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_lookup_method`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_lookup_protocol`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_register_method`](clojure-codegen-runtime-60_records_and_dispatch_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L758](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L758))  

### `test_numeric_extremes`

**c function** · `static` · [lines 725–742](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L725-L742)

```c
static int test_numeric_extremes(void)
```

max/min slow paths follow JVM Numbers.max/min(Object, Object) (#471).

**Calls** (6): [`cljn_gc_enter`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_leave`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_set`](clojure-codegen-runtime-10_gc_c), [`cljn_float_from_bits`](clojure-codegen-runtime-80_core_operations_c), [`cljn_max2`](clojure-codegen-runtime-80_core_operations_c), [`cljn_min2`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `main` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L759](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L759))  

### `main`

**c function** · `extern` · [lines 744–762](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L744-L762)

```c
int main(void)
```

*undocumented.*

**Calls** (15): [`test_arithmetic_and_predicates`](clojure-codegen-tests-c-runtime_abi_c), [`test_byte_arrays`](clojure-codegen-tests-c-runtime_abi_c), [`test_byte_values`](clojure-codegen-tests-c-runtime_abi_c), [`test_callable_keys_and_collections`](clojure-codegen-tests-c-runtime_abi_c), [`test_cons_onto_collection_tail`](clojure-codegen-tests-c-runtime_abi_c), [`test_functions_protocols_and_multimethods`](clojure-codegen-tests-c-runtime_abi_c), [`test_heap_values_and_collections`](clojure-codegen-tests-c-runtime_abi_c), [`test_jvm_handle_tests_without_bridge`](clojure-codegen-tests-c-runtime_abi_c), [`test_keywords_and_substrings`](clojure-codegen-tests-c-runtime_abi_c), [`test_maps_and_records_as_entry_seqs`](clojure-codegen-tests-c-runtime_abi_c), [`test_mutable_references`](clojure-codegen-tests-c-runtime_abi_c), [`test_numeric_extremes`](clojure-codegen-tests-c-runtime_abi_c), [`test_protocol_fallbacks`](clojure-codegen-tests-c-runtime_abi_c), [`test_strings_as_character_seqs`](clojure-codegen-tests-c-runtime_abi_c), [`test_transient_round_trip`](clojure-codegen-tests-c-runtime_abi_c)
