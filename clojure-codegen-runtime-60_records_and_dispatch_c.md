# `src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [60_records_and_dispatch.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c) · **Language:** C · **Lines:** 319 · **Functions:** 22 (22 documented)

## Overview

Records, protocol/capability dispatch, and generic collection operations.

Protocol entries are process-lifetime allocations keyed by raw method ID and
structural type key. The GC treats keys and implementations as permanent
roots. Generic collection functions select built-in tags before consulting
registered capabilities.

## At a glance

- **Defines:** 22 c function, 1 enum, 1 struct
- **Entry points** (public or exported): `cljn_make_record`, `cljn_record_type`, `cljn_record_map`, `cljn_type_key`, `cljn_register_method`, `cljn_lookup_method`, `cljn_lookup_protocol`, `cljn_no_method`, `cljn_get`, `cljn_contains`, `cljn_get_or`, `cljn_conj`, `cljn_assoc`, `cljn_nth`, `cljn_nth_or` and 5 more
- **Used by:** [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (17), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (7), [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) (4), [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) (3), [130_io.c](clojure-codegen-runtime-130_io_c) (3), [140_reader.c](clojure-codegen-runtime-140_reader_c) (3), [10_gc.c](clojure-codegen-runtime-10_gc_c) (2), [70_transients.c](clojure-codegen-runtime-70_transients_c) (2), [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) (2), [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) (1), [150_http.c](clojure-codegen-runtime-150_http_c) (1), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (1) and 5 more files
- **Depends on:** [00_types.c](clojure-codegen-runtime-00_types_c) (27), [10_gc.c](clojure-codegen-runtime-10_gc_c) (19), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (10), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (7), [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) (6), [30_vector.c](clojure-codegen-runtime-30_vector_c) (5), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (3), [95_strings.c](clojure-codegen-runtime-95_strings_c) (3), [70_transients.c](clojure-codegen-runtime-70_transients_c) (2), [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) (2), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (1)
- **Exercised by tests in:** [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (48), [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (6), [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) (2), [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L11) | c function | `cljn_make_record` | Allocate a record from rooted type-name and backing-map Values. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L18) | c function | `cljn_record_type` | Return a record's type-name Value; does not allocate. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L20) | c function | `cljn_record_map` | Return a record's persistent backing map; does not allocate. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L23) | struct | `MethodEntry` | Entries are process-lifetime malloc allocations and permanent GC roots. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L33) | c function | `cljn_type_key` | Return the stable dispatch key for a Value. |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L60) | c function | `cljn_register_method` | Register `(method_id, key) -> impl`, shadowing older identical entries. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L69) | c function | `cljn_lookup_method` | Look up a registered implementation, returning NIL when absent. |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L76) | enum | `(anonymous)` | Protocol dispatch keys with a fallback role (#462). |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L90) | c function | `cljn_lookup_protocol` | Look up the protocol implementation of method `method_id` for type key `key` (from cljn_type_key), as the JVM resolves extend-protocol (#462): the exact key fi… |
| [104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L104) | c function | `cljn_no_method` | Emit a Portuguese missing-protocol diagnostic and terminate the process. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L109) | c function | `gc_mark_method_table` | Mark the type key and implementation of every protocol method entry. |
| [118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L118) | c function | `cljn_get` | Generic associative lookup; returns NIL for absent keys or unsupported types. |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L141) | c function | `cljn_contains` | Return tagged boolean key/index membership across supported collections. |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L163) | c function | `cljn_get_or` | Associative lookup returning `nf` when `key` is absent: `(get coll key nf)`. |
| [177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L177) | c function | `cljn_conj` | Add `x` according to the collection's semantics. |
| [216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L216) | c function | `cljn_assoc` | Associate one key/value pair through built-in or registered capability. |
| [242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L242) | c function | `nth_builtin` | Built-in indexed lookup returns element, MNOTFOUND, or unsupported sentinel. |
| [258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L258) | c function | `cljn_nth` | Indexed lookup with fatal errors for invalid index, bounds, or receiver. |
| [270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L270) | c function | `cljn_nth_or` | Indexed lookup returning `nf` only for a valid out-of-bounds index. |
| [284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L284) | c function | `cljn_fnp` | `(fn? |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L288) | c function | `cljn_sortedp` | `(sorted? |
| [292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L292) | c function | `cljn_setp` | `(set? |
| [306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L306) | c function | `cljn_satisfies` | `(satisfies? |
| [318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L318) | c function | `cljn_gensym_next` | The next number for `gensym`, as a tagged fixnum. |

## Items

### `cljn_make_record`

**c function** · `extern` · [lines 11–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L11-L16)

```c
Value cljn_make_record(Value type_name, Value map)
```

Allocate a record from rooted type-name and backing-map Values. O(1).

**Used by** (2): `cljn_assoc` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L222)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L637](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L637))  
**Calls** (2): [`Record`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L70)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L315)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L577))  

