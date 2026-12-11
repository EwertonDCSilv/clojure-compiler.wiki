# `src/compiler/clojure-codegen/runtime/10_gc.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [10_gc.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c) · **Language:** C · **Lines:** 408 · **Functions:** 28 (17 documented)

## Overview

Garbage collector and generated-code shadow stack.

The collector is a precise, non-moving, single-threaded mark/sweep collector.
Generated code reserves local slots and spills heap-capable temporaries into
`gc_stack`; the collector never scans the native machine stack.

ABI: generated code also accesses `gc_stack` and `gc_sp` directly.
GC: every heap-capable Value live across allocation must occupy a live slot.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L23) | c function | `cljn_gc_enter` | Reserve and clear `nslots` root slots, returning their untagged base index. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L32) | c function | `cljn_gc_leave` | Restore `gc_sp` to an untagged base previously returned by cljn_gc_enter. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L34) | c function | `cljn_gc_push` | Push one tagged Value root; exits fatally if the fixed stack is full. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L39) | c function | `cljn_gc_popn` | Remove an untagged number of temporary roots pushed by generated code. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L41) | c function | `cljn_gc_set` | Store a tagged Value in an absolute untagged shadow-stack slot. |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L62) | c function | `xalloc` | *undocumented* |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L67) | c function | `xrealloc` | *undocumented* |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L78) | c function | `gc_owned_alloc` | Allocate `n` bytes for a payload owned by a collectable object (string, symbol or keyword text; byte-array data) and charge them to the byte budget. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L83) | c function | `gc_budget_spent` | Pure policy: whether the counts since the last collection spend a budget. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L86) | c function | `die` | *undocumented* |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L87) | c function | `obj_type` | *undocumented* |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L102) | c function | `slab_bump` | *undocumented* |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L116) | c function | `gc_init_env` | *undocumented* |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L122) | c function | `maybe_gc` | *undocumented* |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L132) | c function | `gc_collect_at_phase_boundary` | Collect now, whatever budget remains, at a phase boundary such as the end of program startup (#577). |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L138) | c function | `obj_alloc` | *undocumented* |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L170) | c function | `str_text_inline` | Whether `s` keeps its text inside the object rather than in an owned buffer. |
| [178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L178) | c function | `str_obj_alloc` | Allocate a T_STR, T_SYM or T_KW object with room for `len` bytes of text, which the caller fills. |
| [191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L191) | c function | `gc_mark` | *undocumented* |
| [275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L275) | c function | `gc_type_needs_finalizer` | Whether a dead object of `type` needs gc_finalize before reuse. |
| [283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L283) | c function | `gc_finalize` | Release what a dead object owns outside the heap: an out-of-line text buffer, a writer buffer or FILE*, a byte array, a JNI reference or server descriptors. |
| [316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L316) | c function | `gc_sweep` | *undocumented* |
| [347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L347) | c function | `cljn_const_register` | Store `v` in the permanent constant cache at raw index `id`. |
| [355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L355) | c function | `gc_mark_consts` | Mark the registered constants. |
| [377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L377) | c function | `cljn_global_set` | Store `v` in global slot `idx` (raw index) and return it. |
| [384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L384) | c function | `cljn_global_get` | Read global slot `idx` (raw index). |
| [385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L385) | c function | `gc_mark_globals` | *undocumented* |
| [394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L394) | c function | `gc_collect` | static void gc_mark_print_hook(void);   /* fwd |

## Items

### `cljn_gc_enter`

**c function** · `extern` · [lines 23–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L23-L30)

```c
Value cljn_gc_enter(Value nslots)
```

Reserve and clear `nslots` root slots, returning their untagged base index.

ABI: `nslots` and the return value are raw counts carried in Value-sized
registers, not tagged fixnums. Exits fatally on shadow-stack overflow.
GC: clearing to NIL prevents stale pointers from becoming conservative roots.

### `cljn_gc_leave`

**c function** · `extern` · [lines 32–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L32)

```c
void cljn_gc_leave(Value base)
```

Restore `gc_sp` to an untagged base previously returned by cljn_gc_enter.

### `cljn_gc_push`

**c function** · `extern` · [lines 34–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L34-L37)

```c
void cljn_gc_push(Value v)
```

Push one tagged Value root; exits fatally if the fixed stack is full.

### `cljn_gc_popn`

**c function** · `extern` · [lines 39–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L39)

```c
void cljn_gc_popn(Value n)
```

Remove an untagged number of temporary roots pushed by generated code.

### `cljn_gc_set`

**c function** · `extern` · [lines 41–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L41)

```c
void cljn_gc_set(Value idx, Value v)
```

Store a tagged Value in an absolute untagged shadow-stack slot.

### `xalloc`

**c function** · `static` · [lines 62–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L62-L66)

```c
static void *xalloc(size_t n)
```

*undocumented.*

### `xrealloc`

**c function** · `static` · [lines 67–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L67-L71)

```c
static void *xrealloc(void *old, size_t n)
```

*undocumented.*

### `gc_owned_alloc`

**c function** · `static` · [lines 78–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L78-L81)

```c
static void *gc_owned_alloc(size_t n)
```

Allocate `n` bytes for a payload owned by a collectable object (string,
symbol or keyword text; byte-array data) and charge them to the byte budget.
Ownership: the owner's gc_sweep branch frees the buffer. Fatal on OOM.
GC: does not collect; the charge is checked at the next allocation safepoint.

### `gc_budget_spent`

**c function** · `static` · [lines 83–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L83-L85)

```c
static int gc_budget_spent(size_t objects, size_t bytes)
```

Pure policy: whether the counts since the last collection spend a budget.

### `die`

**c function** · `static` · [lines 86–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L86)

```c
static void die(const char *m)
```

*undocumented.*

### `obj_type`

**c function** · `static` · [lines 87–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L87)

```c
static int obj_type(Value v)
```

*undocumented.*

### `slab_bump`

**c function** · `static` · [lines 102–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L102-L114)

```c
static void *slab_bump(size_t n)
```

*undocumented.*

### `gc_init_env`

**c function** · `static` · [lines 116–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L116-L121)

```c
static void gc_init_env(void)
```

*undocumented.*

### `maybe_gc`

**c function** · `static` · [lines 122–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L122-L126)

```c
static void maybe_gc(void)
```

*undocumented.*

### `gc_collect_at_phase_boundary`

**c function** · `static` · [lines 132–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L132-L136)

```c
static void gc_collect_at_phase_boundary(void)
```

Collect now, whatever budget remains, at a phase boundary such as the end of
program startup (#577). Skipped when the collector is off or a no-GC region is
active. GC: a safepoint like any allocation; callers keep live values rooted.

### `obj_alloc`

**c function** · `static` · [lines 138–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L138-L164)

```c
static Obj *obj_alloc(size_t size, int type)
```

*undocumented.*

### `str_text_inline`

**c function** · `static` · [lines 170–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L170)

```c
static int str_text_inline(const Str *s)
```

Whether `s` keeps its text inside the object rather than in an owned buffer.

### `str_obj_alloc`

**c function** · `static` · [lines 178–189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L178-L189)

```c
static Str *str_obj_alloc(int type, size_t len)
```

Allocate a T_STR, T_SYM or T_KW object with room for `len` bytes of text,
which the caller fills. Text up to STR_INLINE_MAX bytes lives in the object;
longer text gets an owned buffer charged to the byte budget. Fatal on OOM.
GC: a safepoint like obj_alloc; the text is uninitialized and the object is
unrooted on return.

### `gc_mark`

**c function** · `static` · [lines 191–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L191-L266)

```c
static void gc_mark(Value v)
```

*undocumented.*

### `gc_type_needs_finalizer`

**c function** · `static` · [lines 275–277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L275-L277)

```c
static int gc_type_needs_finalizer(int type)
```

Whether a dead object of `type` needs gc_finalize before reuse. Pure.

### `gc_finalize`

**c function** · `static` · [lines 283–314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L283-L314)

```c
static void gc_finalize(Obj *o)
```

Release what a dead object owns outside the heap: an out-of-line text buffer,
a writer buffer or FILE*, a byte array, a JNI reference or server descriptors.
Ownership: called once by gc_sweep, before the object returns to a free list.

### `gc_sweep`

**c function** · `static` · [lines 316–334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L316-L334)

```c
static void gc_sweep(void)
```

*undocumented.*

### `cljn_const_register`

**c function** · `extern` · [lines 347–351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L347-L351)

```c
void cljn_const_register(Value id, Value v)
```

Store `v` in the permanent constant cache at raw index `id`.

ABI: CONST_MAX must match CONST_CACHE_MAX in clojure-codegen/src/constants.rs.
GC: does not allocate; the value becomes a root at the next collection.

### `gc_mark_consts`

**c function** · `static` · [lines 355–362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L355-L362)

```c
static void gc_mark_consts(void)
```

Mark the registered constants. Slot ids are reserved at compile time by every
site of the program, so the range is sparse: empty slots are skipped inline
instead of calling gc_mark for each (#480). Marking stays in slot order.

### `cljn_global_set`

**c function** · `extern` · [lines 377–382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L377-L382)

```c
Value cljn_global_set(Value idx, Value v)
```

Store `v` in global slot `idx` (raw index) and return it.

ABI: GLOBALS_MAX must match GLOBALS_MAX in clojure-codegen/src/lib.rs; idx is a
raw index, not a tagged fixnum.
GC: does not allocate; `v` becomes a permanent root at the next collection.

### `cljn_global_get`

**c function** · `extern` · [lines 384–384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L384)

```c
Value cljn_global_get(Value idx)
```

Read global slot `idx` (raw index).

### `gc_mark_globals`

**c function** · `static` · [lines 385–387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L385-L387)

```c
static void gc_mark_globals(void)
```

*undocumented.*

### `gc_collect`

**c function** · `static` · [lines 394–407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L394-L407)

```c
static void gc_collect(void)
```

static void gc_mark_print_hook(void);   /* fwd
