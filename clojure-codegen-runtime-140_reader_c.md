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

### `rs_peek`

**c function** · `static` · [lines 32–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L32)

```c
static int rs_peek(RS *r)
```

*undocumented.*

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

### `rs_char_len`

**c function** · `static` · [lines 55–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L55-L62)

```c
static int rs_char_len(const RS *r)
```

Byte length of the UTF-8 character at the cursor, or 0 at end of input.
An invalid or truncated sequence counts as one byte.

### `rs_separator_len`

**c function** · `static` · [lines 66–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L66-L73)

```c
static int rs_separator_len(const RS *r)
```

Byte length of the separator (whitespace or comma) at the cursor, or 0 when
the cursor is at end of input or on any other character.

### `rs_at_delim`

**c function** · `static` · [lines 77–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L77-L84)

```c
static int rs_at_delim(const RS *r)
```

True when the cursor ends a token: end of input, a separator, a collection
bracket, a string quote, or a comment.

### `rs_skip_token`

**c function** · `static` · [lines 87–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L87-L91)

```c
static void rs_skip_token(RS *r)
```

Advances the cursor over whole UTF-8 characters up to the next delimiter.

### `rs_skip_comment`

**c function** · `static` · [lines 95–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L95-L102)

```c
static void rs_skip_comment(RS *r)
```

Consumes a line comment through its CR or LF terminator, or to end of input,
as LispReader$CommentReader does. The cursor starts on the `;`.

### `rs_ws`

**c function** · `static` · [lines 105–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L105-L117)

```c
static void rs_ws(RS *r)
```

Consumes separators and line comments before the next form.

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

### `rs_number`

**c function** · `static` · [lines 137–153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L137-L153)

```c
static Value rs_number(RS *r)
```

*undocumented.*

### `rs_string`

**c function** · `static` · [lines 155–179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L155-L179)

```c
static Value rs_string(RS *r)
```

*undocumented.*

### `rs_keyword`

**c function** · `static` · [lines 181–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L181-L186)

```c
static Value rs_keyword(RS *r)
```

*undocumented.*

### `rs_char`

**c function** · `static` · [lines 188–218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L188-L218)

```c
static Value rs_char(RS *r)
```

*undocumented.*

### `rs_vector`

**c function** · `static` · [lines 220–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L220-L230)

```c
static Value rs_vector(RS *r)
```

*undocumented.*

### `rs_set`

**c function** · `static` · [lines 231–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L231-L241)

```c
static Value rs_set(RS *r)
```

*undocumented.*

### `rs_map`

**c function** · `static` · [lines 242–256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L242-L256)

```c
static Value rs_map(RS *r)
```

*undocumented.*

### `rs_list`

**c function** · `static` · [lines 261–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L261-L281)

```c
static Value rs_list(RS *r)
```

Reads a list. Items are consed in reverse onto GC-managed cells and then
reversed, so a nested rs_fail that unwinds past this frame leaves no malloc'd
buffer behind.
GC: the caller holds the no-GC region, so the partial cells stay valid.

### `rs_form`

**c function** · `static` · [lines 283–312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L283-L312)

```c
static Value rs_form(RS *r)
```

*undocumented.*

### `cljn_read_string`

**c function** · `extern` · [lines 316–324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L316-L324)

```c
Value cljn_read_string(Value sv)
```

Parse and return the first supported EDN value in runtime string `sv`.
Parse errors throw {:kind :invalid-input} (catchable by read-string callers).

### `cljn_read_from`

**c function** · `extern` · [lines 328–338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L328-L338)

```c
Value cljn_read_from(Value rv)
```

Read one form from an open string reader, advancing its position. Parse errors
throw {:kind :invalid-input}. Only string readers are supported.

### `cljn_reader_eof`

**c function** · `extern` · [lines 342–350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/140_reader.c#L342-L350)

```c
Value cljn_reader_eof(Value rv)
```

True when a string reader has only whitespace remaining; consumes that
whitespace so a following read-from starts at end-of-input.
