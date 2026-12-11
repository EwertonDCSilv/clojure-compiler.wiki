# `src/compiler/clojure-codegen/runtime/99_regex_program.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [99_regex_program.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c) · **Language:** C · **Lines:** 262 · **Functions:** 13 (13 documented)

## Overview

Regular expressions, part 3 of 4: program generation (ADR-0022, #371).

Emits instructions from the parse tree by Thompson's construction (`rxg_*`):
one instruction per leaf, SPLIT/JMP for alternation and repetition, SAVE for
group boundaries. A loop over a sub-pattern that can match empty brackets each
iteration with MARK/CHECK and leaves when an iteration consumed nothing, which
reproduces Java's zero-length iteration rule (`(a*)*b` on "aaab" captures "").
Counted repetitions copy their sub-program, bounded by RX_MAX_INSTS.

`cljn_regex_compile` serializes the program as `RxHeader`, the instructions
and the class ranges into one immutable T_BYTES value. Ownership: the parser
arenas and the instruction buffer are malloc'd here and freed before return on
every path. GC: only the returned Bytes or Str is allocated, after the source
is copied out of the heap. ABI: `cljn_regex_compile` (runtime_abi.rs
`regex_compile`).

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L19) | struct | `RxGen` | *undocumented* |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L32) | c function | `rxg_emit` | Appends an instruction and returns its index, or -1 past RX_MAX_INSTS or on allocation failure (both set `failed`). |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L47) | c function | `rxg_nullable` | Whether node `i` can match the empty string. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L64) | c function | `rxg_patch_split` | Points SPLIT `s` at its preferred and other targets, in greedy or lazy order. |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L73) | c function | `rxg_alt` | `x\|y`: SPLIT a, b; a: x; JMP end; b: y; end. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L86) | c function | `rxg_star` | `x*` or `x*?`; a nullable `x` leaves the loop after an empty iteration. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L108) | c function | `rxg_optional` | Up to `count` optional copies of `child`: each copy's SPLIT leaves to the common end, which the SPLITs record as a chain through `y` until patched. |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L124) | c function | `rxg_repeat` | `x{min,max}` (max -1: unbounded), with `*`, `+` and `?` as special cases. |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L136) | c function | `rxg_node` | Emits node `i`. |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L159) | c function | `rx_units_before` | UTF-16 units in source bytes [0, pos), the index unit of error messages. |
| [171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L171) | enum | `(anonymous)` | Outcomes of `rx_build`, and the source limit checked before it. |
| [174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L174) | c function | `rx_error_value` | The Portuguese error message Str of a failed parse or of a limit (`status`). |
| [193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L193) | c function | `rx_program_value` | Serializes the generated program into a new T_BYTES value. |
| [215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L215) | c function | `rx_build` | Parses and generates `src[0..len)` into `g` (SAVE 0, body, SAVE 1, MATCH). |
| [242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L242) | c function | `cljn_regex_compile` | Compile the pattern in string `source` into a program. |

## Items

### `RxGen`

**struct** · [lines 19–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L19-L28)

```c
typedef struct
```

*undocumented.*

### `rxg_emit`

**c function** · `static` · [lines 32–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L32-L44)

```c
static int32_t rxg_emit(RxGen *g, int op, int flags, int32_t x, int32_t y)
```

Appends an instruction and returns its index, or -1 past RX_MAX_INSTS or on
allocation failure (both set `failed`).

### `rxg_nullable`

**c function** · `static` · [lines 47–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L47-L59)

```c
static int rxg_nullable(const RxParser *p, int32_t i)
```

Whether node `i` can match the empty string.

### `rxg_patch_split`

**c function** · `static` · [lines 64–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L64-L70)

```c
static void rxg_patch_split(RxGen *g, int32_t s, int32_t body, int32_t exit, int greedy)
```

Points SPLIT `s` at its preferred and other targets, in greedy or lazy order.

### `rxg_alt`

**c function** · `static` · [lines 73–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L73-L83)

```c
static void rxg_alt(RxGen *g, const RxNode *n)
```

`x|y`: SPLIT a, b; a: x; JMP end; b: y; end.

### `rxg_star`

**c function** · `static` · [lines 86–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L86-L104)

```c
static void rxg_star(RxGen *g, int32_t child, int greedy)
```

`x*` or `x*?`; a nullable `x` leaves the loop after an empty iteration.

### `rxg_optional`

**c function** · `static` · [lines 108–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L108-L121)

```c
static void rxg_optional(RxGen *g, int32_t child, int32_t count, int greedy)
```

Up to `count` optional copies of `child`: each copy's SPLIT leaves to the
common end, which the SPLITs record as a chain through `y` until patched.

### `rxg_repeat`

**c function** · `static` · [lines 124–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L124-L133)

```c
static void rxg_repeat(RxGen *g, const RxNode *n)
```

`x{min,max}` (max -1: unbounded), with `*`, `+` and `?` as special cases.

### `rxg_node`

**c function** · `static` · [lines 136–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L136-L156)

```c
static void rxg_node(RxGen *g, int32_t i)
```

Emits node `i`.

### `rx_units_before`

**c function** · `static` · [lines 159–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L159-L168)

```c
static int64_t rx_units_before(const RxParser *p, size_t pos)
```

UTF-16 units in source bytes [0, pos), the index unit of error messages.

### `(anonymous)`

**enum** · [lines 171–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L171)

```c
enum { RXB_OK, RXB_PARSE, RXB_TOO_LARGE, RXB_TOO_DEEP, RXB_SOURCE };
```

Outcomes of `rx_build`, and the source limit checked before it.

### `rx_error_value`

**c function** · `static` · [lines 174–190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L174-L190)

```c
static Value rx_error_value(const RxParser *p, int status)
```

The Portuguese error message Str of a failed parse or of a limit (`status`).

### `rx_program_value`

**c function** · `static` · [lines 193–211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L193-L211)

```c
static Value rx_program_value(const RxGen *g, const RxParser *p)
```

Serializes the generated program into a new T_BYTES value.

### `rx_build`

**c function** · `static` · [lines 215–229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L215-L229)

```c
static int rx_build(RxParser *p, RxGen *g)
```

Parses and generates `src[0..len)` into `g` (SAVE 0, body, SAVE 1, MATCH).
Returns an `RXB_*` outcome.

### `cljn_regex_compile`

**c function** · `extern` · [lines 242–261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L242-L261)

```c
Value cljn_regex_compile(Value source)
```

Compile the pattern in string `source` into a program.

Accepts: a T_STR; another type is fatal (the compiled core checks first).
Returns: a new T_BYTES program, or a new T_STR holding the Portuguese error
message (outside the dialect, invalid, or above the ADR-0022 limits, including
RX_MAX_NULLABLE_DEPTH nested loops over sub-patterns matching "") that the
compiled core raises as PatternSyntaxException.
GC: `source` need not be rooted; it is copied before the single allocation.
Never throws. Complexity: O(source + program).
