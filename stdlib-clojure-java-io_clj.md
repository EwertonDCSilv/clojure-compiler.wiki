# `src/stdlib/clojure/java/io.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/clojure/java](stdlib-clojure-java) · **Source:** [io.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/java/io.clj) · **Language:** Clojure · **Lines:** 78 · **Functions:** 6 (6 documented)

## Overview

Compiler-owned native clojure.java.io bridge (issue #232).

Required namespaces and qualified references load this module offline. File
values are path strings, not Java objects; [:cljn-path string] is also accepted.
Existing native writer/output handles keep their identity and ownership.
The caller or with-open closes a writer; construction never closes one.
Invalid arguments throw :invalid-input. Writer options throw :unsupported; no
option is ignored. `resource` searches only the build's embedded resource roots
(#409), never a JVM classpath or class loader.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/java/io.clj#L14) | defn- | `invalid-input` | Throws a catchable invalid-input error for `operation`. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/java/io.clj#L20) | defn- | `unsupported` | Throws an explicit unsupported-operation error for `operation`. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/java/io.clj#L26) | defn- | `native-path?` | Returns true for the string-bearing path shape produced by cljn.io/path. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/java/io.clj#L34) | defn | `as-file` | Returns a path string for `value`, or nil for nil, without filesystem I/O. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/java/io.clj#L47) | defn | `writer` | Returns an existing writer `value` unchanged or eagerly opens its file path. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/java/io.clj#L64) | defn | `resource` | Returns the embedded resource named `name`, or nil when it is absent. |

## Items

### `invalid-input`

**defn-** · `private` · [lines 14–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/java/io.clj#L14-L18)

```clojure
(defn- invalid-input [operation])
```

Throws a catchable invalid-input error for `operation`.

### `unsupported`

**defn-** · `private` · [lines 20–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/java/io.clj#L20-L24)

```clojure
(defn- unsupported [operation])
```

Throws an explicit unsupported-operation error for `operation`.

### `native-path?`

**defn-** · `private` · [lines 26–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/java/io.clj#L26-L32)

```clojure
(defn- native-path? [value])
```

Returns true for the string-bearing path shape produced by cljn.io/path.

### `as-file`

**defn** · `public` · [lines 34–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/java/io.clj#L34-L45)

```clojure
(defn as-file [value])
```

Returns a path string for `value`, or nil for nil, without filesystem I/O.

Accepts one string or native cljn.io/path value; other types throw :invalid-input.
Unlike JVM java.io.File coercion, the result is a string and keeps spelling
verbatim: no normalization, URL decoding or Java object support is provided.

### `writer`

**defn** · `public` · [lines 47–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/java/io.clj#L47-L62)

```clojure
(defn writer [value & options])
```

Returns an existing writer `value` unchanged or eagerly opens its file path.

New handles truncate and write UTF-8. The caller or with-open owns explicit close;
no wrapper/extra buffering is introduced for an existing output handle. Accepts
a string or native path; nil/NUL paths and bad types throw :invalid-input. Unlike
JVM writer, every trailing option throws :unsupported before opening/truncation.
Resource, URL, URI, socket and classloader coercions are not implemented.

### `resource`

**defn** · `public` · [lines 64–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/java/io.clj#L64-L77)

```clojure
(defn resource [name])
(defn resource [name _loader])
```

Returns the embedded resource named `name`, or nil when it is absent.

The build embeds the UTF-8 files below each `--resource-path` root, the first
root winning for a repeated relative name (#409); without roots every name is
absent, as on the JVM for a resource outside the classpath. The result is a
`java.net.URL` host object that `slurp` reads; it has no other members. The
optional loader argument is ignored, as native programs have one fixed resource
set. A non-string `name` throws :invalid-input. Performs no run-time I/O.
