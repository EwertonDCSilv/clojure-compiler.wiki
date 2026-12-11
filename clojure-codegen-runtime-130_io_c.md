# `src/compiler/clojure-codegen/runtime/130_io.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [130_io.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c) · **Language:** C · **Lines:** 842 · **Functions:** 57 (57 documented)

## Overview

Synchronous native I/O and POSIX filesystem operations.

The frontend emits no syscalls or descriptors. This ABI owns text/binary file
access, paths, directories, environment lookup, file streams, close/flush,
output capture, and dynamic rebinding. OS failures become ex-data maps thrown
through cljn_throw and are therefore catchable by native try/catch.

Ownership: temporary C strings and I/O buffers are freed locally. FILE*
ownership transfers to Reader/Writer objects until close or GC sweep.

## At a glance

- **Defines:** 57 c function
- **Entry points** (public or exported): `cljn_slurp`, `cljn_spit`, `cljn_file_exists`, `cljn_getenv`, `cljn_process_cwd`, `cljn_process_environment`, `cljn_out_check`, `cljn_out_newline`, `cljn_mkdir`, `cljn_mkdirs`, `cljn_list_dir`, `cljn_delete_file`, `cljn_rename`, `cljn_directoryp`, `cljn_filep` and 38 more
- **Used by:** [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (53)
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (128), [00_types.c](clojure-codegen-runtime-00_types_c) (41), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (15), [85_writers.c](clojure-codegen-runtime-85_writers_c) (12), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (10), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (8), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (6), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (3), [30_vector.c](clojure-codegen-runtime-30_vector_c) (2), [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (5), [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L18) | c function | `io_cstr` | Copy a runtime string to a NUL-terminated buffer owned by the caller. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L26) | c function | `io_kind` | Map errno to the stable :kind category stored in I/O ex-data. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L36) | c function | `io_throw` | Build {:kind :operation :path :os-code :message} and throw it. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L53) | c function | `cljn_slurp` | Read a complete file in blocks and return a newly allocated runtime string. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L82) | c function | `cljn_spit` | Truncate/write string content to path and return NIL. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L98) | c function | `cljn_file_exists` | Return tagged boolean path existence; type errors are fatal. |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L107) | c function | `cljn_getenv` | Copy an environment value into a runtime string, or return NIL when absent. |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L120) | c function | `cljn_process_cwd` | Return the process working directory as a runtime string; throws structured I/O ex-data when getcwd fails (for example an unreadable path). |
| [130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L130) | c function | `cljn_process_environment` | Snapshot the process environment as an immutable map of name->value strings. |
| [152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L152) | c function | `cljn_out_check` | Throw {:kind :invalid-input} when the current *out* is a closed writer, so pr/prn/newline observe the same error contract as the cljn.io stream API. |
| [164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L164) | c function | `cljn_out_newline` | Write one newline to the current *out* after verifying it is open. |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L170) | c function | `cljn_mkdir` | Create one directory, throwing structured I/O ex-data on failure. |
| [180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L180) | c function | `cljn_mkdirs` | Create every missing path component like `mkdir -p`; EEXIST is accepted. |
| [199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L199) | c function | `cljn_list_dir` | Return a vector of directory entry names excluding "." and "..". |
| [217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L217) | c function | `cljn_delete_file` | Remove a file or empty directory and return NIL. |
| [227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L227) | c function | `cljn_rename` | Rename one filesystem entry and return NIL. |
| [238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L238) | c function | `cljn_directoryp` | Return tagged boolean indicating whether path names a directory. |
| [247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L247) | c function | `cljn_filep` | Return tagged boolean indicating whether path names a regular file. |
| [256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L256) | c function | `cljn_file_size` | Return the file size in bytes; throws structured I/O ex-data if stat fails. |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L267) | c function | `cljn_file_modified` | Return the last-modified time in whole seconds since the epoch. |
| [279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L279) | c function | `bytes_alloc` | Allocate a byte array and its owned external data buffer. |
| [286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L286) | c function | `cljn_bytes` | Copy a runtime string's UTF-8 bytes into a byte array. |
| [296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L296) | c function | `cljn_bytes_to_string` | Copy raw bytes to a runtime string without UTF-8 validation. |
| [305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L305) | c function | `cljn_bytes_of_vec` | Build a byte array from a vector of fixnums 0..255. |
| [322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L322) | c function | `cljn_bytes_to_vec` | Convert a byte array to a persistent vector of fixnums 0..255. |
| [337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L337) | c function | `cljn_valid_utf8` | Return TRUE when the byte array holds well-formed UTF-8, else FALSE. |
| [378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L378) | c function | `cljn_bget` | Return byte at tagged fixnum index as a fixnum from 0 through 255. |
| [388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L388) | c function | `cljn_byte_input_stream` | Byte input stream: a Reader cursor over a byte array. |
| [393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L393) | c function | `cljn_byte_output_stream` | Byte output stream: a Writer accumulating bytes in its growable buffer. |
| [396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L396) | c function | `cljn_read_bytes` | Read up to n bytes from a byte-input Reader into a new array, advancing the    cursor. |
| [413](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L413) | c function | `cljn_write_bytes` | Append a byte array to a byte-output Writer. |
| [421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L421) | c function | `cljn_output_bytes` | Return a copy of a byte-output Writer's accumulated bytes. |
| [432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L432) | c function | `cljn_read_block` | Read up to n items from a Reader: characters for text sources returned as a    string, or bytes for byte sources returned as a byte array. |
| [459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L459) | c function | `cljn_byte_input_p` | Predicate: value is a byte-input Reader. |
| [463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L463) | c function | `cljn_byte_output_p` | Predicate: value is a byte-output Writer. |
| [467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L467) | c function | `cljn_slurp_bytes` | Read a complete file in binary mode into a byte array. |
| [493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L493) | c function | `cljn_spit_bytes` | Write a byte array to a truncated binary file and return NIL. |
| [513](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L513) | c function | `cljn_path_join` | Join two paths textually with POSIX separator semantics. |
| [529](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L529) | c function | `cljn_file_name` | Return the textual final path component as a newly allocated string. |
| [537](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L537) | c function | `cljn_parent` | Return the textual parent path, or NIL when no separator exists. |
| [549](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L549) | c function | `cljn_writer` | Open a truncated binary FILE* and transfer ownership to a Writer object. |
| [567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L567) | c function | `cljn_reader` | Open a binary FILE* and transfer ownership to a Reader object. |
| [586](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L586) | c function | `cljn_close` | Idempotently close a Reader/Writer and mark it closed; closing releases any    file descriptor and gates further stream I/O. |
| [601](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L601) | c function | `cljn_flush` | Flush current *out* when it wraps stdout, stderr, or FILE*. |
| [612](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L612) | c function | `cljn_seek_file` | Seek a file reader to absolute byte offset n and sync the cursor. |
| [627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L627) | c function | `cljn_truncate_file` | Truncate a file writer to n bytes, flushing buffered output first. |
| [639](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L639) | c function | `cljn_position_file` | Return the current byte position of a file reader. |
| [649](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L649) | c function | `cljn_file_reader_p` | Predicate: value is a file-backed Reader. |
| [653](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L653) | c function | `cljn_file_writer_p` | Predicate: value is a file-backed Writer. |
| [665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L665) | c function | `cljn_create_symlink` | Create a symbolic link `linkpath` pointing at `target`. |
| [680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L680) | c function | `cljn_read_link` | Read a symbolic link's target as a runtime string; throws when not a link. |
| [693](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L693) | c function | `cljn_native_symlink_p` | Predicate: path names a symbolic link (lstat + S_ISLNK). |
| [705](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L705) | c function | `cljn_path_absolute` | Predicate: path string is absolute (leading '/'). |
| [717](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L717) | c function | `cljn_path_normalize` | Lexically normalize a path string: collapse "." and resolve ".." against the accumulated segments without touching the filesystem. |
| [770](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L770) | c function | `cljn_real_path` | Resolve a path to its canonical absolute form via realpath(3), following symlinks and requiring every component to exist. |
| [786](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L786) | c function | `cljn_with_out_str` | Invoke zero-arity thunk with *out* rebound to string capture. |
| [816](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L816) | c function | `cljn_with_binding` | Invoke thunk with dynamic Var `id` rebound to `nv`. |

