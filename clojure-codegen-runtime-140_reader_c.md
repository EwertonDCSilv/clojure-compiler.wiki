# `src/compiler/clojure-codegen/runtime/140_reader.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [140_reader.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c) · **Language:** C · **Lines:** 374 · **Functions:** 22 (22 documented)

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
- **Depends on:** [00_types.c](clojure-codegen-runtime-00_types_c) (6), [10_gc.c](clojure-codegen-runtime-10_gc_c) (6), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (4), [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) (4), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (3), [85_writers.c](clojure-codegen-runtime-85_writers_c) (3), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (1), [30_vector.c](clojure-codegen-runtime-30_vector_c) (1), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (6), [edn_read_fuzz.c](clojure-codegen-tests-fuzz-edn_read_fuzz_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L20) | struct | `RS` | Reader cursor over the UTF-8 text `p[0..len)` of the source Str; `pos` is the byte offset of the next character. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L26) | c function | `rs_fail` | Reader parse errors are catchable: throw {:kind :invalid-input} so read/ read-string callers can recover with try/catch instead of aborting. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L35) | c function | `rs_peek` | Byte at the cursor as 0..255, or -1 at end of input; does not advance. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L43) | c function | `rs_is_whitespace` | True when code point `cp` is whitespace for Character.isWhitespace on the JDK 21 tables: U+0009..U+000D, U+001C..U+0020, U+1680, U+2000..U+2006, U+2008..U+200A… |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L58) | c function | `rs_char_len` | Byte length of the UTF-8 character at the cursor, or 0 at end of input. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L69) | c function | `rs_separator_len` | Byte length of the separator (whitespace or comma) at the cursor, or 0 when the cursor is at end of input or on any other character. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L80) | c function | `rs_at_delim` | True when the cursor ends a token: end of input, a separator, a collection bracket, a string quote, or a comment. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L90) | c function | `rs_skip_token` | Advances the cursor over whole UTF-8 characters up to the next delimiter. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L98) | c function | `rs_skip_comment` | Consumes a line comment through its CR or LF terminator, or to end of input, as LispReader$CommentReader does. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L108) | c function | `rs_ws` | Consumes separators and line comments before the next form. |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L127) | c function | `rs_digits_value` | Stores the decimal value of the `len` ASCII digits at `digits` in `*out` and returns 1, or returns 0 when the value exceeds `limit`. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L143) | c function | `rs_number` | Read an optionally signed decimal integer as a fixnum. |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L165) | c function | `rs_string` | Read a string literal from its opening quote. |
| [193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L193) | c function | `rs_keyword` | Read a keyword from its colon: the rest of the token, namespace included, names the interned keyword. |
| [203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L203) | c function | `rs_char` | Read a character literal from its backslash: one UTF-8 character, `\u` followed by hex digits, or the names space, newline, tab, return, formfeed and backspace. |
| [236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L236) | c function | `rs_vector` | Read a vector from `[` by conjoining each form; end of input fails. |
| [249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L249) | c function | `rs_set` | Read a set from the `{` of `#{`. |
| [262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L262) | c function | `rs_map` | Read a map from `{`. |
| [281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L281) | c function | `rs_list` | Reads a list. |
| [306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L306) | c function | `rs_form` | Read one form after any whitespace: a list, vector, map, set, string, keyword, character, integer, `nil`, `true` or `false`. |
| [339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L339) | c function | `cljn_read_string` | Parse and return the first supported EDN value in runtime string `sv`. |
| [351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L351) | c function | `cljn_read_from` | Read one form from an open string reader, advancing its position. |
| [365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L365) | c function | `cljn_reader_eof` | True when a string reader has only whitespace remaining; consumes that whitespace so a following read-from starts at end-of-input. |

## Items

### `RS`

**struct** · [lines 20–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L20)

```c
typedef struct { … } RS;
```

Reader cursor over the UTF-8 text `p[0..len)` of the source Str; `pos` is the
byte offset of the next character.

### `rs_fail`

**c function** · `static` · [lines 26–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L26-L32)

```c
static void rs_fail(void)
```

Reader parse errors are catchable: throw {:kind :invalid-input} so read/
read-string callers can recover with try/catch instead of aborting.

