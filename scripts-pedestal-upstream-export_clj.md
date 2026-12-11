# `scripts/pedestal-upstream-export.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [pedestal-upstream-export.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj) · **Language:** Clojure · **Lines:** 100 · **Functions:** 5 (0 documented)

## Overview

Reads an already-resolved local basis and namespace declarations without loading
upstream code. This manual oracle needs cached JVM jars; normal tests do not.

## At a glance

- **Defines:** 6 def, 5 defn
- **Entry points** (public or exported): `sha256`, `source-for`, `libspec`, `declaration`, `node`
- **Depends on:** [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) (13)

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

**Used by** (3): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L74)), `graph` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L82)), `(top level)` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L99))  

### `basis`

**def** · `public` · [lines 16–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L16)

```clojure
(def basis …)
```

*undocumented.*

**Used by** (3): `libs` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L17)), `jars` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L20)), `(top level)` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L92))  

### `libs`

**def** · `public` · [lines 17–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L17)

```clojure
(def libs …)
```

*undocumented.*

**Used by** (2): `owners` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L19)), `(top level)` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L93))  
**Calls** (1): [`basis`](scripts-pedestal-upstream-export_clj)  

### `owners`

**def** · `public` · [lines 18–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L18-L19)

```clojure
(def owners …)
```

*undocumented.*

**Used by** (1): `source-for` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L32))  
**Calls** (2): [`libs`](scripts-pedestal-upstream-export_clj), [`into`](clojure-native-cli-src-core_compiled_clj)  

### `jars`

**def** · `public` · [lines 20–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L20)

```clojure
(def jars …)
```

*undocumented.*

**Used by** (1): `source-for` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L35))  
**Calls** (1): [`basis`](scripts-pedestal-upstream-export_clj)  

### `sha256`

**defn** · `public` · [lines 22–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L22-L23)

```clojure
(defn sha256 [source-bytes])
```

*undocumented.*

**Used by** (1): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L61))  
**Calls** (1): [`format`](clojure-native-cli-src-core_compiled_clj)  

### `source-for`

**defn** · `public` · [lines 25–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L25-L35)

```clojure
(defn source-for [namespace-name])
```

*undocumented.*

**Used by** (1): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L59))  
**Calls** (2): [`jars`](scripts-pedestal-upstream-export_clj), [`owners`](scripts-pedestal-upstream-export_clj)  

### `libspec`

**defn** · `public` · [lines 37–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L37-L42)

```clojure
(defn libspec [spec prefix])
```

*undocumented.*

**Used by** (1): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L68))  
**Calls** (1): [`mapcat`](clojure-native-cli-src-core_compiled_clj)  

### `declaration`

**defn** · `public` · [lines 44–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L44-L54)

```clojure
(defn declaration [source-bytes])
```

*undocumented.*

**Used by** (1): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L63))  
**Calls** (1): [`pos?`](clojure-native-cli-src-core_compiled_clj)  

### `node`

**defn** · `public` · [lines 56–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L56-L79)

```clojure
(defn node [namespace-name])
```

*undocumented.*

**Used by** (1): `graph` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L86))  
**Calls** (12): [`declaration`](scripts-pedestal-upstream-export_clj), [`entry-names`](scripts-pedestal-upstream-export_clj), [`libspec`](scripts-pedestal-upstream-export_clj), [`sha256`](scripts-pedestal-upstream-export_clj), [`source-for`](scripts-pedestal-upstream-export_clj), [`distinct`](clojure-native-cli-src-core_compiled_clj), [`mapcat`](clojure-native-cli-src-core_compiled_clj), [`merge`](clojure-native-cli-src-core_compiled_clj), [`pr-str`](clojure-native-cli-src-core_compiled_clj), [`sequential?`](clojure-native-cli-src-core_compiled_clj), [`sort`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)  

### `graph`

**def** · `public` · [lines 81–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L81-L88)

```clojure
(def graph …)
```

*undocumented.*

**Used by** (1): `(top level)` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-export.clj#L99))  
**Calls** (4): [`entry-names`](scripts-pedestal-upstream-export_clj), [`node`](scripts-pedestal-upstream-export_clj), [`into`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)
