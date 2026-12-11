# `src/compiler/clojure-codegen/runtime/150_http.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [150_http.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c) · **Language:** C · **Lines:** 434 · **Functions:** 19 (19 documented)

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

## At a glance

- **Defines:** 19 c function, 1 struct
- **Entry points** (public or exported): `cljn_parse_http_request`, `cljn_serialize_http_response`
- **Used by:** [160_server.c](clojure-codegen-runtime-160_server_c) (4), [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (2)
- **Depends on:** [00_types.c](clojure-codegen-runtime-00_types_c) (14), [10_gc.c](clojure-codegen-runtime-10_gc_c) (9), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (7), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (6), [90_print.c](clojure-codegen-runtime-90_print_c) (6), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (2), [30_vector.c](clojure-codegen-runtime-30_vector_c) (1), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (6), [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) (2), [http_parse_fuzz.c](clojure-codegen-tests-fuzz-http_parse_fuzz_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L26) | c function | `http_throw` | Build and throw a categorized parse error (caller already disabled the GC). |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L36) | c function | `http_token_char` | RFC 7230 token character (field-name and method bytes). |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L51) | c function | `cljn_parse_http_request` | (parse-http-request s) -> request map, or throws a categorized error. |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L170) | c function | `http_reason` | Reason phrase for a status code (empty when unknown; the status is authoritative). |
| [194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L194) | c function | `sb_num` | Append the decimal digits of `x` to `b`. |
| [202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L202) | c function | `http_ser_throw` | Throw the categorized serialize error map for `kind`. |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L219) | struct | `HttpResp` | A validated response view (#476). |
| [235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L235) | c function | `http_get_named` | Look up the keyword `name` in `map` without allocating. |
| [241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L241) | c function | `http_header_lines` | Header lines value `hv` yields: each element of a vector, else one (#646). |
| [246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L246) | c function | `http_header_line` | Line `i` of value `hv`: element `i` of a vector, else `hv` itself (#646). |
| [251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L251) | c function | `http_check_header_text` | Throw :invalid-header unless `v` is a string free of CR, LF and NUL. |
| [265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L265) | c function | `http_check_header` | Throw unless header `hk` (a token keyword, not content-length or transfer-encoding) maps to a valid string or to a non-empty vector of valid strings, one respo… |
| [282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L282) | c function | `http_header_cmp` | Lexical comparison of two header-name keywords (shorter prefix first). |
| [290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L290) | c function | `http_resp_read_headers` | Validate the :headers array-map into `r` and sort its indices (n <= 64). |
| [320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L320) | c function | `http_resp_read` | Validate `resp` into the view `r` (#476). |
| [345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L345) | c function | `http_decimal_width` | Number of decimal characters of the non-negative `x`. |
| [361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L361) | c function | `http_resp_trailer` | Header block terminator after content-length: with `connection: close` unless the connection persists. |
| [367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L367) | c function | `http_resp_size` | Exact byte size of the response `http_resp_write` produces from `r`. |
| [390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L390) | c function | `http_resp_write` | Append the HTTP/1.1 bytes of `r` to `b` after one reservation of the exact size: status line, sorted application headers (one line per element of a vector valu… |
| [424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L424) | c function | `cljn_serialize_http_response` | (serialize-http-response resp) -> string com os bytes da resposta HTTP/1.1. |

## Items

### `http_throw`

**c function** · `static` · [lines 26–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L26-L33)

```c
static void http_throw(const char *kind, int status)
```

Build and throw a categorized parse error (caller already disabled the GC).

**Used by** (1): `cljn_parse_http_request` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L58))  
**Calls** (4): [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c)  

### `http_token_char`

**c function** · `static` · [lines 36–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L36-L48)

```c
static int http_token_char(unsigned char c)
```

RFC 7230 token character (field-name and method bytes).

**Used by** (2): `cljn_parse_http_request` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L66)), `http_check_header` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L274))  

### `cljn_parse_http_request`

**c function** · `extern` · [lines 51–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L51-L167)

```c
Value cljn_parse_http_request(Value sv)
```

(parse-http-request s) -> request map, or throws a categorized error.

**Used by** (2): `http_take_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L310)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L610))  
**Calls** (10): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`http_throw`](clojure-codegen-runtime-150_http_c), [`http_token_char`](clojure-codegen-runtime-150_http_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_assoc`](clojure-codegen-runtime-60_records_and_dispatch_c)  
**Exercised by tests** (2): `parse_one` in [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L21)), `LLVMFuzzerTestOneInput` in [http_parse_fuzz.c](clojure-codegen-tests-fuzz-http_parse_fuzz_c) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/fuzz/http_parse_fuzz.c#L23))  

