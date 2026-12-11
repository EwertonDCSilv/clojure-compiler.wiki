# `src/compiler/clojure-codegen/runtime/99_regex_match.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [99_regex_match.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c) · **Language:** C · **Lines:** 497 · **Functions:** 28 (28 documented)

## Overview

Regular expressions, part 4 of 4: matching (ADR-0022, #371).

A Pike VM over the program of 99_regex_program.c. Positions are byte offsets
into the WTF-8 input, decoded into code points as Java does (a supplementary
character is one `.`). Each thread list holds at most one thread per
consuming instruction, in preference order, with its own capture and
loop-register slots; `rxm_add` follows SPLIT/JMP/SAVE/ASSERT/MARK/CHECK with
an explicit stack, so deep programs do not recurse. A MATCH cuts every less
preferred thread, which gives Java's leftmost-first result without
backtracking.

The closure visits a non-consuming instruction once per step and per number
of loop iterations begun at the current position (`active`): two threads
that agree on both have the same future, since a CHECK only asks whether its
iteration began here, so the first (preferred) arrival wins. Counting matters
for Java's zero-length iteration rule: `(a*)*b` on "aaab" re-enters the inner
loop in an empty outer iteration and captures "". An empty iteration's CHECK
clears its register, so `active` counts enclosing loops only and stays within
the header's `depth`.

Ownership: the thread lists and stack are malloc'd per call and freed before
return. GC: the exported entry points root the program and input while they
allocate the result vector and substrings inside a bounded no-GC region.
ABI: `cljn_regex_find`, `cljn_regex_matches`, `cljn_regex_slice`,
`cljn_regex_next` (runtime_abi.rs `regex_find`, `regex_matches`,
`regex_slice`, `regex_next`). Byte offsets are opaque cursors of the compiled
core: they only travel between these functions and are never user-visible. Complexity: O(input x instructions x depth x slots) time
and O(instructions x (depth + slots)) memory per call, with depth at most
RX_MAX_NULLABLE_DEPTH.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L34) | struct | `RxVm` | A decoded program and its input. |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L46) | struct | `RxList` | A thread list: consuming `pcs[0..n)` in preference order, `index` for membership, the slots of each thread at `caps[k * nslots]`, and the `stamp` that marks th… |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L55) | struct | `(anonymous)` | A pending exploration of `pc`, or the restoring of slot `slot` to `old`. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L61) | struct | `RxScratch` | Scratch memory of one match: two lists, the job stack, working slots, the visited closure states `seen[pc * (depth + 1) + active]` (list stamps), the stamp `cl… |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L73) | c function | `rxm_cp_at` | The code point at byte `pos`, its byte length in `*n`, or -1 at the end. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L82) | c function | `rxm_cp_before` | The code point ending at byte `pos`, or -1 at the start. |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L95) | c function | `rxm_final_terminator` | Whether the input from `pos` is exactly one line terminator (or `\r\n`). |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L108) | c function | `rxm_inside_crlf` | Whether `pos` lies between the `\r` and `\n` of a `\r\n` pair. |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L113) | c function | `rxm_assert` | Evaluates assertion `kind` at byte `pos`, with Java's line rules. |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L131) | c function | `rxm_class` | Whether class instruction `inst` contains `cp`, folding ASCII case under `i`. |
| [145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L145) | c function | `rxm_accepts` | Whether consuming instruction `inst` accepts code point `cp` (-1: the end). |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L159) | c function | `rxm_consumes` | Whether `op` consumes input or ends the match, i.e. |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L165) | c function | `rxm_push_thread` | Appends the consuming thread at `pc` with slots `s->work` to `l`, unless a preferred thread already holds `pc`. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L179) | c function | `rxm_seen` | Whether closure state (`pc`, `s->active`) was already visited while filling `l`; marks it otherwise. |
| [192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L192) | c function | `rxm_is_register` | Whether `slot` is a loop register, whose value at `pos` counts in `active`. |
| [197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L197) | c function | `rxm_write` | Writes `value` to `slot`, keeping `s->active` in step, without a restore. |
| [206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L206) | c function | `rxm_set` | Writes `value` to `slot` and pushes the job that restores the old value. |
| [215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L215) | c function | `rxm_follow` | Follows one non-consuming instruction at `pc` for the thread in `s->work`; returns the next pc to explore in the same thread, or -1 when it stops. |
| [242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L242) | c function | `rxm_add` | Adds the thread at `pc0` with slots `s->work` and every thread its epsilon moves reach to list `l`, in preference order. |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L267) | c function | `rxm_reset_list` | Empties `l` for a new step with a fresh stamp; on wraparound of the clock, clears every visited mark first. |
| [277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L277) | c function | `rxm_scratch_init` | Allocates the scratch memory of a program; returns 0 on failure. |
| [298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L298) | c function | `rxm_scratch_free` | Frees the scratch memory of `rxm_scratch_init`, also after a failure. |
| [313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L313) | c function | `rxm_step` | Advances every thread of `from` over the code point at `pos` into `to`. |
| [334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L334) | c function | `rxm_run` | Runs the program from byte `start`: a search when `whole` is 0, else a match of the whole input. |
| [364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L364) | c function | `rxm_vm` | Decodes program `prog` (fatal unless a program of cljn_regex_compile) over string `input` into `vm`. |
| [386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L386) | c function | `rxm_result` | The result vector `[start end g0 g1 ...]` of a match: `start` and `end` are the byte offsets of group 0, each group a new substring or nil. |
| [402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L402) | c function | `rxm_exec` | Shared body of the two entry points. |
| [433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L433) | c function | `cljn_regex_find` | Search string `input` for the leftmost-first match of program `prog`, starting at byte offset `start` (a fixnum at a code-point boundary). |
| [446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L446) | c function | `cljn_regex_matches` | Match program `prog` against the whole of string `input`, as java.util.regex.Matcher.matches. |
| [451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L451) | c function | `rxm_offset_ok` | Whether `v` is a fixnum byte offset within [0, len] of `s`. |
| [465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L465) | c function | `cljn_regex_slice` | The substring of string `input` between byte offsets `from` and `to` (nil: the end), both cursors from cljn_regex_find or cljn_regex_next, so they lie on code-… |
| [485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L485) | c function | `cljn_regex_next` | The byte offset after the code point at cursor `pos` of string `input`, or nil at the end: where a search resumes after an empty match, as Matcher.find moves o… |

## Items

### `RxVm`

**struct** · [lines 34–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L34-L41)

```c
typedef struct
```

A decoded program and its input.

### `RxList`

**struct** · [lines 46–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L46-L52)

```c
typedef struct
```

A thread list: consuming `pcs[0..n)` in preference order, `index` for
membership, the slots of each thread at `caps[k * nslots]`, and the `stamp`
that marks the closure states visited while filling it.

### `(anonymous)`

**struct** · [lines 55–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L55)

```c
typedef struct { int32_t pc; int32_t slot; int64_t old; } RxJob;
```

A pending exploration of `pc`, or the restoring of slot `slot` to `old`.

### `RxScratch`

**struct** · [lines 61–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L61-L70)

```c
typedef struct
```

Scratch memory of one match: two lists, the job stack, working slots, the
visited closure states `seen[pc * (depth + 1) + active]` (list stamps), the
stamp `clock`, and `active`, the loop iterations begun at the current
position on the explored path.

### `rxm_cp_at`

**c function** · `static` · [lines 73–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L73-L79)

```c
static int64_t rxm_cp_at(const RxVm *vm, size_t pos, int *n)
```

The code point at byte `pos`, its byte length in `*n`, or -1 at the end.

### `rxm_cp_before`

**c function** · `static` · [lines 82–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L82-L92)

```c
static int64_t rxm_cp_before(const RxVm *vm, size_t pos)
```

The code point ending at byte `pos`, or -1 at the start.

### `rxm_final_terminator`

**c function** · `static` · [lines 95–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L95-L105)

```c
static int rxm_final_terminator(const RxVm *vm, size_t pos)
```

Whether the input from `pos` is exactly one line terminator (or `\r\n`).

### `rxm_inside_crlf`

**c function** · `static` · [lines 108–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L108-L110)

```c
static int rxm_inside_crlf(const RxVm *vm, size_t pos)
```

Whether `pos` lies between the `\r` and `\n` of a `\r\n` pair.

### `rxm_assert`

**c function** · `static` · [lines 113–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L113-L128)

```c
static int rxm_assert(const RxVm *vm, int kind, size_t pos)
```

Evaluates assertion `kind` at byte `pos`, with Java's line rules.

### `rxm_class`

**c function** · `static` · [lines 131–142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L131-L142)

```c
static int rxm_class(const RxVm *vm, const RxInst *inst, int64_t cp)
```

Whether class instruction `inst` contains `cp`, folding ASCII case under `i`.

### `rxm_accepts`

**c function** · `static` · [lines 145–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L145-L156)

```c
static int rxm_accepts(const RxVm *vm, const RxInst *inst, int64_t cp)
```

Whether consuming instruction `inst` accepts code point `cp` (-1: the end).

### `rxm_consumes`

**c function** · `static` · [lines 159–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L159-L161)

```c
static int rxm_consumes(uint8_t op)
```

Whether `op` consumes input or ends the match, i.e. is kept in a list.

### `rxm_push_thread`

**c function** · `static` · [lines 165–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L165-L174)

```c
static void rxm_push_thread(const RxVm *vm, const RxScratch *s, RxList *l, int32_t pc)
```

Appends the consuming thread at `pc` with slots `s->work` to `l`, unless a
preferred thread already holds `pc`.

### `rxm_seen`

**c function** · `static` · [lines 179–189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L179-L189)

```c
static int rxm_seen(const RxVm *vm, RxScratch *s, const RxList *l, int32_t pc)
```

Whether closure state (`pc`, `s->active`) was already visited while filling
`l`; marks it otherwise. INVARIANT: `active` never exceeds the header's
depth (only enclosing MARK/CHECK loops can have begun here).

### `rxm_is_register`

**c function** · `static` · [lines 192–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L192-L194)

```c
static int rxm_is_register(const RxVm *vm, int32_t slot)
```

Whether `slot` is a loop register, whose value at `pos` counts in `active`.

### `rxm_write`

**c function** · `static` · [lines 197–203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L197-L203)

```c
static void rxm_write(const RxVm *vm, RxScratch *s, int32_t slot, int64_t value, size_t pos)
```

Writes `value` to `slot`, keeping `s->active` in step, without a restore.

### `rxm_set`

**c function** · `static` · [lines 206–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L206-L210)

```c
static void rxm_set(const RxVm *vm, RxScratch *s, size_t *top, int32_t slot, int64_t value,
                    size_t pos)
