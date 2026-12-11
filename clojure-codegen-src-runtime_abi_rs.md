# `src/compiler/clojure-codegen/src/runtime_abi.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [runtime_abi.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs) · **Language:** Rust · **Lines:** 646 · **Functions:** 1 (1 documented)

## Overview

Cranelift import declarations for the C runtime ABI: one `Runtime`
field per `cljn_*` entry point, declared once per compiled object by
`declare_runtime`. Signatures here must match the corresponding
`runtime/*.c` definitions exactly; nothing in this module changes them.

## At a glance

- **Defines:** 1 fn, 1 struct
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (4)
- **Depends on:** [130_io.c](clojure-codegen-runtime-130_io_c) (53), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (48), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (17), [85_writers.c](clojure-codegen-runtime-85_writers_c) (16), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (13), [160_server.c](clojure-codegen-runtime-160_server_c) (9), [90_print.c](clojure-codegen-runtime-90_print_c) (9), [95_strings.c](clojure-codegen-runtime-95_strings_c) (9), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (7), [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) (6), [70_transients.c](clojure-codegen-runtime-70_transients_c) (5), [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) (5) and 10 more files

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L11) | struct | `Runtime` | Cranelift imports for the C runtime ABI. |
| [276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L276) | fn | `declare_runtime` | Declares every imported runtime function and data symbol in `m` and returns their ids. |

## Items

### `Runtime`

**struct** · `pub(crate)` · [lines 11–260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L11-L260)

```rust
pub(crate) struct Runtime
```

Cranelift imports for the C runtime ABI.

**Used by** (4): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L78)), `FnGen` in [lib.rs](clojure-codegen-src-lib_rs) ([L458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L458)), `new` in [lib.rs](clojure-codegen-src-lib_rs) ([L496](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L496)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L276))  

