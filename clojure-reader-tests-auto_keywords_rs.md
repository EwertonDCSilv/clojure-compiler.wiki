# `src/compiler/clojure-reader/tests/auto_keywords.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests](clojure-reader-tests) · **Source:** [auto_keywords.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs) · **Language:** Rust · **Lines:** 148 · **Functions:** 0 (0 documented)

## Overview

Auto-keyword grammar, fixed snapshots and static source namespace contracts.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L8) | test | `fixed_context_matches_pinned_jvm_valid_fixture` | *test; its name states the checked behavior* |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L41) | test | `malformed_tokens_and_missing_aliases_have_full_spans` | *test; its name states the checked behavior* |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L65) | test | `structural_mode_requires_context_and_never_interprets_namespace_declarations` | *test; its name states the checked behavior* |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L82) | test | `source_context_changes_only_after_real_top_level_namespace_declarations` | *test; its name states the checked behavior* |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L116) | test | `source_prefix_libspecs_metadata_and_alias_only_specs_are_static` | *test; its name states the checked behavior* |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L136) | test | `nonliteral_declarations_do_not_invent_a_namespace_or_alias` | *test; its name states the checked behavior* |

## Items

### `fixed_context_matches_pinned_jvm_valid_fixture`

**test** · `private` · [lines 8–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L8-L38)

```rust
fn fixed_context_matches_pinned_jvm_valid_fixture()
```

*test; its name states the checked behavior.*

### `malformed_tokens_and_missing_aliases_have_full_spans`

**test** · `private` · [lines 41–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L41-L62)

```rust
fn malformed_tokens_and_missing_aliases_have_full_spans()
```

*test; its name states the checked behavior.*

### `structural_mode_requires_context_and_never_interprets_namespace_declarations`

**test** · `private` · [lines 65–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L65-L79)

```rust
fn structural_mode_requires_context_and_never_interprets_namespace_declarations()
```

*test; its name states the checked behavior.*

### `source_context_changes_only_after_real_top_level_namespace_declarations`

**test** · `private` · [lines 82–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L82-L113)

```rust
fn source_context_changes_only_after_real_top_level_namespace_declarations()
```

*test; its name states the checked behavior.*

### `source_prefix_libspecs_metadata_and_alias_only_specs_are_static`

**test** · `private` · [lines 116–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L116-L133)

```rust
fn source_prefix_libspecs_metadata_and_alias_only_specs_are_static()
```

*test; its name states the checked behavior.*

### `nonliteral_declarations_do_not_invent_a_namespace_or_alias`

**test** · `private` · [lines 136–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L136-L148)

```rust
fn nonliteral_declarations_do_not_invent_a_namespace_or_alias()
```

*test; its name states the checked behavior.*
