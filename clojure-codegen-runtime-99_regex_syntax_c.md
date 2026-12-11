# `src/compiler/clojure-codegen/runtime/99_regex_syntax.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [99_regex_syntax.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c) · **Language:** C · **Lines:** 445 · **Functions:** 27 (25 documented)

## Overview

Regular expressions, part 1 of 4: syntax (ADR-0022, #371).

The runtime compiles a closed subset of java.util.regex.Pattern syntax to a
small instruction program (99_regex_program.c) that a priority NFA runs
(99_regex_match.c). This fragment holds the shared program and parse-tree
types and limits, and the lexical layer of the parser: escapes, class
shorthands and character classes (`rxp_*`), classifying every failure as
outside the dialect (E0150) or invalid (E0151), the same classes and messages
as the analyzer's build-time recognizer (clojure-analyzer regex_dialect.rs).

Ownership: the parser's node and range arenas are malloc'd and owned by the
caller of `rxp_parse` (99_regex_program.c frees them). Nothing here allocates
Values, throws or touches the GC.

## At a glance

- **Defines:** 27 c function, 7 enum, 6 struct
- **Used by:** [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) (46), [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) (9), [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) (8)
- **Depends on:** [85_writers.c](clojure-codegen-runtime-85_writers_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L18) | enum | `(anonymous)` | Limits of ADR-0022 §8. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L27) | enum | `(anonymous)` | Instruction opcodes. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L32) | enum | `(anonymous)` | Assertion kinds: `^`/`\A`, `\z`, `$`/`\Z` (end of input or before a final line terminator), multiline `^` and `$`, `\b` and `\B`. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L35) | enum | `(anonymous)` | Leaf and parser flags. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L40) | struct | `(anonymous)` | One instruction: CHAR (x = code point), CLASS (ranges [x, x+y)), SPLIT (prefer x, then y), JMP x, SAVE (slot x), ASSERT (kind x), MARK (register x), CHECK (reg… |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L41) | struct | `(anonymous)` | *undocumented* |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L44) | struct | `RxHeader` | Serialized program header; `ngroups` counts group 0, `depth` is the deepest nesting of MARK/CHECK loops (at most RX_MAX_NULLABLE_DEPTH). |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L54) | enum | `(anonymous)` | Node kinds of the parse tree; CAT and ALT are binary. |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L57) | struct | `(anonymous)` | `a`/`b`: code point, class first/count, group index, repeat min/max (-1 for none) or assertion kind; `left`/`right`: child node indices. |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L60) | enum | `(anonymous)` | Error classes: a construct outside the dialect, or an invalid pattern. |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L62) | struct | `RxParser` | *undocumented* |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L80) | c function | `rxp_fail` | Records the first error at the current position; returns -1. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L91) | c function | `rx_reserve` | Grows `*buf` (of `*cap` items of `size` bytes) to hold `need` items; returns 0 when allocation fails. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L109) | c function | `rxp_node` | Appends a node and returns its index, or -1 on allocation failure. |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L125) | c function | `rxp_join` | Joins two nodes with CAT or ALT; -1 operands propagate. |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L138) | c function | `rxp_range` | Appends the range [lo, hi]; returns 0 on allocation failure. |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L150) | c function | `rx_digit` | ASCII character tests, independent of the C locale. |
| [153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L153) | c function | `rx_alpha` | *undocumented* |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L156) | c function | `rx_lower` | *undocumented* |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L160) | c function | `rx_hex_digit` | The value of hexadecimal digit `c`, or -1. |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L169) | c function | `rx_line_terminator` | Whether `cp` is one of Java's line terminators. |
| [174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L174) | c function | `rx_word` | Whether `cp` is an ASCII word character ([A-Za-z0-9_]), as `\w` and `\b`. |
| [180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L180) | c function | `rx_fold` | ASCII lower case of `cp` (the only folding of `(?i)` without UNICODE_CASE). |
| [185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L185) | c function | `rxp_peek_cp` | The code point at byte `pos` of the source, and its byte length in `*n`. |
| [190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L190) | c function | `rxp_skip_comment_line` | Skips a `#` comment up to, not including, the next line terminator. |
| [202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L202) | c function | `rxp_skip_comments` | In comments mode, skips whitespace and `#` comments to the end of the line. |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L219) | c function | `rxp_peek` | The next significant source byte, or -1 at the end. |
| [225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L225) | c function | `rxp_hex` | Reads `digits` hexadecimal digits as a code point, or -1. |
| [237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L237) | c function | `rxp_hex_braced` | `\x{h...}`: a braced hexadecimal code point up to U+10FFFF, or -1. |
| [251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L251) | c function | `rxp_octal` | `\0ooo`: one to three octal digits with a value up to 0377, or -1. |
| [264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L264) | enum | `(anonymous)` | A parsed escape: a literal code point, a class shorthand (`cls` is one of dDwWsS), an assertion (`cp` is its kind) or the start of `\Q` quoting. |
| [265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L265) | struct | `(anonymous)` | *undocumented* |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L269) | c function | `rx_control_escape` | The code point of a control escape letter (`\t`, `\n`, `\r`, `\f`, `\a`, `\e`), or -1 for another letter. |
| [283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L283) | c function | `rxp_numeric_escape` | Parses a numeric escape after `\x`, `\u` or `\0` into `out->cp`; returns -1 with an error for malformed digits. |
| [298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L298) | c function | `rxp_letter_escape` | Classifies an escape letter that is neither control, numeric nor shorthand: assertions and `\Q` outside classes; other letters are invalid or outside the diale… |
| [319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L319) | c function | `rxp_escape` | Parses the escape after a backslash at `p->pos` into `out`; returns -1 with an error, else 0. |
| [355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L355) | c function | `rxp_shorthand` | Adds the ranges of shorthand `cls` (dDwWsS), complementing the upper-case forms over all code points; returns 0 on allocation failure. |
| [379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L379) | c function | `rxp_class_endpoint` | Parses one class endpoint: a literal or escaped code point into `*cp` (returns 1), a shorthand added to the ranges (returns 2), or -1 with an error. |
| [399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L399) | c function | `rxp_class_item` | Parses one class item: an endpoint, a shorthand or a range `lo-hi`. |
| [419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L419) | c function | `rxp_class` | Parses a class after `[`: optional `^`, items, `]`; a leading `]` is literal. |

