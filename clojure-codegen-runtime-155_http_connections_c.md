# `src/compiler/clojure-codegen/runtime/155_http_connections.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [155_http_connections.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c) · **Language:** C · **Lines:** 291 · **Functions:** 21 (21 documented)

## Overview

Persistent connections of the loopback HTTP provider (ADR-0025, #678).

A server handle owns one HttpConns: a private epoll set (listener, stop pipe and
clients), a fixed table of client connections, and a FIFO queue of connections
that hold a complete request. This fragment frames requests and keeps the
table; 160_server.c waits on the set, raises categorized errors and writes
responses. Nothing here throws or allocates a Value.

INVARIANT: a client is armed in the epoll set (EPOLLONESHOT) only while it is
reading, never while it is queued or being answered, so one connection yields
at most one request per turn and an idle peer never delays a ready one. A new
client joins the set only when its first receive finds no complete request:
a client that sends right after connecting costs no epoll_ctl. Sockets stay
blocking; every receive and send passes MSG_DONTWAIT.
Ownership: every descriptor and buffer belongs to the table; http_conns_free
closes and frees them all.

## At a glance

- **Defines:** 21 c function, 1 enum, 2 struct
- **Used by:** [160_server.c](clojure-codegen-runtime-160_server_c) (24), [10_gc.c](clojure-codegen-runtime-10_gc_c) (3), [00_types.c](clojure-codegen-runtime-00_types_c) (2)
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L33) | enum | `(anonymous)` | *undocumented* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L35) | struct | `HttpConn` | *undocumented* |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L46) | struct | `HttpConns` | *undocumented* |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L61) | c function | `http_now_ms` | Milliseconds of the C11 calendar clock. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L69) | c function | `http_header_end` | Offset just past the CRLFCRLF that ends the header block of `buf[0, len)`, or -1 when it has not arrived. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L79) | c function | `http_ascii_lower` | `c` in ASCII lowercase. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L83) | c function | `http_ascii_case_equal` | Whether `buf[at, at + n)` equals the lowercase `text` without regard to ASCII case. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L92) | c function | `http_header_value_at` | Start of the value of the header `name` (lowercase, with its colon) in `buf[0, hend)`, matched at a line start without regard to case, or -1. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L106) | c function | `http_request_end` | Total bytes of the first request in `buf[0, len)` (header block plus its Content-Length), or -1 while the header block is incomplete. |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L120) | c function | `http_request_keeps_alive` | Whether the request `buf[0, n)` allows its connection to stay open (ADR-0025 §3): an HTTP/1.1 request line and no `Connection: close`. |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L132) | c function | `http_conn_arm` | Arm slot `i` for one readiness event, adding it to the epoll set on first use. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L143) | c function | `http_conns_watch` | Register a descriptor that is not a client (listener or stop pipe) for level-triggered input. |
| [152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L152) | c function | `http_conns_new` | A new empty table with its epoll descriptor, or NULL when epoll_create1 or the allocation fails. |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L167) | c function | `http_conn_close` | Close slot `i`: its descriptor (which also leaves the epoll set) and buffer. |
| [178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L178) | c function | `http_conns_free` | Close every connection and the epoll descriptor, then free the table. |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L188) | c function | `http_conns_add` | Take ownership of the accepted descriptor `fd` in a free slot, in the reading state but not yet in the epoll set, or close it at once when the table is full. |
| [204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L204) | c function | `http_conns_enqueue` | Append slot `i` to the ready queue. |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L211) | c function | `http_conns_dequeue` | Remove and return the oldest queued slot that is still open, or -1. |
| [223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L223) | c function | `http_conn_has_request` | Whether slot `i` holds a complete request or one that can no longer fit, so that the server must answer it. |
| [231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L231) | c function | `http_conn_continue` | Queue slot `i` if it holds a request, otherwise arm it to read more. |
| [242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L242) | c function | `http_conn_grow` | Make room for more bytes in slot `c`: doubles the buffer up to HTTP_MAX_REQUEST. |
| [257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L257) | c function | `http_conn_receive` | Read what slot `i` has received, after a readiness event or speculatively right after accept. |
| [276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L276) | c function | `http_conn_consume` | Drop the first `n` received bytes of slot `c`, keeping any that follow. |
| [283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L283) | c function | `http_conns_close_idle` | Close the reading connections idle for HTTP_KEEPALIVE_IDLE_MS at `now`. |

## Items

### `(anonymous)`

**enum** · [lines 33–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L33)

```c
enum { HTTP_CONN_FREE = 0, HTTP_CONN_READING, HTTP_CONN_QUEUED, HTTP_CONN_CURRENT };
```

*undocumented.*

### `HttpConn`

**struct** · [lines 35–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L35-L44)

```c
typedef struct
```

*undocumented.*

