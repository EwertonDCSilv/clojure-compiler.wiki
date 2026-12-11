# `src/compiler/clojure-codegen/runtime/80_core_operations.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [80_core_operations.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c) · **Language:** C · **Lines:** 676 · **Functions:** 64 (64 documented)

## Overview

Core arithmetic, equality, predicates, and sequence operations.

Numeric operations accept tagged fixnums, boxed doubles and immediate Bytes
(#461), which widen to the fixnum of the same value as Clojure widens a Byte
to long, and terminate with Portuguese diagnostics on type, divide-by-zero,
or range errors. Equality is structural
across compatible collection representations and does not allocate.

## At a glance

- **Defines:** 64 c function
- **Entry points** (public or exported): `cljn_float_from_bits`, `cljn_add`, `cljn_sub`, `cljn_mul`, `cljn_div`, `cljn_quot`, `cljn_mod`, `cljn_inc`, `cljn_dec`, `cljn_lt`, `cljn_le`, `cljn_gt`, `cljn_ge`, `cljn_max2`, `cljn_min2` and 35 more
- **Used by:** [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (48), [130_io.c](clojure-codegen-runtime-130_io_c) (10), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (10), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (9), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (7), [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) (6), [85_writers.c](clojure-codegen-runtime-85_writers_c) (5), [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) (3), [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) (2), [95_strings.c](clojure-codegen-runtime-95_strings_c) (2), [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) (1), [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) (1) and 2 more files
- **Depends on:** [00_types.c](clojure-codegen-runtime-00_types_c) (93), [10_gc.c](clojure-codegen-runtime-10_gc_c) (57), [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) (13), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (8), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (8), [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) (4), [30_vector.c](clojure-codegen-runtime-30_vector_c) (3), [95_strings.c](clojure-codegen-runtime-95_strings_c) (3), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (1)
- **Exercised by tests in:** [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (100), [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (20), [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L10) | c function | `need_fix` | Core arithmetic, equality, predicates, and sequence operations. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L16) | c function | `mk_fix_checked` | Validate the fixnum range before retagging a raw machine integer. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L21) | c function | `mk_float` | Box an IEEE-754 double. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L27) | c function | `cljn_float_from_bits` | Reinterpret a raw 64-bit pattern as a double and box it (float literals). |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L34) | c function | `num_to_double` | Coerce a numeric Value to double; type errors are fatal. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L41) | c function | `cljn_add` | Add: fixnum fast path; otherwise promote to double. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L48) | c function | `cljn_sub` | Subtract: fixnum fast path; otherwise promote to double. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L55) | c function | `cljn_mul` | Multiply: fixnum fast path; otherwise promote to double. |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L62) | c function | `cljn_div` | Divide: exact fixnum quotient when divisible, otherwise a double. |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L76) | c function | `cljn_quot` | Return truncating fixnum quotient; divide-by-zero and overflow are fatal. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L78) | c function | `cljn_mod` | Return floored-modulus fixnum; divide-by-zero and type errors are fatal. |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L85) | c function | `cljn_inc` | Increment: fixnum fast path; otherwise promote to double. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L91) | c function | `cljn_dec` | Decrement: fixnum fast path; otherwise promote to double. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L98) | c function | `b2v` | TRUEV or FALSEV for the C truth value `b`. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L100) | c function | `cljn_lt` | Return tagged boolean `a < b`; fixnum fast path, otherwise as doubles. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L102) | c function | `cljn_le` | Return tagged boolean `a <= b`. |
| [104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L104) | c function | `cljn_gt` | Return tagged boolean `a > b`. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L106) | c function | `cljn_ge` | Return tagged boolean `a >= b`. |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L110) | c function | `num_is_nan` | Whether `v` is a NaN double; any other Value, numeric or not, is not. |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L123) | c function | `cljn_max2` | Greater of numbers `a` and `b`, as JVM `Numbers.max(Object, Object)` (#471): a NaN operand is returned (the first when both are), otherwise `a` when `a > b`, e… |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L134) | c function | `cljn_min2` | Lesser of numbers `a` and `b`, as JVM `Numbers.min(Object, Object)` (#471); the mirror of cljn_max2 with `<`. |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L146) | c function | `is_seq` | Whether type tag `t` is a list or vector, the collections that compare sequentially. |
| [148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L148) | c function | `seq_nth` | Element `i` of a list or vector of type `t`; `i` must be in range. |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L155) | c function | `seq_len` | Length of a vector, or of a list counted up to its first non-cons tail. |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L169) | c function | `cljn_equal_raw` | Return raw structural equality for two Values. |
| [233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L233) | c function | `cljn_eq` | Return tagged boolean structural equality; see cljn_equal_raw. |
| [242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L242) | c function | `cljn_identical` | `(identical? |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L245) | c function | `cljn_char` | Convert a fixnum to a character, or return a character unchanged. |
| [254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L254) | c function | `cljn_int` | Convert to a fixnum: char code point, truncated float, Byte value, or fixnum unchanged. |
| [263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L263) | c function | `cljn_charp` | Return tagged boolean indicating whether `x` is an immediate character. |
| [265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L265) | c function | `cljn_double` | Coerce a number to a boxed double (fixnum or float). |
| [270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L270) | c function | `cljn_floatp` | Return tagged boolean indicating whether `x` is a boxed float. |
| [272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L272) | c function | `cljn_stringp` | Return tagged boolean indicating whether `x` is a string. |
| [274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L274) | c function | `cljn_intp` | `(integer? |
| [283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L283) | c function | `cljn_unchecked_byte` | `(unchecked-byte x)` (#461): the Byte holding the low 8 bits of the two's complement of `x`, a fixnum, Byte or double (truncated toward zero first, as the JVM… |
| [290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L290) | c function | `cljn_keywordp` | Return tagged boolean indicating whether `x` is a keyword. |
| [297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L297) | c function | `cljn_seqp` | `(seq? |
| [299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L299) | c function | `cljn_symbolp` | Return tagged boolean indicating whether `x` is a symbol. |
| [301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L301) | c function | `cljn_vectorp` | Return tagged boolean indicating whether `x` is a persistent or transient vector. |
| [303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L303) | c function | `cljn_mapp` | Return tagged boolean indicating whether `x` uses any native map representation. |
| [305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L305) | c function | `cljn_bytesp` | Return tagged boolean indicating whether `x` is an immutable byte sequence. |
| [315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L315) | c function | `cljn_bset` | Store the low 8 bits of fixnum `x` at fixnum index `i` of byte array `b` in place, for `aset` (#452), and return NIL. |
| [332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L332) | c function | `cljn_truthy` | Return raw C truthiness: only NIL and FALSEV are false. |
| [334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L334) | c function | `cljn_not` | Return tagged logical negation according to Clojure truthiness. |
| [336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L336) | c function | `cljn_nilp` | Return tagged boolean indicating exact NIL identity. |
| [338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L338) | c function | `cljn_emptyp` | Return tagged emptiness for supported collections; unsupported values are false. |
| [358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L358) | c function | `bytes_first` | The first item of byte array `v` as a signed java.lang.Byte immediate (#452), or NIL when empty. |
| [368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L368) | c function | `bytes_rest` | The items of byte array `v` after the first, as a new list of signed java.lang.Byte immediates (#452), or EMPTY. |
| [387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L387) | c function | `cljn_first` | Return the first item of a supported sequence or NIL when empty. |
| [427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L427) | c function | `cljn_rest` | Return the remaining items as a sequence, or EMPTY when no items remain. |
| [476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L476) | c function | `cljn_count` | Return a tagged fixnum count. |
| [509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L509) | c function | `named_slash` | Return the index of the `/` that separates a namespace in `s`, or `s->len`. |
| [517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L517) | c function | `is_named` | Whether `x` is a keyword or symbol, whose Str text is `ns/name` or `name`. |
| [528](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L528) | c function | `cljn_name` | `(name x)`: the name part of a keyword or symbol, or a string unchanged. |
| [546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L546) | c function | `cljn_namespace` | `(namespace x)`: the namespace string of a keyword or symbol, or nil. |
| [560](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L560) | c function | `cljn_symbol` | `(symbol x)`: a symbol with the text of a string or keyword; a symbol unchanged. |
| [577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L577) | c function | `cljn_symbol2` | `(symbol ns name)`: a symbol from a namespace string (or nil) and a name string. |
| [595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L595) | c function | `cljn_keyword` | `(keyword x)`: a keyword with the text of a string or symbol; a keyword is returned unchanged and nil gives nil, as on the JVM (issue #229). |
| [612](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L612) | c function | `cljn_keyword2` | `(keyword ns name)`: the keyword `:ns/name`, or `:name` when `ns` is nil. |
| [644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L644) | c function | `ref_require` | Return the Ref behind `ref`, or terminate with the Portuguese `message`. |
| [653](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L653) | c function | `cljn_ref_new` | A fresh reference of tagged-fixnum `kind` holding `value`. |
| [662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L662) | c function | `cljn_ref_get` | The value (or pending thunk) of a reference. |
| [666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L666) | c function | `cljn_ref_put` | Store `value` with tagged-fixnum `kind` in a reference and return `value`. |
| [675](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L675) | c function | `cljn_ref_kind` | The tagged-fixnum kind of a reference, or -1 for any other value. |

## Items

### `need_fix`

**c function** · `static` · [lines 10–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L10-L14)

```c
static intptr_t need_fix(Value v, const char *op)
```

Core arithmetic, equality, predicates, and sequence operations.

Numeric operations accept tagged fixnums, boxed doubles and immediate Bytes
(#461), which widen to the fixnum of the same value as Clojure widens a Byte
to long, and terminate with Portuguese diagnostics on type, divide-by-zero,
or range errors. Equality is structural
across compatible collection representations and does not allocate.

**Used by** (3): `cljn_quot` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L76)), `cljn_mod` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L79)), `cljn_unchecked_byte` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L287))  
**Calls** (2): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c)  

### `mk_fix_checked`

**c function** · `static` · [lines 16–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L16-L19)

```c
static Value mk_fix_checked(intptr_t r, const char *op)
```

Validate the fixnum range before retagging a raw machine integer.

**Used by** (9): `cljn_add` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L44)), `cljn_sub` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L51)), `cljn_mul` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L58)), `cljn_div` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L68)), `cljn_quot` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L76)), `cljn_mod` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L82)), `cljn_inc` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L87)), `cljn_dec` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L93)), `cljn_int` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L258))  

### `mk_float`

**c function** · `static` · [lines 21–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L21-L25)

```c
static Value mk_float(double d)
```

Box an IEEE-754 double. GC: allocates; heap operands stay rooted by the caller.

**Used by** (9): `jb_to_native` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L363)), `cljn_float_from_bits` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L31)), `cljn_add` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L45)), `cljn_sub` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L52)), `cljn_mul` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L59)), `cljn_div` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L69)), `cljn_inc` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L88)), `cljn_dec` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L94)), `cljn_double` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L267))  
**Calls** (2): [`Float`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  

### `cljn_float_from_bits`

**c function** · `extern` · [lines 27–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L27-L32)

```c
Value cljn_float_from_bits(Value bits)
```

Reinterpret a raw 64-bit pattern as a double and box it (float literals).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L619))  
**Calls** (1): [`mk_float`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L110)), `test_numeric_extremes` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L727](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L727))  

### `num_to_double`

**c function** · `static` · [lines 34–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L34-L39)

```c
static double num_to_double(Value v, const char *op)
```

Coerce a numeric Value to double; type errors are fatal.

**Used by** (11): `cljn_add` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L45)), `cljn_sub` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L52)), `cljn_mul` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L59)), `cljn_div` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L71)), `cljn_inc` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L88)), `cljn_dec` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L94)), `cljn_lt` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L100)), `cljn_le` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L102)), `cljn_gt` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L104)), `cljn_ge` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L106)), `cljn_double` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L267))  
**Calls** (5): [`BYTE_VAL`](clojure-codegen-runtime-00_types_c), [`Float`](clojure-codegen-runtime-00_types_c), [`IS_BYTE`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_add`

**c function** · `extern` · [lines 41–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L41-L46)

```c
Value cljn_add(Value a, Value b)
```

Add: fixnum fast path; otherwise promote to double.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L366))  
**Calls** (6): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`mk_fix_checked`](clojure-codegen-runtime-80_core_operations_c), [`mk_float`](clojure-codegen-runtime-80_core_operations_c), [`num_to_double`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (7): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L97)), `test_arithmetic_and_predicates` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L136)), `captured_adder` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L360)), `multimethod_implementation` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L372)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L655](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L655)), `(top level)` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L11)), `main` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L27))  

