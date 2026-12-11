# `src/compiler/clojure-codegen/runtime/20_values_and_functions.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [20_values_and_functions.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c) · **Language:** C · **Lines:** 373 · **Functions:** 26 (26 documented)

## Overview

Scalar constructors, cons cells, first-class functions, and call ABI.

ABI: callable entries receive `(self, argc, argv)` and return a tagged Value.
Counts and indices passed to helpers are raw machine integers unless stated.
GC: generated callers root heap-capable arguments before allocating helpers.

## At a glance

- **Defines:** 26 c function, 1 struct
- **Entry points** (public or exported): `cljn_str_from`, `cljn_empty`, `cljn_cons`, `cljn_make_fn`, `cljn_fn_set_free`, `cljn_fn_free`, `cljn_fn_code`, `cljn_as_fn`, `cljn_argv`, `cljn_check_arity`, `cljn_check_arity_min`, `cljn_collect_rest`, `cljn_spread_args`, `cljn_sym`, `cljn_kw`
- **Used by:** [130_io.c](clojure-codegen-runtime-130_io_c) (15), [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (13), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (8), [95_strings.c](clojure-codegen-runtime-95_strings_c) (7), [150_http.c](clojure-codegen-runtime-150_http_c) (6), [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) (4), [140_reader.c](clojure-codegen-runtime-140_reader_c) (4), [85_writers.c](clojure-codegen-runtime-85_writers_c) (4), [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) (3), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (3), [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) (3), [10_gc.c](clojure-codegen-runtime-10_gc_c) (2) and 7 more files
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (19), [00_types.c](clojure-codegen-runtime-00_types_c) (15), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (3), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (3), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (3), [30_vector.c](clojure-codegen-runtime-30_vector_c) (1), [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) (1), [95_strings.c](clojure-codegen-runtime-95_strings_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (42), [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (32), [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) (3), [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) (3), [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) (2), [edn_read_fuzz.c](clojure-codegen-tests-fuzz-edn_read_fuzz_c) (1), [http_parse_fuzz.c](clojure-codegen-tests-fuzz-http_parse_fuzz_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L11) | c function | `cljn_str_from` | Allocate and copy `len` raw UTF-8 bytes into a runtime string. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L19) | c function | `cljn_empty` | Return the immediate empty-list sentinel; does not allocate. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L26) | c function | `cons_tail_needs_seq` | Whether `t` is a seqable collection that `cons` must turn into a seq (#287). |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L39) | c function | `cons_seq_of` | The seq of a vector, set, sorted collection, string (#216) or map or record (#316) `coll` as cons cells, or EMPTY. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L58) | c function | `cljn_cons` | Allocate a cons cell from already-rooted head and tail Values. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L72) | c function | `cljn_make_fn` | Allocate a function object with raw code/arity/count and NIL capture slots. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L82) | c function | `cljn_fn_set_free` | Store captured Value `v` at raw index `i`; does not allocate. |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L84) | c function | `cljn_fn_free` | Return a captured Value from raw index `i`; does not allocate. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L86) | c function | `cljn_fn_code` | Return the raw native entry address carried by a function object. |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L93) | c function | `lookup_check_arity` | Exit through the fatal path unless a key or collection call passes 1 to `max` arguments, as the JVM's IFn implementations accept. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L108) | c function | `lookup_invoke` | Entry of a callable wrapper (#317), with the uniform (self, argc, argv) convention: calls the target in freev[0] as Clojure's IFn does. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L129) | c function | `lookup_callable` | Whether `f` is a keyword, symbol, map, set or vector, the non-function values the JVM can call (records are not callable there either). |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L147) | c function | `cljn_as_fn` | Return the function object that calls `f`: `f` itself when it is one, or a fresh wrapper whose entry is lookup_invoke for a keyword, symbol, map, set or vector… |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L160) | c function | `cljn_argv` | Return a raw pointer to `argc` arguments at the shadow-stack top. |
| [164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L164) | c function | `cljn_check_arity` | Validate exact raw argument count; emits a Portuguese fatal diagnostic. |
| [172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L172) | c function | `cljn_check_arity_min` | Validate minimum raw argument count; emits a Portuguese fatal diagnostic. |
| [181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L181) | c function | `cljn_collect_rest` | Materialize argv[nfixed..argc) as a list for a rest parameter, or nil when there are no rest arguments, as on the JVM (#275). |
| [200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L200) | c function | `cljn_spread_args` | Push `coll` elements after fixed arguments and return total raw argc. |
| [254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L254) | c function | `sym_from_parts` | Allocate a symbol whose text is `ns` + "/" + `name`, or `name` when `ns_len` is 0. |
| [272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L272) | c function | `cljn_sym` | Allocate a symbol from `len` raw UTF-8 bytes of its `ns/name` text. |
| [287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L287) | struct | `KwTable` | Open-addressing keyword table with linear probing. |
| [298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L298) | c function | `kw_intern_find` | The live keyword whose text is `p[0..len)`, or 0 when none exists. |
| [311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L311) | c function | `kw_table_place` | Put `k`, whose text is absent, in the first NULL or tombstone slot of its probe. |
| [319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L319) | c function | `kw_table_rebuild` | Rebuild the table at a capacity sized for the live keywords plus room to grow, dropping tombstones. |
| [334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L334) | c function | `kw_intern_insert` | Add the new keyword `k`, whose text is absent from the table. |
| [345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L345) | c function | `kw_intern_sweep` | Tombstone the entries of keywords left unmarked by the current collection. |
| [363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L363) | c function | `cljn_kw` | Return the keyword whose text is the `len` raw UTF-8 bytes at `p`, creating and interning it on first use (#478). |

## Items

### `cljn_str_from`

**c function** · `extern` · [lines 11–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L11-L17)

```c
Value cljn_str_from(const char *p, long len)
```

Allocate and copy `len` raw UTF-8 bytes into a runtime string. O(len).

**Used by** (39): `jb_throw` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L127)), `jb_to_native` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L352)), `io_throw` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L45)), `cljn_slurp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L75)), `cljn_getenv` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L112)), `cljn_process_cwd` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L125)), `cljn_process_environment` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L137)), `cljn_list_dir` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L210)), `cljn_bytes_to_string` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L299)), `cljn_read_block` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L448)), `cljn_file_name` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L534](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L534)), `cljn_parent` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L545)) and 27 more  
**Calls** (3): [`Str`](clojure-codegen-runtime-00_types_c), [`str_obj_alloc`](clojure-codegen-runtime-10_gc_c), [`str_join_surrogates`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (36): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L20)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L158)), `test_mutable_references` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L428)), `test_keywords_and_substrings` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L479](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L479)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L519)), `test_jvm_handle_tests_without_bridge` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L638](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L638)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L668](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L668)), `parse_one` in [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L20)), `main` in [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L85)), `str_value` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L113)), `test_prefixes_compile_or_fail_cleanly` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L237)), `test_limits_are_errors` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L258)) and 24 more  

### `cljn_empty`

**c function** · `extern` · [lines 19–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L19)

```c
Value cljn_empty(void)
```

Return the immediate empty-list sentinel; does not allocate.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L355))  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L38)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L194))  

### `cons_tail_needs_seq`

**c function** · `static` · [lines 26–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L26-L30)

```c
static int cons_tail_needs_seq(Value t)
```

Whether `t` is a seqable collection that `cons` must turn into a seq (#287).

**Used by** (1): `cljn_cons` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L59))  
**Calls** (1): [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cons_seq_of`

