# `examples/native_http_server.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [examples](examples) · **Source:** [native_http_server.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/native_http_server.clj) · **Language:** Clojure · **Lines:** 43 · **Functions:** 2 (2 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 1 def, 2 defn
- **Entry points** (public or exported): `handler`, `-main`
- **Depends on:** [response.clj](stdlib-cljn-http-response_clj) (2), [connector.clj](stdlib-cljn-pedestal-connector_clj) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/native_http_server.clj#L6) | def | `dump-path` | target/last-request-body.json |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/native_http_server.clj#L8) | defn | `handler` | Logs requests, persists POST /dump bodies, and exposes a health endpoint. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/native_http_server.clj#L32) | defn | `-main` | Starts the synchronous native HTTP server on loopback port 18080. |

## Items

### `dump-path`

**def** · `public` · [lines 6–6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/native_http_server.clj#L6)

```clojure
(def dump-path …)
```

target/last-request-body.json

**Used by** (1): `handler` in [native_http_server.clj](examples-native_http_server_clj) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/native_http_server.clj#L16))  

### `handler`

**defn** · `public` · [lines 8–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/native_http_server.clj#L8-L30)

```clojure
(defn handler [request])
```

Logs requests, persists POST /dump bodies, and exposes a health endpoint.

**Used by** (1): `-main` in [native_http_server.clj](examples-native_http_server_clj) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/native_http_server.clj#L36))  
**Calls** (3): [`dump-path`](examples-native_http_server_clj), [`not-found`](stdlib-cljn-http-response_clj), [`with-header`](stdlib-cljn-http-response_clj)  

### `-main`

**defn** · `public` · [lines 32–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/native_http_server.clj#L32-L40)

```clojure
(defn -main [])
```

Starts the synchronous native HTTP server on loopback port 18080.

**Calls** (2): [`handler`](examples-native_http_server_clj), [`create-connector`](stdlib-cljn-pedestal-connector_clj)