### `cljn_sub`

**c function** · `extern` · [lines 48–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L48-L53)

```c
Value cljn_sub(Value a, Value b)
```

Subtract: fixnum fast path; otherwise promote to double.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L367))  
**Calls** (6): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`mk_fix_checked`](clojure-codegen-runtime-80_core_operations_c), [`mk_float`](clojure-codegen-runtime-80_core_operations_c), [`num_to_double`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L98)), `test_arithmetic_and_predicates` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L137))  

### `cljn_mul`

**c function** · `extern` · [lines 55–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L55-L60)

```c
Value cljn_mul(Value a, Value b)
```

Multiply: fixnum fast path; otherwise promote to double.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L368))  
**Calls** (6): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`mk_fix_checked`](clojure-codegen-runtime-80_core_operations_c), [`mk_float`](clojure-codegen-runtime-80_core_operations_c), [`num_to_double`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L99)), `test_arithmetic_and_predicates` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L138))  

### `cljn_div`

**c function** · `extern` · [lines 62–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L62-L74)

```c
Value cljn_div(Value a, Value b)
```

Divide: exact fixnum quotient when divisible, otherwise a double.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L600))  
**Calls** (6): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`mk_fix_checked`](clojure-codegen-runtime-80_core_operations_c), [`mk_float`](clojure-codegen-runtime-80_core_operations_c), [`num_to_double`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_quot`

**c function** · `extern` · [lines 76–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L76)

```c
Value cljn_quot(Value a, Value b)
```

Return truncating fixnum quotient; divide-by-zero and overflow are fatal.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L369))  
**Calls** (3): [`die`](clojure-codegen-runtime-10_gc_c), [`mk_fix_checked`](clojure-codegen-runtime-80_core_operations_c), [`need_fix`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (5): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L100)), `test_arithmetic_and_predicates` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L139)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L657](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L657)), `(top level)` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L12)), `main` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L25))  

### `cljn_mod`

**c function** · `extern` · [lines 78–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L78-L83)

```c
Value cljn_mod(Value a, Value b)
```

Return floored-modulus fixnum; divide-by-zero and type errors are fatal.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L370))  
**Calls** (3): [`die`](clojure-codegen-runtime-10_gc_c), [`mk_fix_checked`](clojure-codegen-runtime-80_core_operations_c), [`need_fix`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L101)), `test_arithmetic_and_predicates` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L140))  

### `cljn_inc`

**c function** · `extern` · [lines 85–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L85-L89)

```c
Value cljn_inc(Value a)
```

Increment: fixnum fast path; otherwise promote to double.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L380))  
**Calls** (6): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`mk_fix_checked`](clojure-codegen-runtime-80_core_operations_c), [`mk_float`](clojure-codegen-runtime-80_core_operations_c), [`num_to_double`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (5): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L102)), `test_arithmetic_and_predicates` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L142)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L656](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L656)), `catching_handler` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L403)), `rethrowing_handler` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1115))  

### `cljn_dec`

**c function** · `extern` · [lines 91–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L91-L95)

```c
Value cljn_dec(Value a)
```

Decrement: fixnum fast path; otherwise promote to double.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L381))  
**Calls** (6): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`mk_fix_checked`](clojure-codegen-runtime-80_core_operations_c), [`mk_float`](clojure-codegen-runtime-80_core_operations_c), [`num_to_double`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L103)), `test_arithmetic_and_predicates` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L143))  

### `b2v`

**c function** · `static` · [lines 98–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L98)

```c
static Value b2v(int b)
```

TRUEV or FALSEV for the C truth value `b`.

**Used by** (48): `cljn_class_isa` in [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/105_class_hierarchy.c#L218)), `cljn_file_exists` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L103)), `cljn_directoryp` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L244)), `cljn_filep` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L253)), `cljn_valid_utf8` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L338)), `cljn_byte_input_p` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L460)), `cljn_byte_output_p` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L464)), `cljn_file_reader_p` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L650](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L650)), `cljn_file_writer_p` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L654](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L654)), `cljn_native_symlink_p` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L699](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L699)), `cljn_path_absolute` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L710](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L710)), `cljn_reader_eof` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L367)) and 36 more  

### `cljn_lt`

**c function** · `extern` · [lines 100–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L100)

```c
Value cljn_lt(Value a, Value b)
```

Return tagged boolean `a < b`; fixnum fast path, otherwise as doubles.

**Used by** (2): `cljn_min2` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L141)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L371))  
**Calls** (3): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c), [`num_to_double`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L104)), `test_arithmetic_and_predicates` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L144)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L658](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L658))  

### `cljn_le`

**c function** · `extern` · [lines 102–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L102)

```c
Value cljn_le(Value a, Value b)
```

Return tagged boolean `a <= b`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L372))  
**Calls** (3): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c), [`num_to_double`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L105)), `test_arithmetic_and_predicates` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L145))  

### `cljn_gt`

**c function** · `extern` · [lines 104–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L104)

```c
Value cljn_gt(Value a, Value b)
```

Return tagged boolean `a > b`.

**Used by** (2): `cljn_max2` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L130)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L373))  
**Calls** (3): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c), [`num_to_double`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L106)), `test_arithmetic_and_predicates` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L146))  

### `cljn_ge`

**c function** · `extern` · [lines 106–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L106)

```c
Value cljn_ge(Value a, Value b)
```

Return tagged boolean `a >= b`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L374))  
**Calls** (3): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c), [`num_to_double`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L107)), `test_arithmetic_and_predicates` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L147))  

### `num_is_nan`

**c function** · `static` · [lines 110–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L110-L116)

```c
static int num_is_nan(Value v)
```

Whether `v` is a NaN double; any other Value, numeric or not, is not.
`d != d` holds only for NaN, which avoids pulling <math.h> into the runtime.

**Used by** (2): `cljn_max2` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L124)), `cljn_min2` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L135))  
**Calls** (2): [`Float`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_max2`

**c function** · `extern` · [lines 123–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L123-L131)

```c
Value cljn_max2(Value a, Value b)
```

Greater of numbers `a` and `b`, as JVM `Numbers.max(Object, Object)` (#471):
a NaN operand is returned (the first when both are), otherwise `a` when
`a > b`, else `b`. The chosen operand is returned unconverted, so `(max 3 2.5)`
is the fixnum 3. Does not allocate; inputs need no rooting. A non-number
terminates with the `>` diagnostic. Generated code calls it only when the
inline both-fixnum test fails. ABI: `RuntimeAbi::max2` in runtime_abi.rs.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L375))  
**Calls** (2): [`cljn_gt`](clojure-codegen-runtime-80_core_operations_c), [`num_is_nan`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L108)), `test_numeric_extremes` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L731](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L731))  

