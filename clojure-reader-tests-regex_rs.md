# `src/compiler/clojure-reader/tests/regex.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests](clojure-reader-tests) · **Source:** [regex.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs) · **Language:** Rust · **Lines:** 64 · **Functions:** 0 (0 documented)

## Overview

Opaque regex tokens, JVM lexical escapes, round-trip and source-span contracts.

## At a glance

- **Defines:** 5 test
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (6), [lib.rs](clojure-reader-src-lib_rs) (4), [lib.rs](clojure-syntax-src-lib_rs) (3), [context.rs](clojure-reader-src-context_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs#L7) | test | `regex_literals_remain_distinct_from_strings_and_round_trip_verbatim` | *test; its name states the checked behavior* |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs#L32) | test | `regex_escapes_and_literal_newlines_are_not_string_decoded` | *test; its name states the checked behavior* |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs#L42) | test | `unterminated_regex_and_dangling_escape_have_full_token_spans` | *test; its name states the checked behavior* |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs#L51) | test | `regex_is_atomic_to_placeholders_and_quoted_as_data_in_syntax_quote` | *test; its name states the checked behavior* |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs#L58) | test | `closed_pattern_validation_is_deferred_without_losing_type_or_raw_text` | *test; its name states the checked behavior* |

## Items

### `regex_literals_remain_distinct_from_strings_and_round_trip_verbatim`

**test** · `private` · [lines 7–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs#L7-L29)

```rust
fn regex_literals_remain_distinct_from_strings_and_round_trip_verbatim()
```

*test; its name states the checked behavior.*

**Calls** (4): [`read_all`](clojure-reader-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`kind`](clojure-syntax-src-lib_rs)  

### `regex_escapes_and_literal_newlines_are_not_string_decoded`

**test** · `private` · [lines 32–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs#L32-L39)

```rust
fn regex_escapes_and_literal_newlines_are_not_string_decoded()
```

*test; its name states the checked behavior.*

**Calls** (4): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`kind`](clojure-syntax-src-lib_rs)  

### `unterminated_regex_and_dangling_escape_have_full_token_spans`

**test** · `private` · [lines 42–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs#L42-L48)

```rust
fn unterminated_regex_and_dangling_escape_have_full_token_spans()
```

*test; its name states the checked behavior.*

**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs)  

### `regex_is_atomic_to_placeholders_and_quoted_as_data_in_syntax_quote`

**test** · `private` · [lines 51–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs#L51-L55)

```rust
fn regex_is_atomic_to_placeholders_and_quoted_as_data_in_syntax_quote()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Resolver`](clojure-reader-src-context_rs)  

### `closed_pattern_validation_is_deferred_without_losing_type_or_raw_text`

**test** · `private` · [lines 58–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs#L58-L64)

```rust
fn closed_pattern_validation_is_deferred_without_losing_type_or_raw_text()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`kind`](clojure-syntax-src-lib_rs)
