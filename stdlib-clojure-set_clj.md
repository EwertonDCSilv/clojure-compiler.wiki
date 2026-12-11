# `src/stdlib/clojure/set.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/clojure](stdlib-clojure) · **Source:** [set.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj) · **Language:** Clojure · **Lines:** 71 · **Functions:** 7 (7 documented)

## Overview

Compiler-owned native `clojure.set` namespace (issue #231).

Embedded like `clojure.string`: `(:require [clojure.set ...])` and qualified
`clojure.set/...` references resolve offline to this file. It is pure
compiled-core code with the JVM's arities and nil handling.

Difference from Clojure/JVM 1.12.5: the native subset has no `disj`, so
`intersection` and `difference` rebuild their result with `conj`; a sorted
input therefore yields an unsorted set with the same members.

## At a glance

- **Defines:** 6 defn, 1 defn-
- **Entry points** (public or exported): `union`, `intersection`, `difference`, `subset?`, `superset?`, `map-invert`
- **Depends on:** [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L12) | defn- | `bigger-first` | Returns `[larger smaller]` of two sets by count, `s1` first on ties. |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L17) | defn | `union` | Returns the union of the input sets; with no sets, the empty set. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L28) | defn | `intersection` | Returns the members present in every input set. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L41) | defn | `difference` | Returns the members of `s1` absent from every other input set. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L53) | defn | `subset?` | Returns true when every member of `s1` is in `s2`. |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L60) | defn | `superset?` | Returns true when every member of `s2` is in `s1`. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L65) | defn | `map-invert` | Returns a map from each value of `m` to its key; a repeated value keeps the last key. |

## Items

### `bigger-first`

**defn-** · `private` · [lines 12–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L12-L15)

```clojure
(defn- bigger-first [s1 s2])
```

Returns `[larger smaller]` of two sets by count, `s1` first on ties.

**Used by** (2): `union` in [set.clj](stdlib-clojure-set_clj) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L24)), `intersection` in [set.clj](stdlib-clojure-set_clj) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L35))  

### `union`

**defn** · `public` · [lines 17–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L17-L26)

```clojure
(defn union [])
(defn union [s1])
(defn union [s1 s2])
(defn union [s1 s2 & sets])
```

Returns the union of the input sets; with no sets, the empty set.

Nil inputs act as empty sets, and the union of nils is nil, as on the JVM.

**Calls** (2): [`empty`](clojure-native-cli-src-core_compiled_clj), [`bigger-first`](stdlib-clojure-set_clj)  

### `intersection`

**defn** · `public` · [lines 28–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L28-L39)

```clojure
(defn intersection [s1])
(defn intersection [s1 s2])
(defn intersection [s1 s2 & sets])
```

Returns the members present in every input set.

A nil input makes the result nil, as on the JVM. The result is rebuilt with
`conj`, so it is unsorted even for sorted inputs.

**Calls** (1): [`bigger-first`](stdlib-clojure-set_clj)  

### `difference`

**defn** · `public` · [lines 41–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L41-L51)

```clojure
(defn difference [s1])
(defn difference [s1 s2])
(defn difference [s1 s2 & sets])
```

Returns the members of `s1` absent from every other input set.

A nil `s1` gives nil, as on the JVM. The result is rebuilt with `conj`, so it
is unsorted even for a sorted `s1`.

### `subset?`

**defn** · `public` · [lines 53–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L53-L58)

```clojure
(defn subset? [s1 s2])
```

Returns true when every member of `s1` is in `s2`.

**Used by** (1): `superset?` in [set.clj](stdlib-clojure-set_clj) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L63))  

### `superset?`

**defn** · `public` · [lines 60–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L60-L63)

```clojure
(defn superset? [s1 s2])
```

Returns true when every member of `s2` is in `s1`.

**Calls** (1): [`subset?`](stdlib-clojure-set_clj)  

### `map-invert`

**defn** · `public` · [lines 65–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L65-L70)

```clojure
(defn map-invert [m])
```

Returns a map from each value of `m` to its key; a repeated value keeps the last key.

Eager; nil and empty maps give the empty map.

**Calls** (2): [`key`](clojure-native-cli-src-core_compiled_clj), [`reduce-kv`](clojure-native-cli-src-core_compiled_clj)
