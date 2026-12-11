# `src/compiler/clojure-codegen/runtime/99_regex_parse.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [99_regex_parse.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c) · **Language:** C · **Lines:** 280 · **Functions:** 15 (15 documented)

## Overview

Regular expressions, part 2 of 4: grammar (ADR-0022, #371).

Recursive descent over the syntax of 99_regex_syntax.c: `\Q...\E` quotes,
inline and scoped flags, groups, atoms, quantifiers, concatenation and
alternation, building the parse tree that 99_regex_program.c compiles.

Ownership and GC: as 99_regex_syntax.c; nothing here allocates Values,
throws or touches the GC.

## At a glance

- **Defines:** 15 c function
- **Used by:** [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) (1)
- **Depends on:** [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) (46)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L13) | c function | `rxp_quote` | `\Q...\E`: the quoted code points, to `\E` or the end of the pattern. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L29) | c function | `rxp_escape_atom` | The node of an escape outside a class. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L54) | c function | `rxp_flags` | Applies inline flag letters after `(?` up to `)` or `:`; returns 1 for `)` (flags apply to the rest of the group), 0 for `:` (a scoped group) or -1. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L78) | c function | `rxp_group_prefix` | Parses what follows `(?`: 0 for a non-capturing group, 1 for inline flags, -1 with an error for lookarounds, named and atomic groups. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L91) | c function | `rxp_group` | Parses a group after `(`; flags set inside it end with it. |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L123) | c function | `rxp_atom` | One atom: group, class, `.`, anchor, escape or literal code point. |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L150) | c function | `rxp_bound` | Reads a decimal bound up to RX_MAX_REPEAT, or -1 without digits; -2 above it. |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L162) | c function | `rxp_bounds` | Parses `{n}`, `{n,}` or `{n,m}` after `{` into `*min`/`*max` (-1: none). |
| [184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L184) | c function | `rxp_quantifier` | Parses the quantifier after an atom into `*min`/`*max`; returns 0 when there is none, 1 when there is one, -1 with an error. |
| [199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L199) | c function | `rxp_at_quote` | Whether the atom at the current position is a `\Q...\E` quote. |
| [205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L205) | c function | `rxp_repeat_target` | The node a quantifier applies to: the atom, or the last character of a quote (the right child of its CAT), as Java applies it; -1 for an empty quote. |
| [216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L216) | c function | `rxp_repeat` | An atom with an optional greedy, lazy (`?`) or possessive (`+`) quantifier. |
| [251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L251) | c function | `rxp_cat` | A concatenation up to `\|`, `)` or the end. |
| [263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L263) | c function | `rxp_alt` | Alternatives separated by `\|`. |
| [273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L273) | c function | `rxp_parse` | Parses the whole pattern; returns its root node or -1 with an error. |

## Items

### `rxp_quote`

**c function** · `static` · [lines 13–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L13-L26)

```c
static int32_t rxp_quote(RxParser *p)
```

`\Q...\E`: the quoted code points, to `\E` or the end of the pattern.

**Used by** (1): `rxp_escape_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L35))  
**Calls** (4): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_join`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_node`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek_cp`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_escape_atom`

**c function** · `static` · [lines 29–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L29-L48)

```c
static int32_t rxp_escape_atom(RxParser *p)
```

The node of an escape outside a class.

**Used by** (1): `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L140))  
**Calls** (6): [`rxp_quote`](clojure-codegen-runtime-99_regex_parse_c), [`RxEscape`](clojure-codegen-runtime-99_regex_syntax_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_escape`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_node`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_shorthand`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_flags`

**c function** · `static` · [lines 54–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L54-L74)

```c
static int rxp_flags(RxParser *p)
```

Applies inline flag letters after `(?` up to `)` or `:`; returns 1 for `)`
(flags apply to the rest of the group), 0 for `:` (a scoped group) or -1.

**Used by** (1): `rxp_group_prefix` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L87))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_group_prefix`

**c function** · `static` · [lines 78–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L78-L88)

```c
static int rxp_group_prefix(RxParser *p)
```

Parses what follows `(?`: 0 for a non-capturing group, 1 for inline flags,
-1 with an error for lookarounds, named and atomic groups.

**Used by** (1): `rxp_group` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L96))  
**Calls** (3): [`rxp_flags`](clojure-codegen-runtime-99_regex_parse_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_group`

**c function** · `static` · [lines 91–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L91-L120)

```c
static int32_t rxp_group(RxParser *p)
```

Parses a group after `(`; flags set inside it end with it.

**Used by** (1): `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L135))  
**Calls** (6): [`rxp_alt`](clojure-codegen-runtime-99_regex_parse_c), [`rxp_group_prefix`](clojure-codegen-runtime-99_regex_parse_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_node`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_atom`

**c function** · `static` · [lines 123–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L123-L147)

```c
static int32_t rxp_atom(RxParser *p)
```

One atom: group, class, `.`, anchor, escape or literal code point.

**Used by** (1): `rxp_repeat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L218))  
**Calls** (8): [`rxp_escape_atom`](clojure-codegen-runtime-99_regex_parse_c), [`rxp_group`](clojure-codegen-runtime-99_regex_parse_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_class`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_node`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek_cp`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_bound`

**c function** · `static` · [lines 150–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L150-L159)

```c
static int32_t rxp_bound(RxParser *p)
```

Reads a decimal bound up to RX_MAX_REPEAT, or -1 without digits; -2 above it.

**Used by** (1): `rxp_bounds` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L163))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_digit`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_bounds`