### `cljn_min2`

**c function** · `extern` · [lines 134–142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L134-L142)

```c
Value cljn_min2(Value a, Value b)
```

Lesser of numbers `a` and `b`, as JVM `Numbers.min(Object, Object)` (#471);
the mirror of cljn_max2 with `<`. Does not allocate. ABI: `RuntimeAbi::min2`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L376))  
**Calls** (2): [`cljn_lt`](clojure-codegen-runtime-80_core_operations_c), [`num_is_nan`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L109)), `test_numeric_extremes` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L733](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L733))  

### `is_seq`

**c function** · `static` · [lines 146–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L146)

```c
static int is_seq(int t)
```

Whether type tag `t` is a list or vector, the collections that compare
sequentially.

**Used by** (1): `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L184))  

### `seq_nth`

**c function** · `static` · [lines 148–153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L148-L153)

```c
static Value seq_nth(Value coll, int t, int64_t i)
```

Element `i` of a list or vector of type `t`; `i` must be in range.

**Used by** (1): `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L188))  
**Calls** (3): [`Cons`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`pv_nth`](clojure-codegen-runtime-30_vector_c)  

### `seq_len`

**c function** · `static` · [lines 155–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L155-L161)

```c
static int64_t seq_len(Value coll, int t)
```

Length of a vector, or of a list counted up to its first non-cons tail.