**c function** · `static` · [lines 39–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L39-L50)

```c
static Value cons_seq_of(Value coll)
```

The seq of a vector, set, sorted collection, string (#216) or map or record
(#316) `coll` as cons cells, or EMPTY.

GC: `coll` must be rooted by the caller; the head is rooted while the rest is
materialized. Allocates O(n) cells (#287).

**Used by** (1): `cljn_cons` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L60))  
**Calls** (6): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_count`](clojure-codegen-runtime-80_core_operations_c), [`cljn_first`](clojure-codegen-runtime-80_core_operations_c), [`cljn_rest`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_cons`

**c function** · `extern` · [lines 58–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L58-L69)

```c
Value cljn_cons(Value h, Value t)
```

Allocate a cons cell from already-rooted head and tail Values. O(1) for list,
nil or empty tails; a vector, set or sorted-collection tail is first turned
into its seq, as on the JVM, so traversal never stops at it (#287); so is a
string (its characters, #216) and a map or record (its entries, #316).

**Used by** (13): `rs_list` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L294)), `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L23)), `cons_seq_of` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L47)), `cljn_collect_rest` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L190)), `hmap_cons_item` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L222)), `cljn_map_keys` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L505)), `cljn_map_vals` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L548)), `tn_walk_desc` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L157)), `cljn_conj` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L184)), `bytes_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L372)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L454)), `str_cons_char` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L132)) and 1 more  
**Calls** (6): [`Cons`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`cons_seq_of`](clojure-codegen-runtime-20_values_and_functions_c), [`cons_tail_needs_seq`](clojure-codegen-runtime-20_values_and_functions_c)  
**Exercised by tests** (4): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L39)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L197)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L458)), `test_gc_marks_cycles_and_reclaims_them` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L203))  

