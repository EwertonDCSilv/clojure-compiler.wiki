# `src/compiler/clojure-interp/src/core.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [core.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj) · **Language:** Clojure · **Lines:** 84 · **Functions:** 20 (0 documented)

## Overview

core.clj — parte de clojure.core escrita no próprio dialeto (bootstrap).
Ver specs/STANDARD_LIBRARY_SCOPE.md (categoria C) e ADR-0005.
Estas definições usam apenas primitivas em Rust + formas especiais.
Versões eager/recursivas (lazy-seq é [FUTURO], Fase 6+).

## At a glance

- **Defines:** 20 defn
- **Entry points** (public or exported): `identity`, `reduce`, `reverse`, `map`, `mapv`, `filter`, `remove`, `take`, `drop`, `nth-count`, `last`, `second`, `every?`, `some`, `constantly` and 5 more

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L8) | defn | `identity` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L10) | defn | `reduce` | *undocumented* |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L20) | defn | `reverse` | *undocumented* |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L23) | defn | `map` | *undocumented* |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L28) | defn | `mapv` | *undocumented* |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L31) | defn | `filter` | *undocumented* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L37) | defn | `remove` | *undocumented* |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L40) | defn | `take` | *undocumented* |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L45) | defn | `drop` | *undocumented* |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L50) | defn | `nth-count` | *undocumented* |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L53) | defn | `last` | *undocumented* |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L58) | defn | `second` | *undocumented* |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L60) | defn | `every?` | *undocumented* |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L66) | defn | `some` | *undocumented* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L72) | defn | `constantly` | *undocumented* |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L74) | defn | `inc-by` | *undocumented* |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L76) | defn | `sum` | *undocumented* |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L78) | defn | `max-of` | *undocumented* |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L80) | defn | `min-of` | *undocumented* |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L82) | defn | `count-if` | *undocumented* |

## Items

### `identity`

**defn** · `public` · [lines 8–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L8)

```clojure
(defn identity [x])
```

*undocumented.*

### `reduce`

**defn** · `public` · [lines 10–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L10-L18)

```clojure
(defn reduce [f coll])
(defn reduce [f acc coll])
```

*undocumented.*

### `reverse`

**defn** · `public` · [lines 20–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L20-L21)

```clojure
(defn reverse [coll])
```

*undocumented.*

### `map`

**defn** · `public` · [lines 23–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L23-L26)

```clojure
(defn map [f coll])
```

*undocumented.*

### `mapv`

**defn** · `public` · [lines 28–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L28-L29)

```clojure
(defn mapv [f coll])
```

*undocumented.*

### `filter`

**defn** · `public` · [lines 31–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L31-L35)

```clojure
(defn filter [pred coll])
```

*undocumented.*

### `remove`

**defn** · `public` · [lines 37–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L37-L38)

```clojure
(defn remove [pred coll])
```

*undocumented.*

### `take`

**defn** · `public` · [lines 40–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L40-L43)

```clojure
(defn take [n coll])
```

*undocumented.*

### `drop`

**defn** · `public` · [lines 45–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L45-L48)

```clojure
(defn drop [n coll])
```

*undocumented.*

### `nth-count`

**defn** · `public` · [lines 50–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L50-L51)

```clojure
(defn nth-count [coll])
```

*undocumented.*

### `last`

**defn** · `public` · [lines 53–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L53-L56)

```clojure
(defn last [coll])
```

*undocumented.*

### `second`

**defn** · `public` · [lines 58–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L58)

```clojure
(defn second [coll])
```

*undocumented.*

### `every?`

**defn** · `public` · [lines 60–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L60-L64)

```clojure
(defn every? [pred coll])
```

*undocumented.*

### `some`

**defn** · `public` · [lines 66–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L66-L70)

```clojure
(defn some [pred coll])
```

*undocumented.*

### `constantly`

**defn** · `public` · [lines 72–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L72)

```clojure
(defn constantly [x])
```

*undocumented.*

### `inc-by`

**defn** · `public` · [lines 74–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L74)

```clojure
(defn inc-by [n])
```

*undocumented.*

### `sum`

**defn** · `public` · [lines 76–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L76)

```clojure
(defn sum [coll])
```

*undocumented.*

### `max-of`

**defn** · `public` · [lines 78–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L78)

```clojure
(defn max-of [coll])
```

*undocumented.*

### `min-of`

**defn** · `public` · [lines 80–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L80)

```clojure
(defn min-of [coll])
```

*undocumented.*

### `count-if`

**defn** · `public` · [lines 82–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/core.clj#L82-L83)

```clojure
(defn count-if [pred coll])
```

*undocumented.*
