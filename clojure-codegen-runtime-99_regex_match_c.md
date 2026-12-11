# `src/compiler/clojure-codegen/runtime/99_regex_match.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [99_regex_match.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c) · **Language:** C · **Lines:** 497 · **Functions:** 28 (28 documented)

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

## At a glance

- **Defines:** 28 c function, 4 struct
- **Entry points** (public or exported): `cljn_regex_find`, `cljn_regex_matches`, `cljn_regex_slice`, `cljn_regex_next`
- **Used by:** [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (4)
- **Depends on:** [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) (17), [10_gc.c](clojure-codegen-runtime-10_gc_c) (11), [00_types.c](clojure-codegen-runtime-00_types_c) (8), [85_writers.c](clojure-codegen-runtime-85_writers_c) (3), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (2), [30_vector.c](clojure-codegen-runtime-30_vector_c) (1), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (1)
- **Exercised by tests in:** [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) (7)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L34) | struct | `RxVm` | A decoded program and its input. |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L46) | struct | `RxList` | A thread list: consuming `pcs[0..n)` in preference order, `index` for membership, the slots of each thread at `caps[k * nslots]`, and the `stamp` that marks th… |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L55) | struct | `RxJob` | A pending exploration of `pc`, or the restoring of slot `slot` to `old`. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L61) | struct | `RxScratch` | Scratch memory of one match: two lists, the job stack, working slots, the visited closure states `seen[pc * (depth + 1) + active]` (list stamps), the stamp `cl… |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L73) | c function | `rxm_cp_at` | The code point at byte `pos`, its byte length in `*n`, or -1 at the end. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L82) | c function | `rxm_cp_before` | The code point ending at byte `pos`, or -1 at the start. |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L95) | c function | `rxm_final_terminator` | Whether the input from `pos` is exactly one line terminator (or `\r\n`). |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L108) | c function | `rxm_inside_crlf` | Whether `pos` lies between the `\r` and `\n` of a `\r\n` pair. |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L113) | c function | `rxm_assert` | Evaluates assertion `kind` at byte `pos`, with Java's line rules. |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L131) | c function | `rxm_class` | Whether class instruction `inst` contains `cp`, folding ASCII case under `i`. |
| [145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L145) | c function | `rxm_accepts` | Whether consuming instruction `inst` accepts code point `cp` (-1: the end). |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L159) | c function | `rxm_consumes` | Whether `op` consumes input or ends the match, i.e. |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L165) | c function | `rxm_push_thread` | Appends the consuming thread at `pc` with slots `s->work` to `l`, unless a preferred thread already holds `pc`. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L179) | c function | `rxm_seen` | Whether closure state (`pc`, `s->active`) was already visited while filling `l`; marks it otherwise. |
| [192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L192) | c function | `rxm_is_register` | Whether `slot` is a loop register, whose value at `pos` counts in `active`. |
| [197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L197) | c function | `rxm_write` | Writes `value` to `slot`, keeping `s->active` in step, without a restore. |
| [206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L206) | c function | `rxm_set` | Writes `value` to `slot` and pushes the job that restores the old value. |
| [215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L215) | c function | `rxm_follow` | Follows one non-consuming instruction at `pc` for the thread in `s->work`; returns the next pc to explore in the same thread, or -1 when it stops. |
| [242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L242) | c function | `rxm_add` | Adds the thread at `pc0` with slots `s->work` and every thread its epsilon moves reach to list `l`, in preference order. |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L267) | c function | `rxm_reset_list` | Empties `l` for a new step with a fresh stamp; on wraparound of the clock, clears every visited mark first. |
| [277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L277) | c function | `rxm_scratch_init` | Allocates the scratch memory of a program; returns 0 on failure. |
| [298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L298) | c function | `rxm_scratch_free` | Frees the scratch memory of `rxm_scratch_init`, also after a failure. |
| [313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L313) | c function | `rxm_step` | Advances every thread of `from` over the code point at `pos` into `to`. |
| [334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L334) | c function | `rxm_run` | Runs the program from byte `start`: a search when `whole` is 0, else a match of the whole input. |
| [364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L364) | c function | `rxm_vm` | Decodes program `prog` (fatal unless a program of cljn_regex_compile) over string `input` into `vm`. |
| [386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L386) | c function | `rxm_result` | The result vector `[start end g0 g1 ...]` of a match: `start` and `end` are the byte offsets of group 0, each group a new substring or nil. |
| [402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L402) | c function | `rxm_exec` | Shared body of the two entry points. |
| [433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L433) | c function | `cljn_regex_find` | Search string `input` for the leftmost-first match of program `prog`, starting at byte offset `start` (a fixnum at a code-point boundary). |
| [446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L446) | c function | `cljn_regex_matches` | Match program `prog` against the whole of string `input`, as java.util.regex.Matcher.matches. |
| [451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L451) | c function | `rxm_offset_ok` | Whether `v` is a fixnum byte offset within [0, len] of `s`. |
| [465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L465) | c function | `cljn_regex_slice` | The substring of string `input` between byte offsets `from` and `to` (nil: the end), both cursors from cljn_regex_find or cljn_regex_next, so they lie on code-… |
| [485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L485) | c function | `cljn_regex_next` | The byte offset after the code point at cursor `pos` of string `input`, or nil at the end: where a search resumes after an empty match, as Matcher.find moves o… |

## Items

### `RxVm`

**struct** · [lines 34–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L34-L41)

```c
typedef struct { … } RxVm;
```

A decoded program and its input.

**Used by** (20): `rxm_cp_at` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L73)), `rxm_cp_before` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L82)), `rxm_final_terminator` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L95)), `rxm_inside_crlf` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L108)), `rxm_assert` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L113)), `rxm_class` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L131)), `rxm_accepts` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L145)), `rxm_push_thread` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L165)), `rxm_seen` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L179)), `rxm_is_register` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L192)), `rxm_write` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L197)), `rxm_set` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L206)) and 8 more  
**Calls** (3): [`RxHeader`](clojure-codegen-runtime-99_regex_syntax_c), [`RxInst`](clojure-codegen-runtime-99_regex_syntax_c), [`RxRange`](clojure-codegen-runtime-99_regex_syntax_c)  

### `RxList`

**struct** · [lines 46–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L46-L52)

```c
typedef struct { … } RxList;
```

A thread list: consuming `pcs[0..n)` in preference order, `index` for
membership, the slots of each thread at `caps[k * nslots]`, and the `stamp`
that marks the closure states visited while filling it.

**Used by** (7): `RxScratch` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L62)), `rxm_push_thread` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L165)), `rxm_seen` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L179)), `rxm_add` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L242)), `rxm_reset_list` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L267)), `rxm_step` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L313)), `rxm_run` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L336))  

### `RxJob`

**struct** · [lines 55–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L55)

```c
typedef struct { … } RxJob;
```

A pending exploration of `pc`, or the restoring of slot `slot` to `old`.

**Used by** (5): `RxScratch` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L63)), `rxm_set` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L208)), `rxm_follow` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L221)), `rxm_add` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L245)), `rxm_scratch_init` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L291))  

### `RxScratch`

**struct** · [lines 61–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L61-L70)

```c
typedef struct { … } RxScratch;
```

Scratch memory of one match: two lists, the job stack, working slots, the
visited closure states `seen[pc * (depth + 1) + active]` (list stamps), the
stamp `clock`, and `active`, the loop iterations begun at the current
position on the explored path.

**Used by** (12): `rxm_push_thread` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L165)), `rxm_seen` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L179)), `rxm_write` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L197)), `rxm_set` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L206)), `rxm_follow` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L215)), `rxm_add` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L242)), `rxm_reset_list` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L267)), `rxm_scratch_init` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L277)), `rxm_scratch_free` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L298)), `rxm_step` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L313)), `rxm_run` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L334)), `rxm_exec` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L404))  
**Calls** (2): [`RxJob`](clojure-codegen-runtime-99_regex_match_c), [`RxList`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_cp_at`