**Used by** (9): `rs_number` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L150)), `rs_string` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L187)), `rs_char` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L205)), `rs_vector` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L243)), `rs_set` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L256)), `rs_map` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L269)), `rs_list` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L292)), `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L309)), `cljn_read_from` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L353))  
**Calls** (4): [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_map_set`](clojure-codegen-runtime-40_hash_collections_c)  

### `rs_peek`

**c function** · `static` · [lines 35–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L35)

```c
static int rs_peek(RS *r)
```

Byte at the cursor as 0..255, or -1 at end of input; does not advance.

**Used by** (7): `rs_ws` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L115)), `rs_number` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L145)), `rs_vector` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L241)), `rs_set` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L254)), `rs_map` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L267)), `rs_list` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L286)), `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L308))  

### `rs_is_whitespace`

**c function** · `static` · [lines 43–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L43-L54)

```c
static int rs_is_whitespace(uint32_t cp)
```

True when code point `cp` is whitespace for Character.isWhitespace on the
JDK 21 tables: U+0009..U+000D, U+001C..U+0020, U+1680, U+2000..U+2006,
U+2008..U+200A, U+2028, U+2029, U+205F, and U+3000. NEL (U+0085) and the
non-breaking spaces U+00A0, U+2007, and U+202F are token constituents.
INVARIANT: mirrors clojure-reader `trivia::is_whitespace`, so compiled and
runtime reads split source text identically.

**Used by** (1): `rs_separator_len` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L75))  

### `rs_char_len`

**c function** · `static` · [lines 58–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L58-L65)

```c
static int rs_char_len(const RS *r)
```

Byte length of the UTF-8 character at the cursor, or 0 at end of input.
An invalid or truncated sequence counts as one byte.

**Used by** (2): `rs_skip_token` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L92)), `rs_char` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L207))  
**Calls** (1): [`utf8_decode`](clojure-codegen-runtime-85_writers_c)  
**Exercised by tests** (1): `test_reader_separators_decode_utf8` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1449))  

### `rs_separator_len`

**c function** · `static` · [lines 69–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L69-L76)

```c
static int rs_separator_len(const RS *r)
```

Byte length of the separator (whitespace or comma) at the cursor, or 0 when
the cursor is at end of input or on any other character.

**Used by** (2): `rs_at_delim` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L86)), `rs_ws` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L110))  
**Calls** (2): [`rs_is_whitespace`](clojure-codegen-runtime-140_reader_c), [`utf8_decode`](clojure-codegen-runtime-85_writers_c)  
**Exercised by tests** (1): `test_reader_separators_decode_utf8` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1429))  

### `rs_at_delim`

**c function** · `static` · [lines 80–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L80-L87)

```c
static int rs_at_delim(const RS *r)
```

True when the cursor ends a token: end of input, a separator, a collection
bracket, a string quote, or a comment.

**Used by** (1): `rs_skip_token` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L91))  
**Calls** (1): [`rs_separator_len`](clojure-codegen-runtime-140_reader_c)  
**Exercised by tests** (1): `test_reader_separators_decode_utf8` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1454))  

### `rs_skip_token`

**c function** · `static` · [lines 90–94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L90-L94)

```c
static void rs_skip_token(RS *r)
```

Advances the cursor over whole UTF-8 characters up to the next delimiter.

**Used by** (3): `rs_keyword` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L196)), `rs_char` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L208)), `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L327))  
**Calls** (2): [`rs_at_delim`](clojure-codegen-runtime-140_reader_c), [`rs_char_len`](clojure-codegen-runtime-140_reader_c)  
**Exercised by tests** (1): `test_reader_separators_decode_utf8` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1455](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1455))  

### `rs_skip_comment`

**c function** · `static` · [lines 98–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L98-L105)

```c
static void rs_skip_comment(RS *r)
```

Consumes a line comment through its CR or LF terminator, or to end of input,
as LispReader$CommentReader does. The cursor starts on the `;`.

**Used by** (1): `rs_ws` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L118))  

### `rs_ws`

**c function** · `static` · [lines 108–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L108-L120)

```c
static void rs_ws(RS *r)
```

Consumes separators and line comments before the next form.

