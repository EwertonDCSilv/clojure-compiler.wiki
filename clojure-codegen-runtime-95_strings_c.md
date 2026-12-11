# `src/compiler/clojure-codegen/runtime/95_strings.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [95_strings.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c) · **Language:** C · **Lines:** 485 · **Functions:** 32 (32 documented)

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

## At a glance

- **Defines:** 32 c function
- **Entry points** (public or exported): `cljn_str_index_of`, `cljn_str_starts_with`, `cljn_str_ends_with`, `cljn_str_replace`, `cljn_str_upper`, `cljn_str_lower`, `cljn_str_trim`, `cljn_str_sub`, `cljn_str_capitalize`
- **Used by:** [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (9), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (6), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (3), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (3), [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) (3), [90_print.c](clojure-codegen-runtime-90_print_c) (1)
- **Depends on:** [00_types.c](clojure-codegen-runtime-00_types_c) (23), [10_gc.c](clojure-codegen-runtime-10_gc_c) (10), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (7), [85_writers.c](clojure-codegen-runtime-85_writers_c) (7), [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) (2)
- **Exercised by tests in:** [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (7), [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (5)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L28) | c function | `str_copy` | Copy `n` bytes; empty strings have NULL data, which memcpy may not receive. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L36) | c function | `str_bytes_equal` | Whether `n` bytes at `a` and `b` are equal; NULL is fine when `n` is 0. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L41) | c function | `str_require` | Abort with `message` unless `v` is a runtime string. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L49) | c function | `str_is_lead` | Whether byte `c` starts a UTF-8 character rather than continuing one. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L55) | c function | `str_lead_units` | UTF-16 units of the character whose lead byte is `c`: 2 for a 4-byte sequence (outside the BMP), 0 for a continuation byte, otherwise 1. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L64) | c function | `str_units_before` | Number of UTF-16 units of the characters that start in bytes [0, end) of `s`. |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L73) | c function | `str_width_at` | Byte width of the character starting at offset `at` of `s`, clamped to its end. |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L84) | c function | `str_unit_offset` | Byte offset of the character holding UTF-16 unit `index` (>= 0) of `s`. |
| [104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L104) | c function | `str_code_at` | Code point of the character at byte offset `at` (< len) of `s`. |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L110) | c function | `str_surrogate` | The high (`low` == 0) or low surrogate half of astral code point `code`. |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L117) | c function | `str_unit_at` | UTF-16 unit `index` of `s` as an immediate Char (a surrogate half for a character outside the BMP), or MNOTFOUND out of range. |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L131) | c function | `str_cons_char` | Prepends Char `code` to the rooted list at gc_sp - 1. |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L142) | c function | `str_unit_seq` | The UTF-16 units of string `s` from unit `skip` on, as a fresh list of immediate Chars (both surrogate halves for a character outside the BMP), or EMPTY. |
| [171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L171) | c function | `str_is_surrogate3` | Whether the 3 bytes at `p` encode a surrogate in WTF-8: low (`low` != 0, DC00.. |
| [182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L182) | c function | `str_join_surrogates` | Joins each 3-byte high surrogate immediately followed by a 3-byte low surrogate in `data[0..len)` into the 4-byte sequence of their code point, in place (the W… |
| [209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L209) | c function | `str_join_seam` | Joins a high surrogate ending `data[0..seam)` with a low surrogate starting `data[seam..len)` into the 4-byte sequence of their code point, in place, and retur… |
| [227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L227) | c function | `str_find` | Byte offset of `needle` in `hay` at or after `from`, or -1. |
| [252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L252) | c function | `cljn_str_index_of` | `(index-of s sub from)`: UTF-16 index of `sub` in `s` at or after unit `from`, or nil. |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L269) | c function | `cljn_str_starts_with` | `(starts-with? |
| [276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L276) | c function | `cljn_str_ends_with` | `(ends-with? |
| [289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L289) | c function | `str_count_matches` | Count non-overlapping occurrences of non-empty `needle`, left to right. |
| [300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L300) | c function | `str_fill_replaced` | Copy `hay` into `out`, writing `repl` for each non-overlapping `needle`. |
| [320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L320) | c function | `str_interleave` | Insert `repl` before every byte of `hay` and at its end: replacement of an empty match. |
| [343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L343) | c function | `cljn_str_replace` | `(replace s match replacement)` for string arguments: every non-overlapping occurrence of `match`, left to right, becomes `replacement`. |
| [360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L360) | c function | `str_ascii_case` | Copy `s` with ASCII letters mapped to upper (`upper` != 0) or lower case. |
| [378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L378) | c function | `cljn_str_upper` | `(upper-case s)`: ASCII letters only. |
| [381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L381) | c function | `cljn_str_lower` | `(lower-case s)`: ASCII letters only. |
| [384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L384) | c function | `str_is_space` | Whether byte `c` is ASCII whitespace for Java Character.isWhitespace. |
| [395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L395) | c function | `cljn_str_trim` | Trim ASCII whitespace from the left when `mode` has bit 1 and from the right when it has bit 2: `(trim s)` is 3, `triml` 1, `trimr` 2 (raw C ints). |
| [414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L414) | c function | `str_put_half` | Appends the WTF-8 encoding of the `low` or high half of the character at byte offset `at` of `s` to `out`; returns the end. |
| [427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L427) | c function | `cljn_str_sub` | `(subs s start end)`: the UTF-16 units of `s` from `start` (inclusive) to `end` (exclusive), both tagged fixnums, as on the JVM. |
| [469](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L469) | c function | `cljn_str_capitalize` | `(capitalize s)`: `s` with its first character in upper case and the rest in lower case. |

## Items

### `str_copy`

**c function** · `static` · [lines 28–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L28-L33)

```c
static char *str_copy(char *out, const char *src, size_t n)
```

Copy `n` bytes; empty strings have NULL data, which memcpy may not receive.

**Used by** (3): `str_fill_replaced` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L307)), `str_interleave` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L325](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L325)), `cljn_str_sub` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L454))  

