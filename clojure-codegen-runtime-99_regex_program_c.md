# `src/compiler/clojure-codegen/runtime/99_regex_program.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [99_regex_program.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c) · **Language:** C · **Lines:** 265 · **Functions:** 13 (13 documented)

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
- **Depends on:** [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) (17), [10_gc.c](clojure-codegen-runtime-10_gc_c) (5), [00_types.c](clojure-codegen-runtime-00_types_c) (2), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (1), [85_writers.c](clojure-codegen-runtime-85_writers_c) (1), [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) (1)
- **Exercised by tests in:** [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) (5)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L22) | struct | `RxGen` | Generator state: the growing instruction buffer, the number of MARK/CHECK registers, the current and deepest MARK/CHECK nesting, the sticky failure flag and th… |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L35) | c function | `rxg_emit` | Appends an instruction and returns its index, or -1 past RX_MAX_INSTS or on allocation failure (both set `failed`). |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L50) | c function | `rxg_nullable` | Whether node `i` can match the empty string. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L67) | c function | `rxg_patch_split` | Points SPLIT `s` at its preferred and other targets, in greedy or lazy order. |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L76) | c function | `rxg_alt` | `x\|y`: SPLIT a, b; a: x; JMP end; b: y; end. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L89) | c function | `rxg_star` | `x*` or `x*?`; a nullable `x` leaves the loop after an empty iteration. |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L111) | c function | `rxg_optional` | Up to `count` optional copies of `child`: each copy's SPLIT leaves to the common end, which the SPLITs record as a chain through `y` until patched. |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L127) | c function | `rxg_repeat` | `x{min,max}` (max -1: unbounded), with `*`, `+` and `?` as special cases. |
| [139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L139) | c function | `rxg_node` | Emits node `i`. |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L162) | c function | `rx_units_before` | UTF-16 units in source bytes [0, pos), the index unit of error messages. |
| [174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L174) | enum | `RXB_OK…` | Outcomes of `rx_build`, and the source limit checked before it. |
| [177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L177) | c function | `rx_error_value` | The Portuguese error message Str of a failed parse or of a limit (`status`). |
| [196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L196) | c function | `rx_program_value` | Serializes the generated program into a new T_BYTES value. |
| [218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L218) | c function | `rx_build` | Parses and generates `src[0..len)` into `g` (SAVE 0, body, SAVE 1, MATCH). |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L245) | c function | `cljn_regex_compile` | Compile the pattern in string `source` into a program. |

## Items

### `RxGen`

**struct** · [lines 22–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L22-L31)

```c
typedef struct { … } RxGen;
```

Generator state: the growing instruction buffer, the number of MARK/CHECK
registers, the current and deepest MARK/CHECK nesting, the sticky failure
flag and the parser whose tree is emitted.

**Used by** (11): `rxg_emit` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L35)), `(top level)` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L64)), `rxg_patch_split` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L67)), `rxg_alt` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L76)), `rxg_star` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L89)), `rxg_optional` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L111)), `rxg_repeat` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L127)), `rxg_node` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L139)), `rx_program_value` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L196)), `rx_build` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L218)), `cljn_regex_compile` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L251))  
**Calls** (2): [`RxInst`](clojure-codegen-runtime-99_regex_syntax_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxg_emit`

**c function** · `static` · [lines 35–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L35-L47)

```c
static int32_t rxg_emit(RxGen *g, int op, int flags, int32_t x, int32_t y)
```

Appends an instruction and returns its index, or -1 past RX_MAX_INSTS or on
allocation failure (both set `failed`).

**Used by** (5): `rxg_alt` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L77)), `rxg_star` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L91)), `rxg_optional` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L114)), `rxg_node` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L142)), `rx_build` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L224))  
**Calls** (3): [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`RxInst`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_reserve`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxg_nullable`

**c function** · `static` · [lines 50–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L50-L62)

```c
static int rxg_nullable(const RxParser *p, int32_t i)
```

Whether node `i` can match the empty string.

**Used by** (1): `rxg_star` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L90))  
**Calls** (2): [`RxNode`](clojure-codegen-runtime-99_regex_syntax_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxg_patch_split`

**c function** · `static` · [lines 67–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L67-L73)

```c
static void rxg_patch_split(RxGen *g, int32_t s, int32_t body, int32_t exit, int greedy)
```

Points SPLIT `s` at its preferred and other targets, in greedy or lazy order.

**Used by** (3): `rxg_alt` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L82)), `rxg_star` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L103)), `rxg_optional` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L121))  
**Calls** (1): [`RxGen`](clojure-codegen-runtime-99_regex_program_c)  

### `rxg_alt`

**c function** · `static` · [lines 76–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L76-L86)

```c
static void rxg_alt(RxGen *g, const RxNode *n)
```

`x|y`: SPLIT a, b; a: x; JMP end; b: y; end.