**c function** · `static` · [lines 73–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L73-L79)

```c
static int64_t rxm_cp_at(const RxVm *vm, size_t pos, int *n)
```

The code point at byte `pos`, its byte length in `*n`, or -1 at the end.

**Used by** (4): `rxm_final_terminator` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L97)), `rxm_assert` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L115)), `rxm_step` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L315)), `rxm_run` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L357))  
**Calls** (2): [`utf8_decode`](clojure-codegen-runtime-85_writers_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_cp_before`

**c function** · `static` · [lines 82–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L82-L92)

```c
static int64_t rxm_cp_before(const RxVm *vm, size_t pos)
```

The code point ending at byte `pos`, or -1 at the start.

**Used by** (1): `rxm_assert` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L116))  
**Calls** (2): [`utf8_decode`](clojure-codegen-runtime-85_writers_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_final_terminator`

**c function** · `static` · [lines 95–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L95-L105)

```c
static int rxm_final_terminator(const RxVm *vm, size_t pos)
```

Whether the input from `pos` is exactly one line terminator (or `\r\n`).

**Used by** (1): `rxm_assert` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L121))  
**Calls** (3): [`RxVm`](clojure-codegen-runtime-99_regex_match_c), [`rxm_cp_at`](clojure-codegen-runtime-99_regex_match_c), [`rx_line_terminator`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxm_inside_crlf`

**c function** · `static` · [lines 108–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L108-L110)

```c
static int rxm_inside_crlf(const RxVm *vm, size_t pos)
```

Whether `pos` lies between the `\r` and `\n` of a `\r\n` pair.

**Used by** (1): `rxm_assert` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L121))  
**Calls** (1): [`RxVm`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_assert`

**c function** · `static` · [lines 113–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L113-L128)

```c
static int rxm_assert(const RxVm *vm, int kind, size_t pos)
```

Evaluates assertion `kind` at byte `pos`, with Java's line rules.

**Used by** (1): `rxm_follow` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L233))  
**Calls** (7): [`RxVm`](clojure-codegen-runtime-99_regex_match_c), [`rxm_cp_at`](clojure-codegen-runtime-99_regex_match_c), [`rxm_cp_before`](clojure-codegen-runtime-99_regex_match_c), [`rxm_final_terminator`](clojure-codegen-runtime-99_regex_match_c), [`rxm_inside_crlf`](clojure-codegen-runtime-99_regex_match_c), [`rx_line_terminator`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_word`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxm_class`

**c function** · `static` · [lines 131–142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L131-L142)

```c
static int rxm_class(const RxVm *vm, const RxInst *inst, int64_t cp)
```

Whether class instruction `inst` contains `cp`, folding ASCII case under `i`.

**Used by** (1): `rxm_accepts` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L153))  
**Calls** (4): [`RxVm`](clojure-codegen-runtime-99_regex_match_c), [`RxInst`](clojure-codegen-runtime-99_regex_syntax_c), [`RxRange`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_fold`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxm_accepts`

**c function** · `static` · [lines 145–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L145-L156)

```c
static int rxm_accepts(const RxVm *vm, const RxInst *inst, int64_t cp)
```

Whether consuming instruction `inst` accepts code point `cp` (-1: the end).

**Used by** (1): `rxm_step` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L324))  
**Calls** (5): [`RxVm`](clojure-codegen-runtime-99_regex_match_c), [`rxm_class`](clojure-codegen-runtime-99_regex_match_c), [`RxInst`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_fold`](clojure-codegen-runtime-99_regex_syntax_c), [`rx_line_terminator`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxm_consumes`

**c function** · `static` · [lines 159–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L159-L161)

```c
static int rxm_consumes(uint8_t op)
```

Whether `op` consumes input or ends the match, i.e. is kept in a list.

**Used by** (1): `rxm_add` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L253))  

