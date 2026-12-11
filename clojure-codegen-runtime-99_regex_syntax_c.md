# `src/compiler/clojure-codegen/runtime/99_regex_syntax.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [99_regex_syntax.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c) · **Language:** C · **Lines:** 450 · **Functions:** 27 (27 documented)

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
- **Used by:** [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) (47), [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) (17), [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) (17)
- **Depends on:** [85_writers.c](clojure-codegen-runtime-85_writers_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L18) | enum | `(anonymous)` | Limits of ADR-0022 §8. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L27) | enum | `RXO_CHAR…` | Instruction opcodes. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L32) | enum | `RXA_BEGIN…` | Assertion kinds: `^`/`\A`, `\z`, `$`/`\Z` (end of input or before a final line terminator), multiline `^` and `$`, `\b` and `\B`. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L35) | enum | `RXF_ICASE…` | Leaf and parser flags. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L40) | struct | `RxInst` | One instruction: CHAR (x = code point), CLASS (ranges [x, x+y)), SPLIT (prefer x, then y), JMP x, SAVE (slot x), ASSERT (kind x), MARK (register x), CHECK (reg… |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L41) | struct | `RxRange` | Inclusive code-point range. |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L44) | struct | `RxHeader` | Serialized program header; `ngroups` counts group 0, `depth` is the deepest nesting of MARK/CHECK loops (at most RX_MAX_NULLABLE_DEPTH). |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L54) | enum | `RXN_EMPTY…` | Node kinds of the parse tree; CAT and ALT are binary. |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L57) | struct | `RxNode` | `a`/`b`: code point, class first/count, group index, repeat min/max (-1 for none) or assertion kind; `left`/`right`: child node indices. |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L60) | enum | `RXE_NONE…` | Error classes: a construct outside the dialect, or an invalid pattern. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L65) | struct | `RxParser` | Parser state: the pattern bytes and cursor, the active flags, the node and class-range arenas, the group count and the first error with its message and positio… |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L83) | c function | `rxp_fail` | Records the first error at the current position; returns -1. |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L94) | c function | `rx_reserve` | Grows `*buf` (of `*cap` items of `size` bytes) to hold `need` items; returns 0 when allocation fails. |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L112) | c function | `rxp_node` | Appends a node and returns its index, or -1 on allocation failure. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L128) | c function | `rxp_join` | Joins two nodes with CAT or ALT; -1 operands propagate. |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L141) | c function | `rxp_range` | Appends the range [lo, hi]; returns 0 on allocation failure. |
| [153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L153) | c function | `rx_digit` | ASCII character tests, independent of the C locale. |
| [157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L157) | c function | `rx_alpha` | Whether `c` is an ASCII letter. |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L161) | c function | `rx_lower` | ASCII lowercase of `c`; other values are returned unchanged. |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L165) | c function | `rx_hex_digit` | The value of hexadecimal digit `c`, or -1. |
| [174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L174) | c function | `rx_line_terminator` | Whether `cp` is one of Java's line terminators. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L179) | c function | `rx_word` | Whether `cp` is an ASCII word character ([A-Za-z0-9_]), as `\w` and `\b`. |
| [185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L185) | c function | `rx_fold` | ASCII lower case of `cp` (the only folding of `(?i)` without UNICODE_CASE). |
| [190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L190) | c function | `rxp_peek_cp` | The code point at byte `pos` of the source, and its byte length in `*n`. |
| [195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L195) | c function | `rxp_skip_comment_line` | Skips a `#` comment up to, not including, the next line terminator. |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L207) | c function | `rxp_skip_comments` | In comments mode, skips whitespace and `#` comments to the end of the line. |
| [224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L224) | c function | `rxp_peek` | The next significant source byte, or -1 at the end. |
| [230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L230) | c function | `rxp_hex` | Reads `digits` hexadecimal digits as a code point, or -1. |
| [242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L242) | c function | `rxp_hex_braced` | `\x{h...}`: a braced hexadecimal code point up to U+10FFFF, or -1. |
| [256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L256) | c function | `rxp_octal` | `\0ooo`: one to three octal digits with a value up to 0377, or -1. |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L269) | enum | `RXX_CHAR…` | A parsed escape: a literal code point, a class shorthand (`cls` is one of dDwWsS), an assertion (`cp` is its kind) or the start of `\Q` quoting. |
| [270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L270) | struct | `RxEscape` | One parsed escape (RXX_*). |
| [274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L274) | c function | `rx_control_escape` | The code point of a control escape letter (`\t`, `\n`, `\r`, `\f`, `\a`, `\e`), or -1 for another letter. |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L288) | c function | `rxp_numeric_escape` | Parses a numeric escape after `\x`, `\u` or `\0` into `out->cp`; returns -1 with an error for malformed digits. |
| [303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L303) | c function | `rxp_letter_escape` | Classifies an escape letter that is neither control, numeric nor shorthand: assertions and `\Q` outside classes; other letters are invalid or outside the diale… |
| [324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L324) | c function | `rxp_escape` | Parses the escape after a backslash at `p->pos` into `out`; returns -1 with an error, else 0. |
| [360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L360) | c function | `rxp_shorthand` | Adds the ranges of shorthand `cls` (dDwWsS), complementing the upper-case forms over all code points; returns 0 on allocation failure. |
| [384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L384) | c function | `rxp_class_endpoint` | Parses one class endpoint: a literal or escaped code point into `*cp` (returns 1), a shorthand added to the ranges (returns 2), or -1 with an error. |
| [404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L404) | c function | `rxp_class_item` | Parses one class item: an endpoint, a shorthand or a range `lo-hi`. |
| [424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L424) | c function | `rxp_class` | Parses a class after `[`: optional `^`, items, `]`; a leading `]` is literal. |

