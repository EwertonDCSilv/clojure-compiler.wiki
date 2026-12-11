# `src/compiler/clojure-codegen/runtime/160_server.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [160_server.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c) · **Language:** C · **Lines:** 421 · **Functions:** 25 (25 documented)

## Overview

Loopback HTTP/1.1 provider (ADR-0013 Gate 4, §3/§4; ADR-0025).

A narrow synchronous socket provider that the Clojure service loop drives; the
C side never retains or invokes a Clojure closure. accept returns the next
complete request from any persistent connection, respond answers the
connection that produced it, and the connection table of 155_http_connections.c
keeps the rest open. Requests are parsed by the strict parser (150_http.c).
The listener binds 127.0.0.1 unless the caller names an IPv4 address (#645);
port 0 yields an ephemeral port readable through
getsockname.

ABI: no descriptor, sockaddr, or FILE* becomes a Clojure integer or collection.
GC: the handle is a leaf whose sweep closes leaked descriptors; explicit close
is idempotent. The listener is nonblocking and every client receive and send
passes MSG_DONTWAIT, so one stuck peer cannot hang the loop.

SIGINT/SIGTERM become a stop request through a self-pipe once the server opens,
or once a program without a server calls process-stop-handler! (#647).

## At a glance

- **Defines:** 25 c function
- **Entry points** (public or exported): `cljn_process_stop_handler`, `cljn_process_stop_requested`, `cljn_http_server_open`, `cljn_http_server_open_host`, `cljn_http_server_port`, `cljn_http_server_accept`, `cljn_http_server_respond`, `cljn_http_server_stop`, `cljn_http_server_close`
- **Used by:** [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (9)
- **Depends on:** [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) (24), [10_gc.c](clojure-codegen-runtime-10_gc_c) (14), [00_types.c](clojure-codegen-runtime-00_types_c) (13), [150_http.c](clojure-codegen-runtime-150_http_c) (4), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (2), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (2), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (1), [90_print.c](clojure-codegen-runtime-90_print_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (22)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L45) | c function | `http_stop_handler` | SIGINT and SIGTERM handler: sets the stop flag and wakes a blocked wait through the self-pipe. |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L57) | c function | `http_install_signals` | Install the stop handler once. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L74) | c function | `cljn_process_stop_handler` | (process-stop-handler!) -> nil. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L82) | c function | `cljn_process_stop_requested` | (process-stop-requested?) -> boolean. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L89) | c function | `net_throw` | Build and throw a categorized network error. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L102) | c function | `http_configure_listener` | Make the listener nonblocking, so an accept after a stale readiness event returns EAGAIN instead of blocking (#477). |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L108) | c function | `http_server_conns` | The connection table of a new server, watching `listen_fd` and the stop pipe. |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L125) | c function | `http_port_of` | Port number of `port_v`; dies unless it is a fixnum in 0..65535. |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L136) | c function | `http_host_address` | IPv4 address of the dotted-quad string `host_v` (#645), in network byte order. |
| [158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L158) | c function | `http_server_listen` | Bind `address` (network byte order) and `port`, listen with a SOMAXCONN backlog (the kernel caps it at net.core.somaxconn) and return the server handle. |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L186) | c function | `cljn_http_server_open` | (http-server-open port) -> handle. |
| [194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L194) | c function | `cljn_http_server_open_host` | (http-server-open port host) -> handle (#645). |
| [200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L200) | c function | `cljn_http_server_port` | (http-server-port server) -> the bound port (after ephemeral assignment). |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L219) | c function | `http_accept_one` | Accept one pending connection and receive its first bytes at once: a client usually sends its request right after connecting. |
| [235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L235) | c function | `http_handle_events` | Dispatch one batch of `n` readiness events. |
| [254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L254) | c function | `http_next_request` | Block until a connection holds a request and return its slot, or -1 when the server must stop (stop request, stop pipe or EINTR). |
| [282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L282) | c function | `http_drop_unanswered` | Close the connection of a request that was taken but never answered. |
| [297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L297) | c function | `http_take_request` | Make slot `i` the connection being answered and return its parsed request. |
| [319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L319) | c function | `cljn_http_server_accept` | (http-server-accept server) -> request map, or nil when the server must stop. |
| [330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L330) | c function | `http_wait_writable` | Wait up to HTTP_WRITE_TIMEOUT_MS until `fd` accepts more bytes. |
| [340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L340) | c function | `http_send_all` | Send all `len` bytes of `p` on `fd` without blocking in send. |
| [359](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L359) | c function | `http_finish_current` | After the response of the current request: close its connection, or keep it and serve or await its next request. |
| [378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L378) | c function | `cljn_http_server_respond` | (http-server-respond server response) -> nil. |
| [396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L396) | c function | `cljn_http_server_stop` | (http-server-stop server) -> nil. |
| [409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L409) | c function | `cljn_http_server_close` | (http-server-close server) -> nil. |