### `http_reason`

**c function** · `static` · [lines 170–192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L170-L192)

```c
static const char *http_reason(int64_t s)
```

Reason phrase for a status code (empty when unknown; the status is authoritative).

**Used by** (1): `http_resp_read` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L327))  

### `sb_num`

**c function** · `static` · [lines 194–198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L194-L198)

```c
static void sb_num(SB *b, int64_t x)
```

Append the decimal digits of `x` to `b`.

**Used by** (1): `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L393))  
**Calls** (1): [`sb_write`](clojure-codegen-runtime-90_print_c)  

### `http_ser_throw`

**c function** · `static` · [lines 202–209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L202-L209)

```c
static void http_ser_throw(const char *kind)
```

Throw the categorized serialize error map for `kind`.
GC: builds the map in a no-GC region, because its keyword arguments are
unrooted between allocations; the unwind restores `gc_disabled`.

**Used by** (4): `http_check_header_text` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L252)), `http_check_header` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L267)), `http_resp_read_headers` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L294)), `http_resp_read` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L324))  
**Calls** (4): [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c)  

### `HttpResp`

**struct** · [lines 219–228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L219-L228)

```c
typedef struct { … } HttpResp;
```

A validated response view (#476). Pointers borrow from the response map, so
the map must stay rooted until the view is written. `order` lists header
indices in lowercase lexical order for deterministic bytes (ADR-0013 §5).

**Used by** (7): `http_resp_read_headers` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L290)), `http_resp_read` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L320)), `http_resp_trailer` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L361)), `http_resp_size` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L367)), `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L390)), `cljn_serialize_http_response` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L425)), `cljn_http_server_respond` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L381))  
**Calls** (1): [`Map`](clojure-codegen-runtime-00_types_c)  
**Exercised by tests** (1): `http_test_render` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L99))  

### `http_get_named`

**c function** · `static` · [lines 235–238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L235-L238)

```c
static Value http_get_named(Value map, const char *name, size_t len)
```

Look up the keyword `name` in `map` without allocating. Keywords are interned
(#478): when no live keyword has this text, no map holds it as a key. Does not
allocate or collect; `map` must be rooted.

**Used by** (1): `http_resp_read` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L323))  
**Calls** (2): [`kw_intern_find`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_get`](clojure-codegen-runtime-40_hash_collections_c)  

### `http_header_lines`

**c function** · `static` · [lines 241–243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L241-L243)

```c
static int64_t http_header_lines(Value hv)
```

Header lines value `hv` yields: each element of a vector, else one (#646).

**Used by** (3): `http_check_header` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L276)), `http_resp_size` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L374)), `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L400))  
**Calls** (2): [`PVec`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `http_header_line`

**c function** · `static` · [lines 246–248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L246-L248)

```c
static Value http_header_line(Value hv, int64_t i)
```

Line `i` of value `hv`: element `i` of a vector, else `hv` itself (#646).

**Used by** (3): `http_check_header` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L278)), `http_resp_size` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L375)), `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L402))  
**Calls** (3): [`PVec`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`pv_nth`](clojure-codegen-runtime-30_vector_c)  

### `http_check_header_text`

**c function** · `static` · [lines 251–258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L251-L258)

```c
static void http_check_header_text(Value v)
```

Throw :invalid-header unless `v` is a string free of CR, LF and NUL.

**Used by** (1): `http_check_header` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L278))  
**Calls** (3): [`Str`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`http_ser_throw`](clojure-codegen-runtime-150_http_c)  

### `http_check_header`

**c function** · `static` · [lines 265–279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L265-L279)

```c
static void http_check_header(Value hk, Value hv)
```

Throw unless header `hk` (a token keyword, not content-length or
transfer-encoding) maps to a valid string or to a non-empty vector of valid
strings, one response line each (#646).

**Used by** (1): `http_resp_read_headers` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L299))  
**Calls** (7): [`Str`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`http_check_header_text`](clojure-codegen-runtime-150_http_c), [`http_header_line`](clojure-codegen-runtime-150_http_c), [`http_header_lines`](clojure-codegen-runtime-150_http_c), [`http_ser_throw`](clojure-codegen-runtime-150_http_c), [`http_token_char`](clojure-codegen-runtime-150_http_c)  

### `http_header_cmp`

**c function** · `static` · [lines 282–287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L282-L287)

```c
static int http_header_cmp(const Str *a, const Str *b)
```

Lexical comparison of two header-name keywords (shorter prefix first).

**Used by** (1): `http_resp_read_headers` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L305))  
**Calls** (1): [`Str`](clojure-codegen-runtime-00_types_c)  

### `http_resp_read_headers`

**c function** · `static` · [lines 290–313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L290-L313)

```c
static void http_resp_read_headers(Value headers, HttpResp *r)
```

Validate the :headers array-map into `r` and sort its indices (n <= 64).

**Used by** (1): `http_resp_read` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L341))  
**Calls** (7): [`Map`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`HttpResp`](clojure-codegen-runtime-150_http_c), [`http_check_header`](clojure-codegen-runtime-150_http_c), [`http_header_cmp`](clojure-codegen-runtime-150_http_c), [`http_ser_throw`](clojure-codegen-runtime-150_http_c)  

### `http_resp_read`

**c function** · `static` · [lines 320–342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L320-L342)

```c
static void http_resp_read(Value resp, HttpResp *r)
```

Validate `resp` into the view `r` (#476). Throws the categorized
serialize error for an invalid status, body or header; dies when `resp`
is not a map. GC: does not allocate except to build a thrown error.

**Used by** (2): `cljn_serialize_http_response` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L426)), `cljn_http_server_respond` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L382))  
**Calls** (10): [`Bytes`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`HttpResp`](clojure-codegen-runtime-150_http_c), [`http_get_named`](clojure-codegen-runtime-150_http_c), [`http_reason`](clojure-codegen-runtime-150_http_c), [`http_resp_read_headers`](clojure-codegen-runtime-150_http_c), [`http_ser_throw`](clojure-codegen-runtime-150_http_c)  
**Exercised by tests** (1): `http_test_render` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L100))  

### `http_decimal_width`

**c function** · `static` · [lines 345–352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L345-L352)

```c
static size_t http_decimal_width(uint64_t x)
```

Number of decimal characters of the non-negative `x`.

**Used by** (1): `http_resp_size` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L368))  

### `http_resp_trailer`

**c function** · `static` · [lines 361–364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L361-L364)

```c
static const char *http_resp_trailer(const HttpResp *r, size_t *len)
```

Header block terminator after content-length: with `connection: close` unless
the connection persists.

**Used by** (2): `http_resp_size` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L378)), `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L412))  
**Calls** (1): [`HttpResp`](clojure-codegen-runtime-150_http_c)  

