# `src/compiler/clojure-codegen/runtime/150_http.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [150_http.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c) · **Language:** C · **Lines:** 433 · **Functions:** 19 (18 documented)

## Overview

Strict bounded HTTP/1.x request parser (ADR-0013 Gate 4, §5).

One-shot parse of a complete request buffer into a request map
{:method kw :path str :headers map :body nil|str}, or a thrown categorized
error map {:cljn.error/domain :http :kind k :operation :parse :status n}.
This is a purpose-built parser for the P1 grammar, not a general web parser.
It accepts only identity framing with zero or one Content-Length and rejects
Transfer-Encoding, chunked bodies, folded headers, NUL, bare CR/LF, invalid
tokens/versions, duplicate/negative lengths, and limit overflow. Incomplete
input is never accepted as a complete request.

GC: parsing runs in a bounded no-GC region (input is size-limited), so partial
request/header structures need not be individually rooted. On a thrown error
the exception handler restores gc_disabled.

Planned: an incremental socket read loop bounds and buffers bytes before
calling this; sockets, poll, and signal handling are separate Gate 4 work.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L26) | c function | `http_throw` | Build and throw a categorized parse error (caller already disabled the GC). |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L36) | c function | `http_token_char` | RFC 7230 token character (field-name and method bytes). |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L51) | c function | `cljn_parse_http_request` | (parse-http-request s) -> request map, or throws a categorized error. |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L170) | c function | `http_reason` | Reason phrase for a status code (empty when unknown; the status is authoritative). |
| [193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L193) | c function | `sb_num` | *undocumented* |
| [201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L201) | c function | `http_ser_throw` | Throw the categorized serialize error map for `kind`. |
| [218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L218) | struct | `HttpResp` | A validated response view (#476). |
| [234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L234) | c function | `http_get_named` | Look up the keyword `name` in `map` without allocating. |
| [240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L240) | c function | `http_header_lines` | Header lines value `hv` yields: each element of a vector, else one (#646). |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L245) | c function | `http_header_line` | Line `i` of value `hv`: element `i` of a vector, else `hv` itself (#646). |
| [250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L250) | c function | `http_check_header_text` | Throw :invalid-header unless `v` is a string free of CR, LF and NUL. |
| [264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L264) | c function | `http_check_header` | Throw unless header `hk` (a token keyword, not content-length or transfer-encoding) maps to a valid string or to a non-empty vector of valid strings, one respo… |
| [281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L281) | c function | `http_header_cmp` | Lexical comparison of two header-name keywords (shorter prefix first). |
| [289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L289) | c function | `http_resp_read_headers` | Validate the :headers array-map into `r` and sort its indices (n <= 64). |
| [319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L319) | c function | `http_resp_read` | Validate `resp` into the view `r` (#476). |
| [344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L344) | c function | `http_decimal_width` | Number of decimal characters of the non-negative `x`. |
| [360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L360) | c function | `http_resp_trailer` | Header block terminator after content-length: with `connection: close` unless the connection persists. |
| [366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L366) | c function | `http_resp_size` | Exact byte size of the response `http_resp_write` produces from `r`. |
| [389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L389) | c function | `http_resp_write` | Append the HTTP/1.1 bytes of `r` to `b` after one reservation of the exact size: status line, sorted application headers (one line per element of a vector valu… |
| [423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L423) | c function | `cljn_serialize_http_response` | (serialize-http-response resp) -> string com os bytes da resposta HTTP/1.1. |

## Items

### `http_throw`

**c function** · `static` · [lines 26–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L26-L33)

```c
static void http_throw(const char *kind, int status)
```

Build and throw a categorized parse error (caller already disabled the GC).

### `http_token_char`

**c function** · `static` · [lines 36–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L36-L48)

```c
static int http_token_char(unsigned char c)
```

RFC 7230 token character (field-name and method bytes).

### `cljn_parse_http_request`

**c function** · `extern` · [lines 51–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L51-L167)

```c
Value cljn_parse_http_request(Value sv)
```

(parse-http-request s) -> request map, or throws a categorized error.

### `http_reason`

**c function** · `static` · [lines 170–192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L170-L192)

```c
static const char *http_reason(int64_t s)
```

Reason phrase for a status code (empty when unknown; the status is authoritative).

### `sb_num`

**c function** · `static` · [lines 193–197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L193-L197)

```c
static void sb_num(SB *b, int64_t x)
```

*undocumented.*

### `http_ser_throw`

**c function** · `static` · [lines 201–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L201-L208)

```c
static void http_ser_throw(const char *kind)
```

Throw the categorized serialize error map for `kind`.
GC: builds the map in a no-GC region, because its keyword arguments are
unrooted between allocations; the unwind restores `gc_disabled`.

### `HttpResp`

**struct** · [lines 218–227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L218-L227)

```c
typedef struct
```

A validated response view (#476). Pointers borrow from the response map, so
the map must stay rooted until the view is written. `order` lists header
indices in lowercase lexical order for deterministic bytes (ADR-0013 §5).

### `http_get_named`

**c function** · `static` · [lines 234–237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L234-L237)

```c
static Value http_get_named(Value map, const char *name, size_t len)
```

Look up the keyword `name` in `map` without allocating. Keywords are interned
(#478): when no live keyword has this text, no map holds it as a key. Does not
allocate or collect; `map` must be rooted.

### `http_header_lines`

**c function** · `static` · [lines 240–242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L240-L242)

```c
static int64_t http_header_lines(Value hv)
```

Header lines value `hv` yields: each element of a vector, else one (#646).

### `http_header_line`

**c function** · `static` · [lines 245–247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L245-L247)

```c
static Value http_header_line(Value hv, int64_t i)
```

Line `i` of value `hv`: element `i` of a vector, else `hv` itself (#646).

### `http_check_header_text`

**c function** · `static` · [lines 250–257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L250-L257)

```c
static void http_check_header_text(Value v)
```

Throw :invalid-header unless `v` is a string free of CR, LF and NUL.

### `http_check_header`

**c function** · `static` · [lines 264–278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L264-L278)

```c
static void http_check_header(Value hk, Value hv)
```

Throw unless header `hk` (a token keyword, not content-length or
transfer-encoding) maps to a valid string or to a non-empty vector of valid
strings, one response line each (#646).

### `http_header_cmp`

**c function** · `static` · [lines 281–286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L281-L286)

```c
static int http_header_cmp(const Str *a, const Str *b)
```

Lexical comparison of two header-name keywords (shorter prefix first).

### `http_resp_read_headers`

**c function** · `static` · [lines 289–312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L289-L312)

```c
static void http_resp_read_headers(Value headers, HttpResp *r)
```

Validate the :headers array-map into `r` and sort its indices (n <= 64).

### `http_resp_read`

**c function** · `static` · [lines 319–341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L319-L341)

```c
static void http_resp_read(Value resp, HttpResp *r)
```

Validate `resp` into the view `r` (#476). Throws the categorized
serialize error for an invalid status, body or header; dies when `resp`
is not a map. GC: does not allocate except to build a thrown error.

### `http_decimal_width`

**c function** · `static` · [lines 344–351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L344-L351)

```c
static size_t http_decimal_width(uint64_t x)
```

Number of decimal characters of the non-negative `x`.

### `http_resp_trailer`

**c function** · `static` · [lines 360–363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L360-L363)

```c
static const char *http_resp_trailer(const HttpResp *r, size_t *len)
```

Header block terminator after content-length: with `connection: close` unless
the connection persists.

### `http_resp_size`

**c function** · `static` · [lines 366–380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L366-L380)

```c
static size_t http_resp_size(const HttpResp *r)
```

Exact byte size of the response `http_resp_write` produces from `r`.

### `http_resp_write`

**c function** · `static` · [lines 389–414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L389-L414)

```c
static void http_resp_write(const HttpResp *r, SB *b)
```

Append the HTTP/1.1 bytes of `r` to `b` after one reservation of the exact
size: status line, sorted application headers (one line per element of a
vector value, in vector order), computed content-length,
`connection: close` unless `r->keep_alive`, and the body. Ownership: `b`
stays with the caller.

### `cljn_serialize_http_response`

**c function** · `extern` · [lines 423–432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L423-L432)

```c
Value cljn_serialize_http_response(Value resp)
```

(serialize-http-response resp) -> string com os bytes da resposta HTTP/1.1.
Revalida status/headers/corpo, computa Content-Length e força Connection: close
(ADR-0013 §5). Emite os headers da aplicação em ordem lexical (determinística,
array-map com até 64 headers); um valor vetor de strings vira uma linha por
elemento, na ordem do vetor (#646). Não confia na normalização em Clojure.
GC: aloca só a string de resultado (#476); `resp` deve estar rooteado.
Throws: erro categorizado de :serialize para status/headers/corpo inválidos.