## Items

### `io_cstr`

**c function** · `static` · [lines 18–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L18-L24)

```c
static char *io_cstr(Value s)
```

Copy a runtime string to a NUL-terminated buffer owned by the caller.

**Used by** (23): `cljn_slurp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L59)), `cljn_spit` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L85)), `cljn_file_exists` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L100)), `cljn_getenv` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L109)), `cljn_mkdir` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L172)), `cljn_mkdirs` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L182)), `cljn_list_dir` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L201)), `cljn_delete_file` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L219)), `cljn_rename` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L229)), `cljn_directoryp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L240)), `cljn_filep` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L249)), `cljn_file_size` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L258)) and 11 more  
**Calls** (2): [`Str`](clojure-codegen-runtime-00_types_c), [`xalloc`](clojure-codegen-runtime-10_gc_c)  

### `io_kind`

**c function** · `static` · [lines 26–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L26-L33)

```c
static const char *io_kind(int err)
```

Map errno to the stable :kind category stored in I/O ex-data.

**Used by** (17): `cljn_slurp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L62)), `cljn_spit` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L88)), `cljn_process_cwd` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L124)), `cljn_mkdir` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L176)), `cljn_mkdirs` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L187)), `cljn_list_dir` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L204)), `cljn_delete_file` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L223)), `cljn_rename` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L234)), `cljn_file_size` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L263)), `cljn_file_modified` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L274)), `cljn_slurp_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L473](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L473)), `cljn_spit_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L499)) and 5 more  

### `io_throw`

**c function** · `static` · [lines 36–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L36-L48)

```c
static void io_throw(const char *kind, const char *op, Value path, int err)
```

Build {:kind :operation :path :os-code :message} and throw it.
GC: path must be rooted by the caller. This function does not return.

**Used by** (17): `cljn_slurp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L62)), `cljn_spit` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L88)), `cljn_process_cwd` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L124)), `cljn_mkdir` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L176)), `cljn_mkdirs` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L187)), `cljn_list_dir` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L204)), `cljn_delete_file` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L223)), `cljn_rename` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L234)), `cljn_file_size` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L263)), `cljn_file_modified` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L274)), `cljn_slurp_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L473](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L473)), `cljn_spit_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L499)) and 5 more  
**Calls** (6): [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`maybe_gc`](clojure-codegen-runtime-10_gc_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c)  