```

Writes `value` to `slot` and pushes the job that restores the old value.

### `rxm_follow`

**c function** · `static` · [lines 215–236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L215-L236)

```c
static int32_t rxm_follow(const RxVm *vm, RxScratch *s, size_t *top, int32_t pc, size_t pos)
```

Follows one non-consuming instruction at `pc` for the thread in `s->work`;
returns the next pc to explore in the same thread, or -1 when it stops. An
empty iteration's CHECK clears its register as it leaves the loop.

### `rxm_add`

**c function** · `static` · [lines 242–263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L242-L263)

```c
static void rxm_add(const RxVm *vm, RxScratch *s, RxList *l, int32_t pc0, size_t pos)
```

Adds the thread at `pc0` with slots `s->work` and every thread its epsilon
moves reach to list `l`, in preference order. `s->work` is restored on return.
INVARIANT: every job but the first is pushed by a newly visited closure state,
so the stack holds at most `nseen + 1` jobs.

### `rxm_reset_list`

**c function** · `static` · [lines 267–274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L267-L274)

```c
static void rxm_reset_list(RxScratch *s, RxList *l)
```

Empties `l` for a new step with a fresh stamp; on wraparound of the clock,
clears every visited mark first.

### `rxm_scratch_init`

**c function** · `static` · [lines 277–295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L277-L295)

```c
static int rxm_scratch_init(const RxVm *vm, RxScratch *s)
```

Allocates the scratch memory of a program; returns 0 on failure.

### `rxm_scratch_free`

**c function** · `static` · [lines 298–308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L298-L308)

```c
static void rxm_scratch_free(RxScratch *s)
```

Frees the scratch memory of `rxm_scratch_init`, also after a failure.

### `rxm_step`

**c function** · `static` · [lines 313–330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L313-L330)

```c
static int rxm_step(const RxVm *vm, RxScratch *s, RxList *from, RxList *to, size_t pos, int whole)
```

Advances every thread of `from` over the code point at `pos` into `to`.
Returns 1 when a MATCH was taken (its slots in `s->best`); less preferred
threads are then dropped. With `whole`, a MATCH counts only at the end.

### `rxm_run`

**c function** · `static` · [lines 334–360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L334-L360)

```c
static int rxm_run(const RxVm *vm, RxScratch *s, size_t start, int whole)
```

Runs the program from byte `start`: a search when `whole` is 0, else a match
of the whole input. Returns 1 with the slots in `s->best`, else 0.

### `rxm_vm`

**c function** · `static` · [lines 364–381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L364-L381)

```c
static void rxm_vm(RxVm *vm, Value prog, Value input)
```

Decodes program `prog` (fatal unless a program of cljn_regex_compile) over
string `input` into `vm`.

### `rxm_result`

**c function** · `static` · [lines 386–399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L386-L399)

```c
static Value rxm_result(const RxVm *vm, const int64_t *slots, Value input)
```

The result vector `[start end g0 g1 ...]` of a match: `start` and `end` are
the byte offsets of group 0, each group a new substring or nil. GC: caller
roots `input`.

### `rxm_exec`

**c function** · `static` · [lines 402–422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L402-L422)

```c
static Value rxm_exec(Value prog, Value input, size_t start, int whole)
```

Shared body of the two entry points.

### `cljn_regex_find`

**c function** · `extern` · [lines 433–438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L433-L438)

```c
Value cljn_regex_find(Value prog, Value input, Value start)
```

Search string `input` for the leftmost-first match of program `prog`,
starting at byte offset `start` (a fixnum at a code-point boundary).

Accepts: a T_BYTES program of cljn_regex_compile and a T_STR; other types and
a negative start are fatal (the compiled core checks first).
Returns: nil, or a new vector `[start end g0 g1 ...]` (see rxm_result).
GC: inputs need not be rooted by the caller. Never throws.

### `cljn_regex_matches`

**c function** · `extern` · [lines 446–448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L446-L448)

```c
Value cljn_regex_matches(Value prog, Value input)
```

Match program `prog` against the whole of string `input`, as
java.util.regex.Matcher.matches.

Accepts and returns as cljn_regex_find, with `end` equal to the input length.

### `rxm_offset_ok`

**c function** · `static` · [lines 451–453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L451-L453)

```c
static int rxm_offset_ok(const Str *s, Value v)
```

Whether `v` is a fixnum byte offset within [0, len] of `s`.

### `cljn_regex_slice`

**c function** · `extern` · [lines 465–475](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L465-L475)

```c
Value cljn_regex_slice(Value input, Value from, Value to)
```

The substring of string `input` between byte offsets `from` and `to` (nil:
the end), both cursors from cljn_regex_find or cljn_regex_next, so they lie
on code-point boundaries.

Accepts: a T_STR and fixnum offsets with from <= to <= length; anything else
is fatal (the compiled core only passes engine cursors).
Returns: a new string. GC: `input` need not be rooted; it is read before the
single allocation. Never throws. Complexity: O(to - from).

### `cljn_regex_next`

**c function** · `extern` · [lines 485–496](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/99_regex_match.c#L485-L496)

```c
Value cljn_regex_next(Value input, Value pos)
```

The byte offset after the code point at cursor `pos` of string `input`, or nil
at the end: where a search resumes after an empty match, as Matcher.find
moves one character past it.

Accepts: a T_STR and a fixnum cursor within the string; anything else is
fatal. Returns a fixnum or nil without allocating. Never throws.