### `http_resp_size`

**c function** · `static` · [lines 367–381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L367-L381)

```c
static size_t http_resp_size(const HttpResp *r)
```

Exact byte size of the response `http_resp_write` produces from `r`.

**Used by** (1): `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L391))  
**Calls** (6): [`Str`](clojure-codegen-runtime-00_types_c), [`HttpResp`](clojure-codegen-runtime-150_http_c), [`http_decimal_width`](clojure-codegen-runtime-150_http_c), [`http_header_line`](clojure-codegen-runtime-150_http_c), [`http_header_lines`](clojure-codegen-runtime-150_http_c), [`http_resp_trailer`](clojure-codegen-runtime-150_http_c)  
**Exercised by tests** (1): `http_test_render` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L101))  

### `http_resp_write`

**c function** · `static` · [lines 390–415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L390-L415)

```c
static void http_resp_write(const HttpResp *r, SB *b)
```

Append the HTTP/1.1 bytes of `r` to `b` after one reservation of the exact
size: status line, sorted application headers (one line per element of a
vector value, in vector order), computed content-length,
`connection: close` unless `r->keep_alive`, and the body. Ownership: `b`
stays with the caller.

**Used by** (2): `cljn_serialize_http_response` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L429)), `cljn_http_server_respond` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L387))  
**Calls** (11): [`Str`](clojure-codegen-runtime-00_types_c), [`HttpResp`](clojure-codegen-runtime-150_http_c), [`http_header_line`](clojure-codegen-runtime-150_http_c), [`http_header_lines`](clojure-codegen-runtime-150_http_c), [`http_resp_size`](clojure-codegen-runtime-150_http_c), [`http_resp_trailer`](clojure-codegen-runtime-150_http_c), [`sb_num`](clojure-codegen-runtime-150_http_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_reserve`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`sb_write`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (1): `http_test_render` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L104))  

### `cljn_serialize_http_response`

**c function** · `extern` · [lines 424–433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L424-L433)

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

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L611](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L611))  
**Calls** (5): [`HttpResp`](clojure-codegen-runtime-150_http_c), [`http_resp_read`](clojure-codegen-runtime-150_http_c), [`http_resp_write`](clojure-codegen-runtime-150_http_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`sb_init`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (3): `main` in [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L95)), `test_http_serialize_allocates_only_its_result` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L144)), `http_test_serialize_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L843](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L843))