### `str_bytes_equal`

**c function** · `static` · [lines 36–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L36-L38)

```c
static int str_bytes_equal(const char *a, const char *b, size_t n)
```

Whether `n` bytes at `a` and `b` are equal; NULL is fine when `n` is 0.

**Used by** (3): `str_find` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L235)), `cljn_str_starts_with` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L272)), `cljn_str_ends_with` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L285))  

### `str_require`

**c function** · `static` · [lines 41–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L41-L46)

```c
static Str *str_require(Value v, const char *message)
```

Abort with `message` unless `v` is a runtime string.

**Used by** (9): `cljn_str_index_of` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L253)), `cljn_str_starts_with` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L270)), `cljn_str_ends_with` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L277)), `cljn_str_replace` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L344)), `str_ascii_case` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L361)), `cljn_str_trim` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L396)), `cljn_str_sub` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L428)), `cljn_str_capitalize` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L470](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L470)), `cljn_sb_append` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L116))  
**Calls** (3): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `str_is_lead`

**c function** · `static` · [lines 49–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L49-L51)

```c
static int str_is_lead(unsigned char c)
```

Whether byte `c` starts a UTF-8 character rather than continuing one. Pure.

**Used by** (2): `str_lead_units` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L56)), `str_unit_seq` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L150))  

### `str_lead_units`

**c function** · `static` · [lines 55–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L55-L60)

```c
static int str_lead_units(unsigned char c)
```

UTF-16 units of the character whose lead byte is `c`: 2 for a 4-byte sequence
(outside the BMP), 0 for a continuation byte, otherwise 1. Pure.

**Used by** (3): `str_units_before` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L67)), `str_unit_offset` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L92)), `sbuilder_units` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L38))  
**Calls** (1): [`str_is_lead`](clojure-codegen-runtime-95_strings_c)  

