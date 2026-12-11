# `src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/symbol_token](clojure-reader-tests-unit-symbol_token) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs) · **Language:** Rust · **Lines:** 125 · **Functions:** 1 (1 documented)

## Overview

Unit tests for symbol_token.rs.

## At a glance

- **Defines:** 1 fn, 6 test
- **Depends on:** [symbol_token.rs](clojure-reader-src-symbol_token_rs) (4), [lib.rs](clojure-reader-src-lib_rs) (2), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L7) | fn | `shown` | Formats an optional name as `ns\|name`, or `-` for an invalid token. |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L15) | test | `symbols_follow_the_clojure_symbol_pattern` | *test; its name states the checked behavior* |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L46) | test | `array_class_symbols_split_at_the_last_slash` | *test; its name states the checked behavior* |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L63) | test | `invalid_symbol_tokens_are_rejected` | *test; its name states the checked behavior* |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L74) | test | `keywords_follow_the_same_pattern_with_their_colon` | *test; its name states the checked behavior* |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L95) | test | `invalid_tokens_report_e0036_over_the_whole_token` | *test; its name states the checked behavior* |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L121) | test | `reserved_words_and_slash_keep_their_meaning` | *test; its name states the checked behavior* |

## Items

### `shown`

**fn** · `private` · [lines 7–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L7-L12)

```rust
fn shown(name: Option<Name>) -> String
```

Formats an optional name as `ns|name`, or `-` for an invalid token.

**Calls** (1): [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (4): `symbols_follow_the_clojure_symbol_pattern` in [mod.rs](clojure-reader-tests-unit-symbol_token-mod_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L41)), `array_class_symbols_split_at_the_last_slash` in [mod.rs](clojure-reader-tests-unit-symbol_token-mod_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L58)), `invalid_symbol_tokens_are_rejected` in [mod.rs](clojure-reader-tests-unit-symbol_token-mod_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L69)), `keywords_follow_the_same_pattern_with_their_colon` in [mod.rs](clojure-reader-tests-unit-symbol_token-mod_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L90))  

### `symbols_follow_the_clojure_symbol_pattern`

**test** · `private` · [lines 15–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L15-L43)

```rust
fn symbols_follow_the_clojure_symbol_pattern()
```

*test; its name states the checked behavior.*

**Calls** (2): [`symbol_name`](clojure-reader-src-symbol_token_rs), [`shown`](clojure-reader-tests-unit-symbol_token-mod_rs)  

### `array_class_symbols_split_at_the_last_slash`

**test** · `private` · [lines 46–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L46-L60)

```rust
fn array_class_symbols_split_at_the_last_slash()
```

*test; its name states the checked behavior.*

**Calls** (2): [`symbol_name`](clojure-reader-src-symbol_token_rs), [`shown`](clojure-reader-tests-unit-symbol_token-mod_rs)  

### `invalid_symbol_tokens_are_rejected`

**test** · `private` · [lines 63–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L63-L71)

```rust
fn invalid_symbol_tokens_are_rejected()
```

*test; its name states the checked behavior.*

**Calls** (2): [`symbol_name`](clojure-reader-src-symbol_token_rs), [`shown`](clojure-reader-tests-unit-symbol_token-mod_rs)  

### `keywords_follow_the_same_pattern_with_their_colon`

**test** · `private` · [lines 74–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L74-L92)

```rust
fn keywords_follow_the_same_pattern_with_their_colon()
```

*test; its name states the checked behavior.*

**Calls** (2): [`keyword_name`](clojure-reader-src-symbol_token_rs), [`shown`](clojure-reader-tests-unit-symbol_token-mod_rs)  

### `invalid_tokens_report_e0036_over_the_whole_token`

**test** · `private` · [lines 95–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L95-L118)

```rust
fn invalid_tokens_report_e0036_over_the_whole_token()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `reserved_words_and_slash_keep_their_meaning`

**test** · `private` · [lines 121–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L121-L125)

```rust
fn reserved_words_and_slash_keep_their_meaning()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)
