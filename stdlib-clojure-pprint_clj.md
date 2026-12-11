# `src/stdlib/clojure/pprint.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/clojure](stdlib-clojure) · **Source:** [pprint.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj) · **Language:** Clojure · **Lines:** 72 · **Functions:** 5 (5 documented)

## Overview

Compiler-owned native `clojure.pprint` namespace (issue #243).

Embedded like `clojure.string`: `(:require [clojure.pprint ...])` and qualified
`clojure.pprint/...` references resolve offline to this file. It provides the
subset used by the pinned Pedestal sources — `pprint`, `simple-dispatch` and
`write` — on top of the native `pr` and the `*out*` rebinding of `binding` and
`with-out-str`.

Differences from Clojure/JVM 1.12.5, all explicit:
- output is the single-line `pr` form; there is no pretty layout, so data the
JVM would break across lines at the right margin stays on one line;
- a `:dispatch` function applies to the top-level object only; nested elements
print with `pr` instead of being dispatched again;
- `:length`, `:level` and the other `write` options are accepted and ignored.
Errors come from the dispatch function or the writer and propagate unchanged.

## At a glance

- **Defines:** 3 defn, 2 defn-
- **Entry points** (public or exported): `simple-dispatch`, `write`, `pprint`
- **Depends on:** [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L18) | defn | `simple-dispatch` | Prints `object` to `*out*` with `pr` on one line and returns nil. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L26) | defn- | `write-options` | Returns the keyword options of `write` as a map, from alternating `pairs`. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L37) | defn- | `print-with` | Calls `dispatch` on `object` with `*out*` bound to `stream`, or to the current `*out*` when `stream` is true. |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L46) | defn | `write` | Prints `object` with the `:dispatch` function (default `simple-dispatch`). |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L62) | defn | `pprint` | Prints `object` with `simple-dispatch` followed by a newline and returns nil. |

## Items

### `simple-dispatch`

**defn** · `public` · [lines 18–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L18-L24)

```clojure
(defn simple-dispatch [object])
```

Prints `object` to `*out*` with `pr` on one line and returns nil.

Accepts any value. Unlike the JVM, it needs no pretty-writer context, and
collections are not laid out across lines.

**Used by** (2): `write` in [pprint.clj](stdlib-clojure-pprint_clj) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L47)), `pprint` in [pprint.clj](stdlib-clojure-pprint_clj) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L63))  

### `write-options`

**defn-** · `private` · [lines 26–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L26-L35)

```clojure
(defn- write-options [pairs])
```

Returns the keyword options of `write` as a map, from alternating `pairs`.

**Used by** (1): `write` in [pprint.clj](stdlib-clojure-pprint_clj) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L55))  
**Calls** (2): [`seq`](clojure-native-cli-src-core_compiled_clj), [`write`](stdlib-clojure-pprint_clj)  

### `print-with`

**defn-** · `private` · [lines 37–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L37-L44)

```clojure
(defn- print-with [dispatch object stream])
```

Calls `dispatch` on `object` with `*out*` bound to `stream`, or to the current
`*out*` when `stream` is true. Returns nil.

**Used by** (1): `write` in [pprint.clj](stdlib-clojure-pprint_clj) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L60))  

### `write`

**defn** · `public` · [lines 46–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L46-L60)

```clojure
(defn write [object & options])
```

Prints `object` with the `:dispatch` function (default `simple-dispatch`).

Options are alternating keywords and values. With `:stream nil` it returns the
printed text as a string; with `:stream` a writer it prints there, and by
default (or `:stream true`) to `*out*`, returning nil. Eager. `:length`,
`:level` and other options are ignored; the dispatch function is applied to
the top-level object only and output stays on one line, unlike the JVM.

**Used by** (1): `write-options` in [pprint.clj](stdlib-clojure-pprint_clj) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L27))  
**Calls** (3): [`print-with`](stdlib-clojure-pprint_clj), [`simple-dispatch`](stdlib-clojure-pprint_clj), [`write-options`](stdlib-clojure-pprint_clj)  

### `pprint`

**defn** · `public` · [lines 62–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/pprint.clj#L62-L71)

```clojure
(defn pprint [object])
(defn pprint [object writer])
```

Prints `object` with `simple-dispatch` followed by a newline and returns nil.

The optional `writer` receives the output instead of `*out*`. Output is the
single-line `pr` form; the JVM pretty layout across lines is not provided.

**Calls** (1): [`simple-dispatch`](stdlib-clojure-pprint_clj)
