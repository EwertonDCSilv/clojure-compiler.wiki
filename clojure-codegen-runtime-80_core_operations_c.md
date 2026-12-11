# `src/compiler/clojure-codegen/runtime/80_core_operations.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [80_core_operations.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c) · **Language:** C · **Lines:** 671 · **Functions:** 64 (60 documented)

## Overview

Core arithmetic, equality, predicates, and sequence operations.

Numeric operations accept tagged fixnums, boxed doubles and immediate Bytes
(#461), which widen to the fixnum of the same value as Clojure widens a Byte
to long, and terminate with Portuguese diagnostics on type, divide-by-zero,
or range errors. Equality is structural
across compatible collection representations and does not allocate.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L10) | c function | `need_fix` | Core arithmetic, equality, predicates, and sequence operations. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L16) | c function | `mk_fix_checked` | Validate the fixnum range before retagging a raw machine integer. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L21) | c function | `mk_float` | Box an IEEE-754 double. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L27) | c function | `cljn_float_from_bits` | Reinterpret a raw 64-bit pattern as a double and box it (float literals). |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L34) | c function | `num_to_double` | Coerce a numeric Value to double; type errors are fatal. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L41) | c function | `cljn_add` | Add: fixnum fast path; otherwise promote to double. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L48) | c function | `cljn_sub` | Subtract: fixnum fast path; otherwise promote to double. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L55) | c function | `cljn_mul` | Multiply: fixnum fast path; otherwise promote to double. |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L62) | c function | `cljn_div` | Divide: exact fixnum quotient when divisible, otherwise a double. |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L76) | c function | `cljn_quot` | Return truncating fixnum quotient; divide-by-zero and overflow are fatal. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L78) | c function | `cljn_mod` | Return floored-modulus fixnum; divide-by-zero and type errors are fatal. |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L85) | c function | `cljn_inc` | Increment: fixnum fast path; otherwise promote to double. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L91) | c function | `cljn_dec` | Decrement: fixnum fast path; otherwise promote to double. |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L97) | c function | `b2v` | *undocumented* |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L99) | c function | `cljn_lt` | Return tagged boolean `a < b`; fixnum fast path, otherwise as doubles. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L101) | c function | `cljn_le` | Return tagged boolean `a <= b`. |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L103) | c function | `cljn_gt` | Return tagged boolean `a > b`. |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L105) | c function | `cljn_ge` | Return tagged boolean `a >= b`. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L109) | c function | `num_is_nan` | Whether `v` is a NaN double; any other Value, numeric or not, is not. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L122) | c function | `cljn_max2` | Greater of numbers `a` and `b`, as JVM `Numbers.max(Object, Object)` (#471): a NaN operand is returned (the first when both are), otherwise `a` when `a > b`, e… |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L133) | c function | `cljn_min2` | Lesser of numbers `a` and `b`, as JVM `Numbers.min(Object, Object)` (#471); the mirror of cljn_max2 with `<`. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L143) | c function | `is_seq` | *undocumented* |
| [144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L144) | c function | `seq_nth` | *undocumented* |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L150) | c function | `seq_len` | *undocumented* |
| [164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L164) | c function | `cljn_equal_raw` | Return raw structural equality for two Values. |
| [228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L228) | c function | `cljn_eq` | Return tagged boolean structural equality; see cljn_equal_raw. |
| [237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L237) | c function | `cljn_identical` | `(identical? |
| [240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L240) | c function | `cljn_char` | Convert a fixnum to a character, or return a character unchanged. |
| [249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L249) | c function | `cljn_int` | Convert to a fixnum: char code point, truncated float, Byte value, or fixnum unchanged. |
| [258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L258) | c function | `cljn_charp` | Return tagged boolean indicating whether `x` is an immediate character. |
| [260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L260) | c function | `cljn_double` | Coerce a number to a boxed double (fixnum or float). |
| [265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L265) | c function | `cljn_floatp` | Return tagged boolean indicating whether `x` is a boxed float. |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L267) | c function | `cljn_stringp` | Return tagged boolean indicating whether `x` is a string. |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L269) | c function | `cljn_intp` | `(integer? |
| [278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L278) | c function | `cljn_unchecked_byte` | `(unchecked-byte x)` (#461): the Byte holding the low 8 bits of the two's complement of `x`, a fixnum, Byte or double (truncated toward zero first, as the JVM… |
| [285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L285) | c function | `cljn_keywordp` | Return tagged boolean indicating whether `x` is a keyword. |
| [292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L292) | c function | `cljn_seqp` | `(seq? |
| [294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L294) | c function | `cljn_symbolp` | Return tagged boolean indicating whether `x` is a symbol. |
| [296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L296) | c function | `cljn_vectorp` | Return tagged boolean indicating whether `x` is a persistent or transient vector. |
| [298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L298) | c function | `cljn_mapp` | Return tagged boolean indicating whether `x` uses any native map representation. |
| [300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L300) | c function | `cljn_bytesp` | Return tagged boolean indicating whether `x` is an immutable byte sequence. |
| [310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L310) | c function | `cljn_bset` | Store the low 8 bits of fixnum `x` at fixnum index `i` of byte array `b` in place, for `aset` (#452), and return NIL. |
| [327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L327) | c function | `cljn_truthy` | Return raw C truthiness: only NIL and FALSEV are false. |
| [329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L329) | c function | `cljn_not` | Return tagged logical negation according to Clojure truthiness. |
| [331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L331) | c function | `cljn_nilp` | Return tagged boolean indicating exact NIL identity. |
| [333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L333) | c function | `cljn_emptyp` | Return tagged emptiness for supported collections; unsupported values are false. |
| [353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L353) | c function | `bytes_first` | The first item of byte array `v` as a signed java.lang.Byte immediate (#452), or NIL when empty. |
| [363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L363) | c function | `bytes_rest` | The items of byte array `v` after the first, as a new list of signed java.lang.Byte immediates (#452), or EMPTY. |
| [382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L382) | c function | `cljn_first` | Return the first item of a supported sequence or NIL when empty. |
| [422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L422) | c function | `cljn_rest` | Return the remaining items as a sequence, or EMPTY when no items remain. |
| [471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L471) | c function | `cljn_count` | Return a tagged fixnum count. |
| [504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L504) | c function | `named_slash` | Return the index of the `/` that separates a namespace in `s`, or `s->len`. |
| [512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L512) | c function | `is_named` | Whether `x` is a keyword or symbol, whose Str text is `ns/name` or `name`. |
| [523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L523) | c function | `cljn_name` | `(name x)`: the name part of a keyword or symbol, or a string unchanged. |
| [541](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L541) | c function | `cljn_namespace` | `(namespace x)`: the namespace string of a keyword or symbol, or nil. |
| [555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L555) | c function | `cljn_symbol` | `(symbol x)`: a symbol with the text of a string or keyword; a symbol unchanged. |
| [572](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L572) | c function | `cljn_symbol2` | `(symbol ns name)`: a symbol from a namespace string (or nil) and a name string. |
| [590](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L590) | c function | `cljn_keyword` | `(keyword x)`: a keyword with the text of a string or symbol; a keyword is returned unchanged and nil gives nil, as on the JVM (issue #229). |
| [607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L607) | c function | `cljn_keyword2` | `(keyword ns name)`: the keyword `:ns/name`, or `:name` when `ns` is nil. |
| [639](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L639) | c function | `ref_require` | Return the Ref behind `ref`, or terminate with the Portuguese `message`. |
| [648](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L648) | c function | `cljn_ref_new` | A fresh reference of tagged-fixnum `kind` holding `value`. |
| [657](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L657) | c function | `cljn_ref_get` | The value (or pending thunk) of a reference. |
| [661](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L661) | c function | `cljn_ref_put` | Store `value` with tagged-fixnum `kind` in a reference and return `value`. |
| [670](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L670) | c function | `cljn_ref_kind` | The tagged-fixnum kind of a reference, or -1 for any other value. |

## Items

### `need_fix`

**c function** · `static` · [lines 10–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L10-L14)

```c
static intptr_t need_fix(Value v, const char *op)
```

Core arithmetic, equality, predicates, and sequence operations.

Numeric operations accept tagged fixnums, boxed doubles and immediate Bytes
(#461), which widen to the fixnum of the same value as Clojure widens a Byte
to long, and terminate with Portuguese diagnostics on type, divide-by-zero,
or range errors. Equality is structural
across compatible collection representations and does not allocate.

### `mk_fix_checked`

**c function** · `static` · [lines 16–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L16-L19)

```c
static Value mk_fix_checked(intptr_t r, const char *op)
```

Validate the fixnum range before retagging a raw machine integer.

### `mk_float`

**c function** · `static` · [lines 21–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L21-L25)

```c
static Value mk_float(double d)
```

Box an IEEE-754 double. GC: allocates; heap operands stay rooted by the caller.

### `cljn_float_from_bits`

**c function** · `extern` · [lines 27–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L27-L32)

```c
Value cljn_float_from_bits(Value bits)
```

Reinterpret a raw 64-bit pattern as a double and box it (float literals).

### `num_to_double`

**c function** · `static` · [lines 34–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L34-L39)

```c
static double num_to_double(Value v, const char *op)
```

Coerce a numeric Value to double; type errors are fatal.

### `cljn_add`

**c function** · `extern` · [lines 41–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L41-L46)

```c
Value cljn_add(Value a, Value b)
```

Add: fixnum fast path; otherwise promote to double.

### `cljn_sub`

**c function** · `extern` · [lines 48–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L48-L53)

```c
Value cljn_sub(Value a, Value b)
```

Subtract: fixnum fast path; otherwise promote to double.

### `cljn_mul`

**c function** · `extern` · [lines 55–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L55-L60)

```c
Value cljn_mul(Value a, Value b)
```

Multiply: fixnum fast path; otherwise promote to double.

### `cljn_div`

**c function** · `extern` · [lines 62–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L62-L74)

```c
Value cljn_div(Value a, Value b)
```

Divide: exact fixnum quotient when divisible, otherwise a double.

### `cljn_quot`

**c function** · `extern` · [lines 76–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L76)

```c
Value cljn_quot(Value a, Value b)
```

Return truncating fixnum quotient; divide-by-zero and overflow are fatal.

### `cljn_mod`

**c function** · `extern` · [lines 78–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L78-L83)

```c
Value cljn_mod(Value a, Value b)
```

Return floored-modulus fixnum; divide-by-zero and type errors are fatal.

### `cljn_inc`

**c function** · `extern` · [lines 85–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L85-L89)

```c
Value cljn_inc(Value a)
```

Increment: fixnum fast path; otherwise promote to double.

### `cljn_dec`

**c function** · `extern` · [lines 91–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L91-L95)

```c
Value cljn_dec(Value a)
```

Decrement: fixnum fast path; otherwise promote to double.

### `b2v`

**c function** · `static` · [lines 97–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L97)

```c
static Value b2v(int b)
```

*undocumented.*

### `cljn_lt`

**c function** · `extern` · [lines 99–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L99)

```c
Value cljn_lt(Value a, Value b)
```

Return tagged boolean `a < b`; fixnum fast path, otherwise as doubles.

### `cljn_le`

**c function** · `extern` · [lines 101–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L101)

```c
Value cljn_le(Value a, Value b)
```

Return tagged boolean `a <= b`.

### `cljn_gt`

**c function** · `extern` · [lines 103–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L103)

```c
Value cljn_gt(Value a, Value b)
```

Return tagged boolean `a > b`.

### `cljn_ge`

**c function** · `extern` · [lines 105–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L105)

```c
Value cljn_ge(Value a, Value b)
```

Return tagged boolean `a >= b`.

### `num_is_nan`

**c function** · `static` · [lines 109–115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L109-L115)

```c
static int num_is_nan(Value v)
```

Whether `v` is a NaN double; any other Value, numeric or not, is not.
`d != d` holds only for NaN, which avoids pulling <math.h> into the runtime.

### `cljn_max2`

**c function** · `extern` · [lines 122–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L122-L130)

```c
Value cljn_max2(Value a, Value b)
```

Greater of numbers `a` and `b`, as JVM `Numbers.max(Object, Object)` (#471):
a NaN operand is returned (the first when both are), otherwise `a` when
`a > b`, else `b`. The chosen operand is returned unconverted, so `(max 3 2.5)`
is the fixnum 3. Does not allocate; inputs need no rooting. A non-number
terminates with the `>` diagnostic. Generated code calls it only when the
inline both-fixnum test fails. ABI: `RuntimeAbi::max2` in runtime_abi.rs.

### `cljn_min2`

**c function** · `extern` · [lines 133–141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L133-L141)

```c
Value cljn_min2(Value a, Value b)
```

Lesser of numbers `a` and `b`, as JVM `Numbers.min(Object, Object)` (#471);
the mirror of cljn_max2 with `<`. Does not allocate. ABI: `RuntimeAbi::min2`.

### `is_seq`

**c function** · `static` · [lines 143–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L143)

```c
static int is_seq(int t)
```

*undocumented.*

### `seq_nth`

**c function** · `static` · [lines 144–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L144-L149)

```c
static Value seq_nth(Value coll, int t, int64_t i)
```

*undocumented.*

### `seq_len`

**c function** · `static` · [lines 150–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L150-L156)

```c
static int64_t seq_len(Value coll, int t)
```

*undocumented.*

### `cljn_equal_raw`

**c function** · `extern` · [lines 164–226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L164-L226)

```c
int cljn_equal_raw(Value a, Value b)
```

Return raw structural equality for two Values.

Lists and vectors compare sequentially; map and set representations compare
across implementations without insertion order. Complexity is O(n) for
ordinary finite acyclic values and may recurse through nested collections.

### `cljn_eq`

**c function** · `extern` · [lines 228–228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L228)

```c
Value cljn_eq(Value a, Value b)
```

Return tagged boolean structural equality; see cljn_equal_raw.

### `cljn_identical`

**c function** · `extern` · [lines 237–237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L237)

```c
Value cljn_identical(Value a, Value b)
```

`(identical? a b)`: tagged true when `a` and `b` are the same object. Immediates
(fixnums, characters, nil, booleans) are identical when equal, and keywords are
interned (#478), so equal keywords are one object, as on the JVM. Symbols and
strings compare by reference, as uninterned JVM values do.
Pure; does not allocate. ABI: counterpart `identical` in
clojure-codegen/src/runtime_abi.rs (issue #349).

### `cljn_char`

**c function** · `extern` · [lines 240–246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L240-L246)

```c
Value cljn_char(Value x)
```

Convert a fixnum to a character, or return a character unchanged.

### `cljn_int`

**c function** · `extern` · [lines 249–256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L249-L256)

```c
Value cljn_int(Value x)
```

Convert to a fixnum: char code point, truncated float, Byte value, or fixnum
unchanged.

### `cljn_charp`

**c function** · `extern` · [lines 258–258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L258)

```c
Value cljn_charp(Value x)
```

Return tagged boolean indicating whether `x` is an immediate character.

### `cljn_double`

**c function** · `extern` · [lines 260–263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L260-L263)

```c
Value cljn_double(Value x)
```

Coerce a number to a boxed double (fixnum or float).

### `cljn_floatp`

**c function** · `extern` · [lines 265–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L265)

```c
Value cljn_floatp(Value x)
```

Return tagged boolean indicating whether `x` is a boxed float.

### `cljn_stringp`

**c function** · `extern` · [lines 267–267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L267)

```c
Value cljn_stringp(Value x)
```

Return tagged boolean indicating whether `x` is a string.

### `cljn_intp`

**c function** · `extern` · [lines 269–269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L269)

```c
Value cljn_intp(Value x)
```

`(integer? x)`/`(int? x)`: tagged true for a fixnum or a Byte (#461). Pure.

### `cljn_unchecked_byte`

**c function** · `extern` · [lines 278–283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L278-L283)

```c
Value cljn_unchecked_byte(Value x)
```

`(unchecked-byte x)` (#461): the Byte holding the low 8 bits of the two's
complement of `x`, a fixnum, Byte or double (truncated toward zero first, as
the JVM narrows a double to long). Immediate result; does not allocate.
Fatal "argumento não-numérico" for other Values; doubles outside the long
range are fatal, as with `int`. ABI: counterpart `unchecked_byte` in
clojure-codegen/src/runtime_abi.rs.

### `cljn_keywordp`

**c function** · `extern` · [lines 285–285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L285)

```c
Value cljn_keywordp(Value x)
```

Return tagged boolean indicating whether `x` is a keyword.

### `cljn_seqp`

**c function** · `extern` · [lines 292–292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L292)

```c
Value cljn_seqp(Value x)
```

`(seq? x)`: tagged true for cons cells and the empty list, the native seqs.

Vectors, maps, sets, strings and nil are not seqs. Pure; does not allocate.
ABI: counterpart `seqp` in clojure-codegen/src/runtime_abi.rs.

### `cljn_symbolp`

**c function** · `extern` · [lines 294–294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L294)

```c
Value cljn_symbolp(Value x)
```

Return tagged boolean indicating whether `x` is a symbol.

### `cljn_vectorp`

**c function** · `extern` · [lines 296–296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L296)

```c
Value cljn_vectorp(Value x)
```

Return tagged boolean indicating whether `x` is a persistent or transient vector.

### `cljn_mapp`

**c function** · `extern` · [lines 298–298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L298)

```c
Value cljn_mapp(Value x)
```

Return tagged boolean indicating whether `x` uses any native map representation.

### `cljn_bytesp`

**c function** · `extern` · [lines 300–300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L300)

```c
Value cljn_bytesp(Value x)
```

Return tagged boolean indicating whether `x` is an immutable byte sequence.

### `cljn_bset`

**c function** · `extern` · [lines 310–324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L310-L324)

```c
Value cljn_bset(Value b, Value i, Value x)
```

Store the low 8 bits of fixnum `x` at fixnum index `i` of byte array `b` in
place, for `aset` (#452), and return NIL. Byte arrays are mutable, as JVM
byte[] values are.
ABI: Rust `bset` in clojure-codegen/src/runtime_abi.rs. The compiled `aset`
validates its arguments and the index first, so the fatal paths for a
non-bytes receiver, non-fixnum argument or out-of-range index are internal
errors. Does not allocate. O(1).

### `cljn_truthy`

**c function** · `extern` · [lines 327–327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L327)

```c
int cljn_truthy(Value v)
```

Return raw C truthiness: only NIL and FALSEV are false.

### `cljn_not`

**c function** · `extern` · [lines 329–329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L329)

```c
Value cljn_not(Value v)
```

Return tagged logical negation according to Clojure truthiness.

### `cljn_nilp`

**c function** · `extern` · [lines 331–331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L331)

```c
Value cljn_nilp(Value v)
```

Return tagged boolean indicating exact NIL identity.

### `cljn_emptyp`

**c function** · `extern` · [lines 333–350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L333-L350)

```c
Value cljn_emptyp(Value v)
```

Return tagged emptiness for supported collections; unsupported values are false.

### `bytes_first`

**c function** · `static` · [lines 353–356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L353-L356)

```c
static Value bytes_first(Value v)
```

The first item of byte array `v` as a signed java.lang.Byte immediate
(#452), or NIL when empty. Does not allocate.

### `bytes_rest`

**c function** · `static` · [lines 363–372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L363-L372)

```c
static Value bytes_rest(Value v)
```

The items of byte array `v` after the first, as a new list of signed
java.lang.Byte immediates (#452), or EMPTY.
GC: the caller roots `v`; the list under construction stays rooted across
each cons allocation, and its items are immediates. O(n) cells.

### `cljn_first`

**c function** · `extern` · [lines 382–413](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L382-L413)

```c
Value cljn_first(Value v)
```

Return the first item of a supported sequence or NIL when empty.

A string yields its first UTF-16 unit (#216, #322); a map or record its first `[k v]`
entry in `keys` order (#316); a byte array its first signed Byte (#452). Hash-set order follows its internal traversal.
Invalid receivers are fatal. May allocate while materializing a hash, sorted,
map or record view; `v` must be rooted by the caller. An infinite repeat
(#415) yields its value.

### `cljn_rest`

**c function** · `extern` · [lines 422–462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L422-L462)

```c
Value cljn_rest(Value v)
```

Return the remaining items as a sequence, or EMPTY when no items remain.

Vectors, sets, strings (UTF-16 units, #216/#322), maps and records (`[k v]` entries,
#316) and byte arrays (signed Bytes, #452) are eagerly materialized as lists and therefore allocate O(n) cells;
`v` must be rooted by the caller. An infinite repeat (#415) is its own rest.
Invalid receivers terminate through the fatal path.

### `cljn_count`

**c function** · `extern` · [lines 471–494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L471-L494)

```c
Value cljn_count(Value v)
```

Return a tagged fixnum count.

Flat and tree collections are O(1); cons lists are O(n). A string counts its
UTF-16 units, as on the JVM (#216, #322), by scanning its bytes, O(n). An
infinite repeat (#415) throws the catchable :infinite-sequence error, where
the JVM never returns.

### `named_slash`

**c function** · `static` · [lines 504–510](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L504-L510)

```c
static size_t named_slash(const Str *s)
```

Return the index of the `/` that separates a namespace in `s`, or `s->len`.

The first `/` separates; a lone "/" has no namespace, and "ns//" names "/".
Pure; does not allocate. O(len).

### `is_named`

**c function** · `static` · [lines 512–515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L512-L515)

```c
static int is_named(Value x)
```

Whether `x` is a keyword or symbol, whose Str text is `ns/name` or `name`.

### `cljn_name`

**c function** · `extern` · [lines 523–534](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L523-L534)

```c
Value cljn_name(Value x)
```

`(name x)`: the name part of a keyword or symbol, or a string unchanged.

Accepts strings, keywords and symbols; other Values are fatal. Allocates the
result string for keywords and symbols; `x` must be rooted by the caller.
ABI: counterpart `name` in clojure-codegen/src/runtime_abi.rs. O(len).

### `cljn_namespace`

**c function** · `extern` · [lines 541–548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L541-L548)

```c
Value cljn_namespace(Value x)
```

`(namespace x)`: the namespace string of a keyword or symbol, or nil.

Other Values are fatal. Allocates the result; `x` must be rooted by the caller.
ABI: counterpart `namespace` in clojure-codegen/src/runtime_abi.rs. O(len).

### `cljn_symbol`

**c function** · `extern` · [lines 555–565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L555-L565)

```c
Value cljn_symbol(Value x)
```

`(symbol x)`: a symbol with the text of a string or keyword; a symbol unchanged.

Other Values are fatal. Allocates; `x` must be rooted by the caller.
ABI: counterpart `symbol` in clojure-codegen/src/runtime_abi.rs. O(len).

### `cljn_symbol2`

**c function** · `extern` · [lines 572–582](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L572-L582)

```c
Value cljn_symbol2(Value ns, Value name)
```

`(symbol ns name)`: a symbol from a namespace string (or nil) and a name string.

Non-string arguments are fatal. Allocates; inputs must be rooted by the caller.
ABI: counterpart `symbol2` in clojure-codegen/src/runtime_abi.rs. O(len).

### `cljn_keyword`

**c function** · `extern` · [lines 590–599](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L590-L599)

```c
Value cljn_keyword(Value x)
```

`(keyword x)`: a keyword with the text of a string or symbol; a keyword is
returned unchanged and nil gives nil, as on the JVM (issue #229).

Other Values are fatal. Allocates; `x` must be rooted by the caller.
ABI: counterpart `keyword` in clojure-codegen/src/runtime_abi.rs. O(len).

### `cljn_keyword2`

**c function** · `extern` · [lines 607–628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L607-L628)

```c
Value cljn_keyword2(Value ns, Value name)
```

`(keyword ns name)`: the keyword `:ns/name`, or `:name` when `ns` is nil.

Non-string arguments are fatal. Builds the text in malloc'd memory and
allocates the keyword once; inputs must be rooted by the caller.
ABI: counterpart `keyword2` in clojure-codegen/src/runtime_abi.rs. O(len).

### `ref_require`

**c function** · `static` · [lines 639–644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L639-L644)

```c
static Ref *ref_require(Value ref, const char *message)
```

Return the Ref behind `ref`, or terminate with the Portuguese `message`.

### `cljn_ref_new`

**c function** · `extern` · [lines 648–653](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L648-L653)

```c
Value cljn_ref_new(Value kind, Value value)
```

A fresh reference of tagged-fixnum `kind` holding `value`. Allocates;
GC: `value` must be rooted by the caller. ABI: counterpart `ref_new`.

### `cljn_ref_get`

**c function** · `extern` · [lines 657–657](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L657)

```c
Value cljn_ref_get(Value ref)
```

The value (or pending thunk) of a reference. Does not allocate; non-references
are fatal. ABI: counterpart `ref_get`.

### `cljn_ref_put`

**c function** · `extern` · [lines 661–666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L661-L666)

```c
Value cljn_ref_put(Value ref, Value kind, Value value)
```

Store `value` with tagged-fixnum `kind` in a reference and return `value`.
Does not allocate; non-references are fatal. ABI: counterpart `ref_put`.

### `cljn_ref_kind`

**c function** · `extern` · [lines 670–670](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/80_core_operations.c#L670)

```c
Value cljn_ref_kind(Value x)
```

The tagged-fixnum kind of a reference, or -1 for any other value. Pure.
ABI: counterpart `ref_kind`.