**Used by** (1): `rxg_node` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L150))  
**Calls** (5): [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rxg_emit`](clojure-codegen-runtime-99_regex_program_c), [`rxg_node`](clojure-codegen-runtime-99_regex_program_c), [`rxg_patch_split`](clojure-codegen-runtime-99_regex_program_c), [`RxNode`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxg_star`

**c function** · `static` · [lines 89–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L89-L107)

```c
static void rxg_star(RxGen *g, int32_t child, int greedy)
```

`x*` or `x*?`; a nullable `x` leaves the loop after an empty iteration.

**Used by** (1): `rxg_repeat` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L132))  
**Calls** (5): [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rxg_emit`](clojure-codegen-runtime-99_regex_program_c), [`rxg_node`](clojure-codegen-runtime-99_regex_program_c), [`rxg_nullable`](clojure-codegen-runtime-99_regex_program_c), [`rxg_patch_split`](clojure-codegen-runtime-99_regex_program_c)  

### `rxg_optional`

**c function** · `static` · [lines 111–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L111-L124)

```c
static void rxg_optional(RxGen *g, int32_t child, int32_t count, int greedy)
```

Up to `count` optional copies of `child`: each copy's SPLIT leaves to the
common end, which the SPLITs record as a chain through `y` until patched.

**Used by** (1): `rxg_repeat` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L134))  
**Calls** (4): [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rxg_emit`](clojure-codegen-runtime-99_regex_program_c), [`rxg_node`](clojure-codegen-runtime-99_regex_program_c), [`rxg_patch_split`](clojure-codegen-runtime-99_regex_program_c)  

### `rxg_repeat`

**c function** · `static` · [lines 127–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L127-L136)

```c
static void rxg_repeat(RxGen *g, const RxNode *n)
```

`x{min,max}` (max -1: unbounded), with `*`, `+` and `?` as special cases.

**Used by** (1): `rxg_node` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L156))  
**Calls** (5): [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rxg_node`](clojure-codegen-runtime-99_regex_program_c), [`rxg_optional`](clojure-codegen-runtime-99_regex_program_c), [`rxg_star`](clojure-codegen-runtime-99_regex_program_c), [`RxNode`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxg_node`

**c function** · `static` · [lines 139–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L139-L159)

```c
static void rxg_node(RxGen *g, int32_t i)
```

Emits node `i`.

**Used by** (6): `(top level)` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L64)), `rxg_alt` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L78)), `rxg_star` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L98)), `rxg_optional` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L116)), `rxg_repeat` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L129)), `rx_build` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L225))  
**Calls** (5): [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rxg_alt`](clojure-codegen-runtime-99_regex_program_c), [`rxg_emit`](clojure-codegen-runtime-99_regex_program_c), [`rxg_repeat`](clojure-codegen-runtime-99_regex_program_c), [`RxNode`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rx_units_before`

**c function** · `static` · [lines 162–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L162-L171)

```c
static int64_t rx_units_before(const RxParser *p, size_t pos)
```

UTF-16 units in source bytes [0, pos), the index unit of error messages.

**Used by** (1): `rx_error_value` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L190))  
**Calls** (2): [`utf8_decode`](clojure-codegen-runtime-85_writers_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `RXB_OK…`

**enum** · [lines 174–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L174)

```c
enum { … }
```

Outcomes of `rx_build`, and the source limit checked before it.

### `rx_error_value`

**c function** · `static` · [lines 177–193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L177-L193)

```c
static Value rx_error_value(const RxParser *p, int status)
```

The Portuguese error message Str of a failed parse or of a limit (`status`).

**Used by** (1): `cljn_regex_compile` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L258))  
**Calls** (3): [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`rx_units_before`](clojure-codegen-runtime-99_regex_program_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rx_program_value`

**c function** · `static` · [lines 196–214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L196-L214)

```c
static Value rx_program_value(const RxGen *g, const RxParser *p)
```

Serializes the generated program into a new T_BYTES value.

**Used by** (1): `cljn_regex_compile` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L258))  
**Calls** (8): [`Bytes`](clojure-codegen-runtime-00_types_c), [`gc_owned_alloc`](clojure-codegen-runtime-10_gc_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c), [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`RxHeader`](clojure-codegen-runtime-99_regex_syntax_c), [`RxInst`](clojure-codegen-runtime-99_regex_syntax_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c), [`RxRange`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rx_build`

**c function** · `static` · [lines 218–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L218-L232)

```c
static int rx_build(RxParser *p, RxGen *g)
```

Parses and generates `src[0..len)` into `g` (SAVE 0, body, SAVE 1, MATCH).
Returns an `RXB_*` outcome.

**Used by** (1): `cljn_regex_compile` in [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L257))  
**Calls** (5): [`rxp_parse`](clojure-codegen-runtime-99_regex_parse_c), [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rxg_emit`](clojure-codegen-runtime-99_regex_program_c), [`rxg_node`](clojure-codegen-runtime-99_regex_program_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  

### `cljn_regex_compile`

**c function** · `extern` · [lines 245–264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_program.c#L245-L264)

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

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L452))  
**Calls** (9): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`RxGen`](clojure-codegen-runtime-99_regex_program_c), [`rx_build`](clojure-codegen-runtime-99_regex_program_c), [`rx_error_value`](clojure-codegen-runtime-99_regex_program_c), [`rx_program_value`](clojure-codegen-runtime-99_regex_program_c), [`RxParser`](clojure-codegen-runtime-99_regex_syntax_c)  
**Exercised by tests** (5): `test_dialect_table_matches_the_analyzer` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L131)), `test_matches_agree_with_the_jvm` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L174)), `test_find_starts_at_the_given_offset_and_reports_the_end` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L192)), `test_prefixes_compile_or_fail_cleanly` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L237)), `test_limits_are_errors` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L258))