**Used by** (1): `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L185))  
**Calls** (3): [`Cons`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_equal_raw`

**c function** · `extern` · [lines 169–231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L169-L231)

```c
int cljn_equal_raw(Value a, Value b)
```

Return raw structural equality for two Values.

Lists and vectors compare sequentially; map and set representations compare
across implementations without insertion order. Complexity is O(n) for
ordinary finite acyclic values and may recurse through nested collections.

**Used by** (13): `multi_class_method` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L69)), `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L225)), `set_member` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L21)), `node_get` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L129)), `node_assoc` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L170)), `map_index` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L329)), `hmap_dissoc_walk` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L470](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L470)), `hmap_node_subset` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L517)), `compare_raw` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L64)), `tn_map_subset` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L230)), `tn_reassoc_walk` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L249)), `cljn_lookup_method` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L71)) and 1 more  
**Calls** (21): [`Float`](clojure-codegen-runtime-00_types_c), [`HMap`](clojure-codegen-runtime-00_types_c), [`IS_BYTE`](clojure-codegen-runtime-00_types_c), [`Map`](clojure-codegen-runtime-00_types_c), [`Record`](clojure-codegen-runtime-00_types_c), [`Sorted`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`Vec`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_map_contains`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_get`](clojure-codegen-runtime-40_hash_collections_c), [`hmap_node_subset`](clojure-codegen-runtime-40_hash_collections_c), [`hnode_all_in`](clojure-codegen-runtime-40_hash_collections_c), [`tn_all_in`](clojure-codegen-runtime-50_sorted_collections_c), [`tn_map_subset`](clojure-codegen-runtime-50_sorted_collections_c), [`cljn_contains`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_truthy`](clojure-codegen-runtime-80_core_operations_c), [`is_seq`](clojure-codegen-runtime-80_core_operations_c), [`seq_len`](clojure-codegen-runtime-80_core_operations_c) and 1 more  
**Exercised by tests** (8): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L112)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L166)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L660](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L660)), `test_vec_of_fills_one_tail` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L295)), `test_string_utf16_units` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L480)), `test_keywords_are_interned_weakly` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L987](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L987)), `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1090](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1090)), `test_empty_names_compare_equal` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1498](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1498))  

### `cljn_eq`

**c function** · `extern` · [lines 233–233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L233)

```c
Value cljn_eq(Value a, Value b)
```

Return tagged boolean structural equality; see cljn_equal_raw.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L377))  
**Calls** (2): [`b2v`](clojure-codegen-runtime-80_core_operations_c), [`cljn_equal_raw`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (4): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L111)), `test_arithmetic_and_predicates` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L148)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L290)), `test_keywords_and_substrings` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L497))  

### `cljn_identical`

**c function** · `extern` · [lines 242–242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L242)

```c
Value cljn_identical(Value a, Value b)
```

`(identical? a b)`: tagged true when `a` and `b` are the same object. Immediates
(fixnums, characters, nil, booleans) are identical when equal, and keywords are
interned (#478), so equal keywords are one object, as on the JVM. Symbols and
strings compare by reference, as uninterned JVM values do.
Pure; does not allocate. ABI: counterpart `identical` in
clojure-codegen/src/runtime_abi.rs (issue #349).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L436))  
**Calls** (1): [`b2v`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `test_identity_of_values` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1337))  

### `cljn_char`

**c function** · `extern` · [lines 245–251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L245-L251)

```c
Value cljn_char(Value x)
```

Convert a fixnum to a character, or return a character unchanged.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L539))  
**Calls** (4): [`IS_CHAR`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c)  

### `cljn_int`

**c function** · `extern` · [lines 254–261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L254-L261)

```c
Value cljn_int(Value x)
```

Convert to a fixnum: char code point, truncated float, Byte value, or fixnum
unchanged.

**Used by** (2): `cljn_unchecked_byte` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L285)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L540](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L540))  
**Calls** (8): [`CHAR_CP`](clojure-codegen-runtime-00_types_c), [`Float`](clojure-codegen-runtime-00_types_c), [`IS_CHAR`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`mk_fix_checked`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L120)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L652](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L652))  

### `cljn_charp`

**c function** · `extern` · [lines 263–263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L263)

```c
Value cljn_charp(Value x)
```

Return tagged boolean indicating whether `x` is an immediate character.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L541](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L541))  
**Calls** (2): [`IS_CHAR`](clojure-codegen-runtime-00_types_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_double`