## Items

### `http_stop_handler`

**c function** · `static` · [lines 45–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L45-L53)

```c
static void http_stop_handler(int sig)
```

SIGINT and SIGTERM handler: sets the stop flag and wakes a blocked wait through
the self-pipe. Async-signal-safe: it only stores the flag and calls write(2).

### `http_install_signals`

**c function** · `static` · [lines 57–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L57-L67)

```c
static void http_install_signals(void)
```

Install the stop handler once. Without a pipe (descriptor exhaustion) the
signals still set the flag; only the wakeup of a blocked accept is lost, and
poll then returns on EINTR.

**Used by** (2): `cljn_process_stop_handler` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L75)), `http_server_listen` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L174))  

### `cljn_process_stop_handler`

**c function** · `extern` · [lines 74–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L74-L77)

```c
Value cljn_process_stop_handler(void)
```

(process-stop-handler!) -> nil. Installs the SIGINT/SIGTERM handler the HTTP
server uses, so a program without a server, such as a consumer loop, can poll
process-stop-requested? and leave through its normal path, running its
`finally` forms (#647). Afterwards those signals no longer terminate the
process. Idempotent; allocates nothing.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L578](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L578))  
**Calls** (1): [`http_install_signals`](clojure-codegen-runtime-160_server_c)  
**Exercised by tests** (1): `test_process_stop_handler_records_signals` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L942](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L942))  

### `cljn_process_stop_requested`

**c function** · `extern` · [lines 82–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L82-L84)

```c
Value cljn_process_stop_requested(void)
```

(process-stop-requested?) -> boolean. True once SIGINT or SIGTERM arrived after
the handler was installed (by process-stop-handler! or http-server-open), or
after http-server-stop. Reads the atomic flag; allocates nothing (#647).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L579](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L579))  
**Exercised by tests** (1): `test_process_stop_handler_records_signals` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L941](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L941))  

### `net_throw`

**c function** · `static` · [lines 89–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L89-L98)

```c
static void net_throw(const char *kind, const char *op, int status, int err)
```

Build and throw a categorized network error.
GC: builds the map in a no-GC region, because its keyword arguments are
unrooted between allocations; the unwind restores `gc_disabled` (#477).

**Used by** (7): `http_server_conns` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L113)), `http_host_address` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L139)), `http_server_listen` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L160)), `cljn_http_server_port` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L206)), `http_accept_one` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L225)), `http_next_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L264)), `http_take_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L305))  
**Calls** (4): [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c)  

### `http_configure_listener`

**c function** · `static` · [lines 102–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L102-L104)

```c
static void http_configure_listener(int fd)
```

Make the listener nonblocking, so an accept after a stale readiness event
returns EAGAIN instead of blocking (#477).

**Used by** (1): `http_server_listen` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L173))  

### `http_server_conns`

**c function** · `static` · [lines 108–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L108-L123)

```c
static HttpConns *http_server_conns(int listen_fd)
```

The connection table of a new server, watching `listen_fd` and the stop pipe.
Closes `listen_fd` and throws server-failed (500) when the table cannot be
created.

