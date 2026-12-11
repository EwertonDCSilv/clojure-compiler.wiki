# `src/compiler/clojure-codegen/runtime/10_gc.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [10_gc.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c) · **Language:** C · **Lines:** 408 · **Functions:** 28 (17 documented)

## Overview

Garbage collector and generated-code shadow stack.

The collector is a precise, non-moving, single-threaded mark/sweep collector.
Generated code reserves local slots and spills heap-capable temporaries into
`gc_stack`; the collector never scans the native machine stack.

ABI: generated code also accesses `gc_stack` and `gc_sp` directly.
GC: every heap-capable Value live across allocation must occupy a live slot.

## At a glance

- **Defines:** 28 c function
- **Entry points** (public or exported): `cljn_gc_enter`, `cljn_gc_leave`, `cljn_gc_push`, `cljn_gc_popn`, `cljn_gc_set`, `cljn_const_register`, `cljn_global_set`, `cljn_global_get`
- **Used by:** [130_io.c](clojure-codegen-runtime-130_io_c) (128), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (57), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (47), [85_writers.c](clojure-codegen-runtime-85_writers_c) (24), [90_print.c](clojure-codegen-runtime-90_print_c) (23), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (19), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (19), [70_transients.c](clojure-codegen-runtime-70_transients_c) (17), [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) (15), [160_server.c](clojure-codegen-runtime-160_server_c) (14), [30_vector.c](clojure-codegen-runtime-30_vector_c) (13), [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) (12) and 13 more files
- **Depends on:** [00_types.c](clojure-codegen-runtime-00_types_c) (7), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (1), [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) (1), [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) (1), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (1), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (1), [85_writers.c](clojure-codegen-runtime-85_writers_c) (1), [90_print.c](clojure-codegen-runtime-90_print_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (121), [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (36), [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) (13), [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L23) | c function | `cljn_gc_enter` | Reserve and clear `nslots` root slots, returning their untagged base index. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L32) | c function | `cljn_gc_leave` | Restore `gc_sp` to an untagged base previously returned by cljn_gc_enter. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L34) | c function | `cljn_gc_push` | Push one tagged Value root; exits fatally if the fixed stack is full. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L39) | c function | `cljn_gc_popn` | Remove an untagged number of temporary roots pushed by generated code. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L41) | c function | `cljn_gc_set` | Store a tagged Value in an absolute untagged shadow-stack slot. |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L62) | c function | `xalloc` | *undocumented* |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L67) | c function | `xrealloc` | *undocumented* |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L78) | c function | `gc_owned_alloc` | Allocate `n` bytes for a payload owned by a collectable object (string, symbol or keyword text; byte-array data) and charge them to the byte budget. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L83) | c function | `gc_budget_spent` | Pure policy: whether the counts since the last collection spend a budget. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L86) | c function | `die` | *undocumented* |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L87) | c function | `obj_type` | *undocumented* |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L102) | c function | `slab_bump` | *undocumented* |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L116) | c function | `gc_init_env` | *undocumented* |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L122) | c function | `maybe_gc` | *undocumented* |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L132) | c function | `gc_collect_at_phase_boundary` | Collect now, whatever budget remains, at a phase boundary such as the end of program startup (#577). |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L138) | c function | `obj_alloc` | *undocumented* |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L170) | c function | `str_text_inline` | Whether `s` keeps its text inside the object rather than in an owned buffer. |
| [178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L178) | c function | `str_obj_alloc` | Allocate a T_STR, T_SYM or T_KW object with room for `len` bytes of text, which the caller fills. |
| [191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L191) | c function | `gc_mark` | *undocumented* |
| [275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L275) | c function | `gc_type_needs_finalizer` | Whether a dead object of `type` needs gc_finalize before reuse. |
| [283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L283) | c function | `gc_finalize` | Release what a dead object owns outside the heap: an out-of-line text buffer, a writer buffer or FILE*, a byte array, a JNI reference or server descriptors. |
| [316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L316) | c function | `gc_sweep` | *undocumented* |
| [347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L347) | c function | `cljn_const_register` | Store `v` in the permanent constant cache at raw index `id`. |
| [355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L355) | c function | `gc_mark_consts` | Mark the registered constants. |
| [377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L377) | c function | `cljn_global_set` | Store `v` in global slot `idx` (raw index) and return it. |
| [384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L384) | c function | `cljn_global_get` | Read global slot `idx` (raw index). |
| [385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L385) | c function | `gc_mark_globals` | *undocumented* |
| [394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L394) | c function | `gc_collect` | static void gc_mark_print_hook(void);   /* fwd |

## Items

### `cljn_gc_enter`

**c function** · `extern` · [lines 23–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L23-L30)

```c
Value cljn_gc_enter(Value nslots)
```

Reserve and clear `nslots` root slots, returning their untagged base index.

ABI: `nslots` and the return value are raw counts carried in Value-sized
registers, not tagged fixnums. Exits fatally on shadow-stack overflow.
GC: clearing to NIL prevents stale pointers from becoming conservative roots.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L384))  
**Exercised by tests** (47): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L15)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L156)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L331)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L376)), `test_mutable_references` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L427)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L450)), `test_keywords_and_substrings` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L476)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L518](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L518)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L551)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L592](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L592)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L675](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L675)), `test_numeric_extremes` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L726](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L726)) and 35 more  

### `cljn_gc_leave`

**c function** · `extern` · [lines 32–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L32)

```c
void cljn_gc_leave(Value base)
```

Restore `gc_sp` to an untagged base previously returned by cljn_gc_enter.

**Exercised by tests** (47): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L16)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L326)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L354)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L421)), `test_mutable_references` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L444)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L470](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L470)), `test_keywords_and_substrings` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L512)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L546)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L580](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L580)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L631](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L631)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L700](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L700)), `test_numeric_extremes` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L740](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L740)) and 35 more  

### `cljn_gc_push`

**c function** · `extern` · [lines 34–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L34-L37)

```c
void cljn_gc_push(Value v)
```

Push one tagged Value root; exits fatally if the fixed stack is full.

**Used by** (41): `cljn_multi_register` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L23)), `cljn_slurp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L58)), `cljn_process_environment` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L132)), `cljn_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L288)), `cljn_bytes_of_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L308)), `cljn_bytes_to_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L324)), `cljn_read_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L405)), `cljn_output_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L424)), `cljn_slurp_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L469](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L469)), `cljn_writer` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L551)), `cljn_reader` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L569](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L569)), `cljn_create_symlink` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L667](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L667)) and 29 more  
**Exercised by tests** (5): `test_matches_agree_with_the_jvm` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L176)), `test_find_starts_at_the_given_offset_and_reports_the_end` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L193)), `test_cursors_slice_and_step_by_code_point` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L212)), `test_prefixes_compile_or_fail_cleanly` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L242)), `test_shadow_stack_frames` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L53))  

### `cljn_gc_popn`

**c function** · `extern` · [lines 39–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L39)

```c
void cljn_gc_popn(Value n)
```

Remove an untagged number of temporary roots pushed by generated code.

**Used by** (38): `cljn_multi_register` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L25)), `cljn_slurp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L77)), `cljn_process_environment` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L143)), `cljn_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L292)), `cljn_bytes_of_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L317)), `cljn_bytes_to_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L332)), `cljn_read_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L409)), `cljn_output_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L427)), `cljn_slurp_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L489)), `cljn_writer` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L563](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L563)), `cljn_reader` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L581)), `cljn_create_symlink` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L675](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L675)) and 26 more  
**Exercised by tests** (5): `test_matches_agree_with_the_jvm` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L180)), `test_find_starts_at_the_given_offset_and_reports_the_end` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L199)), `test_cursors_slice_and_step_by_code_point` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L220)), `test_prefixes_compile_or_fail_cleanly` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L247)), `test_shadow_stack_frames` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L56))  

### `cljn_gc_set`

**c function** · `extern` · [lines 41–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L41)

```c
void cljn_gc_set(Value idx, Value v)
```

Store a tagged Value in an absolute untagged shadow-stack slot.

**Exercised by tests** (48): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L17)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L159)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L333)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L379)), `test_mutable_references` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L429)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L453)), `test_keywords_and_substrings` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L480)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L520](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L520)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L553](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L553)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L594](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L594)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L677](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L677)), `test_numeric_extremes` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L728](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L728)) and 36 more  

### `xalloc`

**c function** · `static` · [lines 62–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L62-L66)

```c
static void *xalloc(size_t n)
```

*undocumented.*

**Used by** (22): `jb_string` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L269)), `jb_text` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L281)), `gc_owned_alloc` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L80)), `slab_bump` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L108)), `obj_alloc` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L153)), `cljn_multi_register` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L26)), `io_cstr` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L20)), `cljn_slurp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L64)), `cljn_read_block` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L452)), `cljn_slurp_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L475](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L475)), `rs_string` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L158)), `cljn_register_method` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L61)) and 10 more  

### `xrealloc`

**c function** · `static` · [lines 67–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L67-L71)

```c
static void *xrealloc(void *old, size_t n)
```

*undocumented.*

**Used by** (8): `cljn_slurp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L66)), `cljn_slurp_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L477)), `rs_string` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L173)), `http_conn_grow` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L246)), `writer_write` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L125)), `cljn_read_line` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L188)), `cljn_read_line_from` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L316)), `sb_reserve` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L29))  

### `gc_owned_alloc`

**c function** · `static` · [lines 78–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L78-L81)

```c
static void *gc_owned_alloc(size_t n)
```

Allocate `n` bytes for a payload owned by a collectable object (string,
symbol or keyword text; byte-array data) and charge them to the byte budget.
Ownership: the owner's gc_sweep branch frees the buffer. Fatal on OOM.
GC: does not collect; the charge is checked at the next allocation safepoint.

**Used by** (3): `str_obj_alloc` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L185)), `bytes_alloc` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L282)), `rx_program_value` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L204))  
**Calls** (1): [`xalloc`](clojure-codegen-runtime-10_gc_c)  

### `gc_budget_spent`

**c function** · `static` · [lines 83–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L83-L85)

```c
static int gc_budget_spent(size_t objects, size_t bytes)
```

Pure policy: whether the counts since the last collection spend a budget.

**Used by** (2): `maybe_gc` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L125)), `obj_alloc` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L141))  
**Exercised by tests** (1): `test_gc_budget_is_spent_by_objects_or_bytes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L176))  

### `die`

**c function** · `static` · [lines 86–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L86)

```c
static void die(const char *m)
```

*undocumented.*

**Used by** (109): `cljn_slurp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L57)), `cljn_spit` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L83)), `cljn_file_exists` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L99)), `cljn_getenv` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L108)), `cljn_mkdir` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L171)), `cljn_mkdirs` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L181)), `cljn_list_dir` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L200)), `cljn_delete_file` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L218)), `cljn_rename` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L228)), `cljn_directoryp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L239)), `cljn_filep` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L248)), `cljn_file_size` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L257)) and 97 more  

### `obj_type`

**c function** · `static` · [lines 87–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L87)

```c
static int obj_type(Value v)
```

*undocumented.*

**Used by** (172): `jb_to_java` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L303)), `jb_name` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L376)), `class_code_of_stream` in [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L40)), `class_symbol_isa` in [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L202)), `cljn_class_code` in [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L238)), `cljn_multi_call` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L109)), `cljn_slurp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L57)), `cljn_spit` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L83)), `cljn_file_exists` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L99)), `cljn_getenv` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L108)), `cljn_mkdir` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L171)), `cljn_mkdirs` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L181)) and 160 more  
**Calls** (2): [`IS_PTR`](clojure-codegen-runtime-00_types_c), [`Obj`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (16): `test_dialect_table_matches_the_analyzer` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L134)), `test_matches_agree_with_the_jvm` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L175)), `str_equals` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L206)), `test_prefixes_compile_or_fail_cleanly` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L238)), `test_limits_are_errors` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L260)), `test_http_serialize_allocates_only_its_result` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L145)), `test_vector_trie_boundaries_and_persistence` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L237)), `test_hamt_promotion_update_and_demotion` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L315)), `test_to_str_reuses_an_existing_string` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L494)), `test_server_keeps_connections_open` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L638](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L638)), `test_server_open_collects_startup_garbage` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L677](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L677)), `test_server_drops_truncated_and_skips_idle_clients` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L747](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L747)) and 4 more  

### `slab_bump`

**c function** · `static` · [lines 102–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L102-L114)

```c
static void *slab_bump(size_t n)
```

*undocumented.*

**Used by** (1): `obj_alloc` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L151))  
**Calls** (1): [`xalloc`](clojure-codegen-runtime-10_gc_c)  

### `gc_init_env`

**c function** · `static` · [lines 116–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L116-L121)

```c
static void gc_init_env(void)
```

*undocumented.*

**Used by** (3): `maybe_gc` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L123)), `gc_collect_at_phase_boundary` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L133)), `obj_alloc` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L140))  

### `maybe_gc`

**c function** · `static` · [lines 122–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L122-L126)

```c
static void maybe_gc(void)
```

*undocumented.*

**Used by** (16): `jb_throw` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L123)), `multi_ambiguous` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L44)), `io_throw` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L37)), `cljn_vec_empty` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L67)), `cljn_vec_conj` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L132)), `cljn_vec_assoc` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L187)), `cljn_set_conj` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L36)), `cljn_map_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L369)), `cljn_map_dissoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L425)), `cljn_sorted_assoc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L160)), `cljn_sorted_dissoc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L243)), `cljn_transient` in [70_transients.c](clojure-codegen-runtime-70_transients_c) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L17)) and 4 more  
**Calls** (3): [`gc_budget_spent`](clojure-codegen-runtime-10_gc_c), [`gc_collect`](clojure-codegen-runtime-10_gc_c), [`gc_init_env`](clojure-codegen-runtime-10_gc_c)  

### `gc_collect_at_phase_boundary`

**c function** · `static` · [lines 132–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L132-L136)

```c
static void gc_collect_at_phase_boundary(void)
```

Collect now, whatever budget remains, at a phase boundary such as the end of
program startup (#577). Skipped when the collector is off or a no-GC region is
active. GC: a safepoint like any allocation; callers keep live values rooted.

**Used by** (1): `http_server_listen` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L174))  
**Calls** (2): [`gc_collect`](clojure-codegen-runtime-10_gc_c), [`gc_init_env`](clojure-codegen-runtime-10_gc_c)  

### `obj_alloc`

**c function** · `static` · [lines 138–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L138-L164)

```c
static Obj *obj_alloc(size_t size, int type)
```

*undocumented.*

**Used by** (37): `jb_handle` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L330)), `str_obj_alloc` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L181)), `bytes_alloc` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L280)), `cljn_writer` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L556](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L556)), `cljn_reader` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L574](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L574)), `http_server_listen` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L175)), `cljn_cons` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L64)), `cljn_make_fn` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L74)), `vnode_new` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L10)), `vnode_copy` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L16)), `cljn_edit_new` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L22)), `cljn_vec_empty` in [30_vector.c](clojure-codegen-runtime-30_vector_c) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/30_vector.c#L69)) and 25 more  
**Calls** (6): [`Obj`](clojure-codegen-runtime-00_types_c), [`gc_budget_spent`](clojure-codegen-runtime-10_gc_c), [`gc_collect`](clojure-codegen-runtime-10_gc_c), [`gc_init_env`](clojure-codegen-runtime-10_gc_c), [`slab_bump`](clojure-codegen-runtime-10_gc_c), [`xalloc`](clojure-codegen-runtime-10_gc_c)  

### `str_text_inline`

**c function** · `static` · [lines 170–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L170)

```c
static int str_text_inline(const Str *s)
```

Whether `s` keeps its text inside the object rather than in an owned buffer.

**Used by** (1): `gc_finalize` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L288))  
**Exercised by tests** (1): `test_short_text_is_stored_inline` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1039](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1039))  

### `str_obj_alloc`

**c function** · `static` · [lines 178–189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L178-L189)

```c
static Str *str_obj_alloc(int type, size_t len)
```

Allocate a T_STR, T_SYM or T_KW object with room for `len` bytes of text,
which the caller fills. Text up to STR_INLINE_MAX bytes lives in the object;
longer text gets an owned buffer charged to the byte budget. Fatal on OOM.
GC: a safepoint like obj_alloc; the text is uninitialized and the object is
unrooted on return.

**Used by** (5): `cljn_path_join` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L521)), `cljn_str_from` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L12)), `sym_from_parts` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L256)), `cljn_kw` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L365)), `cljn_str_concat` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L578](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L578))  
**Calls** (2): [`gc_owned_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `gc_mark`

**c function** · `static` · [lines 191–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L191-L266)

```c
static void gc_mark(Value v)
```

*undocumented.*

**Used by** (8): `gc_mark_exceptions` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L137)), `gc_mark_consts` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L359](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L359)), `gc_mark_globals` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L386)), `gc_collect` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L395)), `gc_mark_multi` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L126)), `gc_mark_method_table` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L110)), `gc_mark_dynvars` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L16)), `gc_mark_print_hook` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L389))  
**Calls** (2): [`IS_PTR`](clojure-codegen-runtime-00_types_c), [`Obj`](clojure-codegen-runtime-00_types_c)  

### `gc_type_needs_finalizer`

**c function** · `static` · [lines 275–277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L275-L277)

```c
static int gc_type_needs_finalizer(int type)
```

Whether a dead object of `type` needs gc_finalize before reuse. Pure.

**Used by** (1): `gc_sweep` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L325](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L325))  
**Exercised by tests** (1): `test_sweep_finalizes_only_owning_types` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1058](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1058))  

### `gc_finalize`

**c function** · `static` · [lines 283–314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L283-L314)

```c
static void gc_finalize(Obj *o)
```

Release what a dead object owns outside the heap: an out-of-line text buffer,
a writer buffer or FILE*, a byte array, a JNI reference or server descriptors.
Ownership: called once by gc_sweep, before the object returns to a free list.

**Used by** (1): `gc_sweep` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L325](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L325))  
**Calls** (3): [`Obj`](clojure-codegen-runtime-00_types_c), [`str_text_inline`](clojure-codegen-runtime-10_gc_c), [`http_conns_free`](clojure-codegen-runtime-155_http_connections_c)  

### `gc_sweep`

**c function** · `static` · [lines 316–334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L316-L334)

```c
static void gc_sweep(void)
```

*undocumented.*

**Used by** (1): `gc_collect` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L404))  
**Calls** (3): [`Obj`](clojure-codegen-runtime-00_types_c), [`gc_finalize`](clojure-codegen-runtime-10_gc_c), [`gc_type_needs_finalizer`](clojure-codegen-runtime-10_gc_c)  

### `cljn_const_register`

**c function** · `extern` · [lines 347–351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L347-L351)

```c
void cljn_const_register(Value id, Value v)
```

Store `v` in the permanent constant cache at raw index `id`.

ABI: CONST_MAX must match CONST_CACHE_MAX in clojure-codegen/src/constants.rs.
GC: does not allocate; the value becomes a root at the next collection.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L391))  
**Exercised by tests** (1): `test_const_cache_keeps_sparse_registered_constants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L691](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L691))  

### `gc_mark_consts`

**c function** · `static` · [lines 355–362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L355-L362)

```c
static void gc_mark_consts(void)
```

Mark the registered constants. Slot ids are reserved at compile time by every
site of the program, so the range is sparse: empty slots are skipped inline
instead of calling gc_mark for each (#480). Marking stays in slot order.

**Used by** (1): `gc_collect` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L399))  
**Calls** (1): [`gc_mark`](clojure-codegen-runtime-10_gc_c)  

### `cljn_global_set`

**c function** · `extern` · [lines 377–382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L377-L382)

```c
Value cljn_global_set(Value idx, Value v)
```

Store `v` in global slot `idx` (raw index) and return it.

ABI: GLOBALS_MAX must match GLOBALS_MAX in clojure-codegen/src/lib.rs; idx is a
raw index, not a tagged fixnum.
GC: does not allocate; `v` becomes a permanent root at the next collection.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L585](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L585))  

### `cljn_global_get`

**c function** · `extern` · [lines 384–384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L384)

```c
Value cljn_global_get(Value idx)
```

Read global slot `idx` (raw index).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L584](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L584))  

### `gc_mark_globals`

**c function** · `static` · [lines 385–387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L385-L387)

```c
static void gc_mark_globals(void)
```

*undocumented.*

**Used by** (1): `gc_collect` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L402))  
**Calls** (1): [`gc_mark`](clojure-codegen-runtime-10_gc_c)  

### `gc_collect`

**c function** · `static` · [lines 394–407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L394-L407)

```c
static void gc_collect(void)
```

static void gc_mark_print_hook(void);   /* fwd

**Used by** (5): `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L58)), `maybe_gc` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L125)), `gc_collect_at_phase_boundary` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L135)), `obj_alloc` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L142)), `cljn_gc_force` in [120_test_introspection.c](clojure-codegen-runtime-120_test_introspection_c) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/120_test_introspection.c#L11))  
**Calls** (10): [`gc_mark_exceptions`](clojure-codegen-runtime-100_exceptions_c), [`gc_mark`](clojure-codegen-runtime-10_gc_c), [`gc_mark_consts`](clojure-codegen-runtime-10_gc_c), [`gc_mark_globals`](clojure-codegen-runtime-10_gc_c), [`gc_sweep`](clojure-codegen-runtime-10_gc_c), [`gc_mark_multi`](clojure-codegen-runtime-110_multimethods_c), [`kw_intern_sweep`](clojure-codegen-runtime-20_values_and_functions_c), [`gc_mark_method_table`](clojure-codegen-runtime-60_records_and_dispatch_c), [`gc_mark_dynvars`](clojure-codegen-runtime-85_writers_c), [`gc_mark_print_hook`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (1): `test_const_cache_keeps_sparse_registered_constants` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L695](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L695))