### `str_units_before`

**c function** · `static` · [lines 64–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L64-L70)

```c
static int64_t str_units_before(const Str *s, size_t end)
```

Number of UTF-16 units of the characters that start in bytes [0, end) of `s`.
Pure. O(end).

**Used by** (3): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L234)), `cljn_count` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L484](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L484)), `cljn_str_index_of` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L265))  
**Calls** (2): [`Str`](clojure-codegen-runtime-00_types_c), [`str_lead_units`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (1): `test_string_utf16_units` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L445))  

### `str_width_at`

**c function** · `static` · [lines 73–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L73-L76)

```c
static size_t str_width_at(const Str *s, size_t at)
```

Byte width of the character starting at offset `at` of `s`, clamped to its end.

**Used by** (3): `str_unit_offset` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L98)), `cljn_str_index_of` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L262)), `cljn_str_sub` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L451))  
**Calls** (2): [`Str`](clojure-codegen-runtime-00_types_c), [`utf8_len`](clojure-codegen-runtime-85_writers_c)  

### `str_unit_offset`

**c function** · `static` · [lines 84–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L84-L101)

```c
static size_t str_unit_offset(const Str *s, int64_t index, int *low)
```

Byte offset of the character holding UTF-16 unit `index` (>= 0) of `s`. `*low` is
set when the unit is the low half of a 4-byte character, which then starts at
the returned offset. Returns `s->len` for the index one past the last unit and
`s->len + 1` beyond it. Pure. O(len).

**Used by** (4): `str_unit_at` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L122)), `str_unit_seq` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L145)), `cljn_str_index_of` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L257)), `cljn_str_sub` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L438))  
**Calls** (3): [`Str`](clojure-codegen-runtime-00_types_c), [`str_lead_units`](clojure-codegen-runtime-95_strings_c), [`str_width_at`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (1): `test_string_utf16_units` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L447](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L447))  

### `str_code_at`

**c function** · `static` · [lines 104–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L104-L107)

```c
static uint32_t str_code_at(const Str *s, size_t at)
```

Code point of the character at byte offset `at` (< len) of `s`. Pure.

**Used by** (3): `str_unit_at` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L126)), `str_unit_seq` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L153)), `str_put_half` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L415))  
**Calls** (2): [`Str`](clojure-codegen-runtime-00_types_c), [`utf8_decode`](clojure-codegen-runtime-85_writers_c)  

### `str_surrogate`

**c function** · `static` · [lines 110–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L110-L113)

```c
static uint32_t str_surrogate(uint32_t code, int low)
```

The high (`low` == 0) or low surrogate half of astral code point `code`. Pure.

**Used by** (3): `str_unit_at` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L127)), `str_unit_seq` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L157)), `str_put_half` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L415))  

### `str_unit_at`

**c function** · `static` · [lines 117–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L117-L128)

```c
static Value str_unit_at(const Str *s, int64_t index)
```

UTF-16 unit `index` of `s` as an immediate Char (a surrogate half for a
character outside the BMP), or MNOTFOUND out of range. Pure. O(len).

**Used by** (5): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L235)), `cljn_get` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L134)), `cljn_contains` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L150)), `nth_builtin` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L247)), `cljn_first` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L408))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`str_code_at`](clojure-codegen-runtime-95_strings_c), [`str_surrogate`](clojure-codegen-runtime-95_strings_c), [`str_unit_offset`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (1): `test_string_utf16_units` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L450))  

### `str_cons_char`

**c function** · `static` · [lines 131–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L131-L133)

```c
static void str_cons_char(uint32_t code)
```

Prepends Char `code` to the rooted list at gc_sp - 1. Allocates one cell.

**Used by** (1): `str_unit_seq` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L155))  
**Calls** (1): [`cljn_cons`](clojure-codegen-runtime-20_values_and_functions_c)  

### `str_unit_seq`

**c function** · `static` · [lines 142–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L142-L167)

