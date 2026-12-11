# `src/compiler/clojure-reader/tests/unit/char_literal/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/char_literal](clojure-reader-tests-unit-char_literal) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs) · **Language:** Rust · **Lines:** 78 · **Functions:** 0 (0 documented)

## Overview

Unit tests for char_literal.rs.

## At a glance

- **Defines:** 6 test
- **Depends on:** [char_literal.rs](clojure-reader-src-char_literal_rs) (6)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L6) | test | `decodes_one_to_three_octal_digits` | *test; its name states the checked behavior* |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L13) | test | `accepts_the_range_limits` | *test; its name states the checked behavior* |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L20) | test | `rejects_in_jvm_precedence_order` | *test; its name states the checked behavior* |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L41) | test | `rejects_non_ascii_digits` | *test; its name states the checked behavior* |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L53) | test | `whole_tokens_decode_names_units_and_single_characters` | *test; its name states the checked behavior* |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L63) | test | `other_tokens_explain_why_they_name_no_char` | *test; its name states the checked behavior* |

## Items

### `decodes_one_to_three_octal_digits`

**test** · `private` · [lines 6–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L6-L10)

```rust
fn decodes_one_to_three_octal_digits()
```

*test; its name states the checked behavior.*

**Calls** (1): [`decode_octal_char`](clojure-reader-src-char_literal_rs)  

### `accepts_the_range_limits`

**test** · `private` · [lines 13–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L13-L17)

```rust
fn accepts_the_range_limits()
```

*test; its name states the checked behavior.*

**Calls** (1): [`decode_octal_char`](clojure-reader-src-char_literal_rs)  

### `rejects_in_jvm_precedence_order`

**test** · `private` · [lines 20–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L20-L38)

```rust
fn rejects_in_jvm_precedence_order()
```

*test; its name states the checked behavior.*

**Calls** (1): [`decode_octal_char`](clojure-reader-src-char_literal_rs)  

### `rejects_non_ascii_digits`

**test** · `private` · [lines 41–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L41-L50)

```rust
fn rejects_non_ascii_digits()
```

*test; its name states the checked behavior.*

**Calls** (1): [`decode_octal_char`](clojure-reader-src-char_literal_rs)  

### `whole_tokens_decode_names_units_and_single_characters`

**test** · `private` · [lines 53–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L53-L60)

```rust
fn whole_tokens_decode_names_units_and_single_characters()
```

*test; its name states the checked behavior.*

**Calls** (1): [`decode_char_token`](clojure-reader-src-char_literal_rs)  

### `other_tokens_explain_why_they_name_no_char`

**test** · `private` · [lines 63–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/char_literal/mod.rs#L63-L78)

```rust
fn other_tokens_explain_why_they_name_no_char()
```

*test; its name states the checked behavior.*

**Calls** (1): [`decode_char_token`](clojure-reader-src-char_literal_rs)