**c function** · `extern` · [lines 265–268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L265-L268)

```c
Value cljn_double(Value x)
```

Coerce a number to a boxed double (fixnum or float).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L602](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L602))  
**Calls** (3): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`mk_float`](clojure-codegen-runtime-80_core_operations_c), [`num_to_double`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_floatp`

**c function** · `extern` · [lines 270–270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L270)

```c
Value cljn_floatp(Value x)
```

Return tagged boolean indicating whether `x` is a boxed float.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L601](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L601))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_stringp`

**c function** · `extern` · [lines 272–272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L272)

```c
Value cljn_stringp(Value x)
```

Return tagged boolean indicating whether `x` is a string.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L604](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L604))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_intp`

**c function** · `extern` · [lines 274–274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L274)

```c
Value cljn_intp(Value x)
```

`(integer? x)`/`(int? x)`: tagged true for a fixnum or a Byte (#461). Pure.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L605](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L605))  
**Calls** (3): [`IS_BYTE`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L119)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L663](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L663))  

### `cljn_unchecked_byte`

**c function** · `extern` · [lines 283–288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L283-L288)

```c
Value cljn_unchecked_byte(Value x)
```

`(unchecked-byte x)` (#461): the Byte holding the low 8 bits of the two's
complement of `x`, a fixnum, Byte or double (truncated toward zero first, as
the JVM narrows a double to long). Immediate result; does not allocate.
Fatal "argumento não-numérico" for other Values; doubles outside the long
range are fatal, as with `int`. ABI: counterpart `unchecked_byte` in
clojure-codegen/src/runtime_abi.rs.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L603))  
**Calls** (4): [`MK_BYTE`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_int`](clojure-codegen-runtime-80_core_operations_c), [`need_fix`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L113)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L649](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L649)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L685](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L685))  

### `cljn_keywordp`

**c function** · `extern` · [lines 290–290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L290)

```c
Value cljn_keywordp(Value x)
```

