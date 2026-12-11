# `src/compiler/clojure-codegen/runtime/140_reader.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [140_reader.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c) · **Language:** C · **Lines:** 351 · **Functions:** 22 (13 documented)

## Overview

Runtime EDN reader used by read-string.

Recursive descent produces native Values for nil, booleans, fixnum integers,
strings, keywords, characters, vectors, maps, sets, and lists. Symbols,
floats, ratios, and other reader macros are unsupported and terminate through
the fatal diagnostic path.

Trivia matches the compiler reader: separators are the comma and the UTF-8
decoded Character.isWhitespace domain, and a `;` comment ends at CR, LF, or end
of input.

GC: parsing runs in a bounded no-GC region because partial structures are not
individually rooted. Allocation is bounded by the already-resident input.

## At a glance

- **Defines:** 22 c function, 1 struct
- **Entry points** (public or exported): `cljn_read_string`, `cljn_read_from`, `cljn_reader_eof`
- **Used by:** [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (3)
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (6), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (4), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (4), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (3), [85_writers.c](clojure-codegen-runtime-85_writers_c) (3), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (1), [30_vector.c](clojure-codegen-runtime-30_vector_c) (1), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (6), [edn_read_fuzz.c](clojure-codegen-tests-fuzz-edn_read_fuzz_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L18) | struct | `(anonymous)` | *undocumented* |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L24) | c function | `rs_fail` | Reader parse errors are catchable: throw {:kind :invalid-input} so read/ read-string callers can recover with try/catch instead of aborting. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L32) | c function | `rs_peek` | *undocumented* |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L40) | c function | `rs_is_whitespace` | True when code point `cp` is whitespace for Character.isWhitespace on the JDK 21 tables: U+0009..U+000D, U+001C..U+0020, U+1680, U+2000..U+2006, U+2008..U+200A… |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L55) | c function | `rs_char_len` | Byte length of the UTF-8 character at the cursor, or 0 at end of input. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L66) | c function | `rs_separator_len` | Byte length of the separator (whitespace or comma) at the cursor, or 0 when the cursor is at end of input or on any other character. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L77) | c function | `rs_at_delim` | True when the cursor ends a token: end of input, a separator, a collection bracket, a string quote, or a comment. |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L87) | c function | `rs_skip_token` | Advances the cursor over whole UTF-8 characters up to the next delimiter. |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L95) | c function | `rs_skip_comment` | Consumes a line comment through its CR or LF terminator, or to end of input, as LispReader$CommentReader does. |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L105) | c function | `rs_ws` | Consumes separators and line comments before the next form. |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L124) | c function | `rs_digits_value` | Stores the decimal value of the `len` ASCII digits at `digits` in `*out` and returns 1, or returns 0 when the value exceeds `limit`. |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L137) | c function | `rs_number` | *undocumented* |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L155) | c function | `rs_string` | *undocumented* |
| [181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L181) | c function | `rs_keyword` | *undocumented* |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L188) | c function | `rs_char` | *undocumented* |
| [220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L220) | c function | `rs_vector` | *undocumented* |
| [231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L231) | c function | `rs_set` | *undocumented* |
| [242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L242) | c function | `rs_map` | *undocumented* |
| [261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L261) | c function | `rs_list` | Reads a list. |
| [283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L283) | c function | `rs_form` | *undocumented* |
| [316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L316) | c function | `cljn_read_string` | Parse and return the first supported EDN value in runtime string `sv`. |
| [328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L328) | c function | `cljn_read_from` | Read one form from an open string reader, advancing its position. |
| [342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L342) | c function | `cljn_reader_eof` | True when a string reader has only whitespace remaining; consumes that whitespace so a following read-from starts at end-of-input. |

## Items

### `(anonymous)`

**struct** · [lines 18–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L18)

```c
typedef struct { const char *p; int64_t len; int64_t pos; } RS;
```

*undocumented.*

### `rs_fail`

**c function** · `static` · [lines 24–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L24-L30)

```c
static void rs_fail(void)
```

Reader parse errors are catchable: throw {:kind :invalid-input} so read/
read-string callers can recover with try/catch instead of aborting.

**Used by** (9): `rs_number` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L144)), `rs_string` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L177)), `rs_char` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L190)), `rs_vector` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L227)), `rs_set` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L238)), `rs_map` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L249)), `rs_list` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L272)), `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L286)), `cljn_read_from` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L330))  
**Calls** (4): [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c)  

### `rs_peek`

**c function** · `static` · [lines 32–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L32)

```c
static int rs_peek(RS *r)
```

*undocumented.*

**Used by** (7): `rs_ws` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L112)), `rs_number` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L139)), `rs_vector` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L225)), `rs_set` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L236)), `rs_map` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L247)), `rs_list` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L266)), `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L285))  

### `rs_is_whitespace`

**c function** · `static` · [lines 40–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L40-L51)

```c
static int rs_is_whitespace(uint32_t cp)
```

