# `src/compiler/clojure-codegen/runtime/95_strings.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [95_strings.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c) · **Language:** C · **Lines:** 485 · **Functions:** 32 (32 documented)

## Overview

String search, replacement, ASCII case mapping, trimming (issue #230),
substrings and capitalization (issue #229).

These entries back the regex-free native `clojure.string` namespace and the
view of strings as sequences of UTF-16 units (issues #216, #322). Strings are
generalized UTF-8 (WTF-8) byte arrays: valid UTF-8 plus the 3-byte encoding of
an unpaired surrogate. Substring search compares bytes: the encoding is
self-synchronizing and a byte match is a code-point match.

INVARIANT: every index visible to Clojure code (`count`, `nth`, `get`, `subs`,
`index-of`, seq positions) counts UTF-16 code units, as on the JVM (ADR-0021).
A character outside the BMP is one 4-byte sequence and two units; reading
either unit yields its surrogate half. INVARIANT: strings built by
cljn_str_from and cljn_str_concat hold no adjacent high/low surrogate pair; it
is joined into its 4-byte character, so equal texts have equal bytes. Unit
indices are converted to byte offsets by scanning, so they cost O(n). Case mapping changes
ASCII letters only; trimming removes the ASCII characters that Java's
Character.isWhitespace accepts. Non-ASCII text is left unchanged.

Ownership: results are fresh runtime strings; temporary buffers are freed
before returning. GC: every Value input must be rooted by the caller; a result
is allocated once, after its bytes are prepared in malloc'd memory.
ABI: counterparts in clojure-codegen/src/runtime_abi.rs (`str_*` fields).

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L28) | c function | `str_copy` | Copy `n` bytes; empty strings have NULL data, which memcpy may not receive. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L36) | c function | `str_bytes_equal` | Whether `n` bytes at `a` and `b` are equal; NULL is fine when `n` is 0. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L41) | c function | `str_require` | Abort with `message` unless `v` is a runtime string. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L49) | c function | `str_is_lead` | Whether byte `c` starts a UTF-8 character rather than continuing one. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L55) | c function | `str_lead_units` | UTF-16 units of the character whose lead byte is `c`: 2 for a 4-byte sequence (outside the BMP), 0 for a continuation byte, otherwise 1. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L64) | c function | `str_units_before` | Number of UTF-16 units of the characters that start in bytes [0, end) of `s`. |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L73) | c function | `str_width_at` | Byte width of the character starting at offset `at` of `s`, clamped to its end. |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L84) | c function | `str_unit_offset` | Byte offset of the character holding UTF-16 unit `index` (>= 0) of `s`. |
| [104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L104) | c function | `str_code_at` | Code point of the character at byte offset `at` (< len) of `s`. |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L110) | c function | `str_surrogate` | The high (`low` == 0) or low surrogate half of astral code point `code`. |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L117) | c function | `str_unit_at` | UTF-16 unit `index` of `s` as an immediate Char (a surrogate half for a character outside the BMP), or MNOTFOUND out of range. |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L131) | c function | `str_cons_char` | Prepends Char `code` to the rooted list at gc_sp - 1. |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L142) | c function | `str_unit_seq` | The UTF-16 units of string `s` from unit `skip` on, as a fresh list of immediate Chars (both surrogate halves for a character outside the BMP), or EMPTY. |
| [171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L171) | c function | `str_is_surrogate3` | Whether the 3 bytes at `p` encode a surrogate in WTF-8: low (`low` != 0, DC00.. |
| [182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L182) | c function | `str_join_surrogates` | Joins each 3-byte high surrogate immediately followed by a 3-byte low surrogate in `data[0..len)` into the 4-byte sequence of their code point, in place (the W… |
| [209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L209) | c function | `str_join_seam` | Joins a high surrogate ending `data[0..seam)` with a low surrogate starting `data[seam..len)` into the 4-byte sequence of their code point, in place, and retur… |
| [227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L227) | c function | `str_find` | Byte offset of `needle` in `hay` at or after `from`, or -1. |
| [252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L252) | c function | `cljn_str_index_of` | `(index-of s sub from)`: UTF-16 index of `sub` in `s` at or after unit `from`, or nil. |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L269) | c function | `cljn_str_starts_with` | `(starts-with? |
| [276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L276) | c function | `cljn_str_ends_with` | `(ends-with? |
| [289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L289) | c function | `str_count_matches` | Count non-overlapping occurrences of non-empty `needle`, left to right. |
| [300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L300) | c function | `str_fill_replaced` | Copy `hay` into `out`, writing `repl` for each non-overlapping `needle`. |
| [320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L320) | c function | `str_interleave` | Insert `repl` before every byte of `hay` and at its end: replacement of an empty match. |
| [343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L343) | c function | `cljn_str_replace` | `(replace s match replacement)` for string arguments: every non-overlapping occurrence of `match`, left to right, becomes `replacement`. |
| [360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L360) | c function | `str_ascii_case` | Copy `s` with ASCII letters mapped to upper (`upper` != 0) or lower case. |
| [378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L378) | c function | `cljn_str_upper` | `(upper-case s)`: ASCII letters only. |
| [381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L381) | c function | `cljn_str_lower` | `(lower-case s)`: ASCII letters only. |
| [384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L384) | c function | `str_is_space` | Whether byte `c` is ASCII whitespace for Java Character.isWhitespace. |
| [395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L395) | c function | `cljn_str_trim` | Trim ASCII whitespace from the left when `mode` has bit 1 and from the right when it has bit 2: `(trim s)` is 3, `triml` 1, `trimr` 2 (raw C ints). |
| [414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L414) | c function | `str_put_half` | Appends the WTF-8 encoding of the `low` or high half of the character at byte offset `at` of `s` to `out`; returns the end. |
| [427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L427) | c function | `cljn_str_sub` | `(subs s start end)`: the UTF-16 units of `s` from `start` (inclusive) to `end` (exclusive), both tagged fixnums, as on the JVM. |
| [469](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L469) | c function | `cljn_str_capitalize` | `(capitalize s)`: `s` with its first character in upper case and the rest in lower case. |

## Items

### `str_copy`

**c function** · `static` · [lines 28–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L28-L33)

```c
static char *str_copy(char *out, const char *src, size_t n)
```

Copy `n` bytes; empty strings have NULL data, which memcpy may not receive.

### `str_bytes_equal`

**c function** · `static` · [lines 36–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L36-L38)

```c
static int str_bytes_equal(const char *a, const char *b, size_t n)
```

Whether `n` bytes at `a` and `b` are equal; NULL is fine when `n` is 0.

### `str_require`

**c function** · `static` · [lines 41–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L41-L46)

```c
static Str *str_require(Value v, const char *message)
```

Abort with `message` unless `v` is a runtime string.

### `str_is_lead`

**c function** · `static` · [lines 49–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L49-L51)

```c
static int str_is_lead(unsigned char c)
```

Whether byte `c` starts a UTF-8 character rather than continuing one. Pure.

### `str_lead_units`

**c function** · `static` · [lines 55–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L55-L60)

```c
static int str_lead_units(unsigned char c)
```

UTF-16 units of the character whose lead byte is `c`: 2 for a 4-byte sequence
(outside the BMP), 0 for a continuation byte, otherwise 1. Pure.

### `str_units_before`

**c function** · `static` · [lines 64–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L64-L70)

```c
static int64_t str_units_before(const Str *s, size_t end)
```

Number of UTF-16 units of the characters that start in bytes [0, end) of `s`.
Pure. O(end).

### `str_width_at`

**c function** · `static` · [lines 73–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L73-L76)

```c
static size_t str_width_at(const Str *s, size_t at)
```

Byte width of the character starting at offset `at` of `s`, clamped to its end.

### `str_unit_offset`

**c function** · `static` · [lines 84–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L84-L101)

```c
static size_t str_unit_offset(const Str *s, int64_t index, int *low)
```

Byte offset of the character holding UTF-16 unit `index` (>= 0) of `s`. `*low` is
set when the unit is the low half of a 4-byte character, which then starts at
the returned offset. Returns `s->len` for the index one past the last unit and
`s->len + 1` beyond it. Pure. O(len).

### `str_code_at`

**c function** · `static` · [lines 104–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L104-L107)

```c
static uint32_t str_code_at(const Str *s, size_t at)
```

Code point of the character at byte offset `at` (< len) of `s`. Pure.

### `str_surrogate`

**c function** · `static` · [lines 110–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L110-L113)

```c
static uint32_t str_surrogate(uint32_t code, int low)
```

The high (`low` == 0) or low surrogate half of astral code point `code`. Pure.

### `str_unit_at`

**c function** · `static` · [lines 117–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L117-L128)

```c
static Value str_unit_at(const Str *s, int64_t index)
```

UTF-16 unit `index` of `s` as an immediate Char (a surrogate half for a
character outside the BMP), or MNOTFOUND out of range. Pure. O(len).

### `str_cons_char`

**c function** · `static` · [lines 131–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L131-L133)

```c
static void str_cons_char(uint32_t code)
```

Prepends Char `code` to the rooted list at gc_sp - 1. Allocates one cell.

### `str_unit_seq`

**c function** · `static` · [lines 142–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L142-L167)

```c
static Value str_unit_seq(Value s, int64_t skip)
```

The UTF-16 units of string `s` from unit `skip` on, as a fresh list of immediate
Chars (both surrogate halves for a character outside the BMP), or EMPTY. Built
from the end, so no reversal is needed.
GC: `s` must be rooted by the caller; the partial list is rooted while cells
are allocated. Allocates one cell per unit. O(len).

### `str_is_surrogate3`

**c function** · `static` · [lines 171–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L171-L174)

```c
static int str_is_surrogate3(const char *p, int low)
```

Whether the 3 bytes at `p` encode a surrogate in WTF-8: low (`low` != 0, DC00..
DFFF) or high (D800..DBFF). Pure.

### `str_join_surrogates`

**c function** · `static` · [lines 182–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L182-L199)

```c
static size_t str_join_surrogates(char *data, size_t len)
```

Joins each 3-byte high surrogate immediately followed by a 3-byte low surrogate
in `data[0..len)` into the 4-byte sequence of their code point, in place (the
WTF-8 concatenation rule), and returns the new length. Text without surrogates
is unchanged. Pure. O(len).

### `str_join_seam`

**c function** · `static` · [lines 209–224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L209-L224)

```c
static size_t str_join_seam(char *data, size_t seam, size_t len)
```

Joins a high surrogate ending `data[0..seam)` with a low surrogate starting
`data[seam..len)` into the 4-byte sequence of their code point, in place, and
returns the new length (#653). Both sides must already hold no adjacent pair,
as every runtime string does, so the seam is the only place a pair can form.
A 0xED byte is never a continuation byte, so it starts the 3-byte sequence
ending at the seam. Pure. O(1) without a join, O(len - seam) with one.

### `str_find`

**c function** · `static` · [lines 227–240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L227-L240)

```c
static int64_t str_find(const Str *hay, const Str *needle, size_t from)
```

Byte offset of `needle` in `hay` at or after `from`, or -1. Pure. O(n*m).

### `cljn_str_index_of`

**c function** · `extern` · [lines 252–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L252-L266)

```c
Value cljn_str_index_of(Value s, Value sub, Value from)
```

`(index-of s sub from)`: UTF-16 index of `sub` in `s` at or after unit `from`,
or nil.

`from` is a fixnum; negative values count as 0 and values past the end count
as the end, as Java's String.indexOf does (so an empty `sub` is found there).
A `from` on the low half of a character outside the BMP starts after that
character. Non-string inputs are fatal. Does not allocate. O(n*m).
ABI: counterpart `str_index_of`.

### `cljn_str_starts_with`

**c function** · `extern` · [lines 269–273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L269-L273)

```c
Value cljn_str_starts_with(Value s, Value prefix)
```

`(starts-with? s prefix)`: tagged boolean. Non-strings are fatal; no allocation.

### `cljn_str_ends_with`

**c function** · `extern` · [lines 276–286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L276-L286)

```c
Value cljn_str_ends_with(Value s, Value suffix)
```

`(ends-with? s suffix)`: tagged boolean. Non-strings are fatal; no allocation.

### `str_count_matches`

**c function** · `static` · [lines 289–297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L289-L297)

```c
static size_t str_count_matches(const Str *hay, const Str *needle)
```

Count non-overlapping occurrences of non-empty `needle`, left to right. Pure.

### `str_fill_replaced`

**c function** · `static` · [lines 300–313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L300-L313)

```c
static void str_fill_replaced(const Str *hay, const Str *needle, const Str *repl, char *out)
```

Copy `hay` into `out`, writing `repl` for each non-overlapping `needle`. Pure.

### `str_interleave`

**c function** · `static` · [lines 320–333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L320-L333)

```c
static Value str_interleave(const Str *hay, const Str *repl)
```

Insert `repl` before every byte of `hay` and at its end: replacement of an
empty match. Builds the bytes in malloc'd memory and allocates the result once,
so no intermediate Value needs rooting. O(n * repl).

### `cljn_str_replace`

**c function** · `extern` · [lines 343–357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L343-L357)

```c
Value cljn_str_replace(Value s, Value match, Value replacement)
```

`(replace s match replacement)` for string arguments: every non-overlapping
occurrence of `match`, left to right, becomes `replacement`.

An empty `match` inserts `replacement` before every byte and at the end, as the
JVM does for ASCII text. Allocates the result; non-strings are fatal. O(n*m).
ABI: counterpart `str_replace`.

### `str_ascii_case`

**c function** · `static` · [lines 360–375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L360-L375)

```c
static Value str_ascii_case(Value s, int upper, const char *message)
```

Copy `s` with ASCII letters mapped to upper (`upper` != 0) or lower case.

### `cljn_str_upper`

**c function** · `extern` · [lines 378–378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L378)

```c
Value cljn_str_upper(Value s)
```

`(upper-case s)`: ASCII letters only. Allocates; non-strings are fatal.

### `cljn_str_lower`

**c function** · `extern` · [lines 381–381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L381)

```c
Value cljn_str_lower(Value s)
```

`(lower-case s)`: ASCII letters only. Allocates; non-strings are fatal.

### `str_is_space`

**c function** · `static` · [lines 384–386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L384-L386)

```c
static int str_is_space(unsigned char c)
```

Whether byte `c` is ASCII whitespace for Java Character.isWhitespace.

### `cljn_str_trim`

**c function** · `extern` · [lines 395–410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L395-L410)

```c
Value cljn_str_trim(Value s, Value mode)
```

Trim ASCII whitespace from the left when `mode` has bit 1 and from the right
when it has bit 2: `(trim s)` is 3, `triml` 1, `trimr` 2 (raw C ints).

Returns `s` itself when nothing is removed; otherwise allocates. Non-strings
are fatal. ABI: counterpart `str_trim`; `mode` is a tagged fixnum.

### `str_put_half`

**c function** · `static` · [lines 414–416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L414-L416)

```c
static char *str_put_half(char *out, const Str *s, size_t at, int low)
```

Appends the WTF-8 encoding of the `low` or high half of the character at byte
offset `at` of `s` to `out`; returns the end. Pure.

### `cljn_str_sub`

**c function** · `extern` · [lines 427–462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L427-L462)

```c
Value cljn_str_sub(Value s, Value start, Value end)
```

`(subs s start end)`: the UTF-16 units of `s` from `start` (inclusive) to `end`
(exclusive), both tagged fixnums, as on the JVM.

They must satisfy 0 <= start <= end <= (count s); otherwise the call is fatal,
where the JVM throws StringIndexOutOfBoundsException. A bound inside a
character outside the BMP keeps its surrogate half (WTF-8). Allocates the
result; `s` must be rooted by the caller. O(len). ABI: counterpart `str_sub`.

### `cljn_str_capitalize`

**c function** · `extern` · [lines 469–484](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/95_strings.c#L469-L484)

```c
Value cljn_str_capitalize(Value s)
```

`(capitalize s)`: `s` with its first character in upper case and the rest in
lower case. Only ASCII letters change. Allocates; non-strings are fatal.
ABI: counterpart `str_capitalize`. O(n).