**Used by** (1): `http_server_listen` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L175))  
**Calls** (5): [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conns_free`](clojure-codegen-runtime-155_http_connections_c), [`http_conns_new`](clojure-codegen-runtime-155_http_connections_c), [`http_conns_watch`](clojure-codegen-runtime-155_http_connections_c), [`net_throw`](clojure-codegen-runtime-160_server_c)  

### `http_port_of`

**c function** · `static` · [lines 125–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L125-L130)

```c
static uint16_t http_port_of(Value port_v)
```

Port number of `port_v`; dies unless it is a fixnum in 0..65535.

**Used by** (2): `cljn_http_server_open` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L187)), `cljn_http_server_open_host` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L195))  
**Calls** (2): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c)  

### `http_host_address`

**c function** · `static` · [lines 136–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L136-L148)

```c
static uint32_t http_host_address(Value host_v)
```

IPv4 address of the dotted-quad string `host_v` (#645), in network byte order.
Throws :invalid-host for a non-string, an empty or over-long text, or any text
that inet_pton rejects (names such as "localhost" and IPv6 are not resolved).
GC: allocates only to build the thrown error.

**Used by** (1): `cljn_http_server_open_host` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L196))  
**Calls** (3): [`Str`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`net_throw`](clojure-codegen-runtime-160_server_c)  

### `http_server_listen`

**c function** · `static` · [lines 158–182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L158-L182)

```c
static Value http_server_listen(uint32_t address, uint16_t port)
```

Bind `address` (network byte order) and `port`, listen with a SOMAXCONN backlog
(the kernel caps it at net.core.somaxconn) and return the server handle.
Handshakes wait in this queue between two waits of the serving thread; a short
queue made Linux drop the final ACK and stall clients for a TCP retransmission
(#344). Throws server-failed (500) when the epoll set cannot be created.
GC: collects once before allocating the handle, so the garbage of program
startup does not share the first budget cycle with the first requests and
inflate the peak heap (#577); callers keep live values rooted.

**Used by** (2): `cljn_http_server_open` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L187)), `cljn_http_server_open_host` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L196))  
**Calls** (8): [`HttpServer`](clojure-codegen-runtime-00_types_c), [`gc_collect_at_phase_boundary`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_configure_listener`](clojure-codegen-runtime-160_server_c), [`http_install_signals`](clojure-codegen-runtime-160_server_c), [`http_server_conns`](clojure-codegen-runtime-160_server_c), [`net_throw`](clojure-codegen-runtime-160_server_c)  

### `cljn_http_server_open`

**c function** · `extern` · [lines 186–188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L186-L188)

```c
Value cljn_http_server_open(Value port_v)
```

(http-server-open port) -> handle. Binds 127.0.0.1:port (0 = ephemeral); see
http_server_listen for the backlog and GC contract.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L612](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L612))  
**Calls** (2): [`http_port_of`](clojure-codegen-runtime-160_server_c), [`http_server_listen`](clojure-codegen-runtime-160_server_c)  
**Exercised by tests** (4): `test_listener_queues_more_than_sixteen_handshakes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L542)), `test_server_keeps_connections_open` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L629](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L629)), `test_server_open_collects_startup_garbage` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L671)), `test_server_drops_truncated_and_skips_idle_clients` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L741](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L741))  

### `cljn_http_server_open_host`

**c function** · `extern` · [lines 194–197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L194-L197)

```c
Value cljn_http_server_open_host(Value port_v, Value host_v)
```

(http-server-open port host) -> handle (#645). Binds the IPv4 address `host`
("0.0.0.0" for every interface, as a container needs); an invalid host throws
{:cljn.error/domain :http :kind :invalid-host} before any socket is created.
GC: as cljn_http_server_open; `host_v` must be rooted by the caller.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L613](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L613))  
**Calls** (3): [`http_host_address`](clojure-codegen-runtime-160_server_c), [`http_port_of`](clojure-codegen-runtime-160_server_c), [`http_server_listen`](clojure-codegen-runtime-160_server_c)  
**Exercised by tests** (2): `http_test_open_host_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L789](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L789)), `test_server_open_host_binds_the_requested_address` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L807](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L807))  

### `cljn_http_server_port`

**c function** · `extern` · [lines 200–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L200-L208)

```c
Value cljn_http_server_port(Value sv)
```

