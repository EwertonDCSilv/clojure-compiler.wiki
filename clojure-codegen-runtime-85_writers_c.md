# `src/compiler/clojure-codegen/runtime/85_writers.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [85_writers.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c) · **Language:** C · **Lines:** 359 · **Functions:** 25 (25 documented)

## Overview

Dynamic Vars, writers, readers, and UTF-8 stream primitives.

The single-threaded runtime stores built-in dynamic Vars in a global table.
print/println target the Writer in *out*; read-line/read-char consume *in*.
Rebinding helpers save and restore prior Values, including exceptional exit.

ABI: DynVar IDs must match dyn_var_id in clojure-analyzer.
GC: initialized dynamic Var values are permanent roots.

## At a glance

- **Defines:** 25 c function, 1 enum
- **Entry points** (public or exported): `cljn_string_writer`, `cljn_writer_to_string`, `cljn_var_get`, `cljn_set_args`, `cljn_string_reader`, `cljn_read_line`, `cljn_read_char`, `cljn_stream_closed`, `cljn_reader_p`, `cljn_writer_p`, `cljn_closeable_p`, `cljn_read_char_from`, `cljn_read_line_from`, `cljn_unread_char_to`, `cljn_write_to` and 1 more
- **Used by:** [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (16), [130_io.c](clojure-codegen-runtime-130_io_c) (12), [90_print.c](clojure-codegen-runtime-90_print_c) (8), [95_strings.c](clojure-codegen-runtime-95_strings_c) (7), [140_reader.c](clojure-codegen-runtime-140_reader_c) (3), [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) (3), [10_gc.c](clojure-codegen-runtime-10_gc_c) (2), [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) (1), [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) (1)
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (24), [00_types.c](clojure-codegen-runtime-00_types_c) (21), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (5), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (4), [30_vector.c](clojure-codegen-runtime-30_vector_c) (1), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L13) | enum | `VAR_OUT…` | ABI: built-in dynamic Var IDs shared with the analyzer. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L16) | c function | `gc_mark_dynvars` | Mark the values of the built-in dynamic Vars. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L22) | c function | `mk_std_writer` | Allocate an open Writer of kind `kind` with no buffer and no FILE*, as used for the standard streams. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L33) | c function | `utf8_encode` | UTF-8 helpers for immediate characters and stream decoding. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L53) | c function | `utf8_len` | Length of the UTF-8 sequence announced by lead byte `c`. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L63) | c function | `utf8_decode` | Decode the code point at `p` and store its byte length in `*nout`. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L78) | c function | `mk_reader` | Allocate an open Reader of kind `kind` over `src`, with no FILE* and no pushback. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L89) | c function | `dynvar_get` | Read a dynamic Var, lazily constructing standard stream wrappers. |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L105) | c function | `writer_emit` | Write `n` WTF-8 bytes to `fp` as UTF-8, replacing each unpaired surrogate (3 bytes ED A0..BF xx) by '?', as the JVM's UTF-8 encoder does (#322). |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L126) | c function | `writer_write` | Write bytes to a standard stream or file (as UTF-8), or to a growable string buffer (kept as WTF-8). |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L142) | c function | `cljn_string_writer` | Allocate an empty string-capture Writer. |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L146) | c function | `cljn_writer_to_string` | Copy a string Writer's accumulated bytes into a runtime string. |
| [152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L152) | c function | `cljn_var_get` | Return a built-in dynamic Var selected by tagged fixnum ID. |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L161) | c function | `cljn_set_args` | Capture arguments after argv[0] in the *command-line-args* dynamic Var. |
| [172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L172) | c function | `cljn_string_reader` | Allocate a Reader positioned at the start of a runtime string. |
| [178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L178) | c function | `cljn_read_line` | Read one line from *in* without newline, returning NIL at EOF. |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L207) | c function | `cljn_read_char` | Decode one UTF-8 character from *in*, returning NIL at EOF. |
| [237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L237) | c function | `cljn_stream_closed` | Return NIL for a non-stream, else TRUE/FALSE for a Reader/Writer's closed flag. |
| [244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L244) | c function | `cljn_reader_p` | Predicate: value is a Reader. |
| [246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L246) | c function | `cljn_writer_p` | Predicate: value is a Writer. |
| [249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L249) | c function | `cljn_closeable_p` | Predicate: value is a file/string stream that may be closed (not a standard    stream, which cljn.io/close! |
| [259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L259) | c function | `cljn_read_char_from` | Decode one UTF-8 character from an explicit Reader, honoring one pushed-back    character; returns NIL at end of input. |
| [293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L293) | c function | `cljn_read_line_from` | Read one line (without newline) from an explicit Reader; NIL at end of input. |
| [336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L336) | c function | `cljn_unread_char_to` | Push one immediate Char back into an explicit Reader so the next read returns    it, requiring that at least one character was already consumed. |
| [345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L345) | c function | `cljn_write_to` | Append a runtime string's UTF-8 bytes to an explicit Writer. |
| [353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L353) | c function | `cljn_flush_writer` | Flush an explicit Writer's file descriptor; string writers are a no-op. |

## Items

### `VAR_OUT…`

**enum** · [lines 13–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L13)

```c
enum { … }
```

ABI: built-in dynamic Var IDs shared with the analyzer.

### `gc_mark_dynvars`

**c function** · `static` · [lines 16–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L16-L18)

```c
static void gc_mark_dynvars(void)
```

Mark the values of the built-in dynamic Vars.

**Used by** (2): `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L423)), `gc_collect` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L435))  
**Calls** (1): [`gc_mark`](clojure-codegen-runtime-10_gc_c)  

### `mk_std_writer`

**c function** · `static` · [lines 22–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L22-L31)

```c
static Value mk_std_writer(int kind)
```

Allocate an open Writer of kind `kind` with no buffer and no FILE*, as used
for the standard streams. GC: a safepoint.

**Used by** (3): `cljn_byte_output_stream` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L393)), `dynvar_get` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L91)), `cljn_string_writer` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L143))  
**Calls** (2): [`Writer`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `utf8_encode`

**c function** · `static` · [lines 33–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L33-L51)

```c
static int utf8_encode(uint32_t cp, char *out)
```

UTF-8 helpers for immediate characters and stream decoding.

**Used by** (5): `cljn_read_line_from` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L299)), `write_char` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L368)), `str_join_surrogates` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L192)), `str_join_seam` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L220)), `str_put_half` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L415))  

### `utf8_len`

**c function** · `static` · [lines 53–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L53-L59)

```c
static int utf8_len(unsigned char c)
```

Length of the UTF-8 sequence announced by lead byte `c`.

**Used by** (5): `cljn_read_block` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L443)), `utf8_decode` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L65)), `cljn_read_char` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L222)), `cljn_read_char_from` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L279)), `str_width_at` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L74))  

### `utf8_decode`

**c function** · `static` · [lines 63–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L63-L74)

```c
static uint32_t utf8_decode(const char *p, int64_t avail, int *nout)
```

Decode the code point at `p` and store its byte length in `*nout`. A sequence
longer than `avail` bytes, or a stray byte, decodes as that single byte.
Continuation bytes and overlong forms are not validated.

**Used by** (13): `rs_char_len` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L63)), `rs_separator_len` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L74)), `rs_char` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L230)), `cljn_read_char` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L214)), `cljn_read_char_from` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L271)), `str_code_at` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L106)), `str_join_surrogates` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L190)), `str_join_seam` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L217)), `rxm_cp_at` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L78)), `rxm_cp_before` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L91)), `cljn_regex_next` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L494)), `rx_units_before` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L166)) and 1 more  
**Calls** (1): [`utf8_len`](clojure-codegen-runtime-85_writers_c)  

### `mk_reader`

**c function** · `static` · [lines 78–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L78-L87)

```c
static Value mk_reader(int kind, Value src)
```

Allocate an open Reader of kind `kind` over `src`, with no FILE* and no
pushback. GC: a safepoint; the caller roots `src`.

**Used by** (3): `cljn_byte_input_stream` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L390)), `dynvar_get` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L94)), `cljn_string_reader` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L174))  
**Calls** (2): [`Reader`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `dynvar_get`

**c function** · `static` · [lines 89–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L89-L98)

```c
static Value dynvar_get(int id)
```

Read a dynamic Var, lazily constructing standard stream wrappers.

**Used by** (11): `cljn_out_check` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L153)), `cljn_out_newline` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L166)), `cljn_flush` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L603)), `cljn_with_out_str` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L789](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L789)), `cljn_with_binding` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L819](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L819)), `cljn_var_get` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L152)), `cljn_read_line` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L179)), `cljn_read_char` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L208)), `print_to_out` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L554](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L554)), `cljn_print_space` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L624)), `cljn_print_newline` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L626](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L626))  
**Calls** (2): [`mk_reader`](clojure-codegen-runtime-85_writers_c), [`mk_std_writer`](clojure-codegen-runtime-85_writers_c)  

### `writer_emit`

**c function** · `static` · [lines 105–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L105-L122)

```c
static void writer_emit(FILE *fp, const char *p, size_t n)
```

Write `n` WTF-8 bytes to `fp` as UTF-8, replacing each unpaired surrogate (3
bytes ED A0..BF xx) by '?', as the JVM's UTF-8 encoder does (#322). Bytes without
surrogates are written in one call. Does not allocate.

**Used by** (1): `writer_write` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L128))  

### `writer_write`

**c function** · `static` · [lines 126–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L126-L139)

```c
static void writer_write(Value w, const char *p, size_t n)
```

Write bytes to a standard stream or file (as UTF-8), or to a growable string
buffer (kept as WTF-8).

**Used by** (7): `cljn_out_newline` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L166)), `cljn_write_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L417)), `cljn_write_to` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L349)), `cljn_print_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L544)), `print_to_out` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L555)), `cljn_print_space` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L624)), `cljn_print_newline` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L626](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L626))  
**Calls** (3): [`Writer`](clojure-codegen-runtime-00_types_c), [`xrealloc`](clojure-codegen-runtime-10_gc_c), [`writer_emit`](clojure-codegen-runtime-85_writers_c)  

### `cljn_string_writer`

**c function** · `extern` · [lines 142–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L142-L144)

```c
Value cljn_string_writer(void)
```

Allocate an empty string-capture Writer.

**Used by** (2): `cljn_with_out_str` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L787](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L787)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L526))  
**Calls** (1): [`mk_std_writer`](clojure-codegen-runtime-85_writers_c)  
**Exercised by tests** (1): `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1290))  