Return tagged boolean indicating whether `x` is a keyword.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L606](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L606))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_seqp`

**c function** · `extern` · [lines 297–297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L297)

```c
Value cljn_seqp(Value x)
```

`(seq? x)`: tagged true for cons cells and the empty list, the native seqs.

Vectors, maps, sets, strings and nil are not seqs. Pure; does not allocate.
ABI: counterpart `seqp` in clojure-codegen/src/runtime_abi.rs.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L420))  
**Calls** (3): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c), [`host_repeat_p`](clojure-codegen-runtime-98_host_objects_c)  
**Exercised by tests** (4): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L41)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L201)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L464)), `test_infinite_repeat_is_its_own_rest` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1246))  

### `cljn_symbolp`

**c function** · `extern` · [lines 299–299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L299)

```c
Value cljn_symbolp(Value x)
```

Return tagged boolean indicating whether `x` is a symbol.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L419))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L25)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L288))  

### `cljn_vectorp`

**c function** · `extern` · [lines 301–301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L301)

```c
Value cljn_vectorp(Value x)
```

Return tagged boolean indicating whether `x` is a persistent or transient vector.

**Used by** (2): `cljn_host_object_new` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L46)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L607))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_mapp`

**c function** · `extern` · [lines 303–303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L303)

```c
Value cljn_mapp(Value x)
```

Return tagged boolean indicating whether `x` uses any native map representation.

**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_bytesp`

**c function** · `extern` · [lines 305–305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L305)

```c
Value cljn_bytesp(Value x)
```

Return tagged boolean indicating whether `x` is an immutable byte sequence.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L608](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L608))  
**Calls** (2): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)  

### `cljn_bset`

**c function** · `extern` · [lines 315–329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L315-L329)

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

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L548))  
**Calls** (4): [`Bytes`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L116)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L690](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L690))  

### `cljn_truthy`

**c function** · `extern` · [lines 332–332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L332)

```c
int cljn_truthy(Value v)
```

Return raw C truthiness: only NIL and FALSEV are false.

**Used by** (10): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L226)), `hnode_all_in` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L276)), `hmap_node_subset` in [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) ([L516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/40_hash_collections.c#L516)), `tn_all_in` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L221)), `tn_map_subset` in [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/50_sorted_collections.c#L229)), `cljn_get_or` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L164)), `cljn_equal_raw` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L203)), `cljn_not` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L334)), `cljn_host_object_new` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L46)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L362))  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L122)), `test_arithmetic_and_predicates` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L149)), `test_tagged_values_and_truthiness` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L31))  

### `cljn_not`

**c function** · `extern` · [lines 334–334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L334)

```c
Value cljn_not(Value v)
```

Return tagged logical negation according to Clojure truthiness.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L382))  
**Calls** (2): [`b2v`](clojure-codegen-runtime-80_core_operations_c), [`cljn_truthy`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `test_tagged_values_and_truthiness` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L35))  

### `cljn_nilp`

**c function** · `extern` · [lines 336–336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L336)

```c
Value cljn_nilp(Value v)
```

Return tagged boolean indicating exact NIL identity.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L383](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L383))  
**Calls** (1): [`b2v`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (1): `test_tagged_values_and_truthiness` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L36))  

### `cljn_emptyp`

**c function** · `extern` · [lines 338–355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L338-L355)

```c
Value cljn_emptyp(Value v)
```

Return tagged emptiness for supported collections; unsupported values are false.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L384))  
**Calls** (12): [`Bytes`](clojure-codegen-runtime-00_types_c), [`HMap`](clojure-codegen-runtime-00_types_c), [`Map`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`Sorted`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`Vec`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c), [`cljn_count`](clojure-codegen-runtime-80_core_operations_c), [`host_queue_items`](clojure-codegen-runtime-98_host_objects_c), [`host_queue_p`](clojure-codegen-runtime-98_host_objects_c)  
**Exercised by tests** (4): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L117)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L684)), `test_infinite_repeat_is_its_own_rest` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1246)), `test_persistent_queue_conj_and_seq` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1378))  

### `bytes_first`

**c function** · `static` · [lines 358–361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L358-L361)

```c
static Value bytes_first(Value v)
```

The first item of byte array `v` as a signed java.lang.Byte immediate
(#452), or NIL when empty. Does not allocate.

**Used by** (1): `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L415))  
**Calls** (2): [`Bytes`](clojure-codegen-runtime-00_types_c), [`MK_BYTE`](clojure-codegen-runtime-00_types_c)  

### `bytes_rest`

**c function** · `static` · [lines 368–377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L368-L377)

```c
static Value bytes_rest(Value v)
```