| Member | Description |
| --- | --- |
| `add` | — |
| `sub` | — |
| `mul` | — |
| `quot` | — |
| `mod_` | — |
| `lt` | — |
| `le` | — |
| `gt` | — |
| `ge` | — |
| `max2` | ABI: `cljn_max2` in runtime/80_core_operations.c, the non-fixnum path of `(max a b)` (#471). |
| `min2` | ABI: `cljn_min2` in runtime/80_core_operations.c, the non-fixnum path of `(min a b)` (#471). |
| `eq` | — |
| `cons` | — |
| `str_concat` | — |
| `inc` | — |
| `dec` | — |
| `not_` | — |
| `nilp` | — |
| `emptyp` | — |
| `first` | — |
| `rest` | — |
| `count` | — |
| `to_str` | — |
| `empty` | — |
| `str_from` | — |
| `truthy` | — |
| `print` | — |
| `pr` | — |
| `print_space` | — |
| `print_newline` | — |
| `out_check` | — |
| `out_newline` | — |
| `gc_enter` | — |
| `gc_stack_data` | — |
| `gc_sp_data` | — |
| `const_cache_data` | — |
| `const_register` | — |
| `make_fn` | — |
| `set_free` | — |
| `fn_free` | — |
| `fn_code` | — |
| `as_fn` | — |
| `check_arity` | — |
| `collect_rest` | — |
| `spread_args` | — |
| `kw` | — |
| `sym` | — |
| `symbolp` | — |
| `seqp` | — |
| `str_index_of` | — |
| `str_starts_with` | — |
| `str_ends_with` | — |
| `str_replace` | — |
| `str_upper` | — |
| `str_lower` | — |
| `str_trim` | — |
| `str_sub` | — |
| `str_capitalize` | — |
| `keyword` | — |
| `keyword2` | — |
| `fnp` | — |
| `sortedp` | — |
| `setp` | — |
| `satisfies` | — |
| `identical` | — |
| `gensym_next` | — |
| `sb_new` | — |
| `sb_append` | — |
| `sb_to_string` | — |
| `sb_length` | — |
| `sb_capacity` | — |
| `sbp` | — |
| `host_object_new` | — |
| `host_object_class` | — |
| `host_object_slot` | — |
| `host_object_set` | — |
| `jvm` | — |
| `regex_compile` | — |
| `regex_find` | — |
| `regex_matches` | — |
| `regex_slice` | — |
| `regex_next` | — |
| `print_set_hook` | — |
| `print_native` | — |
| `ref_new` | — |
| `ref_get` | — |
| `ref_put` | — |
| `ref_kind` | — |
| `symbol` | — |
| `symbol2` | — |
| `name` | — |
| `namespace` | — |
| `vec_empty` | — |
| `vec_conj` | — |
| `vec_of` | `cljn_vec_of(items, n)`: a vector of `n <= 32` rooted items (#654). |
| `set_alloc` | — |
| `set_add` | — |
| `map_alloc` | — |
| `map_set` | — |
| `p_get` | — |
| `p_get_or` | — |
| `p_nth` | — |
| `p_nth_or` | — |
| `p_assoc` | — |
| `p_dissoc` | — |
| `p_contains` | — |
| `p_keys` | — |
| `p_vals` | — |
| `p_conj` | — |
| `sorted_map_empty` | — |
| `sorted_set_empty` | — |
| `sorted_assoc` | — |
| `compare` | — |
| `try_` | — |
| `throw_` | — |
| `multi_register` | — |
| `multi_call` | — |
| `slurp` | — |
| `spit` | — |
| `file_exists` | — |
| `getenv` | — |
| `with_out_str` | — |
| `var_get` | — |
| `with_binding` | — |
| `read_line` | — |
| `string_reader` | — |
| `string_writer` | — |
| `writer_to_string` | — |
| `stream_closed` | — |
| `reader_p` | — |
| `writer_p` | — |
| `read_char_from` | — |
| `read_line_from` | — |
| `unread_char_to` | — |
| `write_to` | — |
| `flush_writer` | — |
| `closeable_p` | — |
| `char_of` | — |
| `int_of` | — |
| `charp` | — |
| `read_char` | — |
| `path_join` | — |
| `file_name` | — |
| `parent` | — |
| `bytes` | — |
| `bytes_to_string` | — |
| `bget` | — |
| `bset` | — |
| `bytes_of_vec` | — |
| `bytes_to_vec` | — |
| `valid_utf8` | — |
| `byte_input_stream` | — |
| `byte_output_stream` | — |
| `read_bytes` | — |
| `write_bytes` | — |
| `output_bytes` | — |
| `read_block` | — |
| `byte_input_p` | — |
| `byte_output_p` | — |
| `seek_file` | — |
| `truncate_file` | — |
| `position_file` | — |
| `file_reader_p` | — |
| `file_writer_p` | — |
| `create_symlink` | — |
| `read_link` | — |
| `native_symlink_p` | — |
| `path_absolute` | — |
| `path_normalize` | — |
| `real_path` | — |
| `process_cwd` | — |
| `process_environment` | — |
| `process_stop_handler` | — |
| `process_stop_requested` | — |
| `slurp_bytes` | — |
| `spit_bytes` | — |
| `read_string` | — |
| `read_from` | — |
| `reader_eof` | — |
| `set_args` | — |
| `writer_open` | — |
| `reader_open` | — |
| `close` | — |
| `flush` | — |
| `mkdir` | — |
| `mkdirs` | — |
| `list_dir` | — |
| `delete_file` | — |
| `rename` | — |
| `directoryp` | — |
| `filep` | — |
| `file_size` | — |
| `file_modified` | — |
| `global_get` | — |
| `global_set` | — |
| `div` | — |
| `floatp` | — |
| `double_of` | — |
| `unchecked_byte` | — |
| `stringp` | — |
| `intp` | — |
| `keywordp` | — |
| `vectorp` | — |
| `bytesp` | — |
| `str_split` | — |
| `parse_http_request` | — |
| `serialize_http_response` | — |
| `http_server_open` | — |
| `http_server_open_host` | — |
| `http_server_port` | — |
| `http_server_accept` | — |
| `http_server_respond` | — |
| `http_server_close` | — |
| `http_server_stop` | — |
| `float_from_bits` | — |
| `transient` | — |
| `persistent_bang` | — |
| `conj_bang` | — |
| `assoc_bang` | — |
| `dissoc_bang` | — |
| `make_record` | — |
| `type_key` | — |
| `class_code` | — |
| `class_isa` | — |
| `register_method` | — |
| `lookup_protocol` | — |
| `no_method` | — |

### `declare_runtime`

**fn** · `pub(crate)` · [lines 276–645](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L276-L645)

```rust
pub(crate) fn declare_runtime(m: &mut ObjectModule, ptr: types::Type) -> Runtime
```

Declares every imported runtime function and data symbol in `m` and returns
their ids.

Each declaration fixes the Cranelift signature of a `cljn_*` C function, and
the `gc_stack`/`gc_sp`/constant-cache data symbols that generated code reads
directly.

ABI: every signature must match the C definition in `runtime/`; a mismatch is
not detected at link time and corrupts arguments at run time.

#### Panics

Panics if the module rejects a declaration, which only happens for a
duplicate name with a different signature.

**Used by** (1): `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L210))  
**Calls** (225): [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`cljn_try`](clojure-codegen-runtime-100_exceptions_c), [`cljn_class_code`](clojure-codegen-runtime-105_class_hierarchy_c), [`cljn_class_isa`](clojure-codegen-runtime-105_class_hierarchy_c), [`cljn_const_register`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_enter`](clojure-codegen-runtime-10_gc_c), [`cljn_global_get`](clojure-codegen-runtime-10_gc_c), [`cljn_global_set`](clojure-codegen-runtime-10_gc_c), [`cljn_multi_call`](clojure-codegen-runtime-110_multimethods_c), [`cljn_multi_register`](clojure-codegen-runtime-110_multimethods_c), [`cljn_bget`](clojure-codegen-runtime-130_io_c), [`cljn_byte_input_p`](clojure-codegen-runtime-130_io_c), [`cljn_byte_input_stream`](clojure-codegen-runtime-130_io_c), [`cljn_byte_output_p`](clojure-codegen-runtime-130_io_c), [`cljn_byte_output_stream`](clojure-codegen-runtime-130_io_c), [`cljn_bytes`](clojure-codegen-runtime-130_io_c), [`cljn_bytes_of_vec`](clojure-codegen-runtime-130_io_c), [`cljn_bytes_to_string`](clojure-codegen-runtime-130_io_c), [`cljn_bytes_to_vec`](clojure-codegen-runtime-130_io_c), [`cljn_close`](clojure-codegen-runtime-130_io_c) and 205 more
