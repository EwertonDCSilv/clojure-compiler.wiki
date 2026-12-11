# `examples/closures.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [examples](examples) · **Source:** [closures.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj) · **Language:** Clojure · **Lines:** 36 · **Functions:** 7 (0 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 7 defn
- **Entry points** (public or exported): `my-map`, `my-reduce`, `adder`, `compose`, `dobro`, `mais1`, `-main`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L6) | defn | `my-map` | *undocumented* |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L11) | defn | `my-reduce` | *undocumented* |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L17) | defn | `adder` | *undocumented* |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L21) | defn | `compose` | *undocumented* |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L24) | defn | `dobro` | *undocumented* |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L25) | defn | `mais1` | *undocumented* |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L27) | defn | `-main` | *undocumented* |

## Items

### `my-map`

**defn** · `public` · [lines 6–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L6-L9)

```clojure
(defn my-map [f coll])
```

*undocumented.*

**Used by** (1): `-main` in [closures.clj](examples-closures_clj) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L28))  

### `my-reduce`

**defn** · `public` · [lines 11–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L11-L14)

```clojure
(defn my-reduce [f acc coll])
```

*undocumented.*

**Used by** (1): `-main` in [closures.clj](examples-closures_clj) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L29))  

### `adder`

**defn** · `public` · [lines 17–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L17-L18)

```clojure
(defn adder [n])
```

*undocumented.*

**Used by** (1): `-main` in [closures.clj](examples-closures_clj) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L30))  

### `compose`

**defn** · `public` · [lines 21–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L21-L22)

```clojure
(defn compose [f g])
```

*undocumented.*

**Used by** (1): `-main` in [closures.clj](examples-closures_clj) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L32))  

### `dobro`

**defn** · `public` · [lines 24–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L24)

```clojure
(defn dobro [x])
```

*undocumented.*

**Used by** (1): `-main` in [closures.clj](examples-closures_clj) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L32))  

### `mais1`

**defn** · `public` · [lines 25–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L25)

```clojure
(defn mais1 [x])
```

*undocumented.*

**Used by** (1): `-main` in [closures.clj](examples-closures_clj) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L32))  

### `-main`

**defn** · `public` · [lines 27–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/closures.clj#L27-L33)

```clojure
(defn -main [])
```

*undocumented.*

**Calls** (6): [`adder`](examples-closures_clj), [`compose`](examples-closures_clj), [`dobro`](examples-closures_clj), [`mais1`](examples-closures_clj), [`my-map`](examples-closures_clj), [`my-reduce`](examples-closures_clj)