### `cljn_record_type`

**c function** · `extern` · [lines 18–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L18)

```c
Value cljn_record_type(Value r)
```

Return a record's type-name Value; does not allocate.

**Calls** (1): [`Record`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L71)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L317))  

### `cljn_record_map`

**c function** · `extern` · [lines 20–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L20)

```c
Value cljn_record_map(Value r)
```

Return a record's persistent backing map; does not allocate.

**Calls** (1): [`Record`](clojure-codegen-runtime-00_types_c)  

### `MethodEntry`

**struct** · [lines 23–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L23-L28)

```c
typedef struct MethodEntry { … } MethodEntry;
```

Entries are process-lifetime malloc allocations and permanent GC roots.

**Used by** (6): `multi_class_entry_p` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L37)), `multi_class_method` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L64)), `(top level)` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L29)), `cljn_register_method` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L61)), `cljn_lookup_method` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L70)), `gc_mark_method_table` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L110))  

### `cljn_type_key`

**c function** · `extern` · [lines 33–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L33-L53)

```c
Value cljn_type_key(Value v)
```

Return the stable dispatch key for a Value.
ABI: fixnum keys must match analyzer key_for and core capability IDs.

**Used by** (6): `cljn_class_code` in [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L234)), `cljn_assoc` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L234)), `cljn_nth` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L264)), `cljn_nth_or` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L276)), `cljn_satisfies` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L307)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L638](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L638))  
**Calls** (5): [`HostObject`](clojure-codegen-runtime-00_types_c), [`IS_BYTE`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`Record`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (6): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L72)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L318)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L387)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L664](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L664)), `test_host_objects_keep_slots_and_print` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1200)), `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1290))  

### `cljn_register_method`

**c function** · `extern` · [lines 60–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L60-L67)

```c
void cljn_register_method(Value method_id, Value key, Value impl)
```

Register `(method_id, key) -> impl`, shadowing older identical entries.

Ownership: the MethodEntry lives until process exit. GC: key and impl become
permanent roots. Allocation failure follows the fatal runtime path.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L641))  
**Calls** (2): [`xalloc`](clojure-codegen-runtime-10_gc_c), [`MethodEntry`](clojure-codegen-runtime-60_records_and_dispatch_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L78)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L388)), `test_protocol_fallbacks` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L709](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L709))  

### `cljn_lookup_method`

**c function** · `extern` · [lines 69–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L69-L73)

```c
Value cljn_lookup_method(Value method_id, Value key)
```

Look up a registered implementation, returning NIL when absent. O(entries).

**Used by** (6): `multi_fallback` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L99)), `cljn_multi_call` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L114)), `cljn_lookup_protocol` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L91)), `cljn_assoc` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L234)), `cljn_nth` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L264)), `cljn_nth_or` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L276))  
**Calls** (2): [`MethodEntry`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L88)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L389)), `test_protocol_fallbacks` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L713](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L713))  

### `(anonymous)`

**enum** · [lines 76–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L76-L80)

```c
enum { … }
```

Protocol dispatch keys with a fallback role (#462). ABI: they match
`dispatch_code` in clojure-analyzer/src/type_names.rs.

### `cljn_lookup_protocol`

**c function** · `extern` · [lines 90–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L90-L102)

```c
Value cljn_lookup_protocol(Value method_id, Value key)
```

Look up the protocol implementation of method `method_id` for type key `key`
(from cljn_type_key), as the JVM resolves extend-protocol (#462): the exact
key first; for a record without its own implementation, the `java.util.Map`
one, as records are maps; then, for any key but nil's, the `Object` one.
Returns NIL when none applies. Multimethods and core capabilities keep the
exact cljn_lookup_method. Does not allocate. O(entries).
ABI: counterpart `lookup_protocol` in clojure-codegen/src/runtime_abi.rs.

**Used by** (2): `cljn_satisfies` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L307)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L642](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L642))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_lookup_method`](clojure-codegen-runtime-60_records_and_dispatch_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L118)), `test_protocol_fallbacks` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L710](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L710))  

### `cljn_no_method`

**c function** · `extern` · [lines 104–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L104-L107)

```c
void cljn_no_method(Value method_id)
```

Emit a Portuguese missing-protocol diagnostic and terminate the process.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L643](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L643))  

### `gc_mark_method_table`

**c function** · `static` · [lines 109–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L109-L114)

```c
static void gc_mark_method_table(void)
```

Mark the type key and implementation of every protocol method entry.

