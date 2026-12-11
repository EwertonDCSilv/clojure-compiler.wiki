# `src/compiler/clojure-interp/tests/unit/pattern/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/tests/unit/pattern](clojure-interp-tests-unit-pattern) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs) · **Language:** Rust · **Lines:** 74 · **Functions:** 1 (0 documented)

## Overview

Unit tests of the build-time regex parser (#429), declared by `pattern.rs`.

## At a glance

- **Defines:** 1 fn, 5 test
- **Depends on:** [parse.rs](clojure-interp-src-pattern-parse_rs) (7), [matcher.rs](clojure-interp-src-pattern-matcher_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L5) | fn | `parse` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L10) | test | `groups_are_numbered_in_source_order_and_non_capturing_groups_are_not` | *test; its name states the checked behavior* |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L17) | test | `quantifiers_record_bounds_and_laziness` | *test; its name states the checked behavior* |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L33) | test | `classes_keep_ranges_perl_items_and_a_trailing_dash` | *test; its name states the checked behavior* |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L51) | test | `constructs_outside_the_subset_name_what_is_unsupported` | *test; its name states the checked behavior* |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L69) | test | `malformed_patterns_are_invalid` | *test; its name states the checked behavior* |

## Items

### `parse`

**fn** · `private` · [lines 5–7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L5-L7)

```rust
fn parse(source: &str) -> Result<Node, String>
```

*undocumented.*

**Calls** (2): [`Node`](clojure-interp-src-pattern-parse_rs), [`Parser`](clojure-interp-src-pattern-parse_rs)  

### `groups_are_numbered_in_source_order_and_non_capturing_groups_are_not`

**test** · `private` · [lines 10–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L10-L14)

```rust
fn groups_are_numbered_in_source_order_and_non_capturing_groups_are_not()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Parser`](clojure-interp-src-pattern-parse_rs)  

### `quantifiers_record_bounds_and_laziness`

**test** · `private` · [lines 17–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L17-L30)

```rust
fn quantifiers_record_bounds_and_laziness()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Repeat`](clojure-interp-src-pattern-matcher_rs), [`Node`](clojure-interp-src-pattern-parse_rs)  

### `classes_keep_ranges_perl_items_and_a_trailing_dash`

**test** · `private` · [lines 33–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L33-L48)

```rust
fn classes_keep_ranges_perl_items_and_a_trailing_dash()
```

*test; its name states the checked behavior.*

**Calls** (3): [`ClassItem`](clojure-interp-src-pattern-parse_rs), [`Node`](clojure-interp-src-pattern-parse_rs), [`Perl`](clojure-interp-src-pattern-parse_rs)  

### `constructs_outside_the_subset_name_what_is_unsupported`

**test** · `private` · [lines 51–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L51-L66)

```rust
fn constructs_outside_the_subset_name_what_is_unsupported()
```

*test; its name states the checked behavior.*

### `malformed_patterns_are_invalid`

**test** · `private` · [lines 69–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/pattern/mod.rs#L69-L74)

```rust
fn malformed_patterns_are_invalid()
```

*test; its name states the checked behavior.*