### `cljn_make_fn`

**c function** · `extern` · [lines 72–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L72-L80)

```c
Value cljn_make_fn(Value code, Value arity, Value nfree)
```

Allocate a function object with raw code/arity/count and NIL capture slots.

**Used by** (2): `cljn_as_fn` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L154)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L409))  
**Calls** (1): [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (4): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L74)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L378)), `test_exception_unwind_restores_runtime_state` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L416)), `test_throwing_catch_runs_finally` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1127))  

### `cljn_fn_set_free`

**c function** · `extern` · [lines 82–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L82)

```c
void cljn_fn_set_free(Value fn, Value i, Value v)
```

Store captured Value `v` at raw index `i`; does not allocate.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L410))  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L75)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L380))  

### `cljn_fn_free`

**c function** · `extern` · [lines 84–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L84)

```c
Value cljn_fn_free(Value fn, Value i)
```

Return a captured Value from raw index `i`; does not allocate.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L411))  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L76)), `captured_adder` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L360)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L381))  

### `cljn_fn_code`

**c function** · `extern` · [lines 86–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L86)

```c
Value cljn_fn_code(Value fn)
```

Return the raw native entry address carried by a function object.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L412))  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L77)), `test_functions_protocols_and_multimethods` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L382)), `call_entry` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L586](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L586))  

### `lookup_check_arity`

**c function** · `static` · [lines 93–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L93-L99)

```c
static void lookup_check_arity(int64_t argc, int64_t max)
```

Exit through the fatal path unless a key or collection call passes 1 to `max`
arguments, as the JVM's IFn implementations accept.

**Used by** (1): `lookup_invoke` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L112))  

### `lookup_invoke`

**c function** · `static` · [lines 108–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L108-L125)

```c
static Value lookup_invoke(Value self, int64_t argc, Value *argv)
```

Entry of a callable wrapper (#317), with the uniform (self, argc, argv)
convention: calls the target in freev[0] as Clojure's IFn does. A keyword or
symbol looks itself up in its argument and a map looks its argument up, both
with an optional not-found; a set returns the member or nil; a vector indexes
with `nth`, whose bounds error is fatal. Does not allocate; wrong arity is fatal.

**Calls** (5): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`lookup_check_arity`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_get`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_get_or`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `lookup_callable`

**c function** · `static` · [lines 129–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L129-L136)

```c
static int lookup_callable(Value f)
```

Whether `f` is a keyword, symbol, map, set or vector, the non-function values
the JVM can call (records are not callable there either). Pure.

**Used by** (2): `cljn_multi_register` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L24)), `cljn_as_fn` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L151))  
**Calls** (1): [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_as_fn`

**c function** · `extern` · [lines 147–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L147-L157)

```c
Value cljn_as_fn(Value f)
```

Return the function object that calls `f`: `f` itself when it is one, or a
fresh wrapper whose entry is lookup_invoke for a keyword, symbol, map, set or
vector (#317). Other values exit through the fatal path.
GC: `f` must be rooted by the caller. The wrapper is not rooted: generated code
calls it before any further allocation, and lookup_invoke does not allocate.
ABI: counterpart `as_fn` in clojure-codegen/src/runtime_abi.rs; replaces the
former void check `cljn_check_fn`. O(1); allocates only for non-functions.

**Used by** (2): `cljn_multi_register` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L24)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L413](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L413))  
**Calls** (4): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_make_fn`](clojure-codegen-runtime-20_values_and_functions_c), [`lookup_callable`](clojure-codegen-runtime-20_values_and_functions_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L34)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L599](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L599))  

