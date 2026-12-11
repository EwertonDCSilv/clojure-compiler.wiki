# `src/compiler/clojure-reader/tests/context.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests](clojure-reader-tests) · **Source:** [context.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs) · **Language:** Rust · **Lines:** 129 · **Functions:** 1 (0 documented)

## Overview

Public reader-resolution contracts, independent of parser syntax features.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L7) | fn | `assert_fixture` | *undocumented* |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L21) | test | `namespace_fixture_resolves_explicit_vars_and_class_identities` | *test; its name states the checked behavior* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L39) | test | `alias_fixture_expands_known_aliases_and_preserves_literal_namespaces` | *test; its name states the checked behavior* |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L62) | test | `absent_context_fixture_stays_structural_and_rejects_required_resolution` | *test; its name states the checked behavior* |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L82) | test | `resolution_snapshots_are_isolated_and_deterministic_across_threads` | *test; its name states the checked behavior* |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L110) | test | `class_identity_precedes_var_and_alias_resolution_is_separate_from_var_lookup` | *test; its name states the checked behavior* |

## Items

### `assert_fixture`

**fn** · `private` · [lines 7–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L7-L18)

```rust
fn assert_fixture(context: ReaderContext<'_>, input: &str, expected: &str)
```

*undocumented.*

### `namespace_fixture_resolves_explicit_vars_and_class_identities`

**test** · `private` · [lines 21–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L21-L36)

```rust
fn namespace_fixture_resolves_explicit_vars_and_class_identities()
```

*test; its name states the checked behavior.*

### `alias_fixture_expands_known_aliases_and_preserves_literal_namespaces`

**test** · `private` · [lines 39–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L39-L59)

```rust
fn alias_fixture_expands_known_aliases_and_preserves_literal_namespaces()
```

*test; its name states the checked behavior.*

### `absent_context_fixture_stays_structural_and_rejects_required_resolution`

**test** · `private` · [lines 62–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L62-L79)

```rust
fn absent_context_fixture_stays_structural_and_rejects_required_resolution()
```

*test; its name states the checked behavior.*

### `resolution_snapshots_are_isolated_and_deterministic_across_threads`

**test** · `private` · [lines 82–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L82-L107)

```rust
fn resolution_snapshots_are_isolated_and_deterministic_across_threads()
```

*test; its name states the checked behavior.*

### `class_identity_precedes_var_and_alias_resolution_is_separate_from_var_lookup`

**test** · `private` · [lines 110–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L110-L129)

```rust
fn class_identity_precedes_var_and_alias_resolution_is_separate_from_var_lookup()
```

*test; its name states the checked behavior.*