(http-server-port server) -> the bound port (after ephemeral assignment).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L614))  
**Calls** (4): [`HttpServer`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`net_throw`](clojure-codegen-runtime-160_server_c)  
**Exercised by tests** (3): `test_listener_queues_more_than_sixteen_handshakes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L548)), `http_test_client` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L570)), `http_test_truncated_client` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L710](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L710))  

### `http_accept_one`

**c function** · `static` · [lines 219–231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L219-L231)

```c
static int http_accept_one(HttpServer *s, int64_t now)
```

Accept one pending connection and receive its first bytes at once: a client
usually sends its request right after connecting. Returns 1 when a connection
was accepted and 0 when none was pending. While accepts succeed, the next
request first tries a direct accept, up to HTTP_EAGER_ACCEPTS in a row, so a
stream of new connections costs no epoll_wait (ADR-0025 §5). Throws
accept-failed (500) on errors other than EAGAIN, EINTR and a handshake aborted
by its peer.

**Used by** (2): `http_handle_events` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L240)), `http_next_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L271))  
**Calls** (5): [`HttpServer`](clojure-codegen-runtime-00_types_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_receive`](clojure-codegen-runtime-155_http_connections_c), [`http_conns_add`](clojure-codegen-runtime-155_http_connections_c), [`net_throw`](clojure-codegen-runtime-160_server_c)  

### `http_handle_events`

**c function** · `static` · [lines 235–246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L235-L246)

```c
static int http_handle_events(HttpServer *s, const struct epoll_event *ev, int n, int64_t now)
```

Dispatch one batch of `n` readiness events. Returns 0 when the stop pipe fired
and 1 otherwise. A stale event of a connection no longer reading is ignored.

**Used by** (1): `http_next_request` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L277))  
**Calls** (3): [`HttpServer`](clojure-codegen-runtime-00_types_c), [`http_conn_receive`](clojure-codegen-runtime-155_http_connections_c), [`http_accept_one`](clojure-codegen-runtime-160_server_c)  

### `http_next_request`

**c function** · `static` · [lines 254–279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L254-L279)

```c
static int http_next_request(HttpServer *s)
```

Block until a connection holds a request and return its slot, or -1 when the
server must stop (stop request, stop pipe or EINTR). Idle connections are
closed at most once per HTTP_IDLE_SWEEP_MS. Throws accept-timeout (408) after
HTTP_ACCEPT_TIMEOUT_MS without a request and poll-failed (500) on wait errors.

**Used by** (1): `cljn_http_server_accept` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L324))  
**Calls** (8): [`HttpServer`](clojure-codegen-runtime-00_types_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conns_close_idle`](clojure-codegen-runtime-155_http_connections_c), [`http_conns_dequeue`](clojure-codegen-runtime-155_http_connections_c), [`http_now_ms`](clojure-codegen-runtime-155_http_connections_c), [`http_accept_one`](clojure-codegen-runtime-160_server_c), [`http_handle_events`](clojure-codegen-runtime-160_server_c), [`net_throw`](clojure-codegen-runtime-160_server_c)  

### `http_drop_unanswered`

**c function** · `static` · [lines 282–288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L282-L288)

```c
static void http_drop_unanswered(HttpServer *s)
```

Close the connection of a request that was taken but never answered.