```c
static Value str_unit_seq(Value s, int64_t skip)
```

The UTF-16 units of string `s` from unit `skip` on, as a fresh list of immediate
Chars (both surrogate halves for a character outside the BMP), or EMPTY. Built
from the end, so no reversal is needed.
GC: `s` must be rooted by the caller; the partial list is rooted while cells
are allocated. Allocates one cell per unit. O(len).

**Used by** (2): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L236)), `cljn_rest` in [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) ([L460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/80_core_operations.c#L460))  
**Calls** (8): [`Str`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`str_code_at`](clojure-codegen-runtime-95_strings_c), [`str_cons_char`](clojure-codegen-runtime-95_strings_c), [`str_is_lead`](clojure-codegen-runtime-95_strings_c), [`str_surrogate`](clojure-codegen-runtime-95_strings_c), [`str_unit_offset`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (1): `test_string_utf16_units` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L465))  

### `str_is_surrogate3`

**c function** · `static` · [lines 171–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L171-L174)

```c
static int str_is_surrogate3(const char *p, int low)
```

Whether the 3 bytes at `p` encode a surrogate in WTF-8: low (`low` != 0, DC00..
DFFF) or high (D800..DBFF). Pure.

**Used by** (2): `str_join_surrogates` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L188)), `str_join_seam` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L213))  

### `str_join_surrogates`

**c function** · `static` · [lines 182–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L182-L199)

```c
static size_t str_join_surrogates(char *data, size_t len)
```

Joins each 3-byte high surrogate immediately followed by a 3-byte low surrogate
in `data[0..len)` into the 4-byte sequence of their code point, in place (the
WTF-8 concatenation rule), and returns the new length. Text without surrogates
is unchanged. Pure. O(len).

**Used by** (3): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L8)), `cljn_str_from` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L15)), `sbuilder_append_bytes` in [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/97_string_builder.c#L86))  
**Calls** (3): [`utf8_decode`](clojure-codegen-runtime-85_writers_c), [`utf8_encode`](clojure-codegen-runtime-85_writers_c), [`str_is_surrogate3`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (1): `test_string_utf16_units` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L473](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L473))  

### `str_join_seam`

**c function** · `static` · [lines 209–224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L209-L224)

```c
static size_t str_join_seam(char *data, size_t seam, size_t len)
```

Joins a high surrogate ending `data[0..seam)` with a low surrogate starting
`data[seam..len)` into the 4-byte sequence of their code point, in place, and
returns the new length (#653). Both sides must already hold no adjacent pair,
as every runtime string does, so the seam is the only place a pair can form.
A 0xED byte is never a continuation byte, so it starts the 3-byte sequence
ending at the seam. Pure. O(1) without a join, O(len - seam) with one.

**Used by** (2): `(top level)` in [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/20_values_and_functions.c#L9)), `cljn_str_concat` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L596](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L596))  
**Calls** (3): [`utf8_decode`](clojure-codegen-runtime-85_writers_c), [`utf8_encode`](clojure-codegen-runtime-85_writers_c), [`str_is_surrogate3`](clojure-codegen-runtime-95_strings_c)  

### `str_find`

**c function** · `static` · [lines 227–240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L227-L240)

```c
static int64_t str_find(const Str *hay, const Str *needle, size_t from)
```

Byte offset of `needle` in `hay` at or after `from`, or -1. Pure. O(n*m).

**Used by** (3): `cljn_str_index_of` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L264)), `str_count_matches` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L291)), `str_fill_replaced` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L305))  
**Calls** (2): [`Str`](clojure-codegen-runtime-00_types_c), [`str_bytes_equal`](clojure-codegen-runtime-95_strings_c)  

### `cljn_str_index_of`

**c function** · `extern` · [lines 252–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L252-L266)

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

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L421))  
**Calls** (7): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`str_find`](clojure-codegen-runtime-95_strings_c), [`str_require`](clojure-codegen-runtime-95_strings_c), [`str_unit_offset`](clojure-codegen-runtime-95_strings_c), [`str_units_before`](clojure-codegen-runtime-95_strings_c), [`str_width_at`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L33)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L538](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L538))  

