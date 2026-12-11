# `scripts/pedestal-upstream-export.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [pedestal-upstream-export.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj) · **Language:** Clojure · **Lines:** 120 · **Functions:** 5 (5 documented)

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
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L12) | def | `entry-names` | Pedestal namespaces whose dependency closure is exported. |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L17) | def | `basis` | The tools.deps basis read from the file named by the first argument. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L20) | def | `libs` | Libraries of the basis. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L21) | def | `owners` | Map from classpath path to the library that owns it. |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L24) | def | `jars` | The jar classpath roots of the basis. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L28) | defn | `sha256` | Lowercase hex SHA-256 of `source-bytes`. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L33) | defn | `source-for` | The `.clj` or `.cljc` source of a namespace in the jars, with its artifact and resource path; nil when no jar has it. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L48) | defn | `libspec` | The namespace names of a require libspec, expanding prefix lists. |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L57) | defn | `declaration` | The `ns` form among the first 64 forms of `source-bytes`, read without evaluation; nil when there is none. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L72) | defn | `node` | The graph node of a namespace: artifact, resource, source hash, requires and imports, or a boundary marker when its source is missing or unreadable. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L100) | def | `graph` | The nodes of the dependency closure of `entry-names`, by name. |

## Items

### `entry-names`

**def** · `public` · [lines 12–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L12-L16)

```clojure
(def entry-names …)
```

Pedestal namespaces whose dependency closure is exported.

**Used by** (3): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L93)), `graph` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L101)), `(top level)` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L119))  

### `basis`

**def** · `public` · [lines 17–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L17-L19)

```clojure
(def basis …)
```

The tools.deps basis read from the file named by the first argument.

**Used by** (3): `libs` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L20)), `jars` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L26)), `(top level)` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L112))  

### `libs`

**def** · `public` · [lines 20–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L20)

```clojure
(def libs …)
```

Libraries of the basis.

**Used by** (2): `owners` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L23)), `(top level)` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L113))  
**Calls** (1): [`basis`](scripts-pedestal-upstream-export_clj)  

### `owners`

**def** · `public` · [lines 21–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L21-L23)

```clojure
(def owners …)
```

Map from classpath path to the library that owns it.

**Used by** (1): `source-for` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L43))  
**Calls** (2): [`libs`](scripts-pedestal-upstream-export_clj), [`into`](clojure-native-cli-src-core_compiled_clj)  

### `jars`

**def** · `public` · [lines 24–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L24-L26)

```clojure
(def jars …)
```

The jar classpath roots of the basis.

**Used by** (1): `source-for` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L34))  
**Calls** (1): [`basis`](scripts-pedestal-upstream-export_clj)  

### `sha256`

**defn** · `public` · [lines 28–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L28-L31)

```clojure
(defn sha256 [source-bytes])
```

Lowercase hex SHA-256 of `source-bytes`.

**Used by** (1): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L80))  
**Calls** (1): [`format`](clojure-native-cli-src-core_compiled_clj)  

### `source-for`

**defn** · `public` · [lines 33–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L33-L46)

```clojure
(defn source-for [namespace-name])
```

The `.clj` or `.cljc` source of a namespace in the jars, with its artifact and
resource path; nil when no jar has it.

**Used by** (1): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L78))  
**Calls** (2): [`jars`](scripts-pedestal-upstream-export_clj), [`owners`](scripts-pedestal-upstream-export_clj)  

### `libspec`

**defn** · `public` · [lines 48–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L48-L55)

```clojure
(defn libspec [spec prefix])
```

The namespace names of a require libspec, expanding prefix lists.

**Used by** (1): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L87))  
**Calls** (1): [`mapcat`](clojure-native-cli-src-core_compiled_clj)  

### `declaration`

**defn** · `public` · [lines 57–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L57-L70)

```clojure
(defn declaration [source-bytes])
```

The `ns` form among the first 64 forms of `source-bytes`, read without
evaluation; nil when there is none.

**Used by** (1): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L82))  
**Calls** (1): [`pos?`](clojure-native-cli-src-core_compiled_clj)  

### `node`

**defn** · `public` · [lines 72–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L72-L98)

```clojure
(defn node [namespace-name])
```

The graph node of a namespace: artifact, resource, source hash, requires and
imports, or a boundary marker when its source is missing or unreadable.

**Used by** (1): `graph` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L106))  
**Calls** (13): [`declaration`](scripts-pedestal-upstream-export_clj), [`entry-names`](scripts-pedestal-upstream-export_clj), [`graph`](scripts-pedestal-upstream-export_clj), [`libspec`](scripts-pedestal-upstream-export_clj), [`sha256`](scripts-pedestal-upstream-export_clj), [`source-for`](scripts-pedestal-upstream-export_clj), [`distinct`](clojure-native-cli-src-core_compiled_clj), [`mapcat`](clojure-native-cli-src-core_compiled_clj), [`merge`](clojure-native-cli-src-core_compiled_clj), [`pr-str`](clojure-native-cli-src-core_compiled_clj), [`sequential?`](clojure-native-cli-src-core_compiled_clj), [`sort`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)  

### `graph`

**def** · `public` · [lines 100–108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L100-L108)

```clojure
(def graph …)
```

The nodes of the dependency closure of `entry-names`, by name.

**Used by** (2): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L73)), `(top level)` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L119))  
**Calls** (4): [`entry-names`](scripts-pedestal-upstream-export_clj), [`node`](scripts-pedestal-upstream-export_clj), [`into`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)
