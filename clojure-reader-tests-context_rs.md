# `src/compiler/clojure-reader/tests/context.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests](clojure-reader-tests) · **Source:** [context.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs) · **Language:** Rust · **Lines:** 129 · **Functions:** 1 (0 documented)

## Overview

Public reader-resolution contracts, independent of parser syntax features.

## At a glance

- **Defines:** 1 fn, 5 test
- **Depends on:** [context.rs](clojure-reader-src-context_rs) (28), [lib.rs](clojure-syntax-src-lib_rs) (7), [lib.rs](clojure-span-src-lib_rs) (4), [lib.rs](clojure-reader-src-lib_rs) (1)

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

**Calls** (5): [`ReaderContext`](clojure-reader-src-context_rs), [`resolve_symbol`](clojure-reader-src-context_rs), [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (3): `namespace_fixture_resolves_explicit_vars_and_class_identities` in [context.rs](clojure-reader-tests-context_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L31)), `alias_fixture_expands_known_aliases_and_preserves_literal_namespaces` in [context.rs](clojure-reader-tests-context_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L44)), `absent_context_fixture_stays_structural_and_rejects_required_resolution` in [context.rs](clojure-reader-tests-context_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L64))  

### `namespace_fixture_resolves_explicit_vars_and_class_identities`

**test** · `private` · [lines 21–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L21-L36)

```rust
fn namespace_fixture_resolves_explicit_vars_and_class_identities()
```

*test; its name states the checked behavior.*

**Calls** (11): [`ReaderContext`](clojure-reader-src-context_rs), [`Resolver`](clojure-reader-src-context_rs), [`current_namespace`](clojure-reader-src-context_rs), [`resolve_class`](clojure-reader-src-context_rs), [`resolve_var`](clojure-reader-src-context_rs), [`with_class`](clojure-reader-src-context_rs), [`with_var`](clojure-reader-src-context_rs), [`assert_fixture`](clojure-reader-tests-context_rs), [`map`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `alias_fixture_expands_known_aliases_and_preserves_literal_namespaces`

**test** · `private` · [lines 39–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L39-L59)

```rust
fn alias_fixture_expands_known_aliases_and_preserves_literal_namespaces()
```

*test; its name states the checked behavior.*

**Calls** (7): [`ReaderContext`](clojure-reader-src-context_rs), [`Resolver`](clojure-reader-src-context_rs), [`resolve_alias`](clojure-reader-src-context_rs), [`resolve_namespace`](clojure-reader-src-context_rs), [`with_alias`](clojure-reader-src-context_rs), [`assert_fixture`](clojure-reader-tests-context_rs), [`Span`](clojure-span-src-lib_rs)  

### `absent_context_fixture_stays_structural_and_rejects_required_resolution`

**test** · `private` · [lines 62–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L62-L79)

```rust
fn absent_context_fixture_stays_structural_and_rejects_required_resolution()
```

*test; its name states the checked behavior.*

**Calls** (4): [`ReaderContext`](clojure-reader-src-context_rs), [`resolve_namespace`](clojure-reader-src-context_rs), [`assert_fixture`](clojure-reader-tests-context_rs), [`Span`](clojure-span-src-lib_rs)  

### `resolution_snapshots_are_isolated_and_deterministic_across_threads`

**test** · `private` · [lines 82–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L82-L107)

```rust
fn resolution_snapshots_are_isolated_and_deterministic_across_threads()
```

*test; its name states the checked behavior.*

**Calls** (7): [`ReaderContext`](clojure-reader-src-context_rs), [`Resolver`](clojure-reader-src-context_rs), [`resolve_alias`](clojure-reader-src-context_rs), [`resolve_symbol`](clojure-reader-src-context_rs), [`with_alias`](clojure-reader-src-context_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `class_identity_precedes_var_and_alias_resolution_is_separate_from_var_lookup`

**test** · `private` · [lines 110–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L110-L129)

```rust
fn class_identity_precedes_var_and_alias_resolution_is_separate_from_var_lookup()
```

*test; its name states the checked behavior.*

**Calls** (9): [`ReaderContext`](clojure-reader-src-context_rs), [`Resolver`](clojure-reader-src-context_rs), [`resolve_symbol`](clojure-reader-src-context_rs), [`resolve_var`](clojure-reader-src-context_rs), [`with_alias`](clojure-reader-src-context_rs), [`with_class`](clojure-reader-src-context_rs), [`with_var`](clojure-reader-src-context_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)