### `cljn_str_starts_with`

**c function** · `extern` · [lines 269–273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L269-L273)

```c
Value cljn_str_starts_with(Value s, Value prefix)
```

`(starts-with? s prefix)`: tagged boolean. Non-strings are fatal; no allocation.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L422))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c), [`str_bytes_equal`](clojure-codegen-runtime-95_strings_c), [`str_require`](clojure-codegen-runtime-95_strings_c)  

### `cljn_str_ends_with`

**c function** · `extern` · [lines 276–286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L276-L286)

```c
Value cljn_str_ends_with(Value s, Value suffix)
```

`(ends-with? s suffix)`: tagged boolean. Non-strings are fatal; no allocation.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L423))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`b2v`](clojure-codegen-runtime-80_core_operations_c), [`str_bytes_equal`](clojure-codegen-runtime-95_strings_c), [`str_require`](clojure-codegen-runtime-95_strings_c)  

### `str_count_matches`

**c function** · `static` · [lines 289–297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L289-L297)

```c
static size_t str_count_matches(const Str *hay, const Str *needle)
```

Count non-overlapping occurrences of non-empty `needle`, left to right. Pure.

**Used by** (1): `cljn_str_replace` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L350))  
**Calls** (2): [`Str`](clojure-codegen-runtime-00_types_c), [`str_find`](clojure-codegen-runtime-95_strings_c)  

### `str_fill_replaced`

**c function** · `static` · [lines 300–313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L300-L313)

```c
static void str_fill_replaced(const Str *hay, const Str *needle, const Str *repl, char *out)
```

Copy `hay` into `out`, writing `repl` for each non-overlapping `needle`. Pure.

**Used by** (1): `cljn_str_replace` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L353))  
**Calls** (3): [`Str`](clojure-codegen-runtime-00_types_c), [`str_copy`](clojure-codegen-runtime-95_strings_c), [`str_find`](clojure-codegen-runtime-95_strings_c)  

### `str_interleave`

**c function** · `static` · [lines 320–333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L320-L333)

```c
static Value str_interleave(const Str *hay, const Str *repl)
```

Insert `repl` before every byte of `hay` and at its end: replacement of an
empty match. Builds the bytes in malloc'd memory and allocates the result once,
so no intermediate Value needs rooting. O(n * repl).

**Used by** (1): `cljn_str_replace` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L348](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L348))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`str_copy`](clojure-codegen-runtime-95_strings_c)  

### `cljn_str_replace`

**c function** · `extern` · [lines 343–357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L343-L357)

```c
Value cljn_str_replace(Value s, Value match, Value replacement)
```

`(replace s match replacement)` for string arguments: every non-overlapping
occurrence of `match`, left to right, becomes `replacement`.

An empty `match` inserts `replacement` before every byte and at the end, as the
JVM does for ASCII text. Allocates the result; non-strings are fatal. O(n*m).
ABI: counterpart `str_replace`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L424))  
**Calls** (7): [`Str`](clojure-codegen-runtime-00_types_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`str_count_matches`](clojure-codegen-runtime-95_strings_c), [`str_fill_replaced`](clojure-codegen-runtime-95_strings_c), [`str_interleave`](clojure-codegen-runtime-95_strings_c), [`str_require`](clojure-codegen-runtime-95_strings_c)  

### `str_ascii_case`

**c function** · `static` · [lines 360–375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L360-L375)

```c
static Value str_ascii_case(Value s, int upper, const char *message)
```

Copy `s` with ASCII letters mapped to upper (`upper` != 0) or lower case.

**Used by** (2): `cljn_str_upper` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L378)), `cljn_str_lower` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L381))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`str_require`](clojure-codegen-runtime-95_strings_c)  

