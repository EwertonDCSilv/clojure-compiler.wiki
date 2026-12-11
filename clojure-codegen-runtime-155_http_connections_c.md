# `src/compiler/clojure-codegen/runtime/155_http_connections.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [155_http_connections.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c) · **Language:** C · **Lines:** 299 · **Functions:** 21 (21 documented)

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
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L35) | enum | `HTTP_CONN_FREE…` | Lifecycle of a connection slot: unused; reading a request; queued with a complete (or oversized) request awaiting its turn; or being answered. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L40) | struct | `HttpConn` | One client connection: its socket, lifecycle state and receive buffer, the number of requests served and the time of the last received bytes, which drives the… |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L54) | struct | `HttpConns` | Connection table of one server (ADR-0025): the epoll set, a fixed array of HTTP_MAX_CONNECTIONS slots and a FIFO ring of slots that hold a request. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L69) | c function | `http_now_ms` | Milliseconds of the C11 calendar clock. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L77) | c function | `http_header_end` | Offset just past the CRLFCRLF that ends the header block of `buf[0, len)`, or -1 when it has not arrived. |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L87) | c function | `http_ascii_lower` | `c` in ASCII lowercase. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L91) | c function | `http_ascii_case_equal` | Whether `buf[at, at + n)` equals the lowercase `text` without regard to ASCII case. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L100) | c function | `http_header_value_at` | Start of the value of the header `name` (lowercase, with its colon) in `buf[0, hend)`, matched at a line start without regard to case, or -1. |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L114) | c function | `http_request_end` | Total bytes of the first request in `buf[0, len)` (header block plus its Content-Length), or -1 while the header block is incomplete. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L128) | c function | `http_request_keeps_alive` | Whether the request `buf[0, n)` allows its connection to stay open (ADR-0025 §3): an HTTP/1.1 request line and no `Connection: close`. |
| [140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L140) | c function | `http_conn_arm` | Arm slot `i` for one readiness event, adding it to the epoll set on first use. |
| [151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L151) | c function | `http_conns_watch` | Register a descriptor that is not a client (listener or stop pipe) for level-triggered input. |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L160) | c function | `http_conns_new` | A new empty table with its epoll descriptor, or NULL when epoll_create1 or the allocation fails. |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L175) | c function | `http_conn_close` | Close slot `i`: its descriptor (which also leaves the epoll set) and buffer. |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L186) | c function | `http_conns_free` | Close every connection and the epoll descriptor, then free the table. |
| [196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L196) | c function | `http_conns_add` | Take ownership of the accepted descriptor `fd` in a free slot, in the reading state but not yet in the epoll set, or close it at once when the table is full. |
| [212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L212) | c function | `http_conns_enqueue` | Append slot `i` to the ready queue. |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L219) | c function | `http_conns_dequeue` | Remove and return the oldest queued slot that is still open, or -1. |
| [231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L231) | c function | `http_conn_has_request` | Whether slot `i` holds a complete request or one that can no longer fit, so that the server must answer it. |
| [239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L239) | c function | `http_conn_continue` | Queue slot `i` if it holds a request, otherwise arm it to read more. |
| [250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L250) | c function | `http_conn_grow` | Make room for more bytes in slot `c`: doubles the buffer up to HTTP_MAX_REQUEST. |
| [265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L265) | c function | `http_conn_receive` | Read what slot `i` has received, after a readiness event or speculatively right after accept. |
| [284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L284) | c function | `http_conn_consume` | Drop the first `n` received bytes of slot `c`, keeping any that follow. |
| [291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L291) | c function | `http_conns_close_idle` | Close the reading connections idle for HTTP_KEEPALIVE_IDLE_MS at `now`. |

## Items

### `HTTP_CONN_FREE…`

**enum** · [lines 35–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L35)

```c
enum { … }
```

Lifecycle of a connection slot: unused; reading a request; queued with a
complete (or oversized) request awaiting its turn; or being answered.

### `HttpConn`

**struct** · [lines 40–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L40-L49)

```c
typedef struct { … } HttpConn;
```

One client connection: its socket, lifecycle state and receive buffer, the
number of requests served and the time of the last received bytes, which
drives the keep-alive idle timeout.

**Used by** (9): `HttpConns` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L63)), `http_conn_close` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L176)), `http_conns_add` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L203)), `http_conn_has_request` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L231)), `http_conn_grow` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L250)), `http_conn_receive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L266)), `http_conn_consume` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L284)), `http_conns_close_idle` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L293)), `http_take_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L299))  

### `HttpConns`

**struct** · [lines 54–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L54-L64)

```c
struct HttpConns { … }
```

Connection table of one server (ADR-0025): the epoll set, a fixed array of
HTTP_MAX_CONNECTIONS slots and a FIFO ring of slots that hold a request.
Owned by its HttpServer; http_conns_free releases every descriptor and buffer.