### `cljn_argv`

**c function** · `extern` · [lines 160–162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L160-L162)

```c
Value cljn_argv(Value argc)
```

Return a raw pointer to `argc` arguments at the shadow-stack top.

### `cljn_check_arity`

**c function** · `extern` · [lines 164–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L164-L170)

```c
void cljn_check_arity(Value argc, Value expected)
```

Validate exact raw argument count; emits a Portuguese fatal diagnostic.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L414))  
**Exercised by tests** (2): `(top level)` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L15)), `main` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L33))  

### `cljn_check_arity_min`

**c function** · `extern` · [lines 172–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L172-L178)

```c
void cljn_check_arity_min(Value argc, Value minv)
```

Validate minimum raw argument count; emits a Portuguese fatal diagnostic.

### `cljn_collect_rest`

**c function** · `extern` · [lines 181–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L181-L195)

```c
Value cljn_collect_rest(Value argc, Value argv, Value nfixed)
```

Materialize argv[nfixed..argc) as a list for a rest parameter, or nil when
there are no rest arguments, as on the JVM (#275). O(argc).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L415))  
**Calls** (3): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c)  

### `cljn_spread_args`

**c function** · `extern` · [lines 200–222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L200-L222)

```c
Value cljn_spread_args(Value fixed_argc, Value coll)
```

Push `coll` elements after fixed arguments and return total raw argc.
GC: `coll` is rooted by the caller; pushed elements become argument roots.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L416))  
**Calls** (10): [`Cons`](clojure-codegen-runtime-00_types_c), [`HMap`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`Sorted`](clojure-codegen-runtime-00_types_c), [`Vec`](clojure-codegen-runtime-00_types_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`pv_nth`](clojure-codegen-runtime-30_vector_c), [`hnode_push_keys`](clojure-codegen-runtime-40_hash_collections_c), [`tn_push_spread`](clojure-codegen-runtime-50_sorted_collections_c)  

### `sym_from_parts`

**c function** · `static` · [lines 254–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L254-L265)

```c
static Value sym_from_parts(const char *ns, size_t ns_len, const char *name, size_t name_len)
```

Allocate a symbol whose text is `ns` + "/" + `name`, or `name` when `ns_len` is 0.

Inputs are raw byte ranges, not Values, so they need no rooting; the caller
keeps their owners alive. May allocate; allocation failure is fatal.
ABI: counterpart of cljn_sym for qualified construction. O(ns_len + name_len).

**Used by** (2): `cljn_sym` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L272)), `cljn_symbol2` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L583](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L583))  
**Calls** (2): [`Str`](clojure-codegen-runtime-00_types_c), [`str_obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `cljn_sym`

**c function** · `extern` · [lines 272–272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L272)

```c
Value cljn_sym(const char *p, long len)
```

Allocate a symbol from `len` raw UTF-8 bytes of its `ns/name` text. O(len).

ABI: counterpart `sym` in clojure-codegen/src/runtime_abi.rs (ptr, len).
GC: `p` points to static object data, so no Value input needs rooting.

**Used by** (2): `cljn_symbol` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L569](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L569)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L418))  
**Calls** (1): [`sym_from_parts`](clojure-codegen-runtime-20_values_and_functions_c)  
**Exercised by tests** (6): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L24)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L276)), `test_short_text_is_stored_inline` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1033](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1033)), `host_object_from` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1156)), `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1276)), `test_var_prints_its_qualified_name` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1401))  

### `KwTable`

**struct** · [lines 287–292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L287-L292)

```c
typedef struct { … } KwTable;
```

Open-addressing keyword table with linear probing. A slot is NULL (empty),
KW_TOMBSTONE (removed) or a live keyword object.

**Used by** (1): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L293))  
**Calls** (1): [`Str`](clojure-codegen-runtime-00_types_c)  

### `kw_intern_find`

**c function** · `static` · [lines 298–309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L298-L309)

```c
static Value kw_intern_find(const char *p, size_t len)
```

