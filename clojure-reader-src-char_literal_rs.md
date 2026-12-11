# `src/compiler/clojure-reader/src/char_literal.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [char_literal.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs) · **Language:** Rust · **Lines:** 150 · **Functions:** 6 (6 documented)

## Overview

Reads character literals with the token rules of Clojure 1.12.5.

As in `clojure.lang.LispReader$CharacterReader`, the character after `\`
always starts the token, which then runs to whitespace, a comma, or a
terminating macro; `'`, `#`, and `%` stay inside it. The whole token must
be one of:

- a single character, which must be in the Basic Multilingual Plane
  because a Clojure char is one UTF-16 unit;
- `newline`, `space`, `tab`, `backspace`, `formfeed`, or `return`;
- `u` and exactly four hex digits naming a non-surrogate unit;
- `o` and one to three octal digits with a value in `0..=0o377`, checked
  in the order length, digits, range.

Anything else, such as `\00`, `\a#`, or a supplementary character, is
E0016 over the whole token, which is consumed so no suffix becomes a
separate form.

## At a glance

- **Defines:** 1 const, 5 fn, 1 method
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (1)
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (4), [lib.rs](clojure-span-src-lib_rs) (4), [lib.rs](clojure-syntax-src-lib_rs) (2), [lib.rs](clojure-diagnostics-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-char_literal-mod_rs) (6)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L25) | const | `MAX_OCTAL_DIGITS` | Largest number of digits an octal character literal accepts. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L34) | method | `crate::Reader::read_char` | Reads the character literal whose backslash is at `start`. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L53) | fn | `decode_char_token` | Converts the whole token after `\` into its character. |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L73) | fn | `single_char` | Accepts a one-character token unless it lies outside the BMP. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L83) | fn | `named_char` | Maps the character names `CharacterReader` accepts. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L101) | fn | `decode_unicode_char` | Converts the four hex digits after `\u`, rejecting surrogate units. |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L127) | fn | `decode_octal_char` | Converts an `oNNN` word into its character. |

## Items

### `MAX_OCTAL_DIGITS`

**const** · `pub(in ::char_literal)` · [lines 25–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L25)

```rust
const MAX_OCTAL_DIGITS: usize
```

Largest number of digits an octal character literal accepts.

**Used by** (1): `decode_octal_char` in [char_literal.rs](clojure-reader-src-char_literal_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L129))  

### `crate::Reader::read_char`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 34–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L34-L45)

```rust
pub(super) fn read_char(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Reads the character literal whose backslash is at `start`.

#### Errors

E0015 when the source ends after the backslash; E0016 over the whole
token when it names no Clojure character.

**Used by** (1): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L263))  
**Calls** (10): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`decode_char_token`](clojure-reader-src-char_literal_rs), [`TokenKind`](clojure-reader-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`read_token_str`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `decode_char_token`

**fn** · `pub(in ::char_literal)` · [lines 53–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L53-L70)

```rust
fn decode_char_token(token: &str) -> Result<char, String>
```

Converts the whole token after `\` into its character.

#### Errors

Returns the Portuguese message for a token that names no Clojure char.

**Used by** (1): `read_char` in [char_literal.rs](clojure-reader-src-char_literal_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L42))  
**Calls** (4): [`decode_octal_char`](clojure-reader-src-char_literal_rs), [`decode_unicode_char`](clojure-reader-src-char_literal_rs), [`named_char`](clojure-reader-src-char_literal_rs), [`single_char`](clojure-reader-src-char_literal_rs)  
**Exercised by tests** (2): `whole_tokens_decode_names_units_and_single_characters` in [mod.rs](clojure-reader-tests-unit-char_literal-mod_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L54)), `other_tokens_explain_why_they_name_no_char` in [mod.rs](clojure-reader-tests-unit-char_literal-mod_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L64))  

### `single_char`

**fn** · `pub(in ::char_literal)` · [lines 73–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L73-L80)

```rust
fn single_char(c: char) -> Result<char, String>
```

Accepts a one-character token unless it lies outside the BMP.

**Used by** (1): `decode_char_token` in [char_literal.rs](clojure-reader-src-char_literal_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L56))  

### `named_char`

**fn** · `pub(in ::char_literal)` · [lines 83–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L83-L93)

```rust
fn named_char(token: &str) -> Option<char>
```

Maps the character names `CharacterReader` accepts.

**Used by** (1): `decode_char_token` in [char_literal.rs](clojure-reader-src-char_literal_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L58))  

### `decode_unicode_char`

**fn** · `pub(in ::char_literal)` · [lines 101–115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L101-L115)

```rust
fn decode_unicode_char(hex: &str) -> Result<char, String>
```

Converts the four hex digits after `\u`, rejecting surrogate units.

#### Errors

Returns a Portuguese reason for a digit count other than four, a non-hex
digit, or a UTF-16 surrogate, in that order of precedence.

**Used by** (1): `decode_char_token` in [char_literal.rs](clojure-reader-src-char_literal_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L62))  

### `decode_octal_char`

**fn** · `pub(in ::char_literal)` · [lines 127–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L127-L145)

```rust
fn decode_octal_char(word: &str) -> Result<char, String>
```

Converts an `oNNN` word into its character.

The leading `o` is skipped; every remaining scalar must be an octal digit.
The value always fits in Latin-1 because the range check precedes the
conversion.

#### Errors

Returns a Portuguese reason for more than three digits, a non-octal digit,
or a value above `0o377`, in that order of precedence.

**Used by** (1): `decode_char_token` in [char_literal.rs](clojure-reader-src-char_literal_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L66))  
**Calls** (3): [`MAX_OCTAL_DIGITS`](clojure-reader-src-char_literal_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (4): `decodes_one_to_three_octal_digits` in [mod.rs](clojure-reader-tests-unit-char_literal-mod_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L7)), `accepts_the_range_limits` in [mod.rs](clojure-reader-tests-unit-char_literal-mod_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L14)), `rejects_in_jvm_precedence_order` in [mod.rs](clojure-reader-tests-unit-char_literal-mod_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L23)), `rejects_non_ascii_digits` in [mod.rs](clojure-reader-tests-unit-char_literal-mod_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L43))