## Items

### `(anonymous)`

**enum** · [lines 18–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L18-L24)

```c
enum { … }
```

Limits of ADR-0022 §8.

### `RXO_CHAR…`

**enum** · [lines 27–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L27-L28)

```c
enum { … }
```

Instruction opcodes.

### `RXA_BEGIN…`

**enum** · [lines 32–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L32)

```c
enum { … }
```

Assertion kinds: `^`/`\A`, `\z`, `$`/`\Z` (end of input or before a final line
terminator), multiline `^` and `$`, `\b` and `\B`.

### `RXF_ICASE…`

**enum** · [lines 35–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L35)

```c
enum { … }
```

Leaf and parser flags.

### `RxInst`

**struct** · [lines 40–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L40)

```c
typedef struct { … } RxInst;
```

One instruction: CHAR (x = code point), CLASS (ranges [x, x+y)), SPLIT
(prefer x, then y), JMP x, SAVE (slot x), ASSERT (kind x), MARK (register x),
CHECK (register x; exit to y when the iteration was empty).

**Used by** (9): `RxVm` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L36)), `rxm_class` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L131)), `rxm_accepts` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L145)), `rxm_follow` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L216)), `rxm_step` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L318)), `rxm_vm` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L376)), `RxGen` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L23)), `rxg_emit` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L37)), `rx_program_value` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L203))  

### `RxRange`

**struct** · [lines 41–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L41)

```c
typedef struct { … } RxRange;
```

Inclusive code-point range.

**Used by** (8): `RxVm` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L37)), `rxm_class` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L138)), `rxm_vm` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L377)), `rx_program_value` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L204)), `RxParser` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L73)), `rxp_range` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L142)), `(top level)` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L354)), `rxp_shorthand` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L362))  

### `RxHeader`

**struct** · [lines 44–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L44-L51)

```c
typedef struct { … } RxHeader;
```

Serialized program header; `ngroups` counts group 0, `depth` is the deepest
nesting of MARK/CHECK loops (at most RX_MAX_NULLABLE_DEPTH).

**Used by** (3): `RxVm` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L35)), `rxm_vm` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L369)), `rx_program_value` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L197))  

### `RXN_EMPTY…`

**enum** · [lines 54–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L54)

```c
enum { … }
```

Node kinds of the parse tree; CAT and ALT are binary.

### `RxNode`

**struct** · [lines 57–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L57)

```c
typedef struct { … } RxNode;
```

`a`/`b`: code point, class first/count, group index, repeat min/max (-1 for
none) or assertion kind; `left`/`right`: child node indices.

