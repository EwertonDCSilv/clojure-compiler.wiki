# `src/compiler/clojure-interp/src/core.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [core.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj) · **Language:** Clojure · **Lines:** 122 · **Functions:** 20 (20 documented)

## Overview

core.clj: the part of the bootstrap clojure.core written in the interpreted
dialect. See specs/STANDARD_LIBRARY_SCOPE.md (category C) and ADR-0005.
The definitions use only Rust primitives and special forms. They are eager
and recursive; lazy sequences are planned (phase 6+).

## At a glance

- **Defines:** 20 defn
- **Entry points** (public or exported): `identity`, `reduce`, `reverse`, `map`, `mapv`, `filter`, `remove`, `take`, `drop`, `nth-count`, `last`, `second`, `every?`, `some`, `constantly` and 5 more

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L8) | defn | `identity` | Returns its argument. |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L10) | defn | `reduce` | Eager left fold. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L22) | defn | `reverse` | The items of `coll` in reverse order, as a list. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L27) | defn | `map` | Eager, recursive single-collection map returning a list. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L35) | defn | `mapv` | Eager single-collection map returning a vector. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L40) | defn | `filter` | Eager, recursive filter: a list of the items for which `pred` is truthy. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L48) | defn | `remove` | The items for which `pred` is falsey, as a list. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L53) | defn | `take` | A list of the first `n` items, or fewer when `coll` is shorter. |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L60) | defn | `drop` | `coll` without its first `n` items. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L67) | defn | `nth-count` | The number of items, counted by a fold. |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L73) | defn | `last` | The last item, or nil for an empty `coll`. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L80) | defn | `second` | The second item, or nil. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L82) | defn | `every?` | Whether `pred` is truthy for every item; true for an empty `coll`. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L90) | defn | `some` | The first item for which `pred` is truthy, or nil. |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L99) | defn | `constantly` | A function of any arguments that returns `x`. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L101) | defn | `inc-by` | A function adding `n` to its argument. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L106) | defn | `sum` | The sum of the items. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L108) | defn | `max-of` | The largest item; fails on an empty `coll`. |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L113) | defn | `min-of` | The smallest item; fails on an empty `coll`. |
| [118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L118) | defn | `count-if` | The number of items for which `pred` is truthy. |

## Items

### `identity`

**defn** · `public` · [lines 8–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L8)

```clojure
(defn identity [x])
```

Returns its argument.

### `reduce`

**defn** · `public` · [lines 10–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L10-L20)

```clojure
(defn reduce [f coll])
(defn reduce [f acc coll])
```

Eager left fold. Without `acc`, an empty `coll` returns `(f)` and the first
item seeds the fold. There is no `reduced` short-circuit.

### `reverse`

**defn** · `public` · [lines 22–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L22-L25)

```clojure
(defn reverse [coll])
```

The items of `coll` in reverse order, as a list.

### `map`

**defn** · `public` · [lines 27–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L27-L33)

```clojure
(defn map [f coll])
```

Eager, recursive single-collection map returning a list. Not lazy: the
stack depth grows with the input.

### `mapv`

**defn** · `public` · [lines 35–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L35-L38)

```clojure
(defn mapv [f coll])
```

Eager single-collection map returning a vector.

### `filter`

**defn** · `public` · [lines 40–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L40-L46)

```clojure
(defn filter [pred coll])
```

Eager, recursive filter: a list of the items for which `pred` is truthy.

### `remove`

**defn** · `public` · [lines 48–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L48-L51)

```clojure
(defn remove [pred coll])
```

The items for which `pred` is falsey, as a list.

### `take`

**defn** · `public` · [lines 53–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L53-L58)

```clojure
(defn take [n coll])
```

A list of the first `n` items, or fewer when `coll` is shorter.

### `drop`

**defn** · `public` · [lines 60–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L60-L65)

```clojure
(defn drop [n coll])
```

`coll` without its first `n` items.

### `nth-count`

**defn** · `public` · [lines 67–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L67-L71)

```clojure
(defn nth-count [coll])
```

The number of items, counted by a fold. Bootstrap helper, not in
clojure.core.

### `last`

**defn** · `public` · [lines 73–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L73-L78)

```clojure
(defn last [coll])
```

The last item, or nil for an empty `coll`. Linear.

### `second`

**defn** · `public` · [lines 80–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L80)

```clojure
(defn second [coll])
```

The second item, or nil.

### `every?`

**defn** · `public` · [lines 82–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L82-L88)

```clojure
(defn every? [pred coll])
```

Whether `pred` is truthy for every item; true for an empty `coll`.

### `some`

**defn** · `public` · [lines 90–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L90-L97)

```clojure
(defn some [pred coll])
```

The first item for which `pred` is truthy, or nil. Unlike clojure.core/some,
it returns the item, not the value of `pred`.

### `constantly`

**defn** · `public` · [lines 99–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L99)

```clojure
(defn constantly [x])
```

A function of any arguments that returns `x`.

### `inc-by`

**defn** · `public` · [lines 101–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L101-L104)

```clojure
(defn inc-by [n])
```

A function adding `n` to its argument. Bootstrap helper.

### `sum`

**defn** · `public` · [lines 106–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L106)

```clojure
(defn sum [coll])
```

The sum of the items. Bootstrap helper.

### `max-of`

**defn** · `public` · [lines 108–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L108-L111)

```clojure
(defn max-of [coll])
```

The largest item; fails on an empty `coll`. Bootstrap helper.

### `min-of`

**defn** · `public` · [lines 113–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L113-L116)

```clojure
(defn min-of [coll])
```

The smallest item; fails on an empty `coll`. Bootstrap helper.

### `count-if`

**defn** · `public` · [lines 118–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/core.clj#L118-L121)

```clojure
(defn count-if [pred coll])
```

The number of items for which `pred` is truthy. Bootstrap helper.
