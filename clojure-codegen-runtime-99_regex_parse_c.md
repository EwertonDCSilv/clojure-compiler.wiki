# `src/compiler/clojure-codegen/runtime/99_regex_parse.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [99_regex_parse.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c) · **Language:** C · **Lines:** 280 · **Functions:** 15 (15 documented)

## Overview

Regular expressions, part 2 of 4: grammar (ADR-0022, #371).

Recursive descent over the syntax of 99_regex_syntax.c: `\Q...\E` quotes,
inline and scoped flags, groups, atoms, quantifiers, concatenation and
alternation, building the parse tree that 99_regex_program.c compiles.

Ownership and GC: as 99_regex_syntax.c; nothing here allocates Values,
throws or touches the GC.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L13) | c function | `rxp_quote` | `\Q...\E`: the quoted code points, to `\E` or the end of the pattern. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L29) | c function | `rxp_escape_atom` | The node of an escape outside a class. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L54) | c function | `rxp_flags` | Applies inline flag letters after `(?` up to `)` or `:`; returns 1 for `)` (flags apply to the rest of the group), 0 for `:` (a scoped group) or -1. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L78) | c function | `rxp_group_prefix` | Parses what follows `(?`: 0 for a non-capturing group, 1 for inline flags, -1 with an error for lookarounds, named and atomic groups. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L91) | c function | `rxp_group` | Parses a group after `(`; flags set inside it end with it. |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L123) | c function | `rxp_atom` | One atom: group, class, `.`, anchor, escape or literal code point. |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L150) | c function | `rxp_bound` | Reads a decimal bound up to RX_MAX_REPEAT, or -1 without digits; -2 above it. |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L162) | c function | `rxp_bounds` | Parses `{n}`, `{n,}` or `{n,m}` after `{` into `*min`/`*max` (-1: none). |
| [184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L184) | c function | `rxp_quantifier` | Parses the quantifier after an atom into `*min`/`*max`; returns 0 when there is none, 1 when there is one, -1 with an error. |
| [199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L199) | c function | `rxp_at_quote` | Whether the atom at the current position is a `\Q...\E` quote. |
| [205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L205) | c function | `rxp_repeat_target` | The node a quantifier applies to: the atom, or the last character of a quote (the right child of its CAT), as Java applies it; -1 for an empty quote. |
| [216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L216) | c function | `rxp_repeat` | An atom with an optional greedy, lazy (`?`) or possessive (`+`) quantifier. |
| [251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L251) | c function | `rxp_cat` | A concatenation up to `\|`, `)` or the end. |
| [263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L263) | c function | `rxp_alt` | Alternatives separated by `\|`. |
| [273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L273) | c function | `rxp_parse` | Parses the whole pattern; returns its root node or -1 with an error. |

## Items

### `rxp_quote`

**c function** · `static` · [lines 13–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L13-L26)

```c
static int32_t rxp_quote(RxParser *p)
```

`\Q...\E`: the quoted code points, to `\E` or the end of the pattern.

### `rxp_escape_atom`

**c function** · `static` · [lines 29–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L29-L48)

```c
static int32_t rxp_escape_atom(RxParser *p)
```

The node of an escape outside a class.

### `rxp_flags`

**c function** · `static` · [lines 54–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L54-L74)

```c
static int rxp_flags(RxParser *p)
```

Applies inline flag letters after `(?` up to `)` or `:`; returns 1 for `)`
(flags apply to the rest of the group), 0 for `:` (a scoped group) or -1.

### `rxp_group_prefix`

**c function** · `static` · [lines 78–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L78-L88)

```c
static int rxp_group_prefix(RxParser *p)
```

Parses what follows `(?`: 0 for a non-capturing group, 1 for inline flags,
-1 with an error for lookarounds, named and atomic groups.

### `rxp_group`

**c function** · `static` · [lines 91–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L91-L120)

```c
static int32_t rxp_group(RxParser *p)
```

Parses a group after `(`; flags set inside it end with it.

### `rxp_atom`

**c function** · `static` · [lines 123–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L123-L147)

```c
static int32_t rxp_atom(RxParser *p)
```

One atom: group, class, `.`, anchor, escape or literal code point.

### `rxp_bound`

**c function** · `static` · [lines 150–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L150-L159)

```c
static int32_t rxp_bound(RxParser *p)
```

Reads a decimal bound up to RX_MAX_REPEAT, or -1 without digits; -2 above it.

### `rxp_bounds`

**c function** · `static` · [lines 162–180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L162-L180)

```c
static int rxp_bounds(RxParser *p, int32_t *min, int32_t *max)
```

Parses `{n}`, `{n,}` or `{n,m}` after `{` into `*min`/`*max` (-1: none).

### `rxp_quantifier`

**c function** · `static` · [lines 184–196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L184-L196)

```c
static int rxp_quantifier(RxParser *p, int32_t *min, int32_t *max)
```

Parses the quantifier after an atom into `*min`/`*max`; returns 0 when there is
none, 1 when there is one, -1 with an error.

### `rxp_at_quote`

**c function** · `static` · [lines 199–201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L199-L201)

```c
static int rxp_at_quote(RxParser *p)
```

Whether the atom at the current position is a `\Q...\E` quote.

### `rxp_repeat_target`

**c function** · `static` · [lines 205–213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L205-L213)

```c
static int32_t rxp_repeat_target(RxParser *p, int32_t atom, int quoted)
```

The node a quantifier applies to: the atom, or the last character of a quote
(the right child of its CAT), as Java applies it; -1 for an empty quote.

### `rxp_repeat`

**c function** · `static` · [lines 216–248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L216-L248)

```c
static int32_t rxp_repeat(RxParser *p)
```

An atom with an optional greedy, lazy (`?`) or possessive (`+`) quantifier.

### `rxp_cat`

**c function** · `static` · [lines 251–260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L251-L260)

```c
static int32_t rxp_cat(RxParser *p)
```

A concatenation up to `|`, `)` or the end.

### `rxp_alt`

**c function** · `static` · [lines 263–270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L263-L270)

```c
static int32_t rxp_alt(RxParser *p)
```

Alternatives separated by `|`.

### `rxp_parse`

**c function** · `static` · [lines 273–279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L273-L279)

```c
static int32_t rxp_parse(RxParser *p)
```

Parses the whole pattern; returns its root node or -1 with an error.
