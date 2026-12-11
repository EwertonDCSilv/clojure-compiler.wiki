# `src/compiler/clojure-codegen/runtime/85_writers.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [85_writers.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c) · **Language:** C · **Lines:** 350 · **Functions:** 25 (20 documented)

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
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (24), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (5), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (4), [00_types.c](clojure-codegen-runtime-00_types_c) (2), [30_vector.c](clojure-codegen-runtime-30_vector_c) (1), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L13) | enum | `(anonymous)` | ABI: built-in dynamic Var IDs shared with the analyzer. |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L15) | c function | `gc_mark_dynvars` | *undocumented* |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L19) | c function | `mk_std_writer` | *undocumented* |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L30) | c function | `utf8_encode` | UTF-8 helpers for immediate characters and stream decoding. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L49) | c function | `utf8_len` | *undocumented* |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L56) | c function | `utf8_decode` | *undocumented* |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L69) | c function | `mk_reader` | *undocumented* |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L80) | c function | `dynvar_get` | Read a dynamic Var, lazily constructing standard stream wrappers. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L96) | c function | `writer_emit` | Write `n` WTF-8 bytes to `fp` as UTF-8, replacing each unpaired surrogate (3 bytes ED A0..BF xx) by '?', as the JVM's UTF-8 encoder does (#322). |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L117) | c function | `writer_write` | Write bytes to a standard stream or file (as UTF-8), or to a growable string buffer (kept as WTF-8). |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L133) | c function | `cljn_string_writer` | Allocate an empty string-capture Writer. |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L137) | c function | `cljn_writer_to_string` | Copy a string Writer's accumulated bytes into a runtime string. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L143) | c function | `cljn_var_get` | Return a built-in dynamic Var selected by tagged fixnum ID. |
| [152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L152) | c function | `cljn_set_args` | Capture arguments after argv[0] in the *command-line-args* dynamic Var. |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L163) | c function | `cljn_string_reader` | Allocate a Reader positioned at the start of a runtime string. |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L169) | c function | `cljn_read_line` | Read one line from *in* without newline, returning NIL at EOF. |
| [198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L198) | c function | `cljn_read_char` | Decode one UTF-8 character from *in*, returning NIL at EOF. |
| [228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L228) | c function | `cljn_stream_closed` | Return NIL for a non-stream, else TRUE/FALSE for a Reader/Writer's closed flag. |
| [235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L235) | c function | `cljn_reader_p` | Predicate: value is a Reader. |
| [237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L237) | c function | `cljn_writer_p` | Predicate: value is a Writer. |
| [240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L240) | c function | `cljn_closeable_p` | Predicate: value is a file/string stream that may be closed (not a standard    stream, which cljn.io/close! |
| [250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L250) | c function | `cljn_read_char_from` | Decode one UTF-8 character from an explicit Reader, honoring one pushed-back    character; returns NIL at end of input. |
| [284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L284) | c function | `cljn_read_line_from` | Read one line (without newline) from an explicit Reader; NIL at end of input. |
| [327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L327) | c function | `cljn_unread_char_to` | Push one immediate Char back into an explicit Reader so the next read returns    it, requiring that at least one character was already consumed. |
| [336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L336) | c function | `cljn_write_to` | Append a runtime string's UTF-8 bytes to an explicit Writer. |
| [344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L344) | c function | `cljn_flush_writer` | Flush an explicit Writer's file descriptor; string writers are a no-op. |

## Items

### `(anonymous)`

**enum** · [lines 13–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L13)

```c
enum { VAR_OUT = 0, VAR_ERR = 1, VAR_FLUSH = 2, VAR_IN = 3, VAR_ARGS = 4, NDYNVAR = 5 };
```

ABI: built-in dynamic Var IDs shared with the analyzer.

### `gc_mark_dynvars`

**c function** · `static` · [lines 15–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L15-L17)

```c
static void gc_mark_dynvars(void)
```

*undocumented.*

**Used by** (2): `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L392)), `gc_collect` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L400))  
**Calls** (1): [`gc_mark`](clojure-codegen-runtime-10_gc_c)  

### `mk_std_writer`

**c function** · `static` · [lines 19–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L19-L28)

```c
static Value mk_std_writer(int kind)
```

*undocumented.*

**Used by** (3): `cljn_byte_output_stream` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L393)), `dynvar_get` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L82)), `cljn_string_writer` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L134))  
**Calls** (1): [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `utf8_encode`

**c function** · `static` · [lines 30–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L30-L48)

```c
static int utf8_encode(uint32_t cp, char *out)
```

UTF-8 helpers for immediate characters and stream decoding.

**Used by** (5): `cljn_read_line_from` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L290)), `write_char` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L360)), `str_join_surrogates` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L192)), `str_join_seam` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L220)), `str_put_half` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L415))  

### `utf8_len`

**c function** · `static` · [lines 49–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L49-L55)

```c
static int utf8_len(unsigned char c)
```

*undocumented.*

**Used by** (5): `cljn_read_block` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L443)), `utf8_decode` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L58)), `cljn_read_char` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L213)), `cljn_read_char_from` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L270)), `str_width_at` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L74))  

### `utf8_decode`

**c function** · `static` · [lines 56–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L56-L67)

```c
static uint32_t utf8_decode(const char *p, int64_t avail, int *nout)
```

*undocumented.*

**Used by** (13): `rs_char_len` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L60)), `rs_separator_len` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L71)), `rs_char` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L215)), `cljn_read_char` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L205)), `cljn_read_char_from` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L262)), `str_code_at` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L106)), `str_join_surrogates` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L190)), `str_join_seam` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L217)), `rxm_cp_at` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L78)), `rxm_cp_before` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L91)), `cljn_regex_next` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L494)), `rx_units_before` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L163)) and 1 more  
**Calls** (1): [`utf8_len`](clojure-codegen-runtime-85_writers_c)  

### `mk_reader`

**c function** · `static` · [lines 69–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L69-L78)

```c
static Value mk_reader(int kind, Value src)
```

*undocumented.*

**Used by** (3): `cljn_byte_input_stream` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L390)), `dynvar_get` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L85)), `cljn_string_reader` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L165))  
**Calls** (1): [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `dynvar_get`

**c function** · `static` · [lines 80–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L80-L89)

```c
static Value dynvar_get(int id)
```

Read a dynamic Var, lazily constructing standard stream wrappers.

**Used by** (11): `cljn_out_check` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L153)), `cljn_out_newline` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L166)), `cljn_flush` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L603)), `cljn_with_out_str` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L789](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L789)), `cljn_with_binding` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L819](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L819)), `cljn_var_get` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L143)), `cljn_read_line` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L170)), `cljn_read_char` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L199)), `print_to_out` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L542)), `cljn_print_space` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L612](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L612)), `cljn_print_newline` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L614))  
**Calls** (2): [`mk_reader`](clojure-codegen-runtime-85_writers_c), [`mk_std_writer`](clojure-codegen-runtime-85_writers_c)  

### `writer_emit`

**c function** · `static` · [lines 96–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L96-L113)

```c
static void writer_emit(FILE *fp, const char *p, size_t n)
```

Write `n` WTF-8 bytes to `fp` as UTF-8, replacing each unpaired surrogate (3
bytes ED A0..BF xx) by '?', as the JVM's UTF-8 encoder does (#322). Bytes without
surrogates are written in one call. Does not allocate.

**Used by** (1): `writer_write` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L119))  

### `writer_write`

**c function** · `static` · [lines 117–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L117-L130)

```c
static void writer_write(Value w, const char *p, size_t n)
```

Write bytes to a standard stream or file (as UTF-8), or to a growable string
buffer (kept as WTF-8).

**Used by** (7): `cljn_out_newline` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L166)), `cljn_write_bytes` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L417)), `cljn_write_to` in [85_writers.c](clojure-codegen-runtime-85_writers_c) ([L340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L340)), `cljn_print_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L532](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L532)), `print_to_out` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L543](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L543)), `cljn_print_space` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L612](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L612)), `cljn_print_newline` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L614))  
**Calls** (2): [`xrealloc`](clojure-codegen-runtime-10_gc_c), [`writer_emit`](clojure-codegen-runtime-85_writers_c)  