The live keyword whose text is `p[0..len)`, or 0 when none exists. Does not
allocate, so it serves lookups that must not create keywords. O(len) expected.

**Used by** (2): `http_get_named` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L236)), `cljn_kw` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L365))  
**Calls** (2): [`Str`](clojure-codegen-runtime-00_types_c), [`hash_bytes`](clojure-codegen-runtime-40_hash_collections_c)  
**Exercised by tests** (2): `test_keywords_are_interned_weakly` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L983](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L983)), `test_keyword_table_reuses_collected_slots` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1003](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1003))  

### `kw_table_place`

**c function** · `static` · [lines 311–316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L311-L316)

```c
static void kw_table_place(Str **slots, size_t cap, Str *k)
```

Put `k`, whose text is absent, in the first NULL or tombstone slot of its probe.

**Used by** (1): `kw_table_rebuild` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L326))  
**Calls** (1): [`Str`](clojure-codegen-runtime-00_types_c)  

### `kw_table_rebuild`

**c function** · `static` · [lines 319–332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L319-L332)

```c
static void kw_table_rebuild(void)
```

Rebuild the table at a capacity sized for the live keywords plus room to grow,
dropping tombstones. The capacity can shrink after keywords die. Fatal on OOM.

**Used by** (1): `kw_intern_insert` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L335))  
**Calls** (3): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`kw_table_place`](clojure-codegen-runtime-20_values_and_functions_c)  

### `kw_intern_insert`

**c function** · `static` · [lines 334–342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L334-L342)

```c
static void kw_intern_insert(Str *k)
```

Add the new keyword `k`, whose text is absent from the table. Does not collect.

**Used by** (1): `cljn_kw` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L370))  
**Calls** (2): [`Str`](clojure-codegen-runtime-00_types_c), [`kw_table_rebuild`](clojure-codegen-runtime-20_values_and_functions_c)  

### `kw_intern_sweep`

**c function** · `static` · [lines 345–353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L345-L353)

```c
static void kw_intern_sweep(void)
```

Tombstone the entries of keywords left unmarked by the current collection.
GC: called by gc_collect after marking and before gc_sweep frees them. O(cap).

**Used by** (2): `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L59)), `gc_collect` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L438))  
**Calls** (1): [`Str`](clojure-codegen-runtime-00_types_c)  

### `cljn_kw`

**c function** · `extern` · [lines 363–372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L363-L372)

```c
Value cljn_kw(const char *p, long len)
```

Return the keyword whose text is the `len` raw UTF-8 bytes at `p`, creating
and interning it on first use (#478). Expected O(len).

ABI: counterpart `kw` in clojure-codegen/src/runtime_abi.rs (ptr, len).
GC: may collect before copying, so `p` must be static data or text of a rooted
object. Ownership: text up to STR_INLINE_MAX bytes lives in the keyword, longer
text in a buffer that gc_sweep frees with it (#223, #479).

**Used by** (16): `jb_throw` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L126)), `multi_ambiguous` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L49)), `multi_fallback` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L97)), `io_throw` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L40)), `cljn_out_check` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L157)), `rs_fail` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L29)), `rs_keyword` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L197)), `http_throw` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L28)), `cljn_parse_http_request` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L96)), `http_ser_throw` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L205)), `net_throw` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L92)), `cljn_keyword` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L603)) and 4 more  
**Calls** (5): [`Str`](clojure-codegen-runtime-00_types_c), [`str_obj_alloc`](clojure-codegen-runtime-10_gc_c), [`kw_intern_find`](clojure-codegen-runtime-20_values_and_functions_c), [`kw_intern_insert`](clojure-codegen-runtime-20_values_and_functions_c), [`hash_bytes`](clojure-codegen-runtime-40_hash_collections_c)  
**Exercised by tests** (18): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L23)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L286)), `test_keywords_and_substrings` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L485)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L577)), `test_callable_keys_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L593)), `test_protocol_fallbacks` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L708](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L708)), `main` in [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L84)), `http_test_response` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L90)), `test_http_response_render_has_exact_size` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L117)), `http_test_error_kind` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L798](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L798)), `http_test_header_throws` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L852](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L852)), `test_http_response_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L879](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L879)) and 6 more
