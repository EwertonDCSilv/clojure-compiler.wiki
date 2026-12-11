# `src/compiler/clojure-native-cli/tests/http_bind_host.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [http_bind_host.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_bind_host.rs) · **Language:** Rust · **Lines:** 116 · **Functions:** 4 (4 documented)

## Overview

HTTP listener bind address (#645).

`cljn.pedestal.service/start!` accepts `:host`, and `http-server-open` a second
IPv4 argument: "0.0.0.0" binds every interface, as a container needs, while
the default stays 127.0.0.1. An invalid host throws `:invalid-host`.

## At a glance

- **Defines:** 4 fn, 1 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_bind_host.rs#L30) | fn | `scratch` | Creates an isolated scratch directory for one test. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_bind_host.rs#L38) | fn | `build` | Builds `source` as `main.clj` inside `dir` and returns the executable path. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_bind_host.rs#L58) | fn | `have_cc` | Whether a C toolchain is available to link generated programs. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_bind_host.rs#L63) | fn | `listening_addresses` | Local addresses (`ADDR:PORT`, hex) of the IPv4 sockets listening on `port`. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_bind_host.rs#L79) | test | `service_binds_the_requested_host_and_rejects_invalid_hosts` | *test; its name states the checked behavior* |

## Items

### `scratch`

**fn** · `private` · [lines 30–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_bind_host.rs#L30-L35)

```rust
fn scratch(name: &str) -> PathBuf
```

Creates an isolated scratch directory for one test.

### `build`

**fn** · `private` · [lines 38–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_bind_host.rs#L38-L55)

```rust
fn build(dir: &Path, source: &str) -> PathBuf
```

Builds `source` as `main.clj` inside `dir` and returns the executable path.

### `have_cc`

**fn** · `private` · [lines 58–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_bind_host.rs#L58-L60)

```rust
fn have_cc() -> bool
```

Whether a C toolchain is available to link generated programs.

### `listening_addresses`

**fn** · `private` · [lines 63–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_bind_host.rs#L63-L76)

```rust
fn listening_addresses(port: u16) -> Vec<String>
```

Local addresses (`ADDR:PORT`, hex) of the IPv4 sockets listening on `port`.

**Exercised by tests** (1): `service_binds_the_requested_host_and_rejects_invalid_hosts` in [http_bind_host.rs](clojure-native-cli-tests-http_bind_host_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_bind_host.rs#L95))  

### `service_binds_the_requested_host_and_rejects_invalid_hosts`

**test** · `private` · [lines 79–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_bind_host.rs#L79-L116)

```rust
fn service_binds_the_requested_host_and_rejects_invalid_hosts()
```

*test; its name states the checked behavior.*

**Calls** (1): [`listening_addresses`](clojure-native-cli-tests-http_bind_host_rs)