**Used by** (6): `rxg_nullable` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L51)), `rxg_alt` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L76)), `rxg_repeat` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L127)), `rxg_node` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L140)), `RxParser` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L70)), `rxp_node` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L113))  

### `RXE_NONE…`

**enum** · [lines 60–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L60)

```c
enum { … }
```

Error classes: a construct outside the dialect, or an invalid pattern.

### `RxParser`

**struct** · [lines 65–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L65-L80)

```c
typedef struct { … } RxParser;
```

Parser state: the pattern bytes and cursor, the active flags, the node and
class-range arenas, the group count and the first error with its message
and position.

**Used by** (41): `rxp_quote` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L13)), `rxp_escape_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L29)), `(top level)` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L50)), `rxp_flags` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L54)), `rxp_group_prefix` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L78)), `rxp_group` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L91)), `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L123)), `rxp_bound` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L150)), `rxp_bounds` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L162)), `rxp_quantifier` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L184)), `rxp_at_quote` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L199)), `rxp_repeat_target` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L205)) and 29 more  
**Calls** (2): [`RxNode`](clojure-codegen-runtime-99_regex_syntax_c), [`RxRange`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_fail`

**c function** · `static` · [lines 83–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L83-L90)

```c
static int32_t rxp_fail(RxParser *p, int error, const char *message)
```

Records the first error at the current position; returns -1.

**Used by** (15): `rxp_flags` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L68)), `rxp_group_prefix` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L85)), `rxp_group` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L108)), `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L126)), `rxp_bounds` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L170)), `rxp_repeat_target` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L210)), `rxp_repeat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L230)), `rxp_parse` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L276)), `rxp_node` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L114)), `rxp_range` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L143)), `rxp_numeric_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L297)), `rxp_letter_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L314)) and 3 more  
**Calls** (1): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rx_reserve`

**c function** · `static` · [lines 94–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L94-L109)

```c
static int rx_reserve(void **buf, size_t *cap, size_t need, size_t size)
```

Grows `*buf` (of `*cap` items of `size` bytes) to hold `need` items; returns
0 when allocation fails. Ownership stays with the caller.

**Used by** (3): `rxg_emit` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L37)), `rxp_node` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L113)), `rxp_range` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L142))  

### `rxp_node`

**c function** · `static` · [lines 112–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L112-L125)

```c
static int32_t rxp_node(RxParser *p, int kind, int32_t a, int32_t b)
```

Appends a node and returns its index, or -1 on allocation failure.

**Used by** (8): `rxp_quote` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L14)), `rxp_escape_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L38)), `rxp_group` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L98)), `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L137)), `rxp_repeat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L237)), `rxp_cat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L252)), `rxp_join` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L132)), `rxp_class` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L444))  
**Calls** (4): [`RxNode`](clojure-codegen-runtime-99_regex_syntax_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_reserve`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_join`

**c function** · `static` · [lines 128–138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L128-L138)

```c
static int32_t rxp_join(RxParser *p, int kind, int32_t left, int32_t right)
```

Joins two nodes with CAT or ALT; -1 operands propagate.

**Used by** (3): `rxp_quote` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L23)), `rxp_cat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L258)), `rxp_alt` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L267))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_node`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_range`

**c function** · `static` · [lines 141–150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L141-L150)

```c
static int rxp_range(RxParser *p, uint32_t lo, uint32_t hi)
```

Appends the range [lo, hi]; returns 0 on allocation failure.

**Used by** (2): `rxp_shorthand` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L366)), `rxp_class_item` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L412))  
**Calls** (4): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`RxRange`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_reserve`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rx_digit`

**c function** · `static` · [lines 153–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L153-L155)

```c
static int rx_digit(int c)
```

ASCII character tests, independent of the C locale.

**Used by** (2): `rxp_bound` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L152)), `rx_hex_digit` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L166))  

### `rx_alpha`

**c function** · `static` · [lines 157–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L157-L159)

```c
static int rx_alpha(int c)
```

Whether `c` is an ASCII letter.

**Used by** (1): `rxp_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L347))  

### `rx_lower`

**c function** · `static` · [lines 161–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L161-L163)

```c
static int rx_lower(int c)
```

ASCII lowercase of `c`; other values are returned unchanged.