### `cljn_str_upper`

**c function** · `extern` · [lines 378–378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L378)

```c
Value cljn_str_upper(Value s)
```

`(upper-case s)`: ASCII letters only. Allocates; non-strings are fatal.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L425))  
**Calls** (1): [`str_ascii_case`](clojure-codegen-runtime-95_strings_c)  

### `cljn_str_lower`

**c function** · `extern` · [lines 381–381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L381)

```c
Value cljn_str_lower(Value s)
```

`(lower-case s)`: ASCII letters only. Allocates; non-strings are fatal.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L426))  
**Calls** (1): [`str_ascii_case`](clojure-codegen-runtime-95_strings_c)  

### `str_is_space`

**c function** · `static` · [lines 384–386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L384-L386)

```c
static int str_is_space(unsigned char c)
```

Whether byte `c` is ASCII whitespace for Java Character.isWhitespace.

**Used by** (1): `cljn_str_trim` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L400))  

### `cljn_str_trim`

**c function** · `extern` · [lines 395–410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L395-L410)

```c
Value cljn_str_trim(Value s, Value mode)
```

Trim ASCII whitespace from the left when `mode` has bit 1 and from the right
when it has bit 2: `(trim s)` is 3, `triml` 1, `trimr` 2 (raw C ints).

Returns `s` itself when nothing is removed; otherwise allocates. Non-strings
are fatal. ABI: counterpart `str_trim`; `mode` is a tagged fixnum.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L427))  
**Calls** (5): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`str_is_space`](clojure-codegen-runtime-95_strings_c), [`str_require`](clojure-codegen-runtime-95_strings_c)  

### `str_put_half`

**c function** · `static` · [lines 414–416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L414-L416)

```c
static char *str_put_half(char *out, const Str *s, size_t at, int low)
```

Appends the WTF-8 encoding of the `low` or high half of the character at byte
offset `at` of `s` to `out`; returns the end. Pure.

**Used by** (1): `cljn_str_sub` in [95_strings.c](clojure-codegen-runtime-95_strings_c) ([L450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L450))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`utf8_encode`](clojure-codegen-runtime-85_writers_c), [`str_code_at`](clojure-codegen-runtime-95_strings_c), [`str_surrogate`](clojure-codegen-runtime-95_strings_c)  

### `cljn_str_sub`

**c function** · `extern` · [lines 427–462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L427-L462)

```c
Value cljn_str_sub(Value s, Value start, Value end)
```

`(subs s start end)`: the UTF-16 units of `s` from `start` (inclusive) to `end`
(exclusive), both tagged fixnums, as on the JVM.

They must satisfy 0 <= start <= end <= (count s); otherwise the call is fatal,
where the JVM throws StringIndexOutOfBoundsException. A bound inside a
character outside the BMP keeps its surrogate half (WTF-8). Allocates the
result; `s` must be rooted by the caller. O(len). ABI: counterpart `str_sub`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L428))  
**Calls** (10): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`str_copy`](clojure-codegen-runtime-95_strings_c), [`str_put_half`](clojure-codegen-runtime-95_strings_c), [`str_require`](clojure-codegen-runtime-95_strings_c), [`str_unit_offset`](clojure-codegen-runtime-95_strings_c), [`str_width_at`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L32)), `test_keywords_and_substrings` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L503)), `test_strings_as_character_seqs` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L532](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L532))  

### `cljn_str_capitalize`

**c function** · `extern` · [lines 469–484](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/95_strings.c#L469-L484)

```c
Value cljn_str_capitalize(Value s)
```

`(capitalize s)`: `s` with its first character in upper case and the rest in
lower case. Only ASCII letters change. Allocates; non-strings are fatal.
ABI: counterpart `str_capitalize`. O(n).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L429))  
**Calls** (4): [`Str`](clojure-codegen-runtime-00_types_c), [`xalloc`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`str_require`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (2): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L37)), `test_keywords_and_substrings` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L508](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L508))