**c function** · `static` · [lines 162–180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L162-L180)

```c
static int rxp_bounds(RxParser *p, int32_t *min, int32_t *max)
```

Parses `{n}`, `{n,}` or `{n,m}` after `{` into `*min`/`*max` (-1: none).

**Used by** (1): `rxp_quantifier` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L191))  
**Calls** (3): [`rxp_bound`](clojure-codegen-runtime-99_regex_parse_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_quantifier`

**c function** · `static` · [lines 184–196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L184-L196)

```c
static int rxp_quantifier(RxParser *p, int32_t *min, int32_t *max)
```

Parses the quantifier after an atom into `*min`/`*max`; returns 0 when there is
none, 1 when there is one, -1 with an error.

**Used by** (1): `rxp_repeat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L221))  
**Calls** (3): [`rxp_bounds`](clojure-codegen-runtime-99_regex_parse_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_at_quote`

**c function** · `static` · [lines 199–201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L199-L201)

```c
static int rxp_at_quote(RxParser *p)
```

Whether the atom at the current position is a `\Q...\E` quote.

**Used by** (1): `rxp_repeat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L217))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_repeat_target`

**c function** · `static` · [lines 205–213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L205-L213)

```c
static int32_t rxp_repeat_target(RxParser *p, int32_t atom, int quoted)
```

The node a quantifier applies to: the atom, or the last character of a quote
(the right child of its CAT), as Java applies it; -1 for an empty quote.

**Used by** (1): `rxp_repeat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L236))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_repeat`

**c function** · `static` · [lines 216–248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L216-L248)

```c
static int32_t rxp_repeat(RxParser *p)
```

An atom with an optional greedy, lazy (`?`) or possessive (`+`) quantifier.

**Used by** (1): `rxp_cat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L258))  
**Calls** (8): [`rxp_at_quote`](clojure-codegen-runtime-99_regex_parse_c), [`rxp_atom`](clojure-codegen-runtime-99_regex_parse_c), [`rxp_quantifier`](clojure-codegen-runtime-99_regex_parse_c), [`rxp_repeat_target`](clojure-codegen-runtime-99_regex_parse_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_node`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_cat`

**c function** · `static` · [lines 251–260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L251-L260)

```c
static int32_t rxp_cat(RxParser *p)
```

A concatenation up to `|`, `)` or the end.

**Used by** (1): `rxp_alt` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L264))  
**Calls** (5): [`rxp_repeat`](clojure-codegen-runtime-99_regex_parse_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_join`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_node`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_alt`

**c function** · `static` · [lines 263–270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L263-L270)

```c
static int32_t rxp_alt(RxParser *p)
```

Alternatives separated by `|`.

**Used by** (3): `(top level)` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L50)), `rxp_group` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L103)), `rxp_parse` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L274))  
**Calls** (4): [`rxp_cat`](clojure-codegen-runtime-99_regex_parse_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_join`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_parse`

**c function** · `static` · [lines 273–279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L273-L279)

```c
static int32_t rxp_parse(RxParser *p)
```

Parses the whole pattern; returns its root node or -1 with an error.

**Used by** (1): `rx_build` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L219))  
**Calls** (3): [`rxp_alt`](clojure-codegen-runtime-99_regex_parse_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c)