**Used by** (2): `rx_hex_digit` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L169)), `rxp_shorthand` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L361))  

### `rx_hex_digit`

**c function** · `static` · [lines 165–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L165-L171)

```c
static int rx_hex_digit(int c)
```

The value of hexadecimal digit `c`, or -1.

**Used by** (2): `rxp_hex` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L233)), `rxp_hex_braced` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L245))  
**Calls** (2): [`rx_digit`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_lower`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rx_line_terminator`

**c function** · `static` · [lines 174–176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L174-L176)

```c
static int rx_line_terminator(int64_t cp)
```

Whether `cp` is one of Java's line terminators.

**Used by** (4): `rxm_final_terminator` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L98)), `rxm_assert` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L123)), `rxm_accepts` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L152)), `rxp_skip_comment_line` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L199))  

### `rx_word`

**c function** · `static` · [lines 179–182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L179-L182)

```c
static int rx_word(int64_t cp)
```

Whether `cp` is an ASCII word character ([A-Za-z0-9_]), as `\w` and `\b`.

**Used by** (1): `rxm_assert` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L125))  

### `rx_fold`

**c function** · `static` · [lines 185–187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L185-L187)

```c
static int64_t rx_fold(int64_t cp)
```

ASCII lower case of `cp` (the only folding of `(?i)` without UNICODE_CASE).

**Used by** (2): `rxm_class` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L134)), `rxm_accepts` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L151))  

### `rxp_peek_cp`

**c function** · `static` · [lines 190–192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L190-L192)

```c
static uint32_t rxp_peek_cp(const RxParser *p, int *n)
```

The code point at byte `pos` of the source, and its byte length in `*n`.

**Used by** (5): `rxp_quote` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L21)), `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L144)), `rxp_skip_comment_line` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L198)), `rxp_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L329)), `rxp_class_endpoint` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L387))  
**Calls** (2): [`utf8_decode`](clojure-codegen-runtime-85_writers_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_skip_comment_line`

**c function** · `static` · [lines 195–204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L195-L204)

```c
static void rxp_skip_comment_line(RxParser *p)
```

Skips a `#` comment up to, not including, the next line terminator.

**Used by** (1): `rxp_skip_comments` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L214))  
**Calls** (3): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_line_terminator`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek_cp`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_skip_comments`

**c function** · `static` · [lines 207–221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L207-L221)

```c
static void rxp_skip_comments(RxParser *p)
```

In comments mode, skips whitespace and `#` comments to the end of the line.

**Used by** (2): `rxp_peek` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L225)), `rxp_class_item` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L415))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_skip_comment_line`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_peek`

**c function** · `static` · [lines 224–227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L224-L227)

```c
static int rxp_peek(RxParser *p)
```

The next significant source byte, or -1 at the end.

**Used by** (9): `rxp_group` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L107)), `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L124)), `rxp_quantifier` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L185)), `rxp_at_quote` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L200)), `rxp_repeat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L232)), `rxp_cat` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L254)), `rxp_alt` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L265)), `rxp_class_item` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L410)), `rxp_class` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L429))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_skip_comments`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_hex`

**c function** · `static` · [lines 230–239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L230-L239)

```c
static int64_t rxp_hex(RxParser *p, int digits)
```

Reads `digits` hexadecimal digits as a code point, or -1.

**Used by** (1): `rxp_numeric_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L291))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_hex_digit`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_hex_braced`

**c function** · `static` · [lines 242–253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L242-L253)

```c
static int64_t rxp_hex_braced(RxParser *p)
```

`\x{h...}`: a braced hexadecimal code point up to U+10FFFF, or -1.

**Used by** (1): `rxp_numeric_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L291))  
**Calls** (2): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_hex_digit`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_octal`

**c function** · `static` · [lines 256–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L256-L265)

```c
static int64_t rxp_octal(RxParser *p)
```

`\0ooo`: one to three octal digits with a value up to 0377, or -1.

