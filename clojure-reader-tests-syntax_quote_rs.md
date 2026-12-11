# `src/compiler/clojure-reader/tests/syntax_quote.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests](clojure-reader-tests) · **Source:** [syntax_quote.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs) · **Language:** Rust · **Lines:** 255 · **Functions:** 3 (0 documented)

## Overview

Syntax-quote expansion contracts at the public reader boundary.

## At a glance

- **Defines:** 3 fn, 10 test
- **Depends on:** [context.rs](clojure-reader-src-context_rs) (17), [lib.rs](clojure-span-src-lib_rs) (10), [lib.rs](clojure-syntax-src-lib_rs) (10), [lib.rs](clojure-reader-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L5) | fn | `dump` | *undocumented* |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L15) | test | `syntax_quote_list_vector_and_unquote_expansion` | *test; its name states the checked behavior* |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L21) | test | `syntax_quote_scalars_empty_collections_and_outside_unquote` | *test; its name states the checked behavior* |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L38) | test | `syntax_quote_preserves_explicit_metadata` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L43) | test | `source_resolution_tracks_static_bindings_without_leaking_namespaces` | *test; its name states the checked behavior* |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L76) | test | `source_resolution_honors_core_exclusions_and_renamed_refers` | *test; its name states the checked behavior* |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L91) | fn | `canonicalize` | *undocumented* |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L132) | test | `expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming` | *test; its name states the checked behavior* |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L160) | test | `invalid_templates_have_stable_diagnostics_and_in_bounds_utf8_spans` | *test; its name states the checked behavior* |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L188) | test | `generated_spans_and_gensyms_are_deterministic_and_source_local` | *test; its name states the checked behavior* |
| [204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L204) | fn | `check` | *undocumented* |
| [230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L230) | test | `explicit_core_profile_preserves_caller_overrides_and_plain_resolver_is_empty` | *test; its name states the checked behavior* |
| [247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L247) | test | `invalid_metadata_cannot_hide_inside_unquote_or_precede_missing_operands` | *test; its name states the checked behavior* |

## Items

### `dump`

**fn** · `private` · [lines 5–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L5-L12)

```rust
fn dump(source: &str) -> String
```

*undocumented.*

**Calls** (2): [`Resolver`](clojure-reader-src-context_rs), [`map`](clojure-span-src-lib_rs)  

### `syntax_quote_list_vector_and_unquote_expansion`

**test** · `private` · [lines 15–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L15-L18)

```rust
fn syntax_quote_list_vector_and_unquote_expansion()
```

*test; its name states the checked behavior.*

### `syntax_quote_scalars_empty_collections_and_outside_unquote`

**test** · `private` · [lines 21–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L21-L35)

```rust
fn syntax_quote_scalars_empty_collections_and_outside_unquote()
```

*test; its name states the checked behavior.*

### `syntax_quote_preserves_explicit_metadata`

**test** · `private` · [lines 38–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L38-L40)

```rust
fn syntax_quote_preserves_explicit_metadata()
```

*test; its name states the checked behavior.*

### `source_resolution_tracks_static_bindings_without_leaking_namespaces`

**test** · `private` · [lines 43–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L43-L73)

```rust
fn source_resolution_tracks_static_bindings_without_leaking_namespaces()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Resolver`](clojure-reader-src-context_rs), [`with_clojure_core`](clojure-reader-src-context_rs)  

### `source_resolution_honors_core_exclusions_and_renamed_refers`

**test** · `private` · [lines 76–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L76-L89)

```rust
fn source_resolution_honors_core_exclusions_and_renamed_refers()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Resolver`](clojure-reader-src-context_rs), [`with_clojure_core`](clojure-reader-src-context_rs)  

### `canonicalize`

**fn** · `private` · [lines 91–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L91-L129)

```rust
fn canonicalize(
    form: &mut clojure_syntax::SForm,
    identities: &mut std::collections::BTreeMap<String, String>,
)
```

*undocumented.*

**Calls** (3): [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L147))  

### `expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming`

**test** · `private` · [lines 132–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L132-L157)

```rust
fn expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming()
```

*test; its name states the checked behavior.*

**Calls** (11): [`ReaderContext`](clojure-reader-src-context_rs), [`Resolver`](clojure-reader-src-context_rs), [`with_alias`](clojure-reader-src-context_rs), [`with_class`](clojure-reader-src-context_rs), [`with_var`](clojure-reader-src-context_rs), [`read_all_with_context`](clojure-reader-src-lib_rs), [`canonicalize`](clojure-reader-tests-syntax_quote_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `invalid_templates_have_stable_diagnostics_and_in_bounds_utf8_spans`

**test** · `private` · [lines 160–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L160-L185)

```rust
fn invalid_templates_have_stable_diagnostics_and_in_bounds_utf8_spans()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Resolver`](clojure-reader-src-context_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs)  

### `generated_spans_and_gensyms_are_deterministic_and_source_local`

**test** · `private` · [lines 188–227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L188-L227)

```rust
fn generated_spans_and_gensyms_are_deterministic_and_source_local()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Resolver`](clojure-reader-src-context_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `check`

**fn** · `private` · [lines 204–223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L204-L223)

```rust
fn check(form: &SForm, source: &str, unquoted: &mut bool)
```

*undocumented.*

**Calls** (3): [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `explicit_core_profile_preserves_caller_overrides_and_plain_resolver_is_empty`

**test** · `private` · [lines 230–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L230-L244)

```rust
fn explicit_core_profile_preserves_caller_overrides_and_plain_resolver_is_empty()
```

*test; its name states the checked behavior.*

**Calls** (7): [`Resolver`](clojure-reader-src-context_rs), [`resolve_var`](clojure-reader-src-context_rs), [`with_clojure_core`](clojure-reader-src-context_rs), [`with_var`](clojure-reader-src-context_rs), [`map`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `invalid_metadata_cannot_hide_inside_unquote_or_precede_missing_operands`

**test** · `private` · [lines 247–255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L247-L255)

```rust
fn invalid_metadata_cannot_hide_inside_unquote_or_precede_missing_operands()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Resolver`](clojure-reader-src-context_rs)
