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

### `mk_std_writer`

**c function** · `static` · [lines 19–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L19-L28)

```c
static Value mk_std_writer(int kind)
```

*undocumented.*

### `utf8_encode`

**c function** · `static` · [lines 30–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L30-L48)

```c
static int utf8_encode(uint32_t cp, char *out)
```

UTF-8 helpers for immediate characters and stream decoding.

### `utf8_len`

**c function** · `static` · [lines 49–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L49-L55)

```c
static int utf8_len(unsigned char c)
```

*undocumented.*

### `utf8_decode`

**c function** · `static` · [lines 56–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L56-L67)

```c
static uint32_t utf8_decode(const char *p, int64_t avail, int *nout)
```

*undocumented.*

### `mk_reader`

**c function** · `static` · [lines 69–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L69-L78)

```c
static Value mk_reader(int kind, Value src)
```

*undocumented.*

### `dynvar_get`

**c function** · `static` · [lines 80–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L80-L89)

```c
static Value dynvar_get(int id)
```

Read a dynamic Var, lazily constructing standard stream wrappers.

### `writer_emit`

**c function** · `static` · [lines 96–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L96-L113)

```c
static void writer_emit(FILE *fp, const char *p, size_t n)
```

Write `n` WTF-8 bytes to `fp` as UTF-8, replacing each unpaired surrogate (3
bytes ED A0..BF xx) by '?', as the JVM's UTF-8 encoder does (#322). Bytes without
surrogates are written in one call. Does not allocate.

### `writer_write`

**c function** · `static` · [lines 117–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L117-L130)

```c
static void writer_write(Value w, const char *p, size_t n)
```

Write bytes to a standard stream or file (as UTF-8), or to a growable string
buffer (kept as WTF-8).

### `cljn_string_writer`

**c function** · `extern` · [lines 133–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L133-L135)

```c
Value cljn_string_writer(void)
```

Allocate an empty string-capture Writer.

### `cljn_writer_to_string`

**c function** · `extern` · [lines 137–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L137-L140)

```c
Value cljn_writer_to_string(Value w)
```

Copy a string Writer's accumulated bytes into a runtime string.

### `cljn_var_get`

**c function** · `extern` · [lines 143–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L143)

```c
Value cljn_var_get(Value id)
```

Return a built-in dynamic Var selected by tagged fixnum ID.

### `cljn_set_args`

**c function** · `extern` · [lines 152–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L152-L160)

```c
void cljn_set_args(int64_t argc, char **argv)
```

Capture arguments after argv[0] in the *command-line-args* dynamic Var.

ABI: called once by generated main with raw argc and argv.
GC: the bounded no-GC region protects the unrooted partial vector; the final
vector becomes reachable from the permanently marked dynamic-Var table.

### `cljn_string_reader`

**c function** · `extern` · [lines 163–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L163-L166)

```c
Value cljn_string_reader(Value s)
```

Allocate a Reader positioned at the start of a runtime string.

### `cljn_read_line`

**c function** · `extern` · [lines 169–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L169-L195)

```c
Value cljn_read_line(void)
```

Read one line from *in* without newline, returning NIL at EOF.
Ownership: temporary FILE buffers are freed after the result is copied.

### `cljn_read_char`

**c function** · `extern` · [lines 198–224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L198-L224)

```c
Value cljn_read_char(void)
```

Decode one UTF-8 character from *in*, returning NIL at EOF.

### `cljn_stream_closed`

**c function** · `extern` · [lines 228–233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L228-L233)

```c
Value cljn_stream_closed(Value x)
```

Return NIL for a non-stream, else TRUE/FALSE for a Reader/Writer's closed flag.
   The compiled cljn.io wrappers use the NIL sentinel to raise `:invalid-input`.

### `cljn_reader_p`

**c function** · `extern` · [lines 235–235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L235)

```c
Value cljn_reader_p(Value x)
```

Predicate: value is a Reader.

### `cljn_writer_p`

**c function** · `extern` · [lines 237–237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L237)

```c
Value cljn_writer_p(Value x)
```

Predicate: value is a Writer.

### `cljn_closeable_p`

**c function** · `extern` · [lines 240–245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L240-L245)

```c
Value cljn_closeable_p(Value x)
```

Predicate: value is a file/string stream that may be closed (not a standard
   stream, which cljn.io/close! must reject).

### `cljn_read_char_from`

**c function** · `extern` · [lines 250–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L250-L281)

```c
Value cljn_read_char_from(Value rv)
```

Decode one UTF-8 character from an explicit Reader, honoring one pushed-back
   character; returns NIL at end of input. Aborts on a non-Reader (the wrapper
   validates first).

### `cljn_read_line_from`

**c function** · `extern` · [lines 284–323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L284-L323)

```c
Value cljn_read_line_from(Value rv)
```

Read one line (without newline) from an explicit Reader; NIL at end of input.
   A pushed-back character is prepended to the line.

### `cljn_unread_char_to`

**c function** · `extern` · [lines 327–334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L327-L334)

```c
Value cljn_unread_char_to(Value rv, Value ch)
```

Push one immediate Char back into an explicit Reader so the next read returns
   it, requiring that at least one character was already consumed. Returns TRUE
   on success or FALSE when there is nothing to unread.

### `cljn_write_to`

**c function** · `extern` · [lines 336–342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L336-L342)

```c
Value cljn_write_to(Value wv, Value s)
```

Append a runtime string's UTF-8 bytes to an explicit Writer.

### `cljn_flush_writer`

**c function** · `extern` · [lines 344–349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/85_writers.c#L344-L349)

```c
Value cljn_flush_writer(Value wv)
```

Flush an explicit Writer's file descriptor; string writers are a no-op.
