# `src/compiler/clojure-codegen/runtime/120_test_introspection.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [120_test_introspection.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/120_test_introspection.c) · **Language:** C · **Lines:** 12 · **Functions:** 2 (2 documented)

## Overview

Test-only GC introspection ABI.

These functions expose collector state to the C harness and are not emitted
as language primitives.

## At a glance

- **Defines:** 2 c function
- **Entry points** (public or exported): `cljn_gc_live_objects`, `cljn_gc_force`
- **Depends on:** [00_types.c](clojure-codegen-runtime-00_types_c) (1), [10_gc.c](clojure-codegen-runtime-10_gc_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (24), [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (10)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/120_test_introspection.c#L9) | c function | `cljn_gc_live_objects` | Return the raw number of objects currently linked in the heap. |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/120_test_introspection.c#L11) | c function | `cljn_gc_force` | Force a complete collection immediately. |

## Items

### `cljn_gc_live_objects`

**c function** · `extern` · [lines 9–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/120_test_introspection.c#L9)

```c
long cljn_gc_live_objects(void)
```

Return the raw number of objects currently linked in the heap. O(live).

**Calls** (1): [`Obj`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (4): `test_allocator_reuses_swept_small_objects` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L65)), `test_http_serialize_allocates_only_its_result` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L143)), `test_large_garbage_triggers_collection_by_bytes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L188)), `test_gc_marks_cycles_and_reclaims_them` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L200))  

### `cljn_gc_force`

**c function** · `extern` · [lines 11–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/120_test_introspection.c#L11)

```c
void cljn_gc_force(void)
```

Force a complete collection immediately.

**Calls** (1): [`gc_collect`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (30): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L18)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L321)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L352)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L417)), `test_mutable_references` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L433)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L460)), `test_keywords_and_substrings` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L510](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L510)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L529](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L529)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L560](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L560)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L619)), `test_allocator_reuses_swept_small_objects` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L64)), `test_http_serialize_allocates_only_its_result` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L142)) and 18 more