### `cljn_slurp`

**c function** · `extern` · [lines 53–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L53-L79)

```c
Value cljn_slurp(Value path)
```

Read a complete file in blocks and return a newly allocated runtime string.
An embedded resource (a java.net.URL host object, #409) returns its content
string without I/O or allocation. Any other non-string argument is fatal.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L509))  
**Calls** (12): [`HostObject`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`xrealloc`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`host_url_p`](clojure-codegen-runtime-98_host_objects_c)  
**Exercised by tests** (1): `test_embedded_resource_slurps_its_content` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1307))  

### `cljn_spit`

**c function** · `extern` · [lines 82–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L82-L95)

```c
Value cljn_spit(Value path, Value content)
```

Truncate/write string content to path and return NIL.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L510](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L510))  
**Calls** (6): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c)  

### `cljn_file_exists`

**c function** · `extern` · [lines 98–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L98-L104)

```c
Value cljn_file_exists(Value path)
```

Return tagged boolean path existence; type errors are fatal.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L511](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L511))  
**Calls** (4): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_getenv`

**c function** · `extern` · [lines 107–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L107-L113)

```c
Value cljn_getenv(Value name)
```

Copy an environment value into a runtime string, or return NIL when absent.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L512))  
**Calls** (4): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  

### `cljn_process_cwd`

**c function** · `extern` · [lines 120–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L120-L126)

```c
Value cljn_process_cwd(void)
```

Return the process working directory as a runtime string; throws structured
I/O ex-data when getcwd fails (for example an unreadable path).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L576](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L576))  
**Calls** (3): [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  

### `cljn_process_environment`

**c function** · `extern` · [lines 130–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L130-L148)

```c
Value cljn_process_environment(void)
```

Snapshot the process environment as an immutable map of name->value strings.
GC: the accumulating map is rooted across each insertion.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L577))  
**Calls** (5): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_assoc`](clojure-codegen-runtime-40_hash_collections_c)  