### `cljn_string_writer`

**c function** · `extern` · [lines 133–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L133-L135)

```c
Value cljn_string_writer(void)
```

Allocate an empty string-capture Writer.

**Used by** (2): `cljn_with_out_str` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L787](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L787)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L512))  
**Calls** (1): [`mk_std_writer`](clojure-codegen-runtime-85_writers_c)  
**Exercised by tests** (1): `test_class_hierarchy_isa_and_codes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1290))  

### `cljn_writer_to_string`

**c function** · `extern` · [lines 137–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L137-L140)

```c
Value cljn_writer_to_string(Value w)
```

Copy a string Writer's accumulated bytes into a runtime string.

**Used by** (2): `cljn_with_out_str` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L808](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/130_io.c#L808)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L515))  
**Calls** (1): [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  

### `cljn_var_get`

**c function** · `extern` · [lines 143–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L143)

```c
Value cljn_var_get(Value id)
```

Return a built-in dynamic Var selected by tagged fixnum ID.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L500](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L500))  
**Calls** (1): [`dynvar_get`](clojure-codegen-runtime-85_writers_c)  

### `cljn_set_args`

**c function** · `extern` · [lines 152–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L152-L160)

```c
void cljn_set_args(int64_t argc, char **argv)
```

Capture arguments after argv[0] in the *command-line-args* dynamic Var.

ABI: called once by generated main with raw argc and argv.
GC: the bounded no-GC region protects the unrooted partial vector; the final
vector becomes reachable from the permanently marked dynamic-Var table.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L571))  
**Calls** (3): [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_conj`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `cljn_string_reader`

