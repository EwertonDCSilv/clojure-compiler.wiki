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

## At a glance

- **Defines:** 13 c function, 1 enum, 1 struct
- **Entry points** (public or exported): `cljn_regex_compile`
- **Used by:** [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (1)
- **Depends on:** [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) (9), [10_gc.c](clojure-codegen-runtime-10_gc_c) (5), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (1), [85_writers.c](clojure-codegen-runtime-85_writers_c) (1), [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) (1)
- **Exercised by tests in:** [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) (5)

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

**Used by** (11): `rxg_emit` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L32)), `(top level)` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L61)), `rxg_patch_split` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L64)), `rxg_alt` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L73)), `rxg_star` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L86)), `rxg_optional` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L108)), `rxg_repeat` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L124)), `rxg_node` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L136)), `rx_program_value` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L193)), `rx_build` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L215)), `cljn_regex_compile` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L248))  
**Calls** (1): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxg_emit`

**c function** · `static` · [lines 32–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L32-L44)

```c
static int32_t rxg_emit(RxGen *g, int op, int flags, int32_t x, int32_t y)
```

Appends an instruction and returns its index, or -1 past RX_MAX_INSTS or on
allocation failure (both set `failed`).

**Used by** (5): `rxg_alt` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L74)), `rxg_star` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L88)), `rxg_optional` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L111)), `rxg_node` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L139)), `rx_build` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L221))  
**Calls** (2): [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rx_reserve`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxg_nullable`

**c function** · `static` · [lines 47–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L47-L59)

```c
static int rxg_nullable(const RxParser *p, int32_t i)
```

Whether node `i` can match the empty string.

**Used by** (1): `rxg_star` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L87))  
**Calls** (1): [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxg_patch_split`

**c function** · `static` · [lines 64–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L64-L70)

```c
static void rxg_patch_split(RxGen *g, int32_t s, int32_t body, int32_t exit, int greedy)
```

Points SPLIT `s` at its preferred and other targets, in greedy or lazy order.

**Used by** (3): `rxg_alt` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L79)), `rxg_star` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L100)), `rxg_optional` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L118))  
**Calls** (1): [`RxGen`](clojure-codegen-runtime-99_regex_program_c)  

### `rxg_alt`

**c function** · `static` · [lines 73–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L73-L83)

```c
static void rxg_alt(RxGen *g, const RxNode *n)
```

`x|y`: SPLIT a, b; a: x; JMP end; b: y; end.

**Used by** (1): `rxg_node` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L147))  
**Calls** (4): [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rxg_emit`](clojure-codegen-runtime-99_regex_program_c), [`rxg_node`](clojure-codegen-runtime-99_regex_program_c), [`rxg_patch_split`](clojure-codegen-runtime-99_regex_program_c)  

### `rxg_star`

**c function** · `static` · [lines 86–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L86-L104)

```c
static void rxg_star(RxGen *g, int32_t child, int greedy)
```

`x*` or `x*?`; a nullable `x` leaves the loop after an empty iteration.

**Used by** (1): `rxg_repeat` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L129))  
**Calls** (5): [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rxg_emit`](clojure-codegen-runtime-99_regex_program_c), [`rxg_node`](clojure-codegen-runtime-99_regex_program_c), [`rxg_nullable`](clojure-codegen-runtime-99_regex_program_c), [`rxg_patch_split`](clojure-codegen-runtime-99_regex_program_c)  

### `rxg_optional`

**c function** · `static` · [lines 108–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L108-L121)

```c
static void rxg_optional(RxGen *g, int32_t child, int32_t count, int greedy)
```

Up to `count` optional copies of `child`: each copy's SPLIT leaves to the
common end, which the SPLITs record as a chain through `y` until patched.

**Used by** (1): `rxg_repeat` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L131))  
**Calls** (4): [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rxg_emit`](clojure-codegen-runtime-99_regex_program_c), [`rxg_node`](clojure-codegen-runtime-99_regex_program_c), [`rxg_patch_split`](clojure-codegen-runtime-99_regex_program_c)  

### `rxg_repeat`

**c function** · `static` · [lines 124–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L124-L133)

```c
static void rxg_repeat(RxGen *g, const RxNode *n)
```

`x{min,max}` (max -1: unbounded), with `*`, `+` and `?` as special cases.

**Used by** (1): `rxg_node` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L153))  
**Calls** (4): [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rxg_node`](clojure-codegen-runtime-99_regex_program_c), [`rxg_optional`](clojure-codegen-runtime-99_regex_program_c), [`rxg_star`](clojure-codegen-runtime-99_regex_program_c)  

### `rxg_node`

**c function** · `static` · [lines 136–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L136-L156)

```c
static void rxg_node(RxGen *g, int32_t i)
```

Emits node `i`.

**Used by** (6): `(top level)` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L61)), `rxg_alt` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L75)), `rxg_star` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L95)), `rxg_optional` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L113)), `rxg_repeat` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L126)), `rx_build` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L222))  
**Calls** (4): [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rxg_alt`](clojure-codegen-runtime-99_regex_program_c), [`rxg_emit`](clojure-codegen-runtime-99_regex_program_c), [`rxg_repeat`](clojure-codegen-runtime-99_regex_program_c)  

### `rx_units_before`

**c function** · `static` · [lines 159–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L159-L168)

```c
static int64_t rx_units_before(const RxParser *p, size_t pos)
```

UTF-16 units in source bytes [0, pos), the index unit of error messages.

**Used by** (1): `rx_error_value` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L187))  
**Calls** (2): [`utf8_decode`](clojure-codegen-runtime-85_writers_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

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

**Used by** (1): `cljn_regex_compile` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L255))  
**Calls** (3): [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`rx_units_before`](clojure-codegen-runtime-99_regex_program_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rx_program_value`

**c function** · `static` · [lines 193–211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L193-L211)

```c
static Value rx_program_value(const RxGen *g, const RxParser *p)
```

Serializes the generated program into a new T_BYTES value.

**Used by** (1): `cljn_regex_compile` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L255))  
**Calls** (5): [`gc_owned_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`RxHeader`](clojure-codegen-runtime-99_regex_syntax_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rx_build`

**c function** · `static` · [lines 215–229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L215-L229)

```c
static int rx_build(RxParser *p, RxGen *g)
```

Parses and generates `src[0..len)` into `g` (SAVE 0, body, SAVE 1, MATCH).
Returns an `RXB_*` outcome.

**Used by** (1): `cljn_regex_compile` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_program.c#L254))  
**Calls** (5): [`rxp_parse`](clojure-codegen-runtime-99_regex_parse_c), [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rxg_emit`](clojure-codegen-runtime-99_regex_program_c), [`rxg_node`](clojure-codegen-runtime-99_regex_program_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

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

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L438))  
**Calls** (8): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rx_build`](clojure-codegen-runtime-99_regex_program_c), [`rx_error_value`](clojure-codegen-runtime-99_regex_program_c), [`rx_program_value`](clojure-codegen-runtime-99_regex_program_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  
**Exercised by tests** (5): `test_dialect_table_matches_the_analyzer` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L131)), `test_matches_agree_with_the_jvm` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L174)), `test_find_starts_at_the_given_offset_and_reports_the_end` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L192)), `test_prefixes_compile_or_fail_cleanly` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L237)), `test_limits_are_errors` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L258))
