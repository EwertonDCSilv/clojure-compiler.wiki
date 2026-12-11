# `src/stdlib/clojure/edn.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/clojure](stdlib-clojure) · **Source:** [edn.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/edn.clj) · **Language:** Clojure · **Lines:** 28 · **Functions:** 3 (3 documented)

## Overview

Compiler-owned native `clojure.edn` namespace.

Always-available sugar like `cljn.io`: a qualified reference to
`clojure.edn/read-string` auto-loads this module. The native subset reads the
same EDN grammar as `clojure.core/read-string` (no reader eval, no custom tag
dispatch yet); malformed or unsupported input throws `{:kind :invalid-input}`.

## At a glance

- **Defines:** 2 defn, 1 defn-
- **Entry points** (public or exported): `read-string`, `read`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/edn.clj#L9) | defn- | `fail` | Throws the stable invalid-input payload used by this native subset. |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/edn.clj#L15) | defn | `read-string` | Reads one EDN value from a string. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/edn.clj#L23) | defn | `read` | Reads one EDN value from a string reader. |

## Items

### `fail`

**defn-** · `private` · [lines 9–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/edn.clj#L9-L12)

```clojure
(defn- fail [])
```

Throws the stable invalid-input payload used by this native subset.

### `read-string`

**defn** · `public` · [lines 15–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/edn.clj#L15-L20)

```clojure
(defn read-string [s])
(defn read-string [_options s])
```

Reads one EDN value from a string. An optional leading options map is accepted
and ignored in this subset. Malformed or unsupported input raises
`:invalid-input`.

### `read`

**defn** · `public` · [lines 23–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/edn.clj#L23-L27)

```clojure
(defn read [reader])
(defn read [options reader])
```

Reads one EDN value from a string reader. With an options map, an exhausted
reader yields the map's `:eof` value; without one it raises `:invalid-input`.