**Used by** (1): `rxp_numeric_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L295))  
**Calls** (1): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `RXX_CHAR…`

**enum** · [lines 269–269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L269)

```c
enum { … }
```

A parsed escape: a literal code point, a class shorthand (`cls` is one of
dDwWsS), an assertion (`cp` is its kind) or the start of `\Q` quoting.

### `RxEscape`

**struct** · [lines 270–270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L270)

```c
typedef struct { … } RxEscape;
```

One parsed escape (RXX_*).

**Used by** (5): `rxp_escape_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L30)), `rxp_numeric_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L288)), `rxp_letter_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L303)), `rxp_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L324)), `rxp_class_endpoint` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L392))  

### `rx_control_escape`

**c function** · `static` · [lines 274–284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L274-L284)

```c
static int64_t rx_control_escape(uint32_t c)
```

The code point of a control escape letter (`\t`, `\n`, `\r`, `\f`, `\a`, `\e`),
or -1 for another letter.

**Used by** (1): `rxp_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L332))  

### `rxp_numeric_escape`

**c function** · `static` · [lines 288–298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L288-L298)

```c
static int rxp_numeric_escape(RxParser *p, uint32_t c, RxEscape *out)
```

Parses a numeric escape after `\x`, `\u` or `\0` into `out->cp`; returns -1
with an error for malformed digits.

**Used by** (1): `rxp_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L337))  
**Calls** (6): [`RxEscape`](clojure-codegen-runtime-99_regex_syntax_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_hex`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_hex_braced`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_octal`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_letter_escape`

**c function** · `static` · [lines 303–320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L303-L320)

```c
static int rxp_letter_escape(RxParser *p, uint32_t c, int in_class, RxEscape *out)
```

Classifies an escape letter that is neither control, numeric nor shorthand:
assertions and `\Q` outside classes; other letters are invalid or outside the
dialect. Returns -1 with an error, else 0.

**Used by** (1): `rxp_escape` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L348](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L348))  
**Calls** (3): [`RxEscape`](clojure-codegen-runtime-99_regex_syntax_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_escape`

**c function** · `static` · [lines 324–352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L324-L352)

```c
static int rxp_escape(RxParser *p, int in_class, RxEscape *out)
```

Parses the escape after a backslash at `p->pos` into `out`; returns -1 with an
error, else 0.

**Used by** (2): `rxp_escape_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L31)), `rxp_class_endpoint` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L393))  
**Calls** (8): [`RxEscape`](clojure-codegen-runtime-99_regex_syntax_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_alpha`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_control_escape`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_letter_escape`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_numeric_escape`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek_cp`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_shorthand`

**c function** · `static` · [lines 360–380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L360-L380)

```c
static int rxp_shorthand(RxParser *p, int cls)
```

Adds the ranges of shorthand `cls` (dDwWsS), complementing the upper-case
forms over all code points; returns 0 on allocation failure.

**Used by** (2): `rxp_escape_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L44)), `rxp_class_endpoint` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L397))  
**Calls** (4): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`RxRange`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_lower`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_range`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_class_endpoint`

**c function** · `static` · [lines 384–401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L384-L401)

```c
static int rxp_class_endpoint(RxParser *p, int64_t *cp)
```

Parses one class endpoint: a literal or escaped code point into `*cp` (returns
1), a shorthand added to the ranges (returns 2), or -1 with an error.

**Used by** (1): `rxp_class_item` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L406))  
**Calls** (5): [`RxEscape`](clojure-codegen-runtime-99_regex_syntax_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_escape`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek_cp`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_shorthand`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_class_item`

**c function** · `static` · [lines 404–421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L404-L421)

```c
static int rxp_class_item(RxParser *p)
```

Parses one class item: an endpoint, a shorthand or a range `lo-hi`.

**Used by** (1): `rxp_class` in [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) ([L440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L440))  
**Calls** (6): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_class_endpoint`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_range`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_skip_comments`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxp_class`

**c function** · `static` · [lines 424–449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_syntax.c#L424-L449)

```c
static int32_t rxp_class(RxParser *p)
```

Parses a class after `[`: optional `^`, items, `]`; a leading `]` is literal.

**Used by** (1): `rxp_atom` in [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_parse.c#L136))  
**Calls** (5): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_class_item`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_fail`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_node`](clojure-codegen-runtime-99_regex_syntax_c), [`rxp_peek`](clojure-codegen-runtime-99_regex_syntax_c)