### `cljn_out_check`

**c function** · `extern` · [lines 152–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L152-L161)

```c
void cljn_out_check(void)
```

Throw {:kind :invalid-input} when the current *out* is a closed writer, so
pr/prn/newline observe the same error contract as the cljn.io stream API.

**Used by** (3): `cljn_out_newline` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L165)), `cljn_flush` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L602](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L602)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L396))  
**Calls** (6): [`Writer`](clojure-codegen-runtime-00_types_c), [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c), [`dynvar_get`](clojure-codegen-runtime-85_writers_c)  

### `cljn_out_newline`

**c function** · `extern` · [lines 164–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L164-L167)

```c
void cljn_out_newline(void)
```

Write one newline to the current *out* after verifying it is open.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L397))  
**Calls** (3): [`cljn_out_check`](clojure-codegen-runtime-130_io_c), [`dynvar_get`](clojure-codegen-runtime-85_writers_c), [`writer_write`](clojure-codegen-runtime-85_writers_c)  

### `cljn_mkdir`

**c function** · `extern` · [lines 170–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L170-L178)

```c
Value cljn_mkdir(Value path)
```

Create one directory, throwing structured I/O ex-data on failure.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L589](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L589))  
**Calls** (5): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c)  

### `cljn_mkdirs`

**c function** · `extern` · [lines 180–197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L180-L197)

```c
Value cljn_mkdirs(Value path)
```

Create every missing path component like `mkdir -p`; EEXIST is accepted.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L590](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L590))  
**Calls** (5): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c)  

### `cljn_list_dir`

**c function** · `extern` · [lines 199–215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L199-L215)

```c
Value cljn_list_dir(Value path)
```

Return a vector of directory entry names excluding "." and "..".

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L591](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L591))  
**Calls** (8): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_conj`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `cljn_delete_file`

**c function** · `extern` · [lines 217–225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L217-L225)

```c
Value cljn_delete_file(Value path)
```

Remove a file or empty directory and return NIL.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L592](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L592))  
**Calls** (5): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c)  

### `cljn_rename`

**c function** · `extern` · [lines 227–236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L227-L236)

```c
Value cljn_rename(Value from, Value to)
```

Rename one filesystem entry and return NIL.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L593))  
**Calls** (5): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c)  

### `cljn_directoryp`

**c function** · `extern` · [lines 238–245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L238-L245)

```c
Value cljn_directoryp(Value path)
```

Return tagged boolean indicating whether path names a directory.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L594](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L594))  
**Calls** (4): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_filep`

**c function** · `extern` · [lines 247–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L247-L254)

```c
Value cljn_filep(Value path)
```

Return tagged boolean indicating whether path names a regular file.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L595))  
**Calls** (4): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_file_size`

**c function** · `extern` · [lines 256–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L256-L265)

```c
Value cljn_file_size(Value path)
```

Return the file size in bytes; throws structured I/O ex-data if stat fails.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L596](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L596))  
**Calls** (5): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c)  

### `cljn_file_modified`

**c function** · `extern` · [lines 267–276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L267-L276)

```c
Value cljn_file_modified(Value path)
```

Return the last-modified time in whole seconds since the epoch.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L597](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L597))  
**Calls** (5): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c)  

### `bytes_alloc`

**c function** · `static` · [lines 279–284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L279-L284)

```c
static Value bytes_alloc(int64_t n)
```

Allocate a byte array and its owned external data buffer.

**Used by** (5): `cljn_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L289)), `cljn_bytes_of_vec` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L309)), `cljn_read_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L406)), `cljn_output_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L425)), `cljn_slurp_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L486](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L486))  
**Calls** (3): [`Bytes`](clojure-codegen-runtime-00_types_c), [`gc_owned_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (2): `test_http_response_render_has_exact_size` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L120)), `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1286))  

### `cljn_bytes`

**c function** · `extern` · [lines 286–294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L286-L294)

```c
Value cljn_bytes(Value s)
```

Copy a runtime string's UTF-8 bytes into a byte array.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L545))  
**Calls** (7): [`Bytes`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`bytes_alloc`](clojure-codegen-runtime-130_io_c)  

### `cljn_bytes_to_string`

**c function** · `extern` · [lines 296–300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L296-L300)

```c
Value cljn_bytes_to_string(Value b)
```

Copy raw bytes to a runtime string without UTF-8 validation.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L546))  
**Calls** (4): [`Bytes`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  

### `cljn_bytes_of_vec`

**c function** · `extern` · [lines 305–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L305-L319)

```c
Value cljn_bytes_of_vec(Value v)
```

Build a byte array from a vector of fixnums 0..255.
   ABI: aborts on a non-vector, non-fixnum element, or out-of-range value; the
   compiled cljn.io/bytes wrapper validates first, so reaching those is an
   internal error. GC: roots the source vector across allocation.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L549](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L549))  
**Calls** (9): [`Bytes`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`bytes_alloc`](clojure-codegen-runtime-130_io_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L114)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L682](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L682))  

### `cljn_bytes_to_vec`

**c function** · `extern` · [lines 322–334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L322-L334)

```c
Value cljn_bytes_to_vec(Value b)
```

Convert a byte array to a persistent vector of fixnums 0..255.
   GC: roots the source and disables collection while conjoining.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L550](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L550))  
**Calls** (7): [`Bytes`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_conj`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `cljn_valid_utf8`