True when code point `cp` is whitespace for Character.isWhitespace on the
JDK 21 tables: U+0009..U+000D, U+001C..U+0020, U+1680, U+2000..U+2006,
U+2008..U+200A, U+2028, U+2029, U+205F, and U+3000. NEL (U+0085) and the
non-breaking spaces U+00A0, U+2007, and U+202F are token constituents.
INVARIANT: mirrors clojure-reader `trivia::is_whitespace`, so compiled and
runtime reads split source text identically.

**Used by** (1): `rs_separator_len` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L72))  

### `rs_char_len`

**c function** · `static` · [lines 55–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L55-L62)

```c
static int rs_char_len(const RS *r)
```

Byte length of the UTF-8 character at the cursor, or 0 at end of input.
An invalid or truncated sequence counts as one byte.

**Used by** (2): `rs_skip_token` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L89)), `rs_char` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L192))  
**Calls** (1): [`utf8_decode`](clojure-codegen-runtime-85_writers_c)  
**Exercised by tests** (1): `test_reader_separators_decode_utf8` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1449))  

### `rs_separator_len`

**c function** · `static` · [lines 66–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L66-L73)

```c
static int rs_separator_len(const RS *r)
```

Byte length of the separator (whitespace or comma) at the cursor, or 0 when
the cursor is at end of input or on any other character.

**Used by** (2): `rs_at_delim` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L83)), `rs_ws` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L107))  
**Calls** (2): [`rs_is_whitespace`](clojure-codegen-runtime-140_reader_c), [`utf8_decode`](clojure-codegen-runtime-85_writers_c)  
**Exercised by tests** (1): `test_reader_separators_decode_utf8` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1429))  

### `rs_at_delim`

**c function** · `static` · [lines 77–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L77-L84)

```c
static int rs_at_delim(const RS *r)
```

True when the cursor ends a token: end of input, a separator, a collection
bracket, a string quote, or a comment.

**Used by** (1): `rs_skip_token` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L88))  
**Calls** (1): [`rs_separator_len`](clojure-codegen-runtime-140_reader_c)  
**Exercised by tests** (1): `test_reader_separators_decode_utf8` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1454))  

### `rs_skip_token`

**c function** · `static` · [lines 87–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L87-L91)

```c
static void rs_skip_token(RS *r)
```

Advances the cursor over whole UTF-8 characters up to the next delimiter.

**Used by** (3): `rs_keyword` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L184)), `rs_char` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L193)), `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L304))  
**Calls** (2): [`rs_at_delim`](clojure-codegen-runtime-140_reader_c), [`rs_char_len`](clojure-codegen-runtime-140_reader_c)  
**Exercised by tests** (1): `test_reader_separators_decode_utf8` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1455](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1455))  

### `rs_skip_comment`

**c function** · `static` · [lines 95–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L95-L102)

```c
static void rs_skip_comment(RS *r)
```

Consumes a line comment through its CR or LF terminator, or to end of input,
as LispReader$CommentReader does. The cursor starts on the `;`.

**Used by** (1): `rs_ws` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L115))  

### `rs_ws`

**c function** · `static` · [lines 105–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L105-L117)

```c
static void rs_ws(RS *r)
```

Consumes separators and line comments before the next form.

**Used by** (6): `rs_vector` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L224)), `rs_set` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L235)), `rs_map` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L246)), `rs_list` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L265)), `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L284)), `cljn_reader_eof` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L347))  
**Calls** (3): [`rs_peek`](clojure-codegen-runtime-140_reader_c), [`rs_separator_len`](clojure-codegen-runtime-140_reader_c), [`rs_skip_comment`](clojure-codegen-runtime-140_reader_c)  
**Exercised by tests** (1): `test_reader_separators_decode_utf8` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1452))  

### `rs_digits_value`

**c function** · `static` · [lines 124–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L124-L135)

```c
static int rs_digits_value(const char *digits, int64_t len, int64_t limit, int64_t *out)
```

Stores the decimal value of the `len` ASCII digits at `digits` in `*out` and
returns 1, or returns 0 when the value exceeds `limit`. The runtime has only
fixnums, so a literal outside FIXNUM_MIN..FIXNUM_MAX is invalid input rather
than a BigInt as on the JVM. INVARIANT: the check runs before each multiply,
so the accumulator never overflows int64_t.

**Used by** (1): `rs_number` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L149))  

### `rs_number`

**c function** · `static` · [lines 137–153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L137-L153)

```c
static Value rs_number(RS *r)
```