## Items

### `(anonymous)`

**enum** · [lines 18–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L18-L24)

```c
enum
```

Limits of ADR-0022 §8.

### `(anonymous)`

**enum** · [lines 27–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L27-L28)

```c
enum { RXO_CHAR, RXO_ANY, RXO_CLASS, RXO_SPLIT, RXO_JMP, RXO_SAVE, RXO_ASSERT,
```

Instruction opcodes.

### `(anonymous)`

**enum** · [lines 32–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L32)

```c
enum { RXA_BEGIN, RXA_END, RXA_END_LINE, RXA_BOL, RXA_EOL, RXA_WORD, RXA_NOT_WORD };
```

Assertion kinds: `^`/`\A`, `\z`, `$`/`\Z` (end of input or before a final line
terminator), multiline `^` and `$`, `\b` and `\B`.

### `(anonymous)`

**enum** · [lines 35–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L35)

```c
enum { RXF_ICASE = 1, RXF_DOTALL = 2, RXF_MULTI = 4, RXF_COMMENTS = 8, RXF_NEGATE = 16 };
```

Leaf and parser flags.

### `(anonymous)`

**struct** · [lines 40–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L40)

```c
typedef struct { uint8_t op; uint8_t flags; int32_t x; int32_t y; } RxInst;
```

One instruction: CHAR (x = code point), CLASS (ranges [x, x+y)), SPLIT
(prefer x, then y), JMP x, SAVE (slot x), ASSERT (kind x), MARK (register x),
CHECK (register x; exit to y when the iteration was empty).

### `(anonymous)`

**struct** · [lines 41–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L41)

```c
typedef struct { uint32_t lo; uint32_t hi; } RxRange;
```

*undocumented.*

### `RxHeader`

**struct** · [lines 44–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L44-L51)

```c
typedef struct
```