**c function** · `extern` · [lines 337–376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L337-L376)

```c
Value cljn_valid_utf8(Value b)
```

Return TRUE when the byte array holds well-formed UTF-8, else FALSE.
   Rejects overlong forms, surrogates, and out-of-range code points.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L551))  
**Calls** (3): [`Bytes`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_bget`

**c function** · `extern` · [lines 378–385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L378-L385)

```c
Value cljn_bget(Value b, Value i)
```

Return byte at tagged fixnum index as a fixnum from 0 through 255.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L547](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L547))  
**Calls** (4): [`Bytes`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L115)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L691](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L691))  

### `cljn_byte_input_stream`

**c function** · `extern` · [lines 388–391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L388-L391)

```c
Value cljn_byte_input_stream(Value b)
```

Byte input stream: a Reader cursor over a byte array.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L552))  
**Calls** (3): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`mk_reader`](clojure-codegen-runtime-85_writers_c)  
**Exercised by tests** (1): `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1286))  

### `cljn_byte_output_stream`

**c function** · `extern` · [lines 393–393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L393)

```c
Value cljn_byte_output_stream(void)
```

Byte output stream: a Writer accumulating bytes in its growable buffer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L556](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L556))  
**Calls** (1): [`mk_std_writer`](clojure-codegen-runtime-85_writers_c)  
**Exercised by tests** (1): `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1289))  

### `cljn_read_bytes`

**c function** · `extern` · [lines 396–411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L396-L411)

```c
Value cljn_read_bytes(Value rv, Value nv)
```

Read up to n bytes from a byte-input Reader into a new array, advancing the
   cursor. GC: roots the reader across allocation.

**Used by** (2): `cljn_read_block` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L438)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L559](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L559))  
**Calls** (8): [`Bytes`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`Reader`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`bytes_alloc`](clojure-codegen-runtime-130_io_c)  

### `cljn_write_bytes`

**c function** · `extern` · [lines 413–419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L413-L419)

```c
Value cljn_write_bytes(Value wv, Value b)
```

Append a byte array to a byte-output Writer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L560](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L560))  
**Calls** (4): [`Bytes`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`writer_write`](clojure-codegen-runtime-85_writers_c)  

### `cljn_output_bytes`

**c function** · `extern` · [lines 421–429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L421-L429)

```c
Value cljn_output_bytes(Value wv)
```

Return a copy of a byte-output Writer's accumulated bytes.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L561](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L561))  
**Calls** (7): [`Bytes`](clojure-codegen-runtime-00_types_c), [`Writer`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`bytes_alloc`](clojure-codegen-runtime-130_io_c)  

### `cljn_read_block`

**c function** · `extern` · [lines 432–457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L432-L457)

```c
Value cljn_read_block(Value rv, Value nv)
```

Read up to n items from a Reader: characters for text sources returned as a
   string, or bytes for byte sources returned as a byte array.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L562](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L562))  
**Calls** (9): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`Reader`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`cljn_read_bytes`](clojure-codegen-runtime-130_io_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`utf8_len`](clojure-codegen-runtime-85_writers_c)  

### `cljn_byte_input_p`

**c function** · `extern` · [lines 459–461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L459-L461)

```c
Value cljn_byte_input_p(Value x)
```

Predicate: value is a byte-input Reader.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L563](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L563))  
**Calls** (3): [`Reader`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_byte_output_p`

