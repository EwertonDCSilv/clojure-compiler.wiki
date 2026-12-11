# `src/compiler/clojure-native-cli/tests/http_keep_alive.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [http_keep_alive.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs) · **Language:** Rust · **Lines:** 229 · **Functions:** 10 (9 documented)

## Overview

Persistent HTTP connections of the native provider (ADR-0025, #678).

A compiled `cljn.pedestal.service` loop serves real loopback clients. Each
test checks one persistence rule from the client side: reuse, fairness,
closing requests, rejections, the per-connection request limit and descriptor
bounds, with and without `CLJN_GC_STRESS`.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L39) | fn | `start` | Builds `SERVICE` into a private directory and starts it with `env`. |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L71) | fn | `connect` | A client connection with a five-second read timeout. |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L81) | fn | `drop` | *undocumented* |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L96) | fn | `status` | The status line, such as `HTTP/1.1 200 OK`. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L101) | fn | `closes` | Whether the response announces that the server closes the connection. |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L112) | fn | `read_response` | Reads one response from `stream`: the header block, then `content-length` body bytes. |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L137) | fn | `exchange` | Sends `request` on `stream` and reads its response. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L143) | fn | `closed_by_server` | Whether the server has closed `stream`: the next read reports end of file. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L149) | fn | `get` | A keep-alive GET of `path`. |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L154) | fn | `serves_many_requests_on_one_connection` | Serves several requests on one connection, with and without GC stress. |
| [166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L166) | test | `one_connection_serves_many_requests` | *test; its name states the checked behavior* |
| [172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L172) | test | `idle_and_partial_clients_do_not_block_ready_ones` | *test; its name states the checked behavior* |
| [184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L184) | test | `closing_requests_end_the_connection` | *test; its name states the checked behavior* |
| [202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L202) | test | `connection_closes_after_its_request_limit` | *test; its name states the checked behavior* |
| [216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L216) | test | `dropped_connections_release_their_descriptors` | *test; its name states the checked behavior* |

## Items

### `start`

**fn** · `private` · [lines 39–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L39-L68)

```rust
fn start(name: &str, env: &[(&str, &str)]) -> Self
```

Builds `SERVICE` into a private directory and starts it with `env`.

### `connect`

**fn** · `private` · [lines 71–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L71-L77)

```rust
fn connect(&self) -> TcpStream
```

A client connection with a five-second read timeout.

### `drop`

**fn** · `private` · [lines 81–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L81-L85)

```rust
fn drop(&mut self)
```

*undocumented.*

### `status`

**fn** · `private` · [lines 96–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L96-L98)

```rust
fn status(&self) -> &str
```

The status line, such as `HTTP/1.1 200 OK`.

### `closes`

**fn** · `private` · [lines 101–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L101-L103)

```rust
fn closes(&self) -> bool
```

Whether the response announces that the server closes the connection.

### `read_response`

**fn** · `private` · [lines 112–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L112-L134)

```rust
fn read_response(stream: &mut TcpStream) -> Response
```

Reads one response from `stream`: the header block, then `content-length`
body bytes.

#### Panics

Panics when the connection ends or times out first.

### `exchange`

**fn** · `private` · [lines 137–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L137-L140)

```rust
fn exchange(stream: &mut TcpStream, request: &str) -> Response
```

Sends `request` on `stream` and reads its response.

### `closed_by_server`

**fn** · `private` · [lines 143–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L143-L146)

```rust
fn closed_by_server(stream: &mut TcpStream) -> bool
```

Whether the server has closed `stream`: the next read reports end of file.

### `get`

**fn** · `private` · [lines 149–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L149-L151)

```rust
fn get(path: &str) -> String
```

A keep-alive GET of `path`.

### `serves_many_requests_on_one_connection`

**fn** · `private` · [lines 154–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L154-L163)

```rust
fn serves_many_requests_on_one_connection(name: &str, env: &[(&str, &str)])
```

Serves several requests on one connection, with and without GC stress.

### `one_connection_serves_many_requests`

**test** · `private` · [lines 166–169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L166-L169)

```rust
fn one_connection_serves_many_requests()
```

*test; its name states the checked behavior.*

### `idle_and_partial_clients_do_not_block_ready_ones`

**test** · `private` · [lines 172–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L172-L181)

```rust
fn idle_and_partial_clients_do_not_block_ready_ones()
```

*test; its name states the checked behavior.*

### `closing_requests_end_the_connection`

**test** · `private` · [lines 184–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L184-L199)

```rust
fn closing_requests_end_the_connection()
```

*test; its name states the checked behavior.*

### `connection_closes_after_its_request_limit`

**test** · `private` · [lines 202–213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L202-L213)

```rust
fn connection_closes_after_its_request_limit()
```

*test; its name states the checked behavior.*

### `dropped_connections_release_their_descriptors`

**test** · `private` · [lines 216–229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L216-L229)

```rust
fn dropped_connections_release_their_descriptors()
```

*test; its name states the checked behavior.*
