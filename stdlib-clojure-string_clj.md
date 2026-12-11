# `src/stdlib/clojure/string.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/clojure](stdlib-clojure) · **Source:** [string.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj) · **Language:** Clojure · **Lines:** 175 · **Functions:** 21 (21 documented)

## Overview

Compiler-owned native `clojure.string` namespace (issue #230).

Embedded like `clojure.edn`: `(:require [clojure.string ...])` and qualified
`clojure.string/...` references resolve offline to this file. It provides the
subset used by the pinned Pedestal sources, built on the internal
`__cljn-str-*` primitives of runtime/95_strings.c and, for regex arguments,
on the compiled core's Pattern engine (ADR-0022, #372).

Differences from Clojure/JVM 1.12.5, all explicit:
- none for indices: they count UTF-16 units, as on the JVM (#216, #322);
- case mapping and whitespace cover ASCII only; other text is left unchanged;
- regex arguments follow the ADR-0022 dialect of java.util.regex; patterns
outside it are rejected at build time (literals) or throw
PatternSyntaxException (`re-pattern`);
- `capitalize` maps ASCII letters only (#229).
Non-string arguments fail through the runtime's fatal diagnostic path.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L20) | defn- | `pattern?` | Returns true when `x` is a java.util.regex.Pattern. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L25) | defn- | `as-text` | Returns `x` as a string when it is a char or string, for match arguments. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L30) | defn | `join` | Returns the items of `coll` converted with `str` and joined, eagerly. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L39) | defn | `starts-with?` | Returns true when string `s` begins with string `substr`. |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L44) | defn | `ends-with?` | Returns true when string `s` ends with string `substr`. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L49) | defn | `index-of` | Returns the index of `value` (a string or char) in `s` at or after `from`, or nil. |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L56) | defn | `includes?` | Returns true when string `s` contains string `substr`. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L61) | defn | `replace` | Returns `s` with every non-overlapping `match` replaced by `replacement`. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L74) | defn | `replace-first` | Returns `s` with the first `match` replaced by `replacement`, with the argument forms of `replace`: strings or chars literally, or a Pattern with a Java replac… |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L87) | defn | `split` | Splits string `s` around the matches of Pattern `re` into a vector, as java.util.regex.Pattern.split: with `limit` positive at most `limit` parts (the last hol… |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L96) | defn | `upper-case` | Returns `s` with ASCII letters in upper case; other characters are unchanged. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L101) | defn | `lower-case` | Returns `s` with ASCII letters in lower case; other characters are unchanged. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L106) | defn | `trim` | Returns `s` without leading and trailing ASCII whitespace. |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L111) | defn | `triml` | Returns `s` without leading ASCII whitespace. |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L116) | defn | `trimr` | Returns `s` without trailing ASCII whitespace. |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L121) | defn | `blank?` | Returns true when `s` is nil, empty, or only ASCII whitespace. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L126) | defn | `last-index-of` | Returns the index of the last `value` (a string or char) in `s` at or before `from` (default the end of `s`), or nil. |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L142) | defn- | `strip-cr` | Returns `line` without one trailing carriage return. |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L147) | defn- | `drop-trailing-empty` | Returns vector `lines` without its trailing empty strings, as Java's split does. |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L155) | defn | `split-lines` | Returns a vector of the lines of `s`, split on `\ ` or `\r\ `. |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L169) | defn | `capitalize` | Returns `s` with its first character in upper case and the rest in lower case. |

## Items

### `pattern?`

**defn-** · `private` · [lines 20–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L20-L23)

```clojure
(defn- pattern? [x])
```

Returns true when `x` is a java.util.regex.Pattern.

### `as-text`

**defn-** · `private` · [lines 25–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L25-L28)

```clojure
(defn- as-text [x])
```

Returns `x` as a string when it is a char or string, for match arguments.

### `join`

**defn** · `public` · [lines 30–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L30-L37)

```clojure
(defn join [coll])
(defn join [separator coll])
```

Returns the items of `coll` converted with `str` and joined, eagerly.

With `separator`, it is placed between consecutive items; nil items become
empty strings, as on the JVM.

### `starts-with?`

**defn** · `public` · [lines 39–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L39-L42)

```clojure
(defn starts-with? [s substr])
```

Returns true when string `s` begins with string `substr`.

### `ends-with?`

**defn** · `public` · [lines 44–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L44-L47)

```clojure
(defn ends-with? [s substr])
```

Returns true when string `s` ends with string `substr`.

### `index-of`

**defn** · `public` · [lines 49–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L49-L54)

```clojure
(defn index-of [s value])
(defn index-of [s value from])
```

Returns the index of `value` (a string or char) in `s` at or after `from`, or nil.

Indices count UTF-16 units, as on the JVM (#322).

### `includes?`

**defn** · `public` · [lines 56–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L56-L59)

```clojure
(defn includes? [s substr])
```

Returns true when string `s` contains string `substr`.

### `replace`

**defn** · `public` · [lines 61–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L61-L72)

```clojure
(defn replace [s match replacement])
```

Returns `s` with every non-overlapping `match` replaced by `replacement`.

`match` and `replacement` are both strings or both chars, or `match` is a
Pattern and `replacement` a string, where `$n` names group n and a backslash
quotes the next character as in Java, or a function of the match's groups
(shaped as `re-find` returns them) whose string result is taken literally.
Eager.

### `replace-first`

**defn** · `public` · [lines 74–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L74-L85)

```clojure
(defn replace-first [s match replacement])
```

Returns `s` with the first `match` replaced by `replacement`, with the
argument forms of `replace`: strings or chars literally, or a Pattern with a
Java replacement string or a function of the match's groups.

### `split`

**defn** · `public` · [lines 87–94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L87-L94)

```clojure
(defn split [s re])
(defn split [s re limit])
```

Splits string `s` around the matches of Pattern `re` into a vector, as
java.util.regex.Pattern.split: with `limit` positive at most `limit` parts
(the last holds the rest), negative all parts, and 0 (the default) all parts
without trailing empty strings. A zero-width match at the start makes no
leading empty part; without any match the result is `[s]`.

### `upper-case`

**defn** · `public` · [lines 96–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L96-L99)

```clojure
(defn upper-case [s])
```

Returns `s` with ASCII letters in upper case; other characters are unchanged.

### `lower-case`

**defn** · `public` · [lines 101–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L101-L104)

```clojure
(defn lower-case [s])
```

Returns `s` with ASCII letters in lower case; other characters are unchanged.

### `trim`

**defn** · `public` · [lines 106–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L106-L109)

```clojure
(defn trim [s])
```

Returns `s` without leading and trailing ASCII whitespace.

### `triml`

**defn** · `public` · [lines 111–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L111-L114)

```clojure
(defn triml [s])
```

Returns `s` without leading ASCII whitespace.

### `trimr`

**defn** · `public` · [lines 116–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L116-L119)

```clojure
(defn trimr [s])
```

Returns `s` without trailing ASCII whitespace.

### `blank?`

**defn** · `public` · [lines 121–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L121-L124)

```clojure
(defn blank? [s])
```

Returns true when `s` is nil, empty, or only ASCII whitespace.

### `last-index-of`

**defn** · `public` · [lines 126–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L126-L140)

```clojure
(defn last-index-of [s value])
(defn last-index-of [s value from])
```

Returns the index of the last `value` (a string or char) in `s` at or before
`from` (default the end of `s`), or nil.

Indices count UTF-16 units, as on the JVM (#322). O(n*m).

### `strip-cr`

**defn-** · `private` · [lines 142–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L142-L145)

```clojure
(defn- strip-cr [line])
```

Returns `line` without one trailing carriage return.

### `drop-trailing-empty`

**defn-** · `private` · [lines 147–153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L147-L153)

```clojure
(defn- drop-trailing-empty [lines])
```

Returns vector `lines` without its trailing empty strings, as Java's split does.

### `split-lines`

**defn** · `public` · [lines 155–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L155-L167)

```clojure
(defn split-lines [s])
```

Returns a vector of the lines of `s`, split on `\
` or `\r\
`.

Trailing empty lines are dropped and an empty `s` gives `[""]`, as on the JVM.
Eager; needs no regex.

### `capitalize`

**defn** · `public` · [lines 169–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/string.clj#L169-L174)

```clojure
(defn capitalize [s])
```

Returns `s` with its first character in upper case and the rest in lower case.

Only ASCII letters change (#229).
