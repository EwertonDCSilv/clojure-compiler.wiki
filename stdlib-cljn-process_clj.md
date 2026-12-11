# `src/stdlib/cljn/process.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/cljn](stdlib-cljn) · **Source:** [process.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj) · **Language:** Clojure · **Lines:** 47 · **Functions:** 6 (6 documented)

## Overview

Compiler-owned native process namespace (issue #103).

Always-available sugar like `cljn.io`: a qualified reference to
`cljn.process/getenv` auto-loads this module. Invalid input throws a
`{:kind :invalid-input}` data map.

## At a glance

- **Defines:** 5 defn, 1 defn-
- **Entry points** (public or exported): `getenv`, `cwd`, `environment`, `stop-handler!`, `stop-requested?`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L8) | defn- | `fail` | Throws the stable invalid-input payload used by this native subset. |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L13) | defn | `getenv` | Returns the value of environment variable `name`, or nil when unset. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L18) | defn | `cwd` | Returns the process working directory as a `cljn.io` path value, so it composes with the path-algebra functions. |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L24) | defn | `environment` | Returns an immutable map of every environment variable name to its value. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L30) | defn | `stop-handler!` | Installs the SIGINT/SIGTERM handler and returns nil. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L40) | defn | `stop-requested?` | Returns true once SIGINT or SIGTERM arrived after the handler was installed by `stop-handler!` or by opening the native HTTP server, or after `http-server-stop… |

## Items

### `fail`

**defn-** · `private` · [lines 8–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L8-L11)

```clojure
(defn- fail [])
```

Throws the stable invalid-input payload used by this native subset.

### `getenv`

**defn** · `public` · [lines 13–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L13-L16)

```clojure
(defn getenv [name])
```

Returns the value of environment variable `name`, or nil when unset.

**Calls** (1): [`environment`](stdlib-cljn-process_clj)  

### `cwd`

**defn** · `public` · [lines 18–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L18-L22)

```clojure
(defn cwd [& args])
```

Returns the process working directory as a `cljn.io` path value, so it composes
with the path-algebra functions. Any argument is rejected with `:invalid-input`.

### `environment`

**defn** · `public` · [lines 24–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L24-L28)

```clojure
(defn environment [& args])
```

Returns an immutable map of every environment variable name to its value. Any
argument is rejected with `:invalid-input`.

**Used by** (1): `getenv` in [process.clj](stdlib-cljn-process_clj) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L14))  

### `stop-handler!`

**defn** · `public` · [lines 30–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L30-L38)

```clojure
(defn stop-handler! [& args])
```

Installs the SIGINT/SIGTERM handler and returns nil. Afterwards those signals no
longer terminate the process: they set the stop request that `stop-requested?`
reports, so a worker loop can leave through its normal path and run its
`finally` and `with-open` cleanup. Idempotent. Unlike the JVM, there is no
shutdown-hook mechanism, and a signal that arrives during a blocking call is
seen only when the call returns. Any argument is rejected with `:invalid-input`.

**Used by** (1): `stop-requested?` in [process.clj](stdlib-cljn-process_clj) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L42))  
**Calls** (1): [`stop-requested?`](stdlib-cljn-process_clj)  

### `stop-requested?`

**defn** · `public` · [lines 40–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L40-L46)

```clojure
(defn stop-requested? [& args])
```

Returns true once SIGINT or SIGTERM arrived after the handler was installed by
`stop-handler!` or by opening the native HTTP server, or after `http-server-stop`;
false otherwise. Reads an atomic flag without allocating. Any argument is
rejected with `:invalid-input`.

**Used by** (1): `stop-handler!` in [process.clj](stdlib-cljn-process_clj) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/process.clj#L32))  
**Calls** (1): [`stop-handler!`](stdlib-cljn-process_clj)