### `rxm_push_thread`

**c function** · `static` · [lines 165–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L165-L174)

```c
static void rxm_push_thread(const RxVm *vm, const RxScratch *s, RxList *l, int32_t pc)
```

Appends the consuming thread at `pc` with slots `s->work` to `l`, unless a
preferred thread already holds `pc`.

**Used by** (1): `rxm_add` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L254))  
**Calls** (3): [`RxList`](clojure-codegen-runtime-99_regex_match_c), [`RxScratch`](clojure-codegen-runtime-99_regex_match_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_seen`

**c function** · `static` · [lines 179–189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L179-L189)

```c
static int rxm_seen(const RxVm *vm, RxScratch *s, const RxList *l, int32_t pc)
```

Whether closure state (`pc`, `s->active`) was already visited while filling
`l`; marks it otherwise. INVARIANT: `active` never exceeds the header's
depth (only enclosing MARK/CHECK loops can have begun here).

**Used by** (1): `rxm_add` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L257))  
**Calls** (4): [`die`](clojure-codegen-runtime-10_gc_c), [`RxList`](clojure-codegen-runtime-99_regex_match_c), [`RxScratch`](clojure-codegen-runtime-99_regex_match_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_is_register`

**c function** · `static` · [lines 192–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L192-L194)

```c
static int rxm_is_register(const RxVm *vm, int32_t slot)
```

Whether `slot` is a loop register, whose value at `pos` counts in `active`.

**Used by** (1): `rxm_write` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L198))  
**Calls** (1): [`RxVm`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_write`

**c function** · `static` · [lines 197–203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L197-L203)

```c
static void rxm_write(const RxVm *vm, RxScratch *s, int32_t slot, int64_t value, size_t pos)
```

Writes `value` to `slot`, keeping `s->active` in step, without a restore.

**Used by** (2): `rxm_set` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L209)), `rxm_add` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L249))  
**Calls** (3): [`RxScratch`](clojure-codegen-runtime-99_regex_match_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c), [`rxm_is_register`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_set`

**c function** · `static` · [lines 206–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L206-L210)

```c
static void rxm_set(const RxVm *vm, RxScratch *s, size_t *top, int32_t slot, int64_t value,
                    size_t pos)
```

Writes `value` to `slot` and pushes the job that restores the old value.

**Used by** (1): `rxm_follow` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L225))  
**Calls** (4): [`RxJob`](clojure-codegen-runtime-99_regex_match_c), [`RxScratch`](clojure-codegen-runtime-99_regex_match_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c), [`rxm_write`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_follow`

**c function** · `static` · [lines 215–236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L215-L236)

```c
static int32_t rxm_follow(const RxVm *vm, RxScratch *s, size_t *top, int32_t pc, size_t pos)
```

Follows one non-consuming instruction at `pc` for the thread in `s->work`;
returns the next pc to explore in the same thread, or -1 when it stops. An
empty iteration's CHECK clears its register as it leaves the loop.

**Used by** (1): `rxm_add` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L260))  
**Calls** (6): [`RxJob`](clojure-codegen-runtime-99_regex_match_c), [`RxScratch`](clojure-codegen-runtime-99_regex_match_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c), [`rxm_assert`](clojure-codegen-runtime-99_regex_match_c), [`rxm_set`](clojure-codegen-runtime-99_regex_match_c), [`RxInst`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxm_add`

**c function** · `static` · [lines 242–263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L242-L263)

```c
static void rxm_add(const RxVm *vm, RxScratch *s, RxList *l, int32_t pc0, size_t pos)
```

Adds the thread at `pc0` with slots `s->work` and every thread its epsilon
moves reach to list `l`, in preference order. `s->work` is restored on return.
INVARIANT: every job but the first is pushed by a newly visited closure state,
so the stack holds at most `nseen + 1` jobs.

**Used by** (2): `rxm_step` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L326)), `rxm_run` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L344))  
**Calls** (9): [`RxJob`](clojure-codegen-runtime-99_regex_match_c), [`RxList`](clojure-codegen-runtime-99_regex_match_c), [`RxScratch`](clojure-codegen-runtime-99_regex_match_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c), [`rxm_consumes`](clojure-codegen-runtime-99_regex_match_c), [`rxm_follow`](clojure-codegen-runtime-99_regex_match_c), [`rxm_push_thread`](clojure-codegen-runtime-99_regex_match_c), [`rxm_seen`](clojure-codegen-runtime-99_regex_match_c), [`rxm_write`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_reset_list`

**c function** · `static` · [lines 267–274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L267-L274)

```c
static void rxm_reset_list(RxScratch *s, RxList *l)
```

Empties `l` for a new step with a fresh stamp; on wraparound of the clock,
clears every visited mark first.

**Used by** (2): `rxm_step` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L316)), `rxm_run` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L338))  
**Calls** (2): [`RxList`](clojure-codegen-runtime-99_regex_match_c), [`RxScratch`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_scratch_init`

**c function** · `static` · [lines 277–295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L277-L295)

```c
static int rxm_scratch_init(const RxVm *vm, RxScratch *s)
```

Allocates the scratch memory of a program; returns 0 on failure.

**Used by** (1): `rxm_exec` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L409))  
**Calls** (3): [`RxJob`](clojure-codegen-runtime-99_regex_match_c), [`RxScratch`](clojure-codegen-runtime-99_regex_match_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_scratch_free`

**c function** · `static` · [lines 298–308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L298-L308)

```c
static void rxm_scratch_free(RxScratch *s)
```

Frees the scratch memory of `rxm_scratch_init`, also after a failure.

**Used by** (1): `rxm_exec` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L417))  
**Calls** (1): [`RxScratch`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_step`

**c function** · `static` · [lines 313–330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L313-L330)

```c
static int rxm_step(const RxVm *vm, RxScratch *s, RxList *from, RxList *to, size_t pos, int whole)
```

Advances every thread of `from` over the code point at `pos` into `to`.
Returns 1 when a MATCH was taken (its slots in `s->best`); less preferred
threads are then dropped. With `whole`, a MATCH counts only at the end.

**Used by** (1): `rxm_run` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L349))  
**Calls** (8): [`RxList`](clojure-codegen-runtime-99_regex_match_c), [`RxScratch`](clojure-codegen-runtime-99_regex_match_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c), [`rxm_accepts`](clojure-codegen-runtime-99_regex_match_c), [`rxm_add`](clojure-codegen-runtime-99_regex_match_c), [`rxm_cp_at`](clojure-codegen-runtime-99_regex_match_c), [`rxm_reset_list`](clojure-codegen-runtime-99_regex_match_c), [`RxInst`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxm_run`

**c function** · `static` · [lines 334–360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L334-L360)

```c
static int rxm_run(const RxVm *vm, RxScratch *s, size_t start, int whole)
```

Runs the program from byte `start`: a search when `whole` is 0, else a match
of the whole input. Returns 1 with the slots in `s->best`, else 0.

**Used by** (1): `rxm_exec` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L410))  
**Calls** (7): [`RxList`](clojure-codegen-runtime-99_regex_match_c), [`RxScratch`](clojure-codegen-runtime-99_regex_match_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c), [`rxm_add`](clojure-codegen-runtime-99_regex_match_c), [`rxm_cp_at`](clojure-codegen-runtime-99_regex_match_c), [`rxm_reset_list`](clojure-codegen-runtime-99_regex_match_c), [`rxm_step`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_vm`

**c function** · `static` · [lines 364–381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L364-L381)

```c
static void rxm_vm(RxVm *vm, Value prog, Value input)
```

Decodes program `prog` (fatal unless a program of cljn_regex_compile) over
string `input` into `vm`.

**Used by** (1): `rxm_exec` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L405))  
**Calls** (8): [`Bytes`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c), [`RxHeader`](clojure-codegen-runtime-99_regex_syntax_c), [`RxInst`](clojure-codegen-runtime-99_regex_syntax_c), [`RxRange`](clojure-codegen-runtime-99_regex_syntax_c)  