**Used by** (9): `HttpConns` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L55)), `http_conn_close` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L168)), `http_conns_add` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L195)), `http_conn_has_request` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L223)), `http_conn_grow` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L242)), `http_conn_receive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L258)), `http_conn_consume` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L276)), `http_conns_close_idle` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L285)), `http_take_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L297))  

### `HttpConns`

**struct** · [lines 46–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L46-L56)

```c
struct HttpConns
```

*undocumented.*

**Used by** (21): `(top level)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L153)), `(anonymous)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/00_types.c#L154)), `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L60)), `http_conn_arm` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L132)), `http_conns_watch` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L143)), `http_conns_new` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L152)), `http_conn_close` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L167)), `http_conns_free` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L178)), `http_conns_add` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L188)), `http_conns_enqueue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L204)), `http_conns_dequeue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L211)), `http_conn_continue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L231)) and 9 more  
**Calls** (1): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c)  

### `http_now_ms`

**c function** · `static` · [lines 61–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L61-L65)

```c
static int64_t http_now_ms(void)
```

Milliseconds of the C11 calendar clock. The runtime builds as strict C11, which
hides clock_gettime; a clock step only moves the idle deadlines of open
connections and the accept timeout.

**Used by** (1): `http_next_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L254))  

### `http_header_end`

**c function** · `static` · [lines 69–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L69-L76)

```c
static int64_t http_header_end(const char *buf, int64_t len)
```

Offset just past the CRLFCRLF that ends the header block of `buf[0, len)`, or
-1 when it has not arrived. Pure; O(len).

**Used by** (2): `http_request_end` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L107)), `http_request_keeps_alive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L124))  

### `http_ascii_lower`

**c function** · `static` · [lines 79–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L79)

```c
static char http_ascii_lower(char c)
```

`c` in ASCII lowercase. Pure.

**Used by** (1): `http_ascii_case_equal` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L85))  

### `http_ascii_case_equal`

**c function** · `static` · [lines 83–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L83-L88)

```c
static int http_ascii_case_equal(const char *buf, int64_t at, const char *text, size_t n)
```

Whether `buf[at, at + n)` equals the lowercase `text` without regard to ASCII
case. The caller guarantees the range is in bounds. Pure.

**Used by** (2): `http_header_value_at` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L95)), `http_request_keeps_alive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L127))  
**Calls** (1): [`http_ascii_lower`](clojure-codegen-runtime-155_http_connections_c)  

### `http_header_value_at`

**c function** · `static` · [lines 92–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L92-L102)

```c
static int64_t http_header_value_at(const char *buf, int64_t hend, const char *name)
```

Start of the value of the header `name` (lowercase, with its colon) in
`buf[0, hend)`, matched at a line start without regard to case, or -1. Pure.

**Used by** (2): `http_request_end` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L109)), `http_request_keeps_alive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L125))  
**Calls** (1): [`http_ascii_case_equal`](clojure-codegen-runtime-155_http_connections_c)  

### `http_request_end`

**c function** · `static` · [lines 106–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L106-L116)

```c
static int64_t http_request_end(const char *buf, int64_t len)
```

Total bytes of the first request in `buf[0, len)` (header block plus its
Content-Length), or -1 while the header block is incomplete. Pure.

**Used by** (2): `http_conn_has_request` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L224)), `http_take_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L302))  
**Calls** (2): [`http_header_end`](clojure-codegen-runtime-155_http_connections_c), [`http_header_value_at`](clojure-codegen-runtime-155_http_connections_c)  
**Exercised by tests** (2): `http_test_recv_response` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L591](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L591)), `test_http_keep_alive_rules` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L620](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L620))  

### `http_request_keeps_alive`

**c function** · `static` · [lines 120–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L120-L128)

```c
static int http_request_keeps_alive(const char *buf, int64_t n)
```

Whether the request `buf[0, n)` allows its connection to stay open
(ADR-0025 §3): an HTTP/1.1 request line and no `Connection: close`. Pure.

**Used by** (1): `http_take_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L305))  
**Calls** (3): [`http_ascii_case_equal`](clojure-codegen-runtime-155_http_connections_c), [`http_header_end`](clojure-codegen-runtime-155_http_connections_c), [`http_header_value_at`](clojure-codegen-runtime-155_http_connections_c)  
**Exercised by tests** (1): `test_http_keep_alive_rules` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L616))  

### `http_conn_arm`

**c function** · `static` · [lines 132–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L132-L139)

```c
static int http_conn_arm(HttpConns *cs, int i)
```

Arm slot `i` for one readiness event, adding it to the epoll set on first use.
Returns the epoll_ctl result.

**Used by** (1): `http_conn_continue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L237))  
**Calls** (1): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_watch`

**c function** · `static` · [lines 143–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L143-L148)

```c
static int http_conns_watch(HttpConns *cs, int fd, uint64_t tag)
```

Register a descriptor that is not a client (listener or stop pipe) for
level-triggered input. Returns the epoll_ctl result.

