# `examples/protobuffer/jvm/cljn/pedestal/connector.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [examples/protobuffer/jvm/cljn/pedestal](examples-protobuffer-jvm-cljn-pedestal) · **Source:** [connector.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/connector.clj) · **Language:** Clojure · **Lines:** 43 · **Functions:** 3 (0 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 3 defn
- **Entry points** (public or exported): `create-router-connector`, `path-segments`, `dispatch`
- **Depends on:** [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) (2), [string.clj](stdlib-clojure-string_clj) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/connector.clj#L4) | defn | `create-router-connector` | *undocumented* |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/connector.clj#L7) | defn | `path-segments` | *undocumented* |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/connector.clj#L13) | defn | `dispatch` | *undocumented* |

## Items

### `create-router-connector`

**defn** · `public` · [lines 4–5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/connector.clj#L4-L5)

```clojure
(defn create-router-connector [routes])
```

*undocumented.*

### `path-segments`

**defn** · `public` · [lines 7–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/connector.clj#L7-L11)

```clojure
(defn path-segments [path])
```

*undocumented.*

**Calls** (2): [`vec`](clojure-native-cli-src-core_compiled_clj), [`split`](stdlib-clojure-string_clj)  

### `dispatch`

**defn** · `public` · [lines 13–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/jvm/cljn/pedestal/connector.clj#L13-L42)

```clojure
(defn dispatch [connector request])
```

*undocumented.*

**Calls** (1): [`seq`](clojure-native-cli-src-core_compiled_clj)