The items of byte array `v` after the first, as a new list of signed
java.lang.Byte immediates (#452), or EMPTY.
GC: the caller roots `v`; the list under construction stays rooted across
each cons allocation, and its items are immediates. O(n) cells.

**Used by** (1): `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L461))  
**Calls** (5): [`Bytes`](clojure-codegen-runtime-00_types_c), [`MK_BYTE`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c)  

### `cljn_first`

**c function** · `extern` · [lines 387–418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L387-L418)

```c
Value cljn_first(Value v)
```

Return the first item of a supported sequence or NIL when empty.

A string yields its first UTF-16 unit (#216, #322); a map or record its first `[k v]`
entry in `keys` order (#316); a byte array its first signed Byte (#452). Hash-set order follows its internal traversal.
Invalid receivers are fatal. May allocate while materializing a hash, sorted,
map or record view; `v` must be rooted by the caller. An infinite repeat
(#415) yields its value.

**Used by** (3): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L20)), `cons_seq_of` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L43)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L385))  
**Calls** (19): [`Cons`](clojure-codegen-runtime-00_types_c), [`HMap`](clojure-codegen-runtime-00_types_c), [`HostObject`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`Vec`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`pv_nth`](clojure-codegen-runtime-30_vector_c), [`hmap_cons_walk`](clojure-codegen-runtime-40_hash_collections_c), [`map_entry_seq`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_sorted_first`](clojure-codegen-runtime-50_sorted_collections_c), [`bytes_first`](clojure-codegen-runtime-80_core_operations_c), [`str_unit_at`](clojure-codegen-runtime-95_strings_c), [`host_queue_items`](clojure-codegen-runtime-98_host_objects_c), [`host_queue_p`](clojure-codegen-runtime-98_host_objects_c), [`host_repeat_p`](clojure-codegen-runtime-98_host_objects_c)  
**Exercised by tests** (8): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L40)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L214)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L465)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L526)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L562](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L562)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L685](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L685)), `test_infinite_repeat_is_its_own_rest` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1244)), `test_persistent_queue_conj_and_seq` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1379))  

### `cljn_rest`

**c function** · `extern` · [lines 427–467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L427-L467)

```c
Value cljn_rest(Value v)
```

Return the remaining items as a sequence, or EMPTY when no items remain.

Vectors, sets, strings (UTF-16 units, #216/#322), maps and records (`[k v]` entries,
#316) and byte arrays (signed Bytes, #452) are eagerly materialized as lists and therefore allocate O(n) cells;
`v` must be rooted by the caller. An infinite repeat (#415) is its own rest.
Invalid receivers terminate through the fatal path.

**Used by** (3): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L21)), `cons_seq_of` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L45)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L386))  
**Calls** (18): [`Cons`](clojure-codegen-runtime-00_types_c), [`HMap`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`Vec`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c), [`pv_nth`](clojure-codegen-runtime-30_vector_c), [`hmap_cons_walk`](clojure-codegen-runtime-40_hash_collections_c), [`map_entry_seq`](clojure-codegen-runtime-40_hash_collections_c), [`sorted_seq`](clojure-codegen-runtime-50_sorted_collections_c), [`bytes_rest`](clojure-codegen-runtime-80_core_operations_c), [`str_unit_seq`](clojure-codegen-runtime-95_strings_c), [`host_queue_items`](clojure-codegen-runtime-98_host_objects_c), [`host_queue_p`](clojure-codegen-runtime-98_host_objects_c), [`host_repeat_p`](clojure-codegen-runtime-98_host_objects_c)  
**Exercised by tests** (8): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L43)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L215)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L462)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L527)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L558](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L558)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L686](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L686)), `test_infinite_repeat_is_its_own_rest` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1245)), `test_persistent_queue_conj_and_seq` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1387))  

### `cljn_count`

**c function** · `extern` · [lines 476–499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L476-L499)

```c
Value cljn_count(Value v)
```

Return a tagged fixnum count.

Flat and tree collections are O(1); cons lists are O(n). A string counts its
UTF-16 units, as on the JVM (#216, #322), by scanning its bytes, O(n). An
infinite repeat (#415) throws the catchable :infinite-sequence error, where
the JVM never returns.

**Used by** (6): `jb_args` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L319)), `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L22)), `cons_seq_of` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L40)), `cljn_emptyp` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L351)), `cljn_host_object_new` in [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/98_host_objects.c#L49)), `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L387))  
**Calls** (16): [`Bytes`](clojure-codegen-runtime-00_types_c), [`Cons`](clojure-codegen-runtime-00_types_c), [`HMap`](clojure-codegen-runtime-00_types_c), [`Map`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`Record`](clojure-codegen-runtime-00_types_c), [`Sorted`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`TBox`](clojure-codegen-runtime-00_types_c), [`Vec`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`str_units_before`](clojure-codegen-runtime-95_strings_c), [`host_queue_items`](clojure-codegen-runtime-98_host_objects_c), [`host_queue_p`](clojure-codegen-runtime-98_host_objects_c), [`host_repeat_infinite`](clojure-codegen-runtime-98_host_objects_c), [`host_repeat_p`](clojure-codegen-runtime-98_host_objects_c)  
**Exercised by tests** (10): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L44)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L167)), `test_transient_round_trip` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L346)), `test_mutable_references` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L434)), `test_cons_onto_collection_tail` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L461)), `test_keywords_and_substrings` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L507)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L521)), `test_maps_and_records_as_entry_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L561](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L561)), `test_byte_arrays` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L688](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L688)), `test_persistent_queue_conj_and_seq` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1378))  

### `named_slash`

**c function** · `static` · [lines 509–515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L509-L515)

```c
static size_t named_slash(const Str *s)
```

Return the index of the `/` that separates a namespace in `s`, or `s->len`.

The first `/` separates; a lone "/" has no namespace, and "ns//" names "/".
Pure; does not allocate. O(len).

**Used by** (2): `cljn_name` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L536](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L536)), `cljn_namespace` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L551))  
**Calls** (1): [`Str`](clojure-codegen-runtime-00_types_c)  

### `is_named`

**c function** · `static` · [lines 517–520](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L517-L520)

```c
static int is_named(Value x)
```

Whether `x` is a keyword or symbol, whose Str text is `ns/name` or `name`.

**Used by** (2): `cljn_name` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L532](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L532)), `cljn_namespace` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L547](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L547))  
**Calls** (1): [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_name`