**Used by** (21): `(top level)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L154)), `HttpServer` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L159)), `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L60)), `http_conn_arm` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L140)), `http_conns_watch` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L151)), `http_conns_new` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L160)), `http_conn_close` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L175)), `http_conns_free` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L186)), `http_conns_add` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L196)), `http_conns_enqueue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L212)), `http_conns_dequeue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L219)), `http_conn_continue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L239)) and 9 more  
**Calls** (1): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c)  

### `http_now_ms`

**c function** · `static` · [lines 69–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L69-L73)

```c
static int64_t http_now_ms(void)
```

Milliseconds of the C11 calendar clock. The runtime builds as strict C11, which
hides clock_gettime; a clock step only moves the idle deadlines of open
connections and the accept timeout.

**Used by** (1): `http_next_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L256))  

### `http_header_end`

**c function** · `static` · [lines 77–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L77-L84)

```c
static int64_t http_header_end(const char *buf, int64_t len)
```

Offset just past the CRLFCRLF that ends the header block of `buf[0, len)`, or
-1 when it has not arrived. Pure; O(len).

**Used by** (2): `http_request_end` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L115)), `http_request_keeps_alive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L132))  

### `http_ascii_lower`

**c function** · `static` · [lines 87–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L87)

```c
static char http_ascii_lower(char c)
```

`c` in ASCII lowercase. Pure.

**Used by** (1): `http_ascii_case_equal` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L93))  

### `http_ascii_case_equal`

**c function** · `static` · [lines 91–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L91-L96)

```c
static int http_ascii_case_equal(const char *buf, int64_t at, const char *text, size_t n)
```

Whether `buf[at, at + n)` equals the lowercase `text` without regard to ASCII
case. The caller guarantees the range is in bounds. Pure.

**Used by** (2): `http_header_value_at` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L103)), `http_request_keeps_alive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L135))  
**Calls** (1): [`http_ascii_lower`](clojure-codegen-runtime-155_http_connections_c)  

### `http_header_value_at`

**c function** · `static` · [lines 100–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L100-L110)

```c
static int64_t http_header_value_at(const char *buf, int64_t hend, const char *name)
```

Start of the value of the header `name` (lowercase, with its colon) in
`buf[0, hend)`, matched at a line start without regard to case, or -1. Pure.

**Used by** (2): `http_request_end` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L117)), `http_request_keeps_alive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L133))  
**Calls** (1): [`http_ascii_case_equal`](clojure-codegen-runtime-155_http_connections_c)  

### `http_request_end`

**c function** · `static` · [lines 114–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L114-L124)

```c
static int64_t http_request_end(const char *buf, int64_t len)
```

Total bytes of the first request in `buf[0, len)` (header block plus its
Content-Length), or -1 while the header block is incomplete. Pure.

**Used by** (2): `http_conn_has_request` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L232)), `http_take_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L304))  
**Calls** (2): [`http_header_end`](clojure-codegen-runtime-155_http_connections_c), [`http_header_value_at`](clojure-codegen-runtime-155_http_connections_c)  
**Exercised by tests** (2): `http_test_recv_response` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L591](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L591)), `test_http_keep_alive_rules` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L620](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L620))  

### `http_request_keeps_alive`

**c function** · `static` · [lines 128–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L128-L136)

```c
static int http_request_keeps_alive(const char *buf, int64_t n)
```

Whether the request `buf[0, n)` allows its connection to stay open
(ADR-0025 §3): an HTTP/1.1 request line and no `Connection: close`. Pure.

**Used by** (1): `http_take_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L307))  
**Calls** (3): [`http_ascii_case_equal`](clojure-codegen-runtime-155_http_connections_c), [`http_header_end`](clojure-codegen-runtime-155_http_connections_c), [`http_header_value_at`](clojure-codegen-runtime-155_http_connections_c)  
**Exercised by tests** (1): `test_http_keep_alive_rules` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L616))  

### `http_conn_arm`

**c function** · `static` · [lines 140–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L140-L147)

```c
static int http_conn_arm(HttpConns *cs, int i)
```

Arm slot `i` for one readiness event, adding it to the epoll set on first use.
Returns the epoll_ctl result.

**Used by** (1): `http_conn_continue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L245))  
**Calls** (1): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_watch`

**c function** · `static` · [lines 151–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L151-L156)

```c
static int http_conns_watch(HttpConns *cs, int fd, uint64_t tag)
```

Register a descriptor that is not a client (listener or stop pipe) for
level-triggered input. Returns the epoll_ctl result.

**Used by** (1): `http_server_conns` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L115))  
**Calls** (1): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_new`

**c function** · `static` · [lines 160–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L160-L171)

```c
static HttpConns *http_conns_new(void)
```

