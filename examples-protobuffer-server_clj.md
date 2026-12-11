# `examples/protobuffer/server.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [examples/protobuffer](examples-protobuffer) · **Source:** [server.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj) · **Language:** Clojure · **Lines:** 362 · **Functions:** 12 (1 documented)

## Overview

Protobuf UI example, loaded as a script on native or JVM with cljn.* providers.
PORT selects the listener; invalid text throws NumberFormatException and
listener failures use the provider's I/O error contract.

## At a glance

- **Defines:** 23 def, 12 defn
- **Entry points** (public or exported): `varint`, `append-bytes`, `encode-message`, `encode-string`, `encode-uint`, `encode-node`, `encode-screen`, `screen-response`, `home-handler`, `details-handler`, `health-handler`, `-main`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L14) | defn | `varint` | *undocumented* |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L23) | defn | `append-bytes` | *undocumented* |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L30) | defn | `encode-message` | *undocumented* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L37) | defn | `encode-string` | *undocumented* |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L45) | defn | `encode-uint` | *undocumented* |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L56) | defn | `encode-node` | *undocumented* |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L79) | defn | `encode-screen` | *undocumented* |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L97) | def | `column-kind` | *undocumented* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L98) | def | `row-kind` | *undocumented* |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L99) | def | `text-kind` | *undocumented* |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L100) | def | `card-kind` | *undocumented* |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L101) | def | `button-kind` | *undocumented* |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L102) | def | `spacer-kind` | *undocumented* |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L103) | def | `center-kind` | *undocumented* |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L109) | def | `reload-action` | *undocumented* |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L110) | def | `home-action` | *undocumented* |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L111) | def | `details-action` | *undocumented* |
| [118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L118) | def | `purple` | *undocumented* |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L119) | def | `canvas` | *undocumented* |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L120) | def | `ink` | *undocumented* |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L121) | def | `muted` | *undocumented* |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L122) | def | `white` | *undocumented* |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L123) | def | `lavender` | *undocumented* |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L124) | def | `green` | *undocumented* |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L125) | def | `mint` | *undocumented* |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L131) | def | `home-screen` | *undocumented* |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L219) | def | `details-screen` | *undocumented* |
| [272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L272) | defn | `screen-response` | *undocumented* |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L288) | def | `home-response` | *undocumented* |
| [291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L291) | def | `details-response` | *undocumented* |
| [298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L298) | defn | `home-handler` | *undocumented* |
| [301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L301) | defn | `details-handler` | *undocumented* |
| [304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L304) | defn | `health-handler` | *undocumented* |
| [315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L315) | def | `routes` | *undocumented* |
| [335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L335) | defn | `-main` | Eagerly starts the blocking HTTP server with no arguments. |

## Items

### `varint`

**defn** · `public` · [lines 14–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L14-L21)

```clojure
(defn varint [n])
```

*undocumented.*

**Used by** (2): `encode-message` in [server.clj](examples-protobuffer-server_clj) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L33)), `encode-uint` in [server.clj](examples-protobuffer-server_clj) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L49))  

### `append-bytes`

**defn** · `public` · [lines 23–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L23-L28)

```clojure
(defn append-bytes [a b])
```

*undocumented.*

**Used by** (4): `encode-message` in [server.clj](examples-protobuffer-server_clj) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L31)), `encode-uint` in [server.clj](examples-protobuffer-server_clj) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L48)), `encode-node` in [server.clj](examples-protobuffer-server_clj) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L69)), `encode-screen` in [server.clj](examples-protobuffer-server_clj) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L82))  

### `encode-message`

**defn** · `public` · [lines 30–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L30-L35)

```clojure
(defn encode-message [field data])
```

*undocumented.*

**Used by** (3): `encode-string` in [server.clj](examples-protobuffer-server_clj) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L40)), `encode-node` in [server.clj](examples-protobuffer-server_clj) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L75)), `encode-screen` in [server.clj](examples-protobuffer-server_clj) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L87))  
**Calls** (2): [`append-bytes`](examples-protobuffer-server_clj), [`varint`](examples-protobuffer-server_clj)  

### `encode-string`

**defn** · `public` · [lines 37–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L37-L43)

```clojure
(defn encode-string [field value])
```

*undocumented.*

**Used by** (2): `encode-node` in [server.clj](examples-protobuffer-server_clj) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L59)), `encode-screen` in [server.clj](examples-protobuffer-server_clj) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L84))  
**Calls** (1): [`encode-message`](examples-protobuffer-server_clj)  

### `encode-uint`

**defn** · `public` · [lines 45–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L45-L50)

```clojure
(defn encode-uint [field value])
```

*undocumented.*

**Used by** (2): `encode-node` in [server.clj](examples-protobuffer-server_clj) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L58)), `encode-screen` in [server.clj](examples-protobuffer-server_clj) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L85))  
**Calls** (2): [`append-bytes`](examples-protobuffer-server_clj), [`varint`](examples-protobuffer-server_clj)  

