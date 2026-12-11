# `examples/native.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [examples](examples) · **Source:** [native.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj) · **Language:** Clojure · **Lines:** 36 · **Functions:** 5 (0 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 5 defn
- **Entry points** (public or exported): `fib`, `fatorial`, `ate`, `saudacao`, `-main`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj#L7) | defn | `fib` | *undocumented* |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj#L12) | defn | `fatorial` | *undocumented* |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj#L18) | defn | `ate` | *undocumented* |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj#L23) | defn | `saudacao` | *undocumented* |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj#L26) | defn | `-main` | *undocumented* |

## Items

### `fib`

**defn** · `public` · [lines 7–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj#L7-L10)

```clojure
(defn fib [n])
```

*undocumented.*

### `fatorial`

**defn** · `public` · [lines 12–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj#L12-L15)

```clojure
(defn fatorial [n])
```

*undocumented.*

**Used by** (1): `-main` in [native.clj](examples-native_clj) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj#L29))  

### `ate`

**defn** · `public` · [lines 18–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj#L18-L21)

```clojure
(defn ate [n acc])
```

*undocumented.*

**Used by** (1): `-main` in [native.clj](examples-native_clj) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj#L30))  

### `saudacao`

**defn** · `public` · [lines 23–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj#L23-L24)

```clojure
(defn saudacao [nome])
```

*undocumented.*

**Used by** (1): `-main` in [native.clj](examples-native_clj) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj#L32))  

### `-main`

**defn** · `public` · [lines 26–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/native.clj#L26-L33)

```clojure
(defn -main [])
```

*undocumented.*

**Calls** (3): [`ate`](examples-native_clj), [`fatorial`](examples-native_clj), [`saudacao`](examples-native_clj)
