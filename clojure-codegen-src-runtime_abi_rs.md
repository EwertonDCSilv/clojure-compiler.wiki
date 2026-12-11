# `src/compiler/clojure-codegen/src/runtime_abi.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [runtime_abi.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs) · **Language:** Rust · **Lines:** 632 · **Functions:** 1 (0 documented)

## Overview

Cranelift import declarations for the C runtime ABI: one `Runtime`
field per `cljn_*` entry point, declared once per compiled object by
`declare_runtime`. Signatures here must match the corresponding
`runtime/*.c` definitions exactly; nothing in this module changes them.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L11) | struct | `Runtime` | Cranelift imports for the C runtime ABI. |
| [262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L262) | fn | `declare_runtime` | *undocumented* |

## Items

### `Runtime`

**struct** · `pub(crate)` · [lines 11–260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L11-L260)

```rust
pub(crate) struct Runtime
```

Cranelift imports for the C runtime ABI.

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

**fn** · `pub(crate)` · [lines 262–631](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L262-L631)

```rust
pub(crate) fn declare_runtime(m: &mut ObjectModule, ptr: types::Type) -> Runtime
```

*undocumented.*
