# `src/compiler/clojure-codegen/runtime/20_values_and_functions.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [20_values_and_functions.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c) · **Language:** C · **Lines:** 371 · **Functions:** 26 (26 documented)

## Overview

Scalar constructors, cons cells, first-class functions, and call ABI.

ABI: callable entries receive `(self, argc, argv)` and return a tagged Value.
Counts and indices passed to helpers are raw machine integers unless stated.
GC: generated callers root heap-capable arguments before allocating helpers.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L11) | c function | `cljn_str_from` | Allocate and copy `len` raw UTF-8 bytes into a runtime string. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L19) | c function | `cljn_empty` | Return the immediate empty-list sentinel; does not allocate. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L26) | c function | `cons_tail_needs_seq` | Whether `t` is a seqable collection that `cons` must turn into a seq (#287). |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L39) | c function | `cons_seq_of` | The seq of a vector, set, sorted collection, string (#216) or map or record (#316) `coll` as cons cells, or EMPTY. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L58) | c function | `cljn_cons` | Allocate a cons cell from already-rooted head and tail Values. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L72) | c function | `cljn_make_fn` | Allocate a function object with raw code/arity/count and NIL capture slots. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L82) | c function | `cljn_fn_set_free` | Store captured Value `v` at raw index `i`; does not allocate. |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L84) | c function | `cljn_fn_free` | Return a captured Value from raw index `i`; does not allocate. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L86) | c function | `cljn_fn_code` | Return the raw native entry address carried by a function object. |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L93) | c function | `lookup_check_arity` | Exit through the fatal path unless a key or collection call passes 1 to `max` arguments, as the JVM's IFn implementations accept. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L108) | c function | `lookup_invoke` | Entry of a callable wrapper (#317), with the uniform (self, argc, argv) convention: calls the target in freev[0] as Clojure's IFn does. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L129) | c function | `lookup_callable` | Whether `f` is a keyword, symbol, map, set or vector, the non-function values the JVM can call (records are not callable there either). |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L147) | c function | `cljn_as_fn` | Return the function object that calls `f`: `f` itself when it is one, or a fresh wrapper whose entry is lookup_invoke for a keyword, symbol, map, set or vector… |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L160) | c function | `cljn_argv` | Return a raw pointer to `argc` arguments at the shadow-stack top. |
| [164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L164) | c function | `cljn_check_arity` | Validate exact raw argument count; emits a Portuguese fatal diagnostic. |
| [172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L172) | c function | `cljn_check_arity_min` | Validate minimum raw argument count; emits a Portuguese fatal diagnostic. |
| [181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L181) | c function | `cljn_collect_rest` | Materialize argv[nfixed..argc) as a list for a rest parameter, or nil when there are no rest arguments, as on the JVM (#275). |
| [200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L200) | c function | `cljn_spread_args` | static int64_t tn_push_spread(Value node, int entries); /* fwd (spread sobre sorted) |
| [254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L254) | c function | `sym_from_parts` | Allocate a symbol whose text is `ns` + "/" + `name`, or `name` when `ns_len` is 0. |
| [272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L272) | c function | `cljn_sym` | Allocate a symbol from `len` raw UTF-8 bytes of its `ns/name` text. |
| [285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L285) | struct | `KwTable` | *undocumented* |
| [296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L296) | c function | `kw_intern_find` | The live keyword whose text is `p[0..len)`, or 0 when none exists. |
| [309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L309) | c function | `kw_table_place` | Put `k`, whose text is absent, in the first NULL or tombstone slot of its probe. |
| [317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L317) | c function | `kw_table_rebuild` | Rebuild the table at a capacity sized for the live keywords plus room to grow, dropping tombstones. |
| [332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L332) | c function | `kw_intern_insert` | Add the new keyword `k`, whose text is absent from the table. |
| [343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L343) | c function | `kw_intern_sweep` | Tombstone the entries of keywords left unmarked by the current collection. |
| [361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L361) | c function | `cljn_kw` | Return the keyword whose text is the `len` raw UTF-8 bytes at `p`, creating and interning it on first use (#478). |

## Items

### `cljn_str_from`

**c function** · `extern` · [lines 11–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L11-L17)

```c
Value cljn_str_from(const char *p, long len)
```

Allocate and copy `len` raw UTF-8 bytes into a runtime string. O(len).

### `cljn_empty`

**c function** · `extern` · [lines 19–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L19)

```c
Value cljn_empty(void)
```

Return the immediate empty-list sentinel; does not allocate.

### `cons_tail_needs_seq`

**c function** · `static` · [lines 26–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L26-L30)

```c
static int cons_tail_needs_seq(Value t)
```

Whether `t` is a seqable collection that `cons` must turn into a seq (#287).

### `cons_seq_of`

**c function** · `static` · [lines 39–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L39-L50)

```c
static Value cons_seq_of(Value coll)
```

The seq of a vector, set, sorted collection, string (#216) or map or record
(#316) `coll` as cons cells, or EMPTY.

GC: `coll` must be rooted by the caller; the head is rooted while the rest is
materialized. Allocates O(n) cells (#287).

### `cljn_cons`

**c function** · `extern` · [lines 58–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L58-L69)

```c
Value cljn_cons(Value h, Value t)
```

Allocate a cons cell from already-rooted head and tail Values. O(1) for list,
nil or empty tails; a vector, set or sorted-collection tail is first turned
into its seq, as on the JVM, so traversal never stops at it (#287); so is a
string (its characters, #216) and a map or record (its entries, #316).

### `cljn_make_fn`

**c function** · `extern` · [lines 72–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L72-L80)

```c
Value cljn_make_fn(Value code, Value arity, Value nfree)
```

Allocate a function object with raw code/arity/count and NIL capture slots.

### `cljn_fn_set_free`

**c function** · `extern` · [lines 82–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L82)

```c
void cljn_fn_set_free(Value fn, Value i, Value v)
```

Store captured Value `v` at raw index `i`; does not allocate.

### `cljn_fn_free`

**c function** · `extern` · [lines 84–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L84)

```c
Value cljn_fn_free(Value fn, Value i)
```

Return a captured Value from raw index `i`; does not allocate.

### `cljn_fn_code`

**c function** · `extern` · [lines 86–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L86)

```c
Value cljn_fn_code(Value fn)
```

Return the raw native entry address carried by a function object.

### `lookup_check_arity`

**c function** · `static` · [lines 93–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L93-L99)

```c
static void lookup_check_arity(int64_t argc, int64_t max)
```

Exit through the fatal path unless a key or collection call passes 1 to `max`
arguments, as the JVM's IFn implementations accept.

### `lookup_invoke`

**c function** · `static` · [lines 108–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L108-L125)

```c
static Value lookup_invoke(Value self, int64_t argc, Value *argv)
```

Entry of a callable wrapper (#317), with the uniform (self, argc, argv)
convention: calls the target in freev[0] as Clojure's IFn does. A keyword or
symbol looks itself up in its argument and a map looks its argument up, both
with an optional not-found; a set returns the member or nil; a vector indexes
with `nth`, whose bounds error is fatal. Does not allocate; wrong arity is fatal.

### `lookup_callable`

**c function** · `static` · [lines 129–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L129-L136)

```c
static int lookup_callable(Value f)
```

Whether `f` is a keyword, symbol, map, set or vector, the non-function values
the JVM can call (records are not callable there either). Pure.

### `cljn_as_fn`

**c function** · `extern` · [lines 147–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L147-L157)

```c
Value cljn_as_fn(Value f)
```

Return the function object that calls `f`: `f` itself when it is one, or a
fresh wrapper whose entry is lookup_invoke for a keyword, symbol, map, set or
vector (#317). Other values exit through the fatal path.
GC: `f` must be rooted by the caller. The wrapper is not rooted: generated code
calls it before any further allocation, and lookup_invoke does not allocate.
ABI: counterpart `as_fn` in clojure-codegen/src/runtime_abi.rs; replaces the
former void check `cljn_check_fn`. O(1); allocates only for non-functions.

### `cljn_argv`

**c function** · `extern` · [lines 160–162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L160-L162)

```c
Value cljn_argv(Value argc)
```

Return a raw pointer to `argc` arguments at the shadow-stack top.

### `cljn_check_arity`

**c function** · `extern` · [lines 164–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L164-L170)

```c
void cljn_check_arity(Value argc, Value expected)
```

Validate exact raw argument count; emits a Portuguese fatal diagnostic.

### `cljn_check_arity_min`

**c function** · `extern` · [lines 172–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L172-L178)

```c
void cljn_check_arity_min(Value argc, Value minv)
```

Validate minimum raw argument count; emits a Portuguese fatal diagnostic.

### `cljn_collect_rest`

**c function** · `extern` · [lines 181–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L181-L195)

```c
Value cljn_collect_rest(Value argc, Value argv, Value nfixed)
```

Materialize argv[nfixed..argc) as a list for a rest parameter, or nil when
there are no rest arguments, as on the JVM (#275). O(argc).

### `cljn_spread_args`

**c function** · `extern` · [lines 200–222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L200-L222)

```c
Value cljn_spread_args(Value fixed_argc, Value coll)
```

static int64_t tn_push_spread(Value node, int entries); /* fwd (spread sobre sorted)

### `sym_from_parts`

**c function** · `static` · [lines 254–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L254-L265)

```c
static Value sym_from_parts(const char *ns, size_t ns_len, const char *name, size_t name_len)
```

Allocate a symbol whose text is `ns` + "/" + `name`, or `name` when `ns_len` is 0.

Inputs are raw byte ranges, not Values, so they need no rooting; the caller
keeps their owners alive. May allocate; allocation failure is fatal.
ABI: counterpart of cljn_sym for qualified construction. O(ns_len + name_len).

### `cljn_sym`

**c function** · `extern` · [lines 272–272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L272)

```c
Value cljn_sym(const char *p, long len)
```

Allocate a symbol from `len` raw UTF-8 bytes of its `ns/name` text. O(len).

ABI: counterpart `sym` in clojure-codegen/src/runtime_abi.rs (ptr, len).
GC: `p` points to static object data, so no Value input needs rooting.

### `KwTable`

**struct** · [lines 285–290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L285-L290)

```c
typedef struct
```

*undocumented.*

### `kw_intern_find`

**c function** · `static` · [lines 296–307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L296-L307)

```c
static Value kw_intern_find(const char *p, size_t len)
```

The live keyword whose text is `p[0..len)`, or 0 when none exists. Does not
allocate, so it serves lookups that must not create keywords. O(len) expected.

### `kw_table_place`

**c function** · `static` · [lines 309–314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L309-L314)

```c
static void kw_table_place(Str **slots, size_t cap, Str *k)
```

Put `k`, whose text is absent, in the first NULL or tombstone slot of its probe.

### `kw_table_rebuild`

**c function** · `static` · [lines 317–330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L317-L330)

```c
static void kw_table_rebuild(void)
```

Rebuild the table at a capacity sized for the live keywords plus room to grow,
dropping tombstones. The capacity can shrink after keywords die. Fatal on OOM.

### `kw_intern_insert`

**c function** · `static` · [lines 332–340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L332-L340)

```c
static void kw_intern_insert(Str *k)
```

Add the new keyword `k`, whose text is absent from the table. Does not collect.

### `kw_intern_sweep`

**c function** · `static` · [lines 343–351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L343-L351)

```c
static void kw_intern_sweep(void)
```

Tombstone the entries of keywords left unmarked by the current collection.
GC: called by gc_collect after marking and before gc_sweep frees them. O(cap).

### `cljn_kw`

**c function** · `extern` · [lines 361–370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L361-L370)

```c
Value cljn_kw(const char *p, long len)
```

Return the keyword whose text is the `len` raw UTF-8 bytes at `p`, creating
and interning it on first use (#478). Expected O(len).

ABI: counterpart `kw` in clojure-codegen/src/runtime_abi.rs (ptr, len).
GC: may collect before copying, so `p` must be static data or text of a rooted
object. Ownership: text up to STR_INLINE_MAX bytes lives in the keyword, longer
text in a buffer that gc_sweep frees with it (#223, #479).