**Used by** (2): `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L420)), `gc_collect` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L431](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L431))  
**Calls** (2): [`gc_mark`](clojure-codegen-runtime-10_gc_c), [`MethodEntry`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `cljn_get`

**c function** · `extern` · [lines 118–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L118-L139)

```c
Value cljn_get(Value coll, Value key)
```

Generic associative lookup; returns NIL for absent keys or unsupported types.

**Used by** (4): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L87)), `lookup_invoke` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L113)), `cljn_get_or` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L167)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L481))  
**Calls** (17): [`HMap`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`Record`](clojure-codegen-runtime-00_types_c), [`Sorted`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`TBox`](clojure-codegen-runtime-00_types_c), [`Vec`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`pv_nth`](clojure-codegen-runtime-30_vector_c), [`cljn_hash`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_get`](clojure-codegen-runtime-40_hash_collections_c), [`node_get`](clojure-codegen-runtime-40_hash_collections_c), [`set_member`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_sorted_get`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_get`](clojure-codegen-runtime-50_sorted_collections_c), [`str_unit_at`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (4): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L59)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L224)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L524](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L524)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L666))  

### `cljn_contains`

**c function** · `extern` · [lines 141–153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L141-L153)

```c
Value cljn_contains(Value coll, Value key)
```

Return tagged boolean key/index membership across supported collections.

**Used by** (7): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L240)), `hnode_all_in` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L276)), `tn_all_in` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L221)), `(top level)` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L116)), `cljn_get_or` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L164)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L203)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L487))  
**Calls** (11): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`Record`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`TBox`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_map_contains`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_set_contains`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_sorted_contains`](clojure-codegen-runtime-50_sorted_collections_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c), [`str_unit_at`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L61)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L232))  

### `cljn_get_or`

**c function** · `extern` · [lines 163–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L163-L168)

```c
Value cljn_get_or(Value coll, Value key, Value nf)
```

Associative lookup returning `nf` when `key` is absent: `(get coll key nf)`.

Accepts every receiver of cljn_get/cljn_contains; nil and unsupported values
return `nf`. A present key whose value is nil or false returns that value.
Does not allocate, so inputs need no extra rooting; never throws.
ABI: counterpart `p_get_or` in clojure-codegen/src/runtime_abi.rs (ternary).
Complexity: two lookups of the receiver's cljn_get cost.

**Used by** (3): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L88)), `lookup_invoke` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L113)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L482](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L482))  
**Calls** (3): [`cljn_contains`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_get`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_truthy`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L60)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L225)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L525))  

### `cljn_conj`

**c function** · `extern` · [lines 177–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L177-L206)

```c
Value cljn_conj(Value coll, Value x)
```

Add `x` according to the collection's semantics.

May allocate. Transient receivers are mutated only on the analyzer's unique
threading path. Invalid map entries or unsupported receivers are fatal.

**Used by** (9): `cljn_list_dir` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L210)), `cljn_bytes_to_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L329)), `rs_vector` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L244)), `rs_set` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L257)), `cljn_conj_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L86)), `cljn_set_args` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L165)), `cljn_str_split` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L615](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L615)), `rxm_result` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L388)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L490))  
**Calls** (13): [`PVec`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_conj`](clojure-codegen-runtime-30_vector_c), [`pv_nth`](clojure-codegen-runtime-30_vector_c), [`cljn_map_assoc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_set_conj`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_sorted_assoc`](clojure-codegen-runtime-50_sorted_collections_c), [`cljn_sorted_set_conj`](clojure-codegen-runtime-50_sorted_collections_c), [`cljn_conj_bang`](clojure-codegen-runtime-70_transients_c), [`host_queue_conj`](clojure-codegen-runtime-98_host_objects_c), [`host_queue_p`](clojure-codegen-runtime-98_host_objects_c)  
**Exercised by tests** (3): `host_object_from` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1161)), `test_print_modes_quote_strings_and_name_chars` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1225)), `test_persistent_queue_conj_and_seq` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1380))  

### `cljn_assoc`

**c function** · `extern` · [lines 216–240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L216-L240)

```c
Value cljn_assoc(Value coll, Value k, Value v)
```

Associate one key/value pair through built-in or registered capability.
NIL creates a map. Unsupported receivers terminate through the fatal path.

**Used by** (4): `rs_map` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L274)), `cljn_parse_http_request` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L146)), `cljn_assoc_bang` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/70_transients.c#L117)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L485))  
**Calls** (14): [`Record`](clojure-codegen-runtime-00_types_c), [`call_fn3`](clojure-codegen-runtime-100_exceptions_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_vec_assoc`](clojure-codegen-runtime-30_vector_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_assoc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_sorted_assoc`](clojure-codegen-runtime-50_sorted_collections_c), [`cljn_lookup_method`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_make_record`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_type_key`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_assoc_bang`](clojure-codegen-runtime-70_transients_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L52)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L189)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L665))  