**Used by** (6): `rs_vector` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L240)), `rs_set` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L253)), `rs_map` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L266)), `rs_list` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L285)), `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L307)), `cljn_reader_eof` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L370))  
**Calls** (3): [`rs_peek`](clojure-codegen-runtime-140_reader_c), [`rs_separator_len`](clojure-codegen-runtime-140_reader_c), [`rs_skip_comment`](clojure-codegen-runtime-140_reader_c)  
**Exercised by tests** (1): `test_reader_separators_decode_utf8` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1452))  

### `rs_digits_value`

**c function** · `static` · [lines 127–138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L127-L138)

```c
static int rs_digits_value(const char *digits, int64_t len, int64_t limit, int64_t *out)
```

Stores the decimal value of the `len` ASCII digits at `digits` in `*out` and
returns 1, or returns 0 when the value exceeds `limit`. The runtime has only
fixnums, so a literal outside FIXNUM_MIN..FIXNUM_MAX is invalid input rather
than a BigInt as on the JVM. INVARIANT: the check runs before each multiply,
so the accumulator never overflows int64_t.

**Used by** (1): `rs_number` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L155))  

### `rs_number`

**c function** · `static` · [lines 143–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L143-L159)

```c
static Value rs_number(RS *r)
```

Read an optionally signed decimal integer as a fixnum. Floating-point, ratio,
BigInt and BigDecimal syntax (`.`, `e`, `/`, `M` or `N` after the digits) and
values outside the fixnum range fail with `:invalid-input`.

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L323))  
**Calls** (3): [`rs_digits_value`](clojure-codegen-runtime-140_reader_c), [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_peek`](clojure-codegen-runtime-140_reader_c)  

### `rs_string`

**c function** · `static` · [lines 165–189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L165-L189)

```c
static Value rs_string(RS *r)
```

Read a string literal from its opening quote. The escapes `\n`, `\t`, `\r`,
`\"` and `\\` are decoded; any other escaped character, including `u`, stands
for itself, where the JVM reader decodes or rejects it. An unterminated string
fails with `:invalid-input`.

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L318))  
**Calls** (4): [`xalloc`](clojure-codegen-runtime-10_gc_c), [`xrealloc`](clojure-codegen-runtime-10_gc_c), [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  

### `rs_keyword`

**c function** · `static` · [lines 193–198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L193-L198)

```c
static Value rs_keyword(RS *r)
```

Read a keyword from its colon: the rest of the token, namespace included,
names the interned keyword. `::` keywords are not auto-resolved.

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L319))  
**Calls** (2): [`rs_skip_token`](clojure-codegen-runtime-140_reader_c), [`cljn_kw`](clojure-codegen-runtime-20_values_and_functions_c)  

### `rs_char`

**c function** · `static` · [lines 203–233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L203-L233)

```c
static Value rs_char(RS *r)
```

