# `src/compiler/clojure-native-cli/tests/http_keep_alive.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [http_keep_alive.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs) · **Language:** Rust · **Lines:** 248 · **Functions:** 12 (11 documented)

## Overview

Persistent HTTP connections of the native provider (ADR-0025, #678).

A compiled `cljn.pedestal.service` loop serves real loopback clients. Each
test checks one persistence rule from the client side: reuse, fairness,
closing requests, rejections, the per-connection request limit and descriptor
bounds, with and without `CLJN_GC_STRESS`.

## At a glance

- **Defines:** 12 fn, 5 test
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-value-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L39) | fn | `start` | Builds `SERVICE` into a private directory and starts it with `env`. |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L71) | fn | `connect` | A client connection with a five-second read timeout. |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L81) | fn | `drop` | *undocumented* |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L96) | fn | `status` | The status line, such as `HTTP/1.1 200 OK`. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L101) | fn | `closes` | Whether the response announces that the server closes the connection. |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L112) | fn | `read_response` | Reads one response from `stream`: the header block, then `content-length` body bytes. |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L137) | fn | `exchange` | Sends `request` on `stream` and reads its response. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L143) | fn | `closed_by_server` | Whether the server has closed `stream`: the next read reports end of file. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L149) | fn | `get` | A keep-alive GET of `path`. |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L154) | fn | `serves_many_requests_on_one_connection` | Serves several requests on one connection, with and without GC stress. |
| [166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L166) | test | `one_connection_serves_many_requests` | *test; its name states the checked behavior* |
| [172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L172) | test | `idle_and_partial_clients_do_not_block_ready_ones` | *test; its name states the checked behavior* |
| [184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L184) | test | `closing_requests_end_the_connection` | *test; its name states the checked behavior* |
| [202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L202) | test | `connection_closes_after_its_request_limit` | *test; its name states the checked behavior* |
| [216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L216) | fn | `open_descriptors` | The server's open descriptor count, measured over a fresh connection. |
| [223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L223) | fn | `settled_descriptors` | Polls the descriptor count for up to five seconds until it is at most `limit`, returning the last count seen. |
| [236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L236) | test | `dropped_connections_release_their_descriptors` | *test; its name states the checked behavior* |

## Items

### `start`

**fn** · `private` · [lines 39–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L39-L68)

```rust
fn start(name: &str, env: &[(&str, &str)]) -> Self
```

Builds `SERVICE` into a private directory and starts it with `env`.

**Calls** (1): [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (6): `(top level)` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L24)), `serves_many_requests_on_one_connection` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L155)), `idle_and_partial_clients_do_not_block_ready_ones` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L173)), `closing_requests_end_the_connection` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L185)), `connection_closes_after_its_request_limit` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L203)), `dropped_connections_release_their_descriptors` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L237))  

### `connect`

**fn** · `private` · [lines 71–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L71-L77)

```rust
fn connect(&self) -> TcpStream
```

A client connection with a five-second read timeout.

### `drop`

**fn** · `private` · [lines 81–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L81-L85)

```rust
fn drop(&mut self)
```

*undocumented.*

### `status`

**fn** · `private` · [lines 96–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L96-L98)

```rust
fn status(&self) -> &str
```

The status line, such as `HTTP/1.1 200 OK`.

### `closes`

**fn** · `private` · [lines 101–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L101-L103)

```rust
fn closes(&self) -> bool
```

Whether the response announces that the server closes the connection.

### `read_response`

**fn** · `private` · [lines 112–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L112-L134)

```rust
fn read_response(stream: &mut TcpStream) -> Response
```

Reads one response from `stream`: the header block, then `content-length`
body bytes.

#### Panics

Panics when the connection ends or times out first.

**Exercised by tests** (2): `exchange` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L139)), `idle_and_partial_clients_do_not_block_ready_ones` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L180))  

### `exchange`

**fn** · `private` · [lines 137–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L137-L140)

```rust
fn exchange(stream: &mut TcpStream, request: &str) -> Response
```

Sends `request` on `stream` and reads its response.

**Calls** (1): [`read_response`](clojure-native-cli-tests-http_keep_alive_rs)  
**Exercised by tests** (5): `serves_many_requests_on_one_connection` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L158)), `idle_and_partial_clients_do_not_block_ready_ones` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L178)), `closing_requests_end_the_connection` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L187)), `connection_closes_after_its_request_limit` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L207)), `open_descriptors` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L218))  