**c function** · `extern` · [lines 463–465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L463-L465)

```c
Value cljn_byte_output_p(Value x)
```

Predicate: value is a byte-output Writer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L564))  
**Calls** (3): [`Writer`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_slurp_bytes`

**c function** · `extern` · [lines 467–491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L467-L491)

```c
Value cljn_slurp_bytes(Value path)
```

Read a complete file in binary mode into a byte array.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L580](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L580))  
**Calls** (11): [`Bytes`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`xrealloc`](clojure-codegen-runtime-10_gc_c), [`bytes_alloc`](clojure-codegen-runtime-130_io_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c)  

### `cljn_spit_bytes`

**c function** · `extern` · [lines 493–506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L493-L506)

```c
Value cljn_spit_bytes(Value path, Value b)
```

Write a byte array to a truncated binary file and return NIL.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L581))  
**Calls** (6): [`Bytes`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c)  

### `cljn_path_join`

**c function** · `extern` · [lines 513–527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L513-L527)

```c
Value cljn_path_join(Value a, Value b)
```

Join two paths textually with POSIX separator semantics.

An absolute second operand wins. The result does not normalize `.` or `..`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L542))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`str_obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `cljn_file_name`

**c function** · `extern` · [lines 529–535](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L529-L535)

```c
Value cljn_file_name(Value p)
```

Return the textual final path component as a newly allocated string.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L543](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L543))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  

### `cljn_parent`

**c function** · `extern` · [lines 537–546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L537-L546)

```c
Value cljn_parent(Value p)
```

Return the textual parent path, or NIL when no separator exists.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L544))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  

### `cljn_writer`

**c function** · `extern` · [lines 549–565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L549-L565)

```c
Value cljn_writer(Value path)
```

Open a truncated binary FILE* and transfer ownership to a Writer object.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L586](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L586))  
**Calls** (9): [`Writer`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c)  

### `cljn_reader`

**c function** · `extern` · [lines 567–583](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L567-L583)

```c
Value cljn_reader(Value path)
```

Open a binary FILE* and transfer ownership to a Reader object.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L587](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L587))  
**Calls** (9): [`Reader`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c)  

### `cljn_close`

**c function** · `extern` · [lines 586–598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L586-L598)

```c
Value cljn_close(Value x)
```

Idempotently close a Reader/Writer and mark it closed; closing releases any
   file descriptor and gates further stream I/O. Non-streams are a no-op.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L588](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L588))  
**Calls** (3): [`Reader`](clojure-codegen-runtime-00_types_c), [`Writer`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_flush`

**c function** · `extern` · [lines 601–608](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L601-L608)

```c
Value cljn_flush(void)
```

Flush current *out* when it wraps stdout, stderr, or FILE*. A closed writer
raises :invalid-input, matching the pr/prn/newline stream contract.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L623](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L623))  
**Calls** (3): [`Writer`](clojure-codegen-runtime-00_types_c), [`cljn_out_check`](clojure-codegen-runtime-130_io_c), [`dynvar_get`](clojure-codegen-runtime-85_writers_c)  

### `cljn_seek_file`

**c function** · `extern` · [lines 612–620](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L612-L620)

```c
Value cljn_seek_file(Value rv, Value nv)
```

Seek a file reader to absolute byte offset n and sync the cursor. The compiled
   wrapper validates a non-negative offset and a file reader first.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L565))  
**Calls** (3): [`Reader`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_truncate_file`

**c function** · `extern` · [lines 627–637](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L627-L637)

```c
Value cljn_truncate_file(Value wv, Value nv)
```

Truncate a file writer to n bytes, flushing buffered output first.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L566](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L566))  
**Calls** (3): [`Writer`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_position_file`

**c function** · `extern` · [lines 639–647](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L639-L647)

```c
Value cljn_position_file(Value rv)
```

Return the current byte position of a file reader.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L567))  
**Calls** (3): [`Reader`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_file_reader_p`

**c function** · `extern` · [lines 649–651](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L649-L651)

```c
Value cljn_file_reader_p(Value x)
```

Predicate: value is a file-backed Reader.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L568](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L568))  
**Calls** (3): [`Reader`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_file_writer_p`

**c function** · `extern` · [lines 653–655](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L653-L655)

```c
Value cljn_file_writer_p(Value x)
```

Predicate: value is a file-backed Writer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L569](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L569))  
**Calls** (3): [`Writer`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_create_symlink`

**c function** · `extern` · [lines 665–678](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L665-L678)

```c
Value cljn_create_symlink(Value target, Value linkpath)
```

Create a symbolic link `linkpath` pointing at `target`. Throws structured I/O
   ex-data on failure (for example when the link path already exists).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L570))  