### `nth_builtin`

**c function** · `static` · [lines 242–256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L242-L256)

```c
static Value nth_builtin(Value coll, int64_t i)
```

Built-in indexed lookup returns element, MNOTFOUND, or unsupported sentinel.

**Used by** (2): `cljn_nth` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L262)), `cljn_nth_or` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L274))  
**Calls** (6): [`Cons`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`pv_nth`](clojure-codegen-runtime-30_vector_c), [`str_unit_at`](clojure-codegen-runtime-95_strings_c)  

### `cljn_nth`

**c function** · `extern` · [lines 258–268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L258-L268)

```c
Value cljn_nth(Value coll, Value idx)
```

Indexed lookup with fatal errors for invalid index, bounds, or receiver.

**Used by** (9): `jb_args` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L322)), `jb_member` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L387)), `jb_instance` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L407)), `cljn_bytes_of_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L311)), `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L89)), `lookup_invoke` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L121)), `cljn_host_object_new` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L59)), `cljn_jvm` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L192)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L483))  
**Calls** (6): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`call_fn2`](clojure-codegen-runtime-100_exceptions_c), [`die`](clojure-codegen-runtime-10_gc_c), [`cljn_lookup_method`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_type_key`](clojure-codegen-runtime-60_records_and_dispatch_c), [`nth_builtin`](clojure-codegen-runtime-60_records_and_dispatch_c)  
**Exercised by tests** (11): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L50)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L182)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L347)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L466)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L522)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L563](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L563)), `(top level)` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L14)), `main` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L31)), `render` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L158)), `test_find_starts_at_the_given_offset_and_reports_the_end` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L196)), `test_empty_names_compare_equal` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1498](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1498))  

### `cljn_nth_or`

**c function** · `extern` · [lines 270–280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L270-L280)

```c
Value cljn_nth_or(Value coll, Value idx, Value nf)
```

Indexed lookup returning `nf` only for a valid out-of-bounds index.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L484](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L484))  
**Calls** (6): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`call_fn3`](clojure-codegen-runtime-100_exceptions_c), [`die`](clojure-codegen-runtime-10_gc_c), [`cljn_lookup_method`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_type_key`](clojure-codegen-runtime-60_records_and_dispatch_c), [`nth_builtin`](clojure-codegen-runtime-60_records_and_dispatch_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L51)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L185)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L523))  

### `cljn_fnp`

**c function** · `extern` · [lines 284–284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L284)

```c
Value cljn_fnp(Value x)
```

`(fn? x)`: tagged true for function objects. Pure; does not allocate.
ABI: counterpart `fnp` in clojure-codegen/src/runtime_abi.rs (issue #290).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L432))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L79)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L393))  

### `cljn_sortedp`

**c function** · `extern` · [lines 288–288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L288)

```c
Value cljn_sortedp(Value x)
```

`(sorted? x)`: tagged true for sorted maps and sets. Pure; does not allocate.
ABI: counterpart `sortedp` in clojure-codegen/src/runtime_abi.rs (issue #290).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L433))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L80)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L395))  

### `cljn_setp`

**c function** · `extern` · [lines 292–295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L292-L295)

```c
Value cljn_setp(Value x)
```

`(set? x)`: tagged true for hashed and sorted sets. Pure; does not allocate.
ABI: counterpart `setp` in clojure-codegen/src/runtime_abi.rs (issue #308).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L434))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L81)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L396))  

### `cljn_satisfies`

**c function** · `extern` · [lines 306–308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L306-L308)

```c
Value cljn_satisfies(Value method_id, Value x)
```

`(satisfies? P x)`: tagged true when the runtime type of `x` (nil, a builtin
type or a record) has an implementation of method `method_id`, the first method
of protocol P, as registered by extend-type/extend-protocol/defrecord, including
the `java.util.Map` and `Object` fallbacks of cljn_lookup_protocol (#462).

`method_id` is a tagged fixnum emitted by the analyzer. Does not allocate.
ABI: counterpart `satisfies` in clojure-codegen/src/runtime_abi.rs (issue #290).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L435))  
**Calls** (3): [`cljn_lookup_protocol`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_type_key`](clojure-codegen-runtime-60_records_and_dispatch_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L82)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L398](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L398))  

### `cljn_gensym_next`

**c function** · `extern` · [lines 318–318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L318)

```c
Value cljn_gensym_next(void)
```

The next number for `gensym`, as a tagged fixnum. Single-threaded runtime.
ABI: counterpart `gensym_next` in clojure-codegen/src/runtime_abi.rs (#290).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L462))  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L83)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L400))
