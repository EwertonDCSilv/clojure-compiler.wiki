# `src/compiler/clojure-reader/src/symbol_token.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [symbol_token.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs) · **Language:** Rust · **Lines:** 103 · **Functions:** 7 (7 documented)

## Overview

Decides which symbolic tokens are symbols or keywords, as Clojure 1.12.5
`LispReader.matchSymbol` does, and splits them into a `Name`.

A token is valid when it matches `symbolPat`,
`[:]?([\D&&[^/]].*/)?(/|[\D&&[^/]][^/]*)`, unless its namespace group ends
with `:/`, its name group ends with `:`, or it contains `::` after its first
character. Such a symbol or keyword splits at its first `/`, so `a/b/c` has
namespace `a` and name `b/c`, and `/` alone is a simple name. A symbol that
fails `symbolPat` may still be an array-class symbol matching
`arraySymbolPat`, `([\D&&[^/:]].*)/([1-9])`, which splits at its last `/`:
`a/b/1` has namespace `a/b` and name `1`. Resolving those classes is #81.

`\D` is any character but an ASCII digit, as in Java regular expressions,
so Unicode digits may start a name. Auto-resolved keywords `::k` use their
own grammar in the reader. An invalid token is E0036 over the whole token.

## At a glance

- **Defines:** 7 fn
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (2)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (5), [lib.rs](clojure-span-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-symbol_token-mod_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L20) | fn | `starts_name` | Whether `c` may start a namespace or a name: `[\D&&[^/]]`. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L29) | fn | `match_groups` | Matches `([\D&&[^/]].*/)?(/\|[\D&&[^/]][^/]*)` against all of `text` and returns its namespace and name groups, or `None` without a match. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L55) | fn | `matches_symbol_pattern` | Whether the symbolic token `token`, including a keyword's leading `:`, matches `symbolPat` and passes the three `matchSymbol` exclusions. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L66) | fn | `split_first_slash` | Splits a valid token at its first `/`; `/` alone is a simple name. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L74) | fn | `array_class_symbol` | Matches `arraySymbolPat` and splits the token at its last `/`. |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L87) | fn | `symbol_name` | The name of the symbol spelled `token`, or `None` for an invalid token. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L96) | fn | `keyword_name` | The name of the keyword `:token`, or `None` for an invalid token. |

## Items

### `starts_name`

**fn** · `pub(in ::symbol_token)` · [lines 20–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L20-L22)

```rust
fn starts_name(c: char) -> bool
```

Whether `c` may start a namespace or a name: `[\D&&[^/]]`.

**Used by** (2): `match_groups` in [symbol_token.rs](clojure-reader-src-symbol_token_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L46)), `array_class_symbol` in [symbol_token.rs](clojure-reader-src-symbol_token_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L80))  

### `match_groups`

**fn** · `pub(in ::symbol_token)` · [lines 29–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L29-L48)

```rust
fn match_groups(text: &str) -> Option<(Option<&str>, &str)>
```

Matches `([\D&&[^/]].*/)?(/|[\D&&[^/]][^/]*)` against all of `text` and
returns its namespace and name groups, or `None` without a match.

The name group cannot contain `/`, so it follows the last slash, except
for the name `/` itself after a namespace ending in `/` (`a//`).

**Calls** (2): [`starts_name`](clojure-reader-src-symbol_token_rs), [`map`](clojure-span-src-lib_rs)  

### `matches_symbol_pattern`

**fn** · `pub(in ::symbol_token)` · [lines 55–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L55-L63)

```rust
fn matches_symbol_pattern(token: &str) -> bool
```

Whether the symbolic token `token`, including a keyword's leading `:`,
matches `symbolPat` and passes the three `matchSymbol` exclusions.

The optional `:` is tried consumed first, like the greedy regex, and only
the first match is checked against the exclusions.

**Used by** (2): `symbol_name` in [symbol_token.rs](clojure-reader-src-symbol_token_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L88)), `keyword_name` in [symbol_token.rs](clojure-reader-src-symbol_token_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L97))  

### `split_first_slash`

**fn** · `pub(in ::symbol_token)` · [lines 66–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L66-L71)

```rust
fn split_first_slash(token: &str) -> Name
```

Splits a valid token at its first `/`; `/` alone is a simple name.

**Used by** (2): `symbol_name` in [symbol_token.rs](clojure-reader-src-symbol_token_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L89)), `keyword_name` in [symbol_token.rs](clojure-reader-src-symbol_token_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L97))  
**Calls** (2): [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `array_class_symbol`

**fn** · `pub(in ::symbol_token)` · [lines 74–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L74-L82)

```rust
fn array_class_symbol(token: &str) -> Option<Name>
```

Matches `arraySymbolPat` and splits the token at its last `/`.

**Used by** (1): `symbol_name` in [symbol_token.rs](clojure-reader-src-symbol_token_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L91))  
**Calls** (2): [`starts_name`](clojure-reader-src-symbol_token_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `symbol_name`

**fn** · `pub(crate)` · [lines 87–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L87-L93)

```rust
pub(crate) fn symbol_name(token: &str) -> Option<Name>
```

The name of the symbol spelled `token`, or `None` for an invalid token.

The reserved tokens `nil`, `true` and `false` are handled by the caller.

**Used by** (1): `classify_token` in [lib.rs](clojure-reader-src-lib_rs) ([L538](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L538))  
**Calls** (4): [`array_class_symbol`](clojure-reader-src-symbol_token_rs), [`matches_symbol_pattern`](clojure-reader-src-symbol_token_rs), [`split_first_slash`](clojure-reader-src-symbol_token_rs), [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (3): `symbols_follow_the_clojure_symbol_pattern` in [mod.rs](clojure-reader-tests-unit-symbol_token-mod_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L41)), `array_class_symbols_split_at_the_last_slash` in [mod.rs](clojure-reader-tests-unit-symbol_token-mod_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L58)), `invalid_symbol_tokens_are_rejected` in [mod.rs](clojure-reader-tests-unit-symbol_token-mod_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L69))  

### `keyword_name`

**fn** · `pub(crate)` · [lines 96–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbol_token.rs#L96-L98)

```rust
pub(crate) fn keyword_name(token: &str) -> Option<Name>
```

The name of the keyword `:token`, or `None` for an invalid token.

**Used by** (1): `read_keyword` in [lib.rs](clojure-reader-src-lib_rs) ([L494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L494))  
**Calls** (3): [`matches_symbol_pattern`](clojure-reader-src-symbol_token_rs), [`split_first_slash`](clojure-reader-src-symbol_token_rs), [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `keywords_follow_the_same_pattern_with_their_colon` in [mod.rs](clojure-reader-tests-unit-symbol_token-mod_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/symbol_token/mod.rs#L90))
