# `src/stdlib/clojure/walk.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/clojure](stdlib-clojure) · **Source:** [walk.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj) · **Language:** Clojure · **Lines:** 81 · **Functions:** 9 (9 documented)

## Overview

Compiler-owned native `clojure.walk` namespace (issue #262).

Embedded like `clojure.set`: `(:require [clojure.walk ...])` and qualified
`clojure.walk/...` references resolve offline to this file. It provides the
generic tree traversal used by the pinned Pedestal sources
(`io.pedestal.http.route.prefix-tree` calls `postwalk`).

Differences from Clojure/JVM 1.12.5, all explicit:
- records, maps, vectors, lists and seqs are walked; sets are leaves;
- a walked record keeps its type, as on the JVM; a walked map is rebuilt as a new
hash map (the JVM keeps sorted maps); map and record entries reach `inner` as
`[k v]` vectors, as JVM map entries do;
- walking is eager; `keywordize-keys` waits for a native `keyword` (#229).
Errors raised by `inner`/`outer` propagate unchanged.

## At a glance

- **Defines:** 6 defn, 3 defn-
- **Entry points** (public or exported): `walk`, `postwalk`, `prewalk`, `postwalk-replace`, `prewalk-replace`, `stringify-keys`
- **Depends on:** [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) (6)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L17) | defn- | `walk-entries` | Returns `init` with the `[k v]` entries of `form`, transformed by `inner`, associated in turn. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L27) | defn | `walk` | Applies `inner` to each element of `form`, rebuilds a form of the same kind and returns `(outer rebuilt)`; any other value is returned as `(outer form)`. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L42) | defn | `postwalk` | Walks `form` depth-first and returns the result of calling `f` on each sub-form after its children, bottom-up. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L48) | defn | `prewalk` | Walks `form` and returns the result of calling `f` on each sub-form before its children, top-down. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L54) | defn- | `replacer` | Returns a function mapping a value to its replacement in `smap`, or itself. |
| [59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L59) | defn | `postwalk-replace` | Returns `form` with every sub-form that is a key of `smap` replaced by its value, bottom-up. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L65) | defn | `prewalk-replace` | Returns `form` with every sub-form that is a key of `smap` replaced by its value, top-down. |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L71) | defn- | `stringify-map` | Returns map `m` with keyword keys replaced by their names. |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L76) | defn | `stringify-keys` | Returns `m` with every keyword key, at any depth of nested maps, replaced by its name; other keys are unchanged. |

## Items

### `walk-entries`

**defn-** · `private` · [lines 17–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L17-L25)

```clojure
(defn- walk-entries [inner init form])
```

Returns `init` with the `[k v]` entries of `form`, transformed by `inner`,
associated in turn.

**Used by** (1): `walk` in [walk.clj](stdlib-clojure-walk_clj) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L36))  
**Calls** (1): [`reduce-kv`](clojure-native-cli-src-core_compiled_clj)  

### `walk`

**defn** · `public` · [lines 27–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L27-L40)

```clojure
(defn walk [inner outer form])
```

Applies `inner` to each element of `form`, rebuilds a form of the same kind and
returns `(outer rebuilt)`; any other value is returned as `(outer form)`.

Eager. Records (associating the transformed entries onto the record, as on the
JVM), maps (entries as `[k v]` vectors), vectors, lists and seqs are walked; sets
are treated as leaves natively.

**Used by** (2): `postwalk` in [walk.clj](stdlib-clojure-walk_clj) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L46)), `prewalk` in [walk.clj](stdlib-clojure-walk_clj) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L52))  
**Calls** (2): [`record?`](clojure-native-cli-src-core_compiled_clj), [`walk-entries`](stdlib-clojure-walk_clj)  

### `postwalk`

**defn** · `public` · [lines 42–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L42-L46)

```clojure
(defn postwalk [f form])
```

Walks `form` depth-first and returns the result of calling `f` on each
sub-form after its children, bottom-up. Eager; see `walk` for the kinds walked.

**Used by** (2): `postwalk-replace` in [walk.clj](stdlib-clojure-walk_clj) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L63)), `stringify-keys` in [walk.clj](stdlib-clojure-walk_clj) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L80))  
**Calls** (1): [`walk`](stdlib-clojure-walk_clj)  

### `prewalk`

**defn** · `public` · [lines 48–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L48-L52)

```clojure
(defn prewalk [f form])
```

Walks `form` and returns the result of calling `f` on each sub-form before its
children, top-down. Eager; see `walk` for the kinds walked.

**Used by** (1): `prewalk-replace` in [walk.clj](stdlib-clojure-walk_clj) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L69))  
**Calls** (1): [`walk`](stdlib-clojure-walk_clj)  

### `replacer`

**defn-** · `private` · [lines 54–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L54-L57)

```clojure
(defn- replacer [smap])
```

Returns a function mapping a value to its replacement in `smap`, or itself.

**Used by** (2): `postwalk-replace` in [walk.clj](stdlib-clojure-walk_clj) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L63)), `prewalk-replace` in [walk.clj](stdlib-clojure-walk_clj) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L69))  

### `postwalk-replace`

**defn** · `public` · [lines 59–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L59-L63)

```clojure
(defn postwalk-replace [smap form])
```

Returns `form` with every sub-form that is a key of `smap` replaced by its value,
bottom-up.

**Calls** (3): [`key`](clojure-native-cli-src-core_compiled_clj), [`postwalk`](stdlib-clojure-walk_clj), [`replacer`](stdlib-clojure-walk_clj)  

### `prewalk-replace`

**defn** · `public` · [lines 65–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L65-L69)

```clojure
(defn prewalk-replace [smap form])
```

Returns `form` with every sub-form that is a key of `smap` replaced by its value,
top-down.

**Calls** (3): [`key`](clojure-native-cli-src-core_compiled_clj), [`prewalk`](stdlib-clojure-walk_clj), [`replacer`](stdlib-clojure-walk_clj)  

### `stringify-map`

**defn-** · `private` · [lines 71–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L71-L74)

```clojure
(defn- stringify-map [m])
```

Returns map `m` with keyword keys replaced by their names.

**Used by** (1): `stringify-keys` in [walk.clj](stdlib-clojure-walk_clj) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L80))  
**Calls** (1): [`reduce-kv`](clojure-native-cli-src-core_compiled_clj)  

### `stringify-keys`

**defn** · `public` · [lines 76–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/walk.clj#L76-L80)

```clojure
(defn stringify-keys [m])
```

Returns `m` with every keyword key, at any depth of nested maps, replaced by its
name; other keys are unchanged. Eager.

**Calls** (3): [`key`](clojure-native-cli-src-core_compiled_clj), [`postwalk`](stdlib-clojure-walk_clj), [`stringify-map`](stdlib-clojure-walk_clj)