*undocumented.*

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L300))  
**Calls** (3): [`rs_digits_value`](clojure-codegen-runtime-140_reader_c), [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_peek`](clojure-codegen-runtime-140_reader_c)  

### `rs_string`

**c function** · `static` · [lines 155–179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L155-L179)

```c
static Value rs_string(RS *r)
```

*undocumented.*

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L295))  
**Calls** (4): [`xalloc`](clojure-codegen-runtime-10_gc_c), [`xrealloc`](clojure-codegen-runtime-10_gc_c), [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  

### `rs_keyword`

**c function** · `static` · [lines 181–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L181-L186)

```c
static Value rs_keyword(RS *r)
```

*undocumented.*

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L296))  
**Calls** (2): [`rs_skip_token`](clojure-codegen-runtime-140_reader_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c)  

### `rs_char`

**c function** · `static` · [lines 188–218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L188-L218)

```c
static Value rs_char(RS *r)
```

*undocumented.*

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L297))  
**Calls** (4): [`rs_char_len`](clojure-codegen-runtime-140_reader_c), [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_skip_token`](clojure-codegen-runtime-140_reader_c), [`utf8_decode`](clojure-codegen-runtime-85_writers_c)  

### `rs_vector`

**c function** · `static` · [lines 220–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L220-L230)

```c
static Value rs_vector(RS *r)
```

*undocumented.*

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L287))  
**Calls** (6): [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_form`](clojure-codegen-runtime-140_reader_c), [`rs_peek`](clojure-codegen-runtime-140_reader_c), [`rs_ws`](clojure-codegen-runtime-140_reader_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_conj`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `rs_set`

**c function** · `static` · [lines 231–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L231-L241)

```c
static Value rs_set(RS *r)
```

*undocumented.*

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L292))  
**Calls** (6): [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_form`](clojure-codegen-runtime-140_reader_c), [`rs_peek`](clojure-codegen-runtime-140_reader_c), [`rs_ws`](clojure-codegen-runtime-140_reader_c), [`cljn_set_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_conj`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `rs_map`

**c function** · `static` · [lines 242–256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L242-L256)

```c
static Value rs_map(RS *r)
```

*undocumented.*

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L289))  
**Calls** (6): [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_form`](clojure-codegen-runtime-140_reader_c), [`rs_peek`](clojure-codegen-runtime-140_reader_c), [`rs_ws`](clojure-codegen-runtime-140_reader_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_assoc`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `rs_list`

**c function** · `static` · [lines 261–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L261-L281)

```c
static Value rs_list(RS *r)
```

Reads a list. Items are consed in reverse onto GC-managed cells and then
reversed, so a nested rs_fail that unwinds past this frame leaves no malloc'd
buffer behind.
GC: the caller holds the no-GC region, so the partial cells stay valid.

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L288))  
**Calls** (5): [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_form`](clojure-codegen-runtime-140_reader_c), [`rs_peek`](clojure-codegen-runtime-140_reader_c), [`rs_ws`](clojure-codegen-runtime-140_reader_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c)  

### `rs_form`

**c function** · `static` · [lines 283–312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L283-L312)

```c
static Value rs_form(RS *r)
```

*undocumented.*

**Used by** (7): `(top level)` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L20)), `rs_vector` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L228)), `rs_set` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L239)), `rs_map` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L250)), `rs_list` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L274)), `cljn_read_string` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L321)), `cljn_read_from` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L334))  
**Calls** (12): [`rs_char`](clojure-codegen-runtime-140_reader_c), [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_keyword`](clojure-codegen-runtime-140_reader_c), [`rs_list`](clojure-codegen-runtime-140_reader_c), [`rs_map`](clojure-codegen-runtime-140_reader_c), [`rs_number`](clojure-codegen-runtime-140_reader_c), [`rs_peek`](clojure-codegen-runtime-140_reader_c), [`rs_set`](clojure-codegen-runtime-140_reader_c), [`rs_skip_token`](clojure-codegen-runtime-140_reader_c), [`rs_string`](clojure-codegen-runtime-140_reader_c), [`rs_vector`](clojure-codegen-runtime-140_reader_c), [`rs_ws`](clojure-codegen-runtime-140_reader_c)  

### `cljn_read_string`

**c function** · `extern` · [lines 316–324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L316-L324)

```c
Value cljn_read_string(Value sv)
```

Parse and return the first supported EDN value in runtime string `sv`.
Parse errors throw {:kind :invalid-input} (catchable by read-string callers).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L568](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L568))  
**Calls** (3): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`rs_form`](clojure-codegen-runtime-140_reader_c)  
**Exercised by tests** (2): `read_string_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1473](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1473)), `LLVMFuzzerTestOneInput` in [edn_read_fuzz.c](clojure-codegen-tests-fuzz-edn_read_fuzz_c) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/fuzz/edn_read_fuzz.c#L21))  

### `cljn_read_from`

**c function** · `extern` · [lines 328–338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L328-L338)

```c
Value cljn_read_from(Value rv)
```

Read one form from an open string reader, advancing its position. Parse errors
throw {:kind :invalid-input}. Only string readers are supported.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L569](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L569))  
**Calls** (3): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_form`](clojure-codegen-runtime-140_reader_c)  

### `cljn_reader_eof`

**c function** · `extern` · [lines 342–350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L342-L350)

```c
Value cljn_reader_eof(Value rv)
```

True when a string reader has only whitespace remaining; consumes that
whitespace so a following read-from starts at end-of-input.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L570))  
**Calls** (3): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`rs_ws`](clojure-codegen-runtime-140_reader_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)
