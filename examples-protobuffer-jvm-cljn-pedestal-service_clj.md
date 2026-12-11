# `examples/protobuffer/jvm/cljn/pedestal/service.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [examples/protobuffer/jvm/cljn/pedestal](examples-protobuffer-jvm-cljn-pedestal) · **Source:** [service.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj) · **Language:** Clojure · **Lines:** 178 · **Functions:** 6 (0 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 6 defn
- **Entry points** (public or exported): `request-map`, `response-bytes`, `write-response!`, `create-handler`, `start!`, `serve!`
- **Depends on:** [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) (4), [string.clj](stdlib-clojure-string_clj) (1)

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

**Used by** (1): `create-handler` in [service.clj](examples-protobuffer-jvm-cljn-pedestal-service_clj) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L97))  
**Calls** (2): [`into`](clojure-native-cli-src-core_compiled_clj), [`lower-case`](stdlib-clojure-string_clj)  

### `response-bytes`

**defn** · `public` · [lines 46–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L46-L55)

```clojure
(defn response-bytes [body])
```

*undocumented.*

**Used by** (1): `write-response!` in [service.clj](examples-protobuffer-jvm-cljn-pedestal-service_clj) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L62))  
**Calls** (1): [`byte-array`](clojure-native-cli-src-core_compiled_clj)  

### `write-response!`

**defn** · `public` · [lines 57–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L57-L86)

```clojure
(defn write-response! [^HttpExchange exchange response])
```

*undocumented.*

**Used by** (1): `create-handler` in [service.clj](examples-protobuffer-jvm-cljn-pedestal-service_clj) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L104))  
**Calls** (3): [`response-bytes`](examples-protobuffer-jvm-cljn-pedestal-service_clj), [`alength`](clojure-native-cli-src-core_compiled_clj), [`zero?`](clojure-native-cli-src-core_compiled_clj)  

### `create-handler`

**defn** · `public` · [lines 92–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L92-L121)

```clojure
(defn create-handler [app-connector])
```

*undocumented.*

**Used by** (1): `start!` in [service.clj](examples-protobuffer-jvm-cljn-pedestal-service_clj) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L154))  
**Calls** (2): [`request-map`](examples-protobuffer-jvm-cljn-pedestal-service_clj), [`write-response!`](examples-protobuffer-jvm-cljn-pedestal-service_clj)  

### `start!`

**defn** · `public` · [lines 127–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L127-L174)

```clojure
(defn start! [app-connector options])
```

*undocumented.*

**Calls** (1): [`create-handler`](examples-protobuffer-jvm-cljn-pedestal-service_clj)  

### `serve!`

**defn** · `public` · [lines 176–177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/service.clj#L176-L177)

```clojure
(defn serve! [running])
```

*undocumented.*