### `closed_by_server`

**fn** · `private` · [lines 143–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L143-L146)

```rust
fn closed_by_server(stream: &mut TcpStream) -> bool
```

Whether the server has closed `stream`: the next read reports end of file.

**Exercised by tests** (2): `closing_requests_end_the_connection` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L189)), `connection_closes_after_its_request_limit` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L212))  

### `get`

**fn** · `private` · [lines 149–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L149-L151)

```rust
fn get(path: &str) -> String
```

A keep-alive GET of `path`.

### `serves_many_requests_on_one_connection`

**fn** · `private` · [lines 154–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L154-L163)

```rust
fn serves_many_requests_on_one_connection(name: &str, env: &[(&str, &str)])
```

Serves several requests on one connection, with and without GC stress.

**Calls** (2): [`exchange`](clojure-native-cli-tests-http_keep_alive_rs), [`start`](clojure-native-cli-tests-http_keep_alive_rs)  
**Exercised by tests** (1): `one_connection_serves_many_requests` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L167))  

### `one_connection_serves_many_requests`

**test** · `private` · [lines 166–169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L166-L169)

```rust
fn one_connection_serves_many_requests()
```

*test; its name states the checked behavior.*

**Calls** (1): [`serves_many_requests_on_one_connection`](clojure-native-cli-tests-http_keep_alive_rs)  

### `idle_and_partial_clients_do_not_block_ready_ones`

**test** · `private` · [lines 172–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L172-L181)

```rust
fn idle_and_partial_clients_do_not_block_ready_ones()
```

*test; its name states the checked behavior.*

**Calls** (3): [`exchange`](clojure-native-cli-tests-http_keep_alive_rs), [`read_response`](clojure-native-cli-tests-http_keep_alive_rs), [`start`](clojure-native-cli-tests-http_keep_alive_rs)  

### `closing_requests_end_the_connection`

**test** · `private` · [lines 184–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L184-L199)

```rust
fn closing_requests_end_the_connection()
```

*test; its name states the checked behavior.*

**Calls** (3): [`closed_by_server`](clojure-native-cli-tests-http_keep_alive_rs), [`exchange`](clojure-native-cli-tests-http_keep_alive_rs), [`start`](clojure-native-cli-tests-http_keep_alive_rs)  

### `connection_closes_after_its_request_limit`

**test** · `private` · [lines 202–213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L202-L213)

```rust
fn connection_closes_after_its_request_limit()
```

*test; its name states the checked behavior.*

**Calls** (3): [`closed_by_server`](clojure-native-cli-tests-http_keep_alive_rs), [`exchange`](clojure-native-cli-tests-http_keep_alive_rs), [`start`](clojure-native-cli-tests-http_keep_alive_rs)  

### `open_descriptors`

**fn** · `private` · [lines 216–219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L216-L219)

```rust
fn open_descriptors(server: &Server) -> i64
```

The server's open descriptor count, measured over a fresh connection.

**Calls** (1): [`exchange`](clojure-native-cli-tests-http_keep_alive_rs)  
**Exercised by tests** (2): `settled_descriptors` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L224)), `dropped_connections_release_their_descriptors` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L238))  

### `settled_descriptors`

**fn** · `private` · [lines 223–233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L223-L233)

```rust
fn settled_descriptors(server: &Server, limit: i64) -> i64
```

Polls the descriptor count for up to five seconds until it is at most
`limit`, returning the last count seen.

**Calls** (1): [`open_descriptors`](clojure-native-cli-tests-http_keep_alive_rs)  
**Exercised by tests** (1): `dropped_connections_release_their_descriptors` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L243))  

### `dropped_connections_release_their_descriptors`

**test** · `private` · [lines 236–248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L236-L248)

```rust
fn dropped_connections_release_their_descriptors()
```

*test; its name states the checked behavior.*

**Calls** (4): [`open_descriptors`](clojure-native-cli-tests-http_keep_alive_rs), [`settled_descriptors`](clojure-native-cli-tests-http_keep_alive_rs), [`start`](clojure-native-cli-tests-http_keep_alive_rs), [`map`](clojure-span-src-lib_rs)
