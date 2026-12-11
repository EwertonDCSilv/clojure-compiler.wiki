# `examples/protobuffer/jvm/cljn/io.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [examples/protobuffer/jvm/cljn](examples-protobuffer-jvm-cljn) · **Source:** [io.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/io.clj) · **Language:** Clojure · **Lines:** 27 · **Functions:** 5 (0 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 5 defn
- **Entry points** (public or exported): `bytes`, `string->bytes`, `bytes->vector`, `byte-count`, `bytes->string`
- **Depends on:** [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/io.clj#L6) | defn | `bytes` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/io.clj#L10) | defn | `string->bytes` | *undocumented* |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/io.clj#L15) | defn | `bytes->vector` | *undocumented* |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/io.clj#L20) | defn | `byte-count` | *undocumented* |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/io.clj#L23) | defn | `bytes->string` | *undocumented* |

## Items

### `bytes`

**defn** · `public` · [lines 6–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/io.clj#L6-L8)

```clojure
(defn bytes [values])
```

*undocumented.*

**Calls** (1): [`byte-array`](clojure-native-cli-src-core_compiled_clj)  

### `string->bytes`

**defn** · `public` · [lines 10–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/io.clj#L10-L13)

```clojure
(defn string->bytes [value])
```

*undocumented.*

### `bytes->vector`

**defn** · `public` · [lines 15–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/io.clj#L15-L18)

```clojure
(defn bytes->vector [value])
```

*undocumented.*

### `byte-count`

**defn** · `public` · [lines 20–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/io.clj#L20-L21)

```clojure
(defn byte-count [value])
```

*undocumented.*

**Calls** (1): [`alength`](clojure-native-cli-src-core_compiled_clj)  

### `bytes->string`

**defn** · `public` · [lines 23–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/io.clj#L23-L26)

```clojure
(defn bytes->string [value])
```

*undocumented.*