### `rxm_result`

**c function** · `static` · [lines 386–399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L386-L399)

```c
static Value rxm_result(const RxVm *vm, const int64_t *slots, Value input)
```

The result vector `[start end g0 g1 ...]` of a match: `start` and `end` are
the byte offsets of group 0, each group a new substring or nil. GC: caller
roots `input`.

**Used by** (1): `rxm_exec` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L414))  
**Calls** (5): [`Str`](clojure-codegen-runtime-00_types_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_conj`](clojure-codegen-runtime-60_records_and_dispatch_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c)  

### `rxm_exec`

**c function** · `static` · [lines 402–422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L402-L422)

```c
static Value rxm_exec(Value prog, Value input, size_t start, int whole)
```

Shared body of the two entry points.

**Used by** (2): `cljn_regex_find` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L437](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L437)), `cljn_regex_matches` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L447](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L447))  
**Calls** (10): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`RxScratch`](clojure-codegen-runtime-99_regex_match_c), [`RxVm`](clojure-codegen-runtime-99_regex_match_c), [`rxm_result`](clojure-codegen-runtime-99_regex_match_c), [`rxm_run`](clojure-codegen-runtime-99_regex_match_c), [`rxm_scratch_free`](clojure-codegen-runtime-99_regex_match_c), [`rxm_scratch_init`](clojure-codegen-runtime-99_regex_match_c), [`rxm_vm`](clojure-codegen-runtime-99_regex_match_c)  

### `cljn_regex_find`

**c function** · `extern` · [lines 433–438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L433-L438)

```c
Value cljn_regex_find(Value prog, Value input, Value start)
```

Search string `input` for the leftmost-first match of program `prog`,
starting at byte offset `start` (a fixnum at a code-point boundary).

Accepts: a T_BYTES program of cljn_regex_compile and a T_STR; other types and
a negative start are fatal (the compiled core checks first).
Returns: nil, or a new vector `[start end g0 g1 ...]` (see rxm_result).
GC: inputs need not be rooted by the caller. Never throws.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L453))  
**Calls** (3): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`rxm_exec`](clojure-codegen-runtime-99_regex_match_c)  
**Exercised by tests** (3): `test_matches_agree_with_the_jvm` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L178)), `test_find_starts_at_the_given_offset_and_reports_the_end` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L194)), `test_prefixes_compile_or_fail_cleanly` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L244))  

### `cljn_regex_matches`

**c function** · `extern` · [lines 446–448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L446-L448)

```c
Value cljn_regex_matches(Value prog, Value input)
```

Match program `prog` against the whole of string `input`, as
java.util.regex.Matcher.matches.

Accepts and returns as cljn_regex_find, with `end` equal to the input length.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L454))  
**Calls** (1): [`rxm_exec`](clojure-codegen-runtime-99_regex_match_c)  
**Exercised by tests** (2): `test_matches_agree_with_the_jvm` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L179)), `test_prefixes_compile_or_fail_cleanly` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L245))  

### `rxm_offset_ok`

**c function** · `static` · [lines 451–453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L451-L453)

```c
static int rxm_offset_ok(const Str *s, Value v)
```

Whether `v` is a fixnum byte offset within [0, len] of `s`.

**Used by** (2): `cljn_regex_slice` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L471)), `cljn_regex_next` in [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) ([L486](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L486))  
**Calls** (2): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c)  

### `cljn_regex_slice`

**c function** · `extern` · [lines 465–475](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L465-L475)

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

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L455](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L455))  
**Calls** (5): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`rxm_offset_ok`](clojure-codegen-runtime-99_regex_match_c)  
**Exercised by tests** (1): `test_cursors_slice_and_step_by_code_point` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L217))  

### `cljn_regex_next`

**c function** · `extern` · [lines 485–496](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/99_regex_match.c#L485-L496)

```c
Value cljn_regex_next(Value input, Value pos)
```

The byte offset after the code point at cursor `pos` of string `input`, or nil
at the end: where a search resumes after an empty match, as Matcher.find
moves one character past it.

Accepts: a T_STR and a fixnum cursor within the string; anything else is
fatal. Returns a fixnum or nil without allocating. Never throws.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L456))  
**Calls** (5): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`utf8_decode`](clojure-codegen-runtime-85_writers_c), [`rxm_offset_ok`](clojure-codegen-runtime-99_regex_match_c)  
**Exercised by tests** (1): `test_cursors_slice_and_step_by_code_point` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L213))