**c function** · `extern` · [lines 528–539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L528-L539)

```c
Value cljn_name(Value x)
```

`(name x)`: the name part of a keyword or symbol, or a string unchanged.

Accepts strings, keywords and symbols; other Values are fatal. Allocates the
result string for keywords and symbols; `x` must be rooted by the caller.
ABI: counterpart `name` in clojure-codegen/src/runtime_abi.rs. O(len).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L467))  
**Calls** (6): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`is_named`](clojure-codegen-runtime-80_core_operations_c), [`named_slash`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L28)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L292))  

### `cljn_namespace`

**c function** · `extern` · [lines 546–553](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L546-L553)

```c
Value cljn_namespace(Value x)
```

`(namespace x)`: the namespace string of a keyword or symbol, or nil.

Other Values are fatal. Allocates the result; `x` must be rooted by the caller.
ABI: counterpart `namespace` in clojure-codegen/src/runtime_abi.rs. O(len).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L468))  
**Calls** (5): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`is_named`](clojure-codegen-runtime-80_core_operations_c), [`named_slash`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L29)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L293))  

### `cljn_symbol`

**c function** · `extern` · [lines 560–570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L560-L570)

```c
Value cljn_symbol(Value x)
```

`(symbol x)`: a symbol with the text of a string or keyword; a symbol unchanged.

Other Values are fatal. Allocates; `x` must be rooted by the caller.
ABI: counterpart `symbol` in clojure-codegen/src/runtime_abi.rs. O(len).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L465))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_sym`](clojure-codegen-runtime-20_values_and_functions_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L26)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L295))  

### `cljn_symbol2`

**c function** · `extern` · [lines 577–587](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L577-L587)

```c
Value cljn_symbol2(Value ns, Value name)
```

`(symbol ns name)`: a symbol from a namespace string (or nil) and a name string.

Non-string arguments are fatal. Allocates; inputs must be rooted by the caller.
ABI: counterpart `symbol2` in clojure-codegen/src/runtime_abi.rs. O(len).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L466))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`sym_from_parts`](clojure-codegen-runtime-20_values_and_functions_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L27)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L298))  

### `cljn_keyword`

**c function** · `extern` · [lines 595–604](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L595-L604)

```c
Value cljn_keyword(Value x)
```

`(keyword x)`: a keyword with the text of a string or symbol; a keyword is
returned unchanged and nil gives nil, as on the JVM (issue #229).

Other Values are fatal. Allocates; `x` must be rooted by the caller.
ABI: counterpart `keyword` in clojure-codegen/src/runtime_abi.rs. O(len).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L430](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L430))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L30)), `test_keywords_and_substrings` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L497)), `test_keywords_are_interned_weakly` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L981](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L981))  

### `cljn_keyword2`

**c function** · `extern` · [lines 612–633](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L612-L633)

```c
Value cljn_keyword2(Value ns, Value name)
```

`(keyword ns name)`: the keyword `:ns/name`, or `:name` when `ns` is nil.

Non-string arguments are fatal. Builds the text in malloc'd memory and
allocates the keyword once; inputs must be rooted by the caller.
ABI: counterpart `keyword2` in clojure-codegen/src/runtime_abi.rs. O(len).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L431](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L431))  
**Calls** (5): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L31)), `test_keywords_and_substrings` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L500](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L500))  

### `ref_require`

**c function** · `static` · [lines 644–649](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L644-L649)

```c
static Ref *ref_require(Value ref, const char *message)
```

Return the Ref behind `ref`, or terminate with the Portuguese `message`.

**Used by** (2): `cljn_ref_get` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L662)), `cljn_ref_put` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L667](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L667))  
**Calls** (3): [`Ref`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_ref_new`

**c function** · `extern` · [lines 653–658](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L653-L658)

```c
Value cljn_ref_new(Value kind, Value value)
```

A fresh reference of tagged-fixnum `kind` holding `value`. Allocates;
GC: `value` must be rooted by the caller. ABI: counterpart `ref_new`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L437](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L437))  
**Calls** (2): [`Ref`](clojure-codegen-runtime-00_types_c), [`obj_alloc`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L84)), `test_mutable_references` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L430](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L430))  

### `cljn_ref_get`

**c function** · `extern` · [lines 662–662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L662)

```c
Value cljn_ref_get(Value ref)
```

The value (or pending thunk) of a reference. Does not allocate; non-references
are fatal. ABI: counterpart `ref_get`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L438))  
**Calls** (1): [`ref_require`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L85)), `test_mutable_references` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L434))  

### `cljn_ref_put`

**c function** · `extern` · [lines 666–671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L666-L671)

```c
Value cljn_ref_put(Value ref, Value kind, Value value)
```

Store `value` with tagged-fixnum `kind` in a reference and return `value`.
Does not allocate; non-references are fatal. ABI: counterpart `ref_put`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L439))  
**Calls** (2): [`Ref`](clojure-codegen-runtime-00_types_c), [`ref_require`](clojure-codegen-runtime-80_core_operations_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L86)), `test_mutable_references` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L439))  

### `cljn_ref_kind`

**c function** · `extern` · [lines 675–675](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L675)

```c
Value cljn_ref_kind(Value x)
```

The tagged-fixnum kind of a reference, or -1 for any other value. Pure.
ABI: counterpart `ref_kind`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L440))  
**Calls** (2): [`Ref`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L87)), `test_mutable_references` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L435))