**Used by** (1): `http_server_conns` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L113))  
**Calls** (1): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_new`

**c function** · `static` · [lines 152–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L152-L163)

```c
static HttpConns *http_conns_new(void)
```

A new empty table with its epoll descriptor, or NULL when epoll_create1 or the
allocation fails. Ownership: the caller frees it with http_conns_free.

**Used by** (1): `http_server_conns` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L107))  
**Calls** (1): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conn_close`

**c function** · `static` · [lines 167–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L167-L174)

```c
static void http_conn_close(HttpConns *cs, int i)
```

Close slot `i`: its descriptor (which also leaves the epoll set) and buffer.
A queued slot stays in the ring and is skipped when popped.

**Used by** (6): `http_conns_free` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L180)), `http_conn_continue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L237)), `http_conn_receive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L265)), `http_conns_close_idle` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L287)), `http_drop_unanswered` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L283)), `http_finish_current` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L363))  
**Calls** (2): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_free`

**c function** · `static` · [lines 178–183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L178-L183)

```c
static void http_conns_free(HttpConns *cs)
```

Close every connection and the epoll descriptor, then free the table.
Accepts NULL.

**Used by** (4): `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L60)), `gc_finalize` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L310)), `http_server_conns` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L116)), `cljn_http_server_close` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L410))  
**Calls** (2): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_close`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_add`

**c function** · `static` · [lines 188–201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L188-L201)

```c
static int http_conns_add(HttpConns *cs, int fd, int64_t now)
```

Take ownership of the accepted descriptor `fd` in a free slot, in the reading
state but not yet in the epoll set, or close it at once when the table is full.
Returns the slot or -1.

**Used by** (1): `http_accept_one` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L226))  
**Calls** (2): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_enqueue`

**c function** · `static` · [lines 204–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L204-L208)

```c
static void http_conns_enqueue(HttpConns *cs, int i)
```

Append slot `i` to the ready queue.

**Used by** (2): `http_conn_continue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L233)), `http_conn_receive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L260))  
**Calls** (1): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_dequeue`

**c function** · `static` · [lines 211–219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L211-L219)

```c
static int http_conns_dequeue(HttpConns *cs)
```

Remove and return the oldest queued slot that is still open, or -1.

**Used by** (1): `http_next_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L258))  
**Calls** (1): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conn_has_request`

**c function** · `static` · [lines 223–227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L223-L227)

```c
static int http_conn_has_request(const HttpConn *c)
```

Whether slot `i` holds a complete request or one that can no longer fit, so
that the server must answer it. Pure.

**Used by** (1): `http_conn_continue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L232))  
**Calls** (2): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c), [`http_request_end`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conn_continue`

**c function** · `static` · [lines 231–238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L231-L238)

```c
static void http_conn_continue(HttpConns *cs, int i)
```

Queue slot `i` if it holds a request, otherwise arm it to read more. Closes the
connection when rearming fails.

**Used by** (2): `http_conn_receive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L272)), `http_finish_current` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L366))  
**Calls** (5): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_arm`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_close`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_has_request`](clojure-codegen-runtime-155_http_connections_c), [`http_conns_enqueue`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conn_grow`

**c function** · `static` · [lines 242–249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L242-L249)

```c
static int http_conn_grow(HttpConn *c)
```

Make room for more bytes in slot `c`: doubles the buffer up to
HTTP_MAX_REQUEST. Returns 0 when the buffer is already at the limit.

**Used by** (1): `http_conn_receive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L259))  
**Calls** (2): [`xrealloc`](clojure-codegen-runtime-10_gc_c), [`HttpConn`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conn_receive`

**c function** · `static` · [lines 257–273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L257-L273)

```c
static void http_conn_receive(HttpConns *cs, int i, int64_t now)
```

Read what slot `i` has received, after a readiness event or speculatively
right after accept. A peer that closed,
a receive error or a full buffer without a request ends or queues the
connection; otherwise it is queued when a request is complete, or rearmed.

**Used by** (2): `http_accept_one` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L227)), `http_handle_events` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L240))  
**Calls** (6): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_close`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_continue`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_grow`](clojure-codegen-runtime-155_http_connections_c), [`http_conns_enqueue`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conn_consume`

**c function** · `static` · [lines 276–279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L276-L279)

```c
static void http_conn_consume(HttpConn *c, size_t n)
```

Drop the first `n` received bytes of slot `c`, keeping any that follow.

**Used by** (1): `http_take_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L307))  
**Calls** (1): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_close_idle`

**c function** · `static` · [lines 283–290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/155_http_connections.c#L283-L290)

```c
static void http_conns_close_idle(HttpConns *cs, int64_t now)
```

Close the reading connections idle for HTTP_KEEPALIVE_IDLE_MS at `now`.
O(HTTP_MAX_CONNECTIONS); the server calls it at most once per second.

**Used by** (1): `http_next_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L264))  
**Calls** (3): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_close`](clojure-codegen-runtime-155_http_connections_c)