**c function** · `extern` · [lines 163–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L163-L166)

```c
Value cljn_string_reader(Value s)
```

Allocate a Reader positioned at the start of a runtime string.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L508](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L508))  
**Calls** (3): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`mk_reader`](clojure-codegen-runtime-85_writers_c)  

### `cljn_read_line`

**c function** · `extern` · [lines 169–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L169-L195)

```c
Value cljn_read_line(void)
```

Read one line from *in* without newline, returning NIL at EOF.
Ownership: temporary FILE buffers are freed after the result is copied.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L505))  
**Calls** (4): [`xalloc`](clojure-codegen-runtime-10_gc_c), [`xrealloc`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`dynvar_get`](clojure-codegen-runtime-85_writers_c)  

### `cljn_read_char`

**c function** · `extern` · [lines 198–224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L198-L224)

```c
Value cljn_read_char(void)
```

Decode one UTF-8 character from *in*, returning NIL at EOF.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L615](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L615))  
**Calls** (3): [`dynvar_get`](clojure-codegen-runtime-85_writers_c), [`utf8_decode`](clojure-codegen-runtime-85_writers_c), [`utf8_len`](clojure-codegen-runtime-85_writers_c)  

### `cljn_stream_closed`

**c function** · `extern` · [lines 228–233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L228-L233)

```c
Value cljn_stream_closed(Value x)
```

Return NIL for a non-stream, else TRUE/FALSE for a Reader/Writer's closed flag.
   The compiled cljn.io wrappers use the NIL sentinel to raise `:invalid-input`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L516))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_reader_p`

**c function** · `extern` · [lines 235–235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L235)

```c
Value cljn_reader_p(Value x)
```

Predicate: value is a Reader.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L517))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_writer_p`

**c function** · `extern` · [lines 237–237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L237)

```c
Value cljn_writer_p(Value x)
```

Predicate: value is a Writer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L518](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L518))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_closeable_p`

**c function** · `extern` · [lines 240–245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L240-L245)

```c
Value cljn_closeable_p(Value x)
```

Predicate: value is a file/string stream that may be closed (not a standard
   stream, which cljn.io/close! must reject).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L524](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L524))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_read_char_from`

**c function** · `extern` · [lines 250–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L250-L281)

```c
Value cljn_read_char_from(Value rv)
```

Decode one UTF-8 character from an explicit Reader, honoring one pushed-back
   character; returns NIL at end of input. Aborts on a non-Reader (the wrapper
   validates first).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L519))  
**Calls** (4): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`utf8_decode`](clojure-codegen-runtime-85_writers_c), [`utf8_len`](clojure-codegen-runtime-85_writers_c)  

### `cljn_read_line_from`

**c function** · `extern` · [lines 284–323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L284-L323)

```c
Value cljn_read_line_from(Value rv)
```

Read one line (without newline) from an explicit Reader; NIL at end of input.
   A pushed-back character is prepended to the line.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L520](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L520))  
**Calls** (7): [`CHAR_CP`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`xrealloc`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`utf8_encode`](clojure-codegen-runtime-85_writers_c)  

### `cljn_unread_char_to`

**c function** · `extern` · [lines 327–334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L327-L334)

```c
Value cljn_unread_char_to(Value rv, Value ch)
```

Push one immediate Char back into an explicit Reader so the next read returns
   it, requiring that at least one character was already consumed. Returns TRUE
   on success or FALSE when there is nothing to unread.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L521))  
**Calls** (4): [`IS_CHAR`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_write_to`

**c function** · `extern` · [lines 336–342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L336-L342)

```c
Value cljn_write_to(Value wv, Value s)
```

Append a runtime string's UTF-8 bytes to an explicit Writer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L522))  
**Calls** (3): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`writer_write`](clojure-codegen-runtime-85_writers_c)  

### `cljn_flush_writer`

**c function** · `extern` · [lines 344–349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L344-L349)

```c
Value cljn_flush_writer(Value wv)
```

Flush an explicit Writer's file descriptor; string writers are a no-op.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L523))  
**Calls** (2): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)
