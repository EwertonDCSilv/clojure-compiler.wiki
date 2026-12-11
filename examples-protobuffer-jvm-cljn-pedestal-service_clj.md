# `examples/protobuffer/jvm/cljn/pedestal/service.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [examples/protobuffer/jvm/cljn/pedestal](examples-protobuffer-jvm-cljn-pedestal) · **Source:** [service.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj) · **Language:** Clojure · **Lines:** 178 · **Functions:** 6 (0 documented)

## Overview

*This file has no file-level documentation comment.*

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L21) | defn | `request-map` | *undocumented* |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L46) | defn | `response-bytes` | *undocumented* |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L57) | defn | `write-response!` | *undocumented* |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L92) | defn | `create-handler` | *undocumented* |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L127) | defn | `start!` | *undocumented* |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L176) | defn | `serve!` | *undocumented* |

## Items

### `request-map`

**defn** · `public` · [lines 21–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L21-L40)

```clojure
(defn request-map [^HttpExchange exchange])
```

*undocumented.*

### `response-bytes`

**defn** · `public` · [lines 46–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L46-L55)

```clojure
(defn response-bytes [body])
```

*undocumented.*

### `write-response!`

**defn** · `public` · [lines 57–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L57-L86)

```clojure
(defn write-response! [^HttpExchange exchange response])
```

*undocumented.*

### `create-handler`

**defn** · `public` · [lines 92–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L92-L121)

```clojure
(defn create-handler [app-connector])
```

*undocumented.*

### `start!`

**defn** · `public` · [lines 127–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L127-L174)

```clojure
(defn start! [app-connector options])
```

*undocumented.*

### `serve!`

**defn** · `public` · [lines 176–177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L176-L177)

```clojure
(defn serve! [running])
```

*undocumented.*