### `cljn_writer_to_string`

**c function** · `extern` · [lines 146–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L146-L149)

```c
Value cljn_writer_to_string(Value w)
```

Copy a string Writer's accumulated bytes into a runtime string.

**Used by** (2): `cljn_with_out_str` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L808](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L808)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L529](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L529))  
**Calls** (2): [`Writer`](clojure-codegen-runtime-00_types_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  

### `cljn_var_get`

**c function** · `extern` · [lines 152–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L152)

```c
Value cljn_var_get(Value id)
```

Return a built-in dynamic Var selected by tagged fixnum ID.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L514))  
**Calls** (1): [`dynvar_get`](clojure-codegen-runtime-85_writers_c)  

### `cljn_set_args`

**c function** · `extern` · [lines 161–169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L161-L169)

```c
void cljn_set_args(int64_t argc, char **argv)
```

Capture arguments after argv[0] in the *command-line-args* dynamic Var.

ABI: called once by generated main with raw argc and argv.
GC: the bounded no-GC region protects the unrooted partial vector; the final
vector becomes reachable from the permanently marked dynamic-Var table.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L585](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L585))  
**Calls** (3): [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_conj`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `cljn_string_reader`

**c function** · `extern` · [lines 172–175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L172-L175)

```c
Value cljn_string_reader(Value s)
```

Allocate a Reader positioned at the start of a runtime string.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L522))  
**Calls** (3): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`mk_reader`](clojure-codegen-runtime-85_writers_c)  

### `cljn_read_line`

**c function** · `extern` · [lines 178–204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L178-L204)

```c
Value cljn_read_line(void)
```

Read one line from *in* without newline, returning NIL at EOF.
Ownership: temporary FILE buffers are freed after the result is copied.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L519))  
**Calls** (6): [`Reader`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`xrealloc`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`dynvar_get`](clojure-codegen-runtime-85_writers_c)  

### `cljn_read_char`

**c function** · `extern` · [lines 207–233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L207-L233)

```c
Value cljn_read_char(void)
```

Decode one UTF-8 character from *in*, returning NIL at EOF.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L629](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L629))  
**Calls** (5): [`Reader`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`dynvar_get`](clojure-codegen-runtime-85_writers_c), [`utf8_decode`](clojure-codegen-runtime-85_writers_c), [`utf8_len`](clojure-codegen-runtime-85_writers_c)  

### `cljn_stream_closed`

**c function** · `extern` · [lines 237–242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L237-L242)

```c
Value cljn_stream_closed(Value x)
```

Return NIL for a non-stream, else TRUE/FALSE for a Reader/Writer's closed flag.
   The compiled cljn.io wrappers use the NIL sentinel to raise `:invalid-input`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L530))  
**Calls** (4): [`Reader`](clojure-codegen-runtime-00_types_c), [`Writer`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_reader_p`

**c function** · `extern` · [lines 244–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L244)

```c
Value cljn_reader_p(Value x)
```

Predicate: value is a Reader.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L531))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_writer_p`

**c function** · `extern` · [lines 246–246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L246)

```c
Value cljn_writer_p(Value x)
```

Predicate: value is a Writer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L532](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L532))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_closeable_p`