**Used by** (1): `cljn_http_server_accept` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L323))  
**Calls** (3): [`HttpServer`](clojure-codegen-runtime-00_types_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_close`](clojure-codegen-runtime-155_http_connections_c)  

### `http_take_request`

**c function** · `static` · [lines 297–313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L297-L313)

```c
static Value http_take_request(HttpServer *s, int i)
```

Make slot `i` the connection being answered and return its parsed request.
The connection is closed after the response unless the request parses and
allows persistence (ADR-0025 §3). Throws request-too-large (413) for a request
that cannot fit and the parser's categorized errors.
GC: copies the request into a string; `s` must be rooted.

**Used by** (1): `cljn_http_server_accept` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L326))  
**Calls** (9): [`HttpServer`](clojure-codegen-runtime-00_types_c), [`cljn_parse_http_request`](clojure-codegen-runtime-150_http_c), [`HttpConn`](clojure-codegen-runtime-155_http_connections_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_consume`](clojure-codegen-runtime-155_http_connections_c), [`http_request_end`](clojure-codegen-runtime-155_http_connections_c), [`http_request_keeps_alive`](clojure-codegen-runtime-155_http_connections_c), [`net_throw`](clojure-codegen-runtime-160_server_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  

### `cljn_http_server_accept`

**c function** · `extern` · [lines 319–327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L319-L327)

```c
Value cljn_http_server_accept(Value sv)
```

(http-server-accept server) -> request map, or nil when the server must stop.
Waits on every persistent connection and the listener, and returns the next
complete request in FIFO order, one per connection per turn (ADR-0025 §4).
A request taken earlier and never answered has its connection closed.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L615](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L615))  
**Calls** (6): [`HttpServer`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`http_drop_unanswered`](clojure-codegen-runtime-160_server_c), [`http_next_request`](clojure-codegen-runtime-160_server_c), [`http_take_request`](clojure-codegen-runtime-160_server_c)  
**Exercised by tests** (4): `test_server_keeps_connections_open` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L638](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L638)), `http_test_accept_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L732](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L732)), `test_server_drops_truncated_and_skips_idle_clients` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L747](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L747)), `test_server_open_host_binds_the_requested_address` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L812](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L812))  

### `http_wait_writable`

**c function** · `static` · [lines 330–336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L330-L336)

```c
static int http_wait_writable(int fd)
```

Wait up to HTTP_WRITE_TIMEOUT_MS until `fd` accepts more bytes.

**Used by** (1): `http_send_all` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L348](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L348))  

### `http_send_all`

**c function** · `static` · [lines 340–355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L340-L355)

```c
static int http_send_all(int fd, const char *p, size_t len)
```

Send all `len` bytes of `p` on `fd` without blocking in send. Returns 1 when every byte
was sent and 0 when the peer is gone or stayed unwritable too long.

**Used by** (1): `cljn_http_server_respond` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L388))  
**Calls** (1): [`http_wait_writable`](clojure-codegen-runtime-160_server_c)  

### `http_finish_current`

**c function** · `static` · [lines 359–369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L359-L369)

```c
static void http_finish_current(HttpServer *s, int sent)
```

After the response of the current request: close its connection, or keep it
and serve or await its next request.

**Used by** (1): `cljn_http_server_respond` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L390))  
**Calls** (4): [`HttpServer`](clojure-codegen-runtime-00_types_c), [`HttpConns`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_close`](clojure-codegen-runtime-155_http_connections_c), [`http_conn_continue`](clojure-codegen-runtime-155_http_connections_c)  

### `cljn_http_server_respond`

**c function** · `extern` · [lines 378–392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L378-L392)

```c
Value cljn_http_server_respond(Value sv, Value response)
```

(http-server-respond server response) -> nil. Serializes into one buffer of
the exact size and sends it to the connection of the current request without
an intermediate GC string (#476). The response carries `connection: close`
and the connection closes unless it persists (ADR-0025 §3). Does nothing
without a current request. Throws the categorized serialize error for an
invalid response before any byte is sent; the request stays current.
GC: allocates no heap object; `response` must be rooted.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L616))  
**Calls** (9): [`HttpServer`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`HttpResp`](clojure-codegen-runtime-150_http_c), [`http_resp_read`](clojure-codegen-runtime-150_http_c), [`http_resp_write`](clojure-codegen-runtime-150_http_c), [`http_finish_current`](clojure-codegen-runtime-160_server_c), [`http_send_all`](clojure-codegen-runtime-160_server_c), [`sb_init`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (1): `http_test_answer` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L606](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L606))  

### `cljn_http_server_stop`

**c function** · `extern` · [lines 396–405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L396-L405)

```c
Value cljn_http_server_stop(Value sv)
```

(http-server-stop server) -> nil. Requests a graceful stop: sets the atomic flag
and wakes a blocked accept through the self-pipe. Safe from a dispatch path.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L618))  
**Calls** (2): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_http_server_close`

**c function** · `extern` · [lines 409–420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L409-L420)

```c
Value cljn_http_server_close(Value sv)
```

(http-server-close server) -> nil. Idempotent; closes every connection, the
epoll set and the listener.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L617](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L617))  
**Calls** (4): [`HttpServer`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`http_conns_free`](clojure-codegen-runtime-155_http_connections_c)  
**Exercised by tests** (6): `test_listener_queues_more_than_sixteen_handshakes` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L559](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L559)), `test_server_keeps_connections_open` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L653](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L653)), `test_server_open_collects_startup_garbage` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L678](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L678)), `test_server_drops_truncated_and_skips_idle_clients` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L763](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L763)), `http_test_open_host_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L791](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L791)), `test_server_open_host_binds_the_requested_address` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L814](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L814))