### `encode-node`

**defn** · `public` · [lines 56–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L56-L77)

```clojure
(defn encode-node [node])
```

*undocumented.*

**Used by** (1): `encode-screen` in [server.clj](examples-protobuffer-server_clj) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L87))  
**Calls** (4): [`append-bytes`](examples-protobuffer-server_clj), [`encode-message`](examples-protobuffer-server_clj), [`encode-string`](examples-protobuffer-server_clj), [`encode-uint`](examples-protobuffer-server_clj)  

### `encode-screen`

**defn** · `public` · [lines 79–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L79-L90)

```clojure
(defn encode-screen [screen])
```

*undocumented.*

**Used by** (1): `screen-response` in [server.clj](examples-protobuffer-server_clj) ([L281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L281))  
**Calls** (5): [`append-bytes`](examples-protobuffer-server_clj), [`encode-message`](examples-protobuffer-server_clj), [`encode-node`](examples-protobuffer-server_clj), [`encode-string`](examples-protobuffer-server_clj), [`encode-uint`](examples-protobuffer-server_clj)  

### `column-kind`

**def** · `public` · [lines 97–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L97)

```clojure
(def column-kind …)
```

*undocumented.*

**Used by** (2): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L140)), `details-screen` in [server.clj](examples-protobuffer-server_clj) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L228))  

### `row-kind`

**def** · `public` · [lines 98–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L98)

```clojure
(def row-kind …)
```

*undocumented.*

**Used by** (1): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L198))  

### `text-kind`

**def** · `public` · [lines 99–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L99)

```clojure
(def text-kind …)
```

*undocumented.*

**Used by** (2): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L146)), `details-screen` in [server.clj](examples-protobuffer-server_clj) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L234))  

### `card-kind`

**def** · `public` · [lines 100–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L100)

```clojure
(def card-kind …)
```

*undocumented.*

**Used by** (2): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L158)), `details-screen` in [server.clj](examples-protobuffer-server_clj) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L239))  

### `button-kind`

**def** · `public` · [lines 101–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L101)

```clojure
(def button-kind …)
```

*undocumented.*

**Used by** (2): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L203)), `details-screen` in [server.clj](examples-protobuffer-server_clj) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L262))  

### `spacer-kind`

**def** · `public` · [lines 102–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L102)

```clojure
(def spacer-kind …)
```

*undocumented.*

### `center-kind`

**def** · `public` · [lines 103–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L103)

```clojure
(def center-kind …)
```

*undocumented.*

### `reload-action`

**def** · `public` · [lines 109–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L109)

```clojure
(def reload-action …)
```

*undocumented.*

**Used by** (1): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L213))  

### `home-action`

**def** · `public` · [lines 110–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L110)

```clojure
(def home-action …)
```

*undocumented.*

**Used by** (1): `details-screen` in [server.clj](examples-protobuffer-server_clj) ([L266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L266))  

### `details-action`

**def** · `public` · [lines 111–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L111)

```clojure
(def details-action …)
```

*undocumented.*

**Used by** (1): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L207))  

### `purple`

**def** · `public` · [lines 118–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L118)

```clojure
(def purple …)
```

*undocumented.*

**Used by** (2): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L136)), `details-screen` in [server.clj](examples-protobuffer-server_clj) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L224))  

### `canvas`

**def** · `public` · [lines 119–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L119)

```clojure
(def canvas …)
```

*undocumented.*

**Used by** (2): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L135)), `details-screen` in [server.clj](examples-protobuffer-server_clj) ([L223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L223))  

### `ink`

**def** · `public` · [lines 120–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L120)

```clojure
(def ink …)
```

*undocumented.*

**Used by** (2): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L149)), `details-screen` in [server.clj](examples-protobuffer-server_clj) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L237))  

### `muted`

**def** · `public` · [lines 121–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L121)

```clojure
(def muted …)
```

*undocumented.*

**Used by** (2): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L154)), `details-screen` in [server.clj](examples-protobuffer-server_clj) ([L260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L260))  

### `white`

**def** · `public` · [lines 122–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L122)

```clojure
(def white …)
```

*undocumented.*

**Used by** (2): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L179)), `details-screen` in [server.clj](examples-protobuffer-server_clj) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L240))  

### `lavender`

**def** · `public` · [lines 123–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L123)

```clojure
(def lavender …)
```

*undocumented.*

**Used by** (1): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L211))  

### `green`

**def** · `public` · [lines 124–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L124)

```clojure
(def green …)
```

*undocumented.*

**Used by** (1): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L169))  

### `mint`

**def** · `public` · [lines 125–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L125)

```clojure
(def mint …)
```

*undocumented.*

