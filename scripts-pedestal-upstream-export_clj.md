# `scripts/pedestal-upstream-export.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [pedestal-upstream-export.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj) · **Language:** Clojure · **Lines:** 100 · **Functions:** 5 (0 documented)

## Overview

Reads an already-resolved local basis and namespace declarations without loading
upstream code. This manual oracle needs cached JVM jars; normal tests do not.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L12) | def | `entry-names` | *undocumented* |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L16) | def | `basis` | *undocumented* |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L17) | def | `libs` | *undocumented* |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L18) | def | `owners` | *undocumented* |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L20) | def | `jars` | *undocumented* |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L22) | defn | `sha256` | *undocumented* |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L25) | defn | `source-for` | *undocumented* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L37) | defn | `libspec` | *undocumented* |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L44) | defn | `declaration` | *undocumented* |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L56) | defn | `node` | *undocumented* |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L81) | def | `graph` | *undocumented* |

## Items

### `entry-names`

**def** · `public` · [lines 12–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L12-L15)

```clojure
(def entry-names …)
```

*undocumented.*

### `basis`

**def** · `public` · [lines 16–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L16)

```clojure
(def basis …)
```

*undocumented.*

### `libs`

**def** · `public` · [lines 17–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L17)

```clojure
(def libs …)
```

*undocumented.*

### `owners`

**def** · `public` · [lines 18–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L18-L19)

```clojure
(def owners …)
```

*undocumented.*

### `jars`

**def** · `public` · [lines 20–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L20)

```clojure
(def jars …)
```

*undocumented.*

### `sha256`

**defn** · `public` · [lines 22–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L22-L23)

```clojure
(defn sha256 [source-bytes])
```

*undocumented.*

### `source-for`

**defn** · `public` · [lines 25–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L25-L35)

```clojure
(defn source-for [namespace-name])
```

*undocumented.*

### `libspec`

**defn** · `public` · [lines 37–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L37-L42)

```clojure
(defn libspec [spec prefix])
```

*undocumented.*

### `declaration`

**defn** · `public` · [lines 44–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L44-L54)

```clojure
(defn declaration [source-bytes])
```

*undocumented.*

### `node`

**defn** · `public` · [lines 56–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L56-L79)

```clojure
(defn node [namespace-name])
```

*undocumented.*

### `graph`

**def** · `public` · [lines 81–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L81-L88)

```clojure
(def graph …)
```

*undocumented.*