Read a character literal from its backslash: one UTF-8 character, `\u`
followed by hex digits, or the names space, newline, tab, return, formfeed
and backspace. Anything else fails with `:invalid-input`.

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L320))  
**Calls** (4): [`rs_char_len`](clojure-codegen-runtime-140_reader_c), [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_skip_token`](clojure-codegen-runtime-140_reader_c), [`utf8_decode`](clojure-codegen-runtime-85_writers_c)  

### `rs_vector`

**c function** · `static` · [lines 236–246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L236-L246)

```c
static Value rs_vector(RS *r)
```

Read a vector from `[` by conjoining each form; end of input fails.

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L310))  
**Calls** (6): [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_form`](clojure-codegen-runtime-140_reader_c), [`rs_peek`](clojure-codegen-runtime-140_reader_c), [`rs_ws`](clojure-codegen-runtime-140_reader_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_conj`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `rs_set`

**c function** · `static` · [lines 249–259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L249-L259)

```c
static Value rs_set(RS *r)
```

Read a set from the `{` of `#{`. Duplicate elements collapse, where the JVM
reader rejects them.

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L315))  
**Calls** (6): [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_form`](clojure-codegen-runtime-140_reader_c), [`rs_peek`](clojure-codegen-runtime-140_reader_c), [`rs_ws`](clojure-codegen-runtime-140_reader_c), [`cljn_set_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_conj`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `rs_map`

**c function** · `static` · [lines 262–276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L262-L276)

```c
static Value rs_map(RS *r)
```

Read a map from `{`. A key without a value fails; a duplicate key keeps the
last value, where the JVM reader rejects it.

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L312))  
**Calls** (6): [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_form`](clojure-codegen-runtime-140_reader_c), [`rs_peek`](clojure-codegen-runtime-140_reader_c), [`rs_ws`](clojure-codegen-runtime-140_reader_c), [`cljn_map_alloc`](clojure-codegen-runtime-40_hash_collections_c), [`cljn_assoc`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `rs_list`

**c function** · `static` · [lines 281–301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L281-L301)

```c
static Value rs_list(RS *r)
```

Reads a list. Items are consed in reverse onto GC-managed cells and then
reversed, so a nested rs_fail that unwinds past this frame leaves no malloc'd
buffer behind.
GC: the caller holds the no-GC region, so the partial cells stay valid.

**Used by** (1): `rs_form` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L311))  
**Calls** (6): [`Cons`](clojure-codegen-runtime-00_types_c), [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_form`](clojure-codegen-runtime-140_reader_c), [`rs_peek`](clojure-codegen-runtime-140_reader_c), [`rs_ws`](clojure-codegen-runtime-140_reader_c), [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c)  

### `rs_form`

**c function** · `static` · [lines 306–335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L306-L335)

```c
static Value rs_form(RS *r)
```

Read one form after any whitespace: a list, vector, map, set, string, keyword,
character, integer, `nil`, `true` or `false`. Symbols, other dispatch macros
and end of input fail with `:invalid-input`.

**Used by** (7): `(top level)` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L22)), `rs_vector` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L244)), `rs_set` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L257)), `rs_map` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L270)), `rs_list` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L294)), `cljn_read_string` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L344)), `cljn_read_from` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L357))  
**Calls** (12): [`rs_char`](clojure-codegen-runtime-140_reader_c), [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_keyword`](clojure-codegen-runtime-140_reader_c), [`rs_list`](clojure-codegen-runtime-140_reader_c), [`rs_map`](clojure-codegen-runtime-140_reader_c), [`rs_number`](clojure-codegen-runtime-140_reader_c), [`rs_peek`](clojure-codegen-runtime-140_reader_c), [`rs_set`](clojure-codegen-runtime-140_reader_c), [`rs_skip_token`](clojure-codegen-runtime-140_reader_c), [`rs_string`](clojure-codegen-runtime-140_reader_c), [`rs_vector`](clojure-codegen-runtime-140_reader_c), [`rs_ws`](clojure-codegen-runtime-140_reader_c)  

### `cljn_read_string`

**c function** · `extern` · [lines 339–347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L339-L347)

```c
Value cljn_read_string(Value sv)
```

Parse and return the first supported EDN value in runtime string `sv`.
Parse errors throw {:kind :invalid-input} (catchable by read-string callers).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L582](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L582))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`rs_form`](clojure-codegen-runtime-140_reader_c)  
**Exercised by tests** (2): `read_string_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1473](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1473)), `LLVMFuzzerTestOneInput` in [edn_read_fuzz.c](clojure-codegen-tests-fuzz-edn_read_fuzz_c) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/fuzz/edn_read_fuzz.c#L21))  

### `cljn_read_from`

**c function** · `extern` · [lines 351–361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L351-L361)

```c
Value cljn_read_from(Value rv)
```

Read one form from an open string reader, advancing its position. Parse errors
throw {:kind :invalid-input}. Only string readers are supported.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L583](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L583))  
**Calls** (5): [`Reader`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`rs_fail`](clojure-codegen-runtime-140_reader_c), [`rs_form`](clojure-codegen-runtime-140_reader_c)  

### `cljn_reader_eof`

**c function** · `extern` · [lines 365–373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L365-L373)

```c
Value cljn_reader_eof(Value rv)
```

True when a string reader has only whitespace remaining; consumes that
whitespace so a following read-from starts at end-of-input.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L584](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L584))  
**Calls** (5): [`Reader`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`rs_ws`](clojure-codegen-runtime-140_reader_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c)