**Calls** (7): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c)  

### `cljn_read_link`

**c function** · `extern` · [lines 680–691](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L680-L691)

```c
Value cljn_read_link(Value path)
```

Read a symbolic link's target as a runtime string; throws when not a link.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L571))  
**Calls** (8): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  

### `cljn_native_symlink_p`

**c function** · `extern` · [lines 693–700](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L693-L700)

```c
Value cljn_native_symlink_p(Value path)
```

Predicate: path names a symbolic link (lstat + S_ISLNK).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L572](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L572))  
**Calls** (4): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_path_absolute`

**c function** · `extern` · [lines 705–711](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L705-L711)

```c
Value cljn_path_absolute(Value path)
```

Predicate: path string is absolute (leading '/'). Pure lexical, no I/O.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L573](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L573))  
**Calls** (4): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_path_normalize`

**c function** · `extern` · [lines 717–765](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L717-L765)

```c
Value cljn_path_normalize(Value path)
```

Lexically normalize a path string: collapse "." and resolve ".." against the
accumulated segments without touching the filesystem. Preserves a leading '/'
and returns "." for an empty relative result. Returns a fresh runtime string.
GC: input remains rooted; output allocated after native work completes.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L574](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L574))  
**Calls** (6): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  

### `cljn_real_path`

**c function** · `extern` · [lines 770–781](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L770-L781)

```c
Value cljn_real_path(Value path)
```

Resolve a path to its canonical absolute form via realpath(3), following
symlinks and requiring every component to exist. Throws structured I/O
ex-data when the target is missing. GC: input rooted across the call.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L575](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L575))  
**Calls** (8): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`io_cstr`](clojure-codegen-runtime-130_io_c), [`io_kind`](clojure-codegen-runtime-130_io_c), [`io_throw`](clojure-codegen-runtime-130_io_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  

### `cljn_with_out_str`

**c function** · `extern` · [lines 786–811](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L786-L811)

```c
Value cljn_with_out_str(Value thunk)
```

Invoke zero-arity thunk with *out* rebound to string capture.
Restores *out* and rethrows on exception; returns captured text normally.
GC: capture writer and prior *out* remain rooted across the thunk.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L513](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L513))  
**Calls** (8): [`Handler`](clojure-codegen-runtime-100_exceptions_c), [`call_fn0`](clojure-codegen-runtime-100_exceptions_c), [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`cljn_string_writer`](clojure-codegen-runtime-85_writers_c), [`cljn_writer_to_string`](clojure-codegen-runtime-85_writers_c), [`dynvar_get`](clojure-codegen-runtime-85_writers_c)  

### `cljn_with_binding`

**c function** · `extern` · [lines 816–841](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L816-L841)

```c
Value cljn_with_binding(Value id, Value nv, Value thunk)
```

Invoke thunk with dynamic Var `id` rebound to `nv`.
Restores on normal and exceptional exit. `i` is volatile across longjmp.
GC: the new and prior Values remain rooted during the body.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L515))  
**Calls** (6): [`Handler`](clojure-codegen-runtime-100_exceptions_c), [`call_fn0`](clojure-codegen-runtime-100_exceptions_c), [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`dynvar_get`](clojure-codegen-runtime-85_writers_c)