Serialized program header; `ngroups` counts group 0, `depth` is the deepest
nesting of MARK/CHECK loops (at most RX_MAX_NULLABLE_DEPTH).

**Used by** (3): `RxVm` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L35)), `rxm_vm` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L369)), `rx_program_value` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L194))  

### `(anonymous)`

**enum** · [lines 54–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L54)

```c
enum { RXN_EMPTY, RXN_CHAR, RXN_ANY, RXN_CLASS, RXN_CAT, RXN_ALT, RXN_GROUP, RXN_REPEAT, RXN_ASSERT };
```

Node kinds of the parse tree; CAT and ALT are binary.

### `(anonymous)`

**struct** · [lines 57–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L57)

```c
typedef struct { uint8_t kind; uint8_t flags; uint8_t greedy; int32_t a; int32_t b; int32_t left; int32_t right; } RxNode;
```

`a`/`b`: code point, class first/count, group index, repeat min/max (-1 for
none) or assertion kind; `left`/`right`: child node indices.

### `(anonymous)`

**enum** · [lines 60–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L60)

```c
enum { RXE_NONE, RXE_DIALECT, RXE_INVALID };
```

Error classes: a construct outside the dialect, or an invalid pattern.

### `RxParser`

**struct** · [lines 62–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L62-L77)

```c
typedef struct
```

*undocumented.*

**Used by** (41): `rxp_quote` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L13)), `rxp_escape_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L29)), `(top level)` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L50)), `rxp_flags` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L54)), `rxp_group_prefix` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L78)), `rxp_group` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L91)), `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L123)), `rxp_bound` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L150)), `rxp_bounds` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L162)), `rxp_quantifier` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L184)), `rxp_at_quote` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L199)), `rxp_repeat_target` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L205)) and 29 more  

### `rxp_fail`

**c function** · `static` · [lines 80–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L80-L87)

```c
static int32_t rxp_fail(RxParser *p, int error, const char *message)
```

Records the first error at the current position; returns -1.

**Used by** (15): `rxp_flags` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L68)), `rxp_group_prefix` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L85)), `rxp_group` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L108)), `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L126)), `rxp_bounds` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L170)), `rxp_repeat_target` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L210)), `rxp_repeat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L230)), `rxp_parse` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L276)), `rxp_node` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L111)), `rxp_range` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L140)), `rxp_numeric_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L292)), `rxp_letter_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L309)) and 3 more  
**Calls** (1): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rx_reserve`

**c function** · `static` · [lines 91–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L91-L106)

```c
static int rx_reserve(void **buf, size_t *cap, size_t need, size_t size)
```

Grows `*buf` (of `*cap` items of `size` bytes) to hold `need` items; returns
0 when allocation fails. Ownership stays with the caller.

**Used by** (3): `rxg_emit` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L34)), `rxp_node` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L110)), `rxp_range` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L139))  

### `rxp_node`

**c function** · `static` · [lines 109–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L109-L122)

```c
static int32_t rxp_node(RxParser *p, int kind, int32_t a, int32_t b)
```

Appends a node and returns its index, or -1 on allocation failure.

**Used by** (8): `rxp_quote` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L14)), `rxp_escape_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L38)), `rxp_group` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L98)), `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L137)), `rxp_repeat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L237)), `rxp_cat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L252)), `rxp_join` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L129)), `rxp_class` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L439))  
**Calls** (3): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_reserve`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_join`

**c function** · `static` · [lines 125–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L125-L135)

```c
static int32_t rxp_join(RxParser *p, int kind, int32_t left, int32_t right)
```

Joins two nodes with CAT or ALT; -1 operands propagate.

**Used by** (3): `rxp_quote` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L23)), `rxp_cat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L258)), `rxp_alt` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L267))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_node`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_range`

**c function** · `static` · [lines 138–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L138-L147)

```c
static int rxp_range(RxParser *p, uint32_t lo, uint32_t hi)
```

Appends the range [lo, hi]; returns 0 on allocation failure.

**Used by** (2): `rxp_shorthand` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L361)), `rxp_class_item` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L407))  
**Calls** (3): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_reserve`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rx_digit`

**c function** · `static` · [lines 150–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L150-L152)