A new empty table with its epoll descriptor, or NULL when epoll_create1 or the
allocation fails. Ownership: the caller frees it with http_conns_free.

**Used by** (1): `http_server_conns` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L109))  
**Calls** (1): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conn_close`

**c function** · `static` · [lines 175–182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L175-L182)

```c
static void http_conn_close(HttpConns *cs, int i)
```

Close slot `i`: its descriptor (which also leaves the epoll set) and buffer.
A queued slot stays in the ring and is skipped when popped.

**Used by** (6): `http_conns_free` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L188)), `http_conn_continue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L245)), `http_conn_receive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L273)), `http_conns_close_idle` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L295)), `http_drop_unanswered` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L285)), `http_finish_current` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L365))  
**Calls** (2): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_free`

**c function** · `static` · [lines 186–191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L186-L191)

```c
static void http_conns_free(HttpConns *cs)
```

Close every connection and the epoll descriptor, then free the table.
Accepts NULL.

**Used by** (4): `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L60)), `gc_finalize` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L336)), `http_server_conns` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L118)), `cljn_http_server_close` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L412))  
**Calls** (2): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_close`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_add`

**c function** · `static` · [lines 196–209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L196-L209)

```c
static int http_conns_add(HttpConns *cs, int fd, int64_t now)
```

Take ownership of the accepted descriptor `fd` in a free slot, in the reading
state but not yet in the epoll set, or close it at once when the table is full.
Returns the slot or -1.

**Used by** (1): `http_accept_one` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L228))  
**Calls** (2): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_enqueue`

**c function** · `static` · [lines 212–216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L212-L216)

```c
static void http_conns_enqueue(HttpConns *cs, int i)
```

Append slot `i` to the ready queue.

**Used by** (2): `http_conn_continue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L241)), `http_conn_receive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L268))  
**Calls** (1): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_dequeue`

**c function** · `static` · [lines 219–227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L219-L227)

```c
static int http_conns_dequeue(HttpConns *cs)
```

Remove and return the oldest queued slot that is still open, or -1.

**Used by** (1): `http_next_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L260))  
**Calls** (1): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conn_has_request`

**c function** · `static` · [lines 231–235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L231-L235)

```c
static int http_conn_has_request(const HttpConn *c)
```

Whether slot `i` holds a complete request or one that can no longer fit, so
that the server must answer it. Pure.

**Used by** (1): `http_conn_continue` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L240))  
**Calls** (2): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c), [`http_request_end`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conn_continue`

**c function** · `static` · [lines 239–246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L239-L246)

```c
static void http_conn_continue(HttpConns *cs, int i)
```

Queue slot `i` if it holds a request, otherwise arm it to read more. Closes the
connection when rearming fails.

**Used by** (2): `http_conn_receive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L280)), `http_finish_current` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L368))  
**Calls** (5): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_arm`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_close`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_has_request`](clojure-codegen-runtime-155_http_connections_c), [`http_conns_enqueue`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conn_grow`

**c function** · `static` · [lines 250–257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L250-L257)

```c
static int http_conn_grow(HttpConn *c)
```

Make room for more bytes in slot `c`: doubles the buffer up to
HTTP_MAX_REQUEST. Returns 0 when the buffer is already at the limit.

**Used by** (1): `http_conn_receive` in [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L267))  
**Calls** (2): [`xrealloc`](clojure-codegen-runtime-10_gc_c), [`HttpConn`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conn_receive`

**c function** · `static` · [lines 265–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L265-L281)

```c
static void http_conn_receive(HttpConns *cs, int i, int64_t now)
```

Read what slot `i` has received, after a readiness event or speculatively
right after accept. A peer that closed,
a receive error or a full buffer without a request ends or queues the
connection; otherwise it is queued when a request is complete, or rearmed.

**Used by** (2): `http_accept_one` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L229)), `http_handle_events` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L242))  
**Calls** (6): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_close`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_continue`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_grow`](clojure-codegen-runtime-155_http_connections_c), [`http_conns_enqueue`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conn_consume`

**c function** · `static` · [lines 284–287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L284-L287)

```c
static void http_conn_consume(HttpConn *c, size_t n)
```

Drop the first `n` received bytes of slot `c`, keeping any that follow.

**Used by** (1): `http_take_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L309))  
**Calls** (1): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c)  

### `http_conns_close_idle`

**c function** · `static` · [lines 291–298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/155_http_connections.c#L291-L298)

```c
static void http_conns_close_idle(HttpConns *cs, int64_t now)
```

Close the reading connections idle for HTTP_KEEPALIVE_IDLE_MS at `now`.
O(HTTP_MAX_CONNECTIONS); the server calls it at most once per second.

**Used by** (1): `http_next_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L266))  
**Calls** (3): [`HttpConn`](clojure-codegen-runtime-155_http_connections_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_close`](clojure-codegen-runtime-155_http_connections_c)
