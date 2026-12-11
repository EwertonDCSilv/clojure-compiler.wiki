# `examples/native_http_server.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [examples](examples) · **Source:** [native_http_server.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/native_http_server.clj) · **Language:** Clojure · **Lines:** 43 · **Functions:** 2 (2 documented)

## Overview

*This file has no file-level documentation comment.*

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

### `handler`

**defn** · `public` · [lines 8–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/native_http_server.clj#L8-L30)

```clojure
(defn handler [request])
```

Logs requests, persists POST /dump bodies, and exposes a health endpoint.

### `-main`

**defn** · `public` · [lines 32–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/native_http_server.clj#L32-L40)

```clojure
(defn -main [])
```

Starts the synchronous native HTTP server on loopback port 18080.