```c
static int rx_digit(int c)
```

ASCII character tests, independent of the C locale.

**Used by** (2): `rxp_bound` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L152)), `rx_hex_digit` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L161))  

### `rx_alpha`

**c function** · `static` · [lines 153–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L153-L155)

```c
static int rx_alpha(int c)
```

*undocumented.*

**Used by** (1): `rxp_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L342))  

### `rx_lower`

**c function** · `static` · [lines 156–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L156-L158)

```c
static int rx_lower(int c)
```

*undocumented.*

**Used by** (2): `rx_hex_digit` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L164)), `rxp_shorthand` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L356))  

### `rx_hex_digit`

**c function** · `static` · [lines 160–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L160-L166)

```c
static int rx_hex_digit(int c)
```

The value of hexadecimal digit `c`, or -1.

**Used by** (2): `rxp_hex` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L228)), `rxp_hex_braced` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L240))  
**Calls** (2): [`rx_digit`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_lower`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rx_line_terminator`

**c function** · `static` · [lines 169–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L169-L171)

```c
static int rx_line_terminator(int64_t cp)
```

Whether `cp` is one of Java's line terminators.

**Used by** (4): `rxm_final_terminator` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L98)), `rxm_assert` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L123)), `rxm_accepts` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L152)), `rxp_skip_comment_line` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L194))  

### `rx_word`

**c function** · `static` · [lines 174–177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L174-L177)

```c
static int rx_word(int64_t cp)
```

Whether `cp` is an ASCII word character ([A-Za-z0-9_]), as `\w` and `\b`.

**Used by** (1): `rxm_assert` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L125))  

### `rx_fold`

**c function** · `static` · [lines 180–182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L180-L182)

```c
static int64_t rx_fold(int64_t cp)
```

ASCII lower case of `cp` (the only folding of `(?i)` without UNICODE_CASE).

**Used by** (2): `rxm_class` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L134)), `rxm_accepts` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L151))  

### `rxp_peek_cp`

**c function** · `static` · [lines 185–187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L185-L187)

```c
static uint32_t rxp_peek_cp(const RxParser *p, int *n)
```

The code point at byte `pos` of the source, and its byte length in `*n`.

**Used by** (5): `rxp_quote` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L21)), `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L144)), `rxp_skip_comment_line` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L193)), `rxp_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L324)), `rxp_class_endpoint` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L382))  
**Calls** (2): [`utf8_decode`](clojure-codegen-runtime-85_writers_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_skip_comment_line`

**c function** · `static` · [lines 190–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L190-L199)

```c
static void rxp_skip_comment_line(RxParser *p)
```

Skips a `#` comment up to, not including, the next line terminator.

**Used by** (1): `rxp_skip_comments` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L209))  
**Calls** (3): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_line_terminator`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek_cp`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_skip_comments`

**c function** · `static` · [lines 202–216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L202-L216)

```c
static void rxp_skip_comments(RxParser *p)
```

In comments mode, skips whitespace and `#` comments to the end of the line.

**Used by** (2): `rxp_peek` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L220)), `rxp_class_item` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L410))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_skip_comment_line`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_peek`

**c function** · `static` · [lines 219–222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L219-L222)

```c
static int rxp_peek(RxParser *p)
```

The next significant source byte, or -1 at the end.

**Used by** (9): `rxp_group` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L107)), `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L124)), `rxp_quantifier` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L185)), `rxp_at_quote` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L200)), `rxp_repeat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L232)), `rxp_cat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L254)), `rxp_alt` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L265)), `rxp_class_item` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L405)), `rxp_class` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L424))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_skip_comments`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_hex`

**c function** · `static` · [lines 225–234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L225-L234)

```c
static int64_t rxp_hex(RxParser *p, int digits)
```

Reads `digits` hexadecimal digits as a code point, or -1.

**Used by** (1): `rxp_numeric_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L286))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_hex_digit`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_hex_braced`

**c function** · `static` · [lines 237–248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L237-L248)

```c
static int64_t rxp_hex_braced(RxParser *p)
```

`\x{h...}`: a braced hexadecimal code point up to U+10FFFF, or -1.