**c function** · `extern` · [lines 249–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L249-L254)

```c
Value cljn_closeable_p(Value x)
```

Predicate: value is a file/string stream that may be closed (not a standard
   stream, which cljn.io/close! must reject).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L538](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L538))  
**Calls** (4): [`Reader`](clojure-codegen-runtime-00_types_c), [`Writer`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_read_char_from`

**c function** · `extern` · [lines 259–290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L259-L290)

```c
Value cljn_read_char_from(Value rv)
```

Decode one UTF-8 character from an explicit Reader, honoring one pushed-back
   character; returns NIL at end of input. Aborts on a non-Reader (the wrapper
   validates first).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L533](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L533))  
**Calls** (6): [`Reader`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`utf8_decode`](clojure-codegen-runtime-85_writers_c), [`utf8_len`](clojure-codegen-runtime-85_writers_c)  

### `cljn_read_line_from`

**c function** · `extern` · [lines 293–332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L293-L332)

```c
Value cljn_read_line_from(Value rv)
```

Read one line (without newline) from an explicit Reader; NIL at end of input.
   A pushed-back character is prepended to the line.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L534](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L534))  
**Calls** (9): [`CHAR_CP`](clojure-codegen-runtime-00_types_c), [`Reader`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`xrealloc`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`utf8_encode`](clojure-codegen-runtime-85_writers_c)  

### `cljn_unread_char_to`

**c function** · `extern` · [lines 336–343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L336-L343)

```c
Value cljn_unread_char_to(Value rv, Value ch)
```

Push one immediate Char back into an explicit Reader so the next read returns
   it, requiring that at least one character was already consumed. Returns TRUE
   on success or FALSE when there is nothing to unread.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L535](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L535))  
**Calls** (5): [`IS_CHAR`](clojure-codegen-runtime-00_types_c), [`Reader`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_write_to`

**c function** · `extern` · [lines 345–351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L345-L351)

```c
Value cljn_write_to(Value wv, Value s)
```

Append a runtime string's UTF-8 bytes to an explicit Writer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L536](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L536))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`writer_write`](clojure-codegen-runtime-85_writers_c)  

### `cljn_flush_writer`

**c function** · `extern` · [lines 353–358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/85_writers.c#L353-L358)

```c
Value cljn_flush_writer(Value wv)
```

Flush an explicit Writer's file descriptor; string writers are a no-op.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L537](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L537))  
**Calls** (3): [`Writer`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)