**Used by** (1): `home-screen` in [server.clj](examples-protobuffer-server_clj) ([L159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L159))  

### `home-screen`

**def** · `public` · [lines 131–213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L131-L213)

```clojure
(def home-screen …)
```

*undocumented.*

**Used by** (1): `home-response` in [server.clj](examples-protobuffer-server_clj) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L289))  
**Calls** (15): [`button-kind`](examples-protobuffer-server_clj), [`canvas`](examples-protobuffer-server_clj), [`card-kind`](examples-protobuffer-server_clj), [`column-kind`](examples-protobuffer-server_clj), [`details-action`](examples-protobuffer-server_clj), [`green`](examples-protobuffer-server_clj), [`ink`](examples-protobuffer-server_clj), [`lavender`](examples-protobuffer-server_clj), [`mint`](examples-protobuffer-server_clj), [`muted`](examples-protobuffer-server_clj), [`purple`](examples-protobuffer-server_clj), [`reload-action`](examples-protobuffer-server_clj), [`row-kind`](examples-protobuffer-server_clj), [`text-kind`](examples-protobuffer-server_clj), [`white`](examples-protobuffer-server_clj)  

### `details-screen`

**def** · `public` · [lines 219–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L219-L266)

```clojure
(def details-screen …)
```

*undocumented.*

**Used by** (1): `details-response` in [server.clj](examples-protobuffer-server_clj) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L292))  
**Calls** (10): [`button-kind`](examples-protobuffer-server_clj), [`canvas`](examples-protobuffer-server_clj), [`card-kind`](examples-protobuffer-server_clj), [`column-kind`](examples-protobuffer-server_clj), [`home-action`](examples-protobuffer-server_clj), [`ink`](examples-protobuffer-server_clj), [`muted`](examples-protobuffer-server_clj), [`purple`](examples-protobuffer-server_clj), [`text-kind`](examples-protobuffer-server_clj), [`white`](examples-protobuffer-server_clj)  

### `screen-response`

**defn** · `public` · [lines 272–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L272-L281)

```clojure
(defn screen-response [screen])
```

*undocumented.*

**Used by** (2): `home-response` in [server.clj](examples-protobuffer-server_clj) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L289)), `details-response` in [server.clj](examples-protobuffer-server_clj) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L292))  
**Calls** (1): [`encode-screen`](examples-protobuffer-server_clj)  

### `home-response`

**def** · `public` · [lines 288–289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L288-L289)

```clojure
(def home-response …)
```

*undocumented.*

**Used by** (1): `home-handler` in [server.clj](examples-protobuffer-server_clj) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L299))  
**Calls** (2): [`home-screen`](examples-protobuffer-server_clj), [`screen-response`](examples-protobuffer-server_clj)  

### `details-response`

**def** · `public` · [lines 291–292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L291-L292)

```clojure
(def details-response …)
```

*undocumented.*

**Used by** (1): `details-handler` in [server.clj](examples-protobuffer-server_clj) ([L302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L302))  
**Calls** (2): [`details-screen`](examples-protobuffer-server_clj), [`screen-response`](examples-protobuffer-server_clj)  

### `home-handler`

**defn** · `public` · [lines 298–299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L298-L299)

```clojure
(defn home-handler [_request])
```

*undocumented.*

**Used by** (1): `routes` in [server.clj](examples-protobuffer-server_clj) ([L319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L319))  
**Calls** (1): [`home-response`](examples-protobuffer-server_clj)  

### `details-handler`

**defn** · `public` · [lines 301–302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L301-L302)

```clojure
(defn details-handler [_request])
```

*undocumented.*

**Used by** (1): `routes` in [server.clj](examples-protobuffer-server_clj) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L324))  
**Calls** (1): [`details-response`](examples-protobuffer-server_clj)  

### `health-handler`

**defn** · `public` · [lines 304–309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L304-L309)

```clojure
(defn health-handler [_request])
```

*undocumented.*

**Used by** (1): `routes` in [server.clj](examples-protobuffer-server_clj) ([L329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L329))  

### `routes`

**def** · `public` · [lines 315–329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L315-L329)

```clojure
(def routes …)
```

*undocumented.*

**Used by** (1): `-main` in [server.clj](examples-protobuffer-server_clj) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L343))  
**Calls** (3): [`details-handler`](examples-protobuffer-server_clj), [`health-handler`](examples-protobuffer-server_clj), [`home-handler`](examples-protobuffer-server_clj)  

### `-main`

**defn** · `public` · [lines 335–359](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/server.clj#L335-L359)

```clojure
(defn -main [])
```

Eagerly starts the blocking HTTP server with no arguments.
PORT is parsed as a decimal integer, defaulting to 18081; malformed text throws
NumberFormatException. Native and JVM providers serve the same screen bytes.

**Calls** (1): [`routes`](examples-protobuffer-server_clj)