**Used by** (1): `rxp_numeric_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L286))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_hex_digit`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_octal`

**c function** · `static` · [lines 251–260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L251-L260)

```c
static int64_t rxp_octal(RxParser *p)
```

`\0ooo`: one to three octal digits with a value up to 0377, or -1.

**Used by** (1): `rxp_numeric_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L290))  
**Calls** (1): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `(anonymous)`

**enum** · [lines 264–264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L264)

```c
enum { RXX_CHAR, RXX_CLASS, RXX_ASSERT, RXX_QUOTE };
```

A parsed escape: a literal code point, a class shorthand (`cls` is one of
dDwWsS), an assertion (`cp` is its kind) or the start of `\Q` quoting.

### `(anonymous)`

**struct** · [lines 265–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L265)

```c
typedef struct { int kind; int64_t cp; int cls; } RxEscape;
```

*undocumented.*

### `rx_control_escape`

**c function** · `static` · [lines 269–279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L269-L279)

```c
static int64_t rx_control_escape(uint32_t c)
```

The code point of a control escape letter (`\t`, `\n`, `\r`, `\f`, `\a`, `\e`),
or -1 for another letter.

**Used by** (1): `rxp_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L327))  

### `rxp_numeric_escape`

**c function** · `static` · [lines 283–293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L283-L293)

```c
static int rxp_numeric_escape(RxParser *p, uint32_t c, RxEscape *out)
```

Parses a numeric escape after `\x`, `\u` or `\0` into `out->cp`; returns -1
with an error for malformed digits.

**Used by** (1): `rxp_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L332))  
**Calls** (5): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_hex`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_hex_braced`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_octal`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_letter_escape`

**c function** · `static` · [lines 298–315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L298-L315)

```c
static int rxp_letter_escape(RxParser *p, uint32_t c, int in_class, RxEscape *out)
```

Classifies an escape letter that is neither control, numeric nor shorthand:
assertions and `\Q` outside classes; other letters are invalid or outside the
dialect. Returns -1 with an error, else 0.

**Used by** (1): `rxp_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L343))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_escape`

**c function** · `static` · [lines 319–347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L319-L347)

```c
static int rxp_escape(RxParser *p, int in_class, RxEscape *out)
```

Parses the escape after a backslash at `p->pos` into `out`; returns -1 with an
error, else 0.

**Used by** (2): `rxp_escape_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L31)), `rxp_class_endpoint` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L388))  
**Calls** (7): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_alpha`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_control_escape`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_letter_escape`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_numeric_escape`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek_cp`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_shorthand`

**c function** · `static` · [lines 355–375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L355-L375)

```c
static int rxp_shorthand(RxParser *p, int cls)
```

Adds the ranges of shorthand `cls` (dDwWsS), complementing the upper-case
forms over all code points; returns 0 on allocation failure.

**Used by** (2): `rxp_escape_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L44)), `rxp_class_endpoint` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L392))  
**Calls** (3): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_lower`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_range`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_class_endpoint`

**c function** · `static` · [lines 379–396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L379-L396)

```c
static int rxp_class_endpoint(RxParser *p, int64_t *cp)
```

Parses one class endpoint: a literal or escaped code point into `*cp` (returns
1), a shorthand added to the ranges (returns 2), or -1 with an error.

**Used by** (1): `rxp_class_item` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L401))  
**Calls** (4): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_escape`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek_cp`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_shorthand`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_class_item`

**c function** · `static` · [lines 399–416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L399-L416)

```c
static int rxp_class_item(RxParser *p)
```

Parses one class item: an endpoint, a shorthand or a range `lo-hi`.

**Used by** (1): `rxp_class` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L435))  
**Calls** (6): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_class_endpoint`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_range`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_skip_comments`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_class`

**c function** · `static` · [lines 419–444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L419-L444)

```c
static int32_t rxp_class(RxParser *p)
```

Parses a class after `[`: optional `^`, items, `]`; a leading `]` is literal.

**Used by** (1): `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L136))  
**Calls** (5): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_class_item`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_node`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek`](clojure-codegen-runtime-99_regex_syntax_c)
