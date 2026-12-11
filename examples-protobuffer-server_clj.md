# `examples/protobuffer/server.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [examples/protobuffer](examples-protobuffer) · **Source:** [server.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj) · **Language:** Clojure · **Lines:** 362 · **Functions:** 12 (1 documented)

## Overview

Protobuf UI example, loaded as a script on native or JVM with cljn.* providers.
PORT selects the listener; invalid text throws NumberFormatException and
listener failures use the provider's I/O error contract.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L14) | defn | `varint` | *undocumented* |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L23) | defn | `append-bytes` | *undocumented* |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L30) | defn | `encode-message` | *undocumented* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L37) | defn | `encode-string` | *undocumented* |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L45) | defn | `encode-uint` | *undocumented* |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L56) | defn | `encode-node` | *undocumented* |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L79) | defn | `encode-screen` | *undocumented* |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L97) | def | `column-kind` | *undocumented* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L98) | def | `row-kind` | *undocumented* |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L99) | def | `text-kind` | *undocumented* |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L100) | def | `card-kind` | *undocumented* |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L101) | def | `button-kind` | *undocumented* |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L102) | def | `spacer-kind` | *undocumented* |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L103) | def | `center-kind` | *undocumented* |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L109) | def | `reload-action` | *undocumented* |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L110) | def | `home-action` | *undocumented* |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L111) | def | `details-action` | *undocumented* |
| [118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L118) | def | `purple` | *undocumented* |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L119) | def | `canvas` | *undocumented* |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L120) | def | `ink` | *undocumented* |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L121) | def | `muted` | *undocumented* |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L122) | def | `white` | *undocumented* |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L123) | def | `lavender` | *undocumented* |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L124) | def | `green` | *undocumented* |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L125) | def | `mint` | *undocumented* |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L131) | def | `home-screen` | *undocumented* |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L219) | def | `details-screen` | *undocumented* |
| [272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L272) | defn | `screen-response` | *undocumented* |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L288) | def | `home-response` | *undocumented* |
| [291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L291) | def | `details-response` | *undocumented* |
| [298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L298) | defn | `home-handler` | *undocumented* |
| [301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L301) | defn | `details-handler` | *undocumented* |
| [304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L304) | defn | `health-handler` | *undocumented* |
| [315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L315) | def | `routes` | *undocumented* |
| [335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L335) | defn | `-main` | Eagerly starts the blocking HTTP server with no arguments. |

## Items

### `varint`

**defn** · `public` · [lines 14–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L14-L21)

```clojure
(defn varint [n])
```

*undocumented.*

### `append-bytes`

**defn** · `public` · [lines 23–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L23-L28)

```clojure
(defn append-bytes [a b])
```

*undocumented.*

### `encode-message`

**defn** · `public` · [lines 30–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L30-L35)

```clojure
(defn encode-message [field data])
```

*undocumented.*

### `encode-string`

**defn** · `public` · [lines 37–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L37-L43)

```clojure
(defn encode-string [field value])
```

*undocumented.*

### `encode-uint`

**defn** · `public` · [lines 45–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L45-L50)

```clojure
(defn encode-uint [field value])
```

*undocumented.*

### `encode-node`

**defn** · `public` · [lines 56–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L56-L77)

```clojure
(defn encode-node [node])
```

*undocumented.*

### `encode-screen`

**defn** · `public` · [lines 79–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L79-L90)

```clojure
(defn encode-screen [screen])
```

*undocumented.*

### `column-kind`

**def** · `public` · [lines 97–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L97)

```clojure
(def column-kind …)
```

*undocumented.*

### `row-kind`

**def** · `public` · [lines 98–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L98)

```clojure
(def row-kind …)
```

*undocumented.*

### `text-kind`

**def** · `public` · [lines 99–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L99)

```clojure
(def text-kind …)
```

*undocumented.*

### `card-kind`

**def** · `public` · [lines 100–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L100)

```clojure
(def card-kind …)
```

*undocumented.*

### `button-kind`

**def** · `public` · [lines 101–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L101)

```clojure
(def button-kind …)
```

*undocumented.*

### `spacer-kind`

**def** · `public` · [lines 102–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L102)

```clojure
(def spacer-kind …)
```

*undocumented.*

### `center-kind`

**def** · `public` · [lines 103–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L103)

```clojure
(def center-kind …)
```

*undocumented.*

### `reload-action`

**def** · `public` · [lines 109–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L109)

```clojure
(def reload-action …)
```

*undocumented.*

### `home-action`

**def** · `public` · [lines 110–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L110)

```clojure
(def home-action …)
```

*undocumented.*

### `details-action`

**def** · `public` · [lines 111–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L111)

```clojure
(def details-action …)
```

*undocumented.*

### `purple`

**def** · `public` · [lines 118–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L118)

```clojure
(def purple …)
```

*undocumented.*

### `canvas`

**def** · `public` · [lines 119–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L119)

```clojure
(def canvas …)
```

*undocumented.*

### `ink`

**def** · `public` · [lines 120–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L120)

```clojure
(def ink …)
```

*undocumented.*

### `muted`

**def** · `public` · [lines 121–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L121)

```clojure
(def muted …)
```

*undocumented.*

### `white`

**def** · `public` · [lines 122–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L122)

```clojure
(def white …)
```

*undocumented.*

### `lavender`

**def** · `public` · [lines 123–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L123)

```clojure
(def lavender …)
```

*undocumented.*

### `green`

**def** · `public` · [lines 124–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L124)

```clojure
(def green …)
```

*undocumented.*

### `mint`

**def** · `public` · [lines 125–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L125)

```clojure
(def mint …)
```

*undocumented.*

### `home-screen`

**def** · `public` · [lines 131–213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L131-L213)

```clojure
(def home-screen …)
```

*undocumented.*

### `details-screen`

**def** · `public` · [lines 219–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L219-L266)

```clojure
(def details-screen …)
```

*undocumented.*

### `screen-response`

**defn** · `public` · [lines 272–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L272-L281)

```clojure
(defn screen-response [screen])
```

*undocumented.*

### `home-response`

**def** · `public` · [lines 288–289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L288-L289)

```clojure
(def home-response …)
```

*undocumented.*

### `details-response`

**def** · `public` · [lines 291–292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L291-L292)

```clojure
(def details-response …)
```

*undocumented.*

### `home-handler`

**defn** · `public` · [lines 298–299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L298-L299)

```clojure
(defn home-handler [_request])
```

*undocumented.*

### `details-handler`

**defn** · `public` · [lines 301–302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L301-L302)

```clojure
(defn details-handler [_request])
```

*undocumented.*

### `health-handler`

**defn** · `public` · [lines 304–309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L304-L309)

```clojure
(defn health-handler [_request])
```

*undocumented.*

### `routes`

**def** · `public` · [lines 315–329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L315-L329)

```clojure
(def routes …)
```

*undocumented.*

### `-main`

**defn** · `public` · [lines 335–359](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/server.clj#L335-L359)

```clojure
(defn -main [])
```

Eagerly starts the blocking HTTP server with no arguments.
PORT is parsed as a decimal integer, defaulting to 18081; malformed text throws
NumberFormatException. Native and JVM providers serve the same screen bytes.
