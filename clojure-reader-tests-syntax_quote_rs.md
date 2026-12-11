# `src/compiler/clojure-reader/tests/syntax_quote.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests](clojure-reader-tests) · **Source:** [syntax_quote.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs) · **Language:** Rust · **Lines:** 255 · **Functions:** 3 (0 documented)

## Overview

Syntax-quote expansion contracts at the public reader boundary.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L5) | fn | `dump` | *undocumented* |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L15) | test | `syntax_quote_list_vector_and_unquote_expansion` | *test; its name states the checked behavior* |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L21) | test | `syntax_quote_scalars_empty_collections_and_outside_unquote` | *test; its name states the checked behavior* |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L38) | test | `syntax_quote_preserves_explicit_metadata` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L43) | test | `source_resolution_tracks_static_bindings_without_leaking_namespaces` | *test; its name states the checked behavior* |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L76) | test | `source_resolution_honors_core_exclusions_and_renamed_refers` | *test; its name states the checked behavior* |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L91) | fn | `canonicalize` | *undocumented* |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L132) | test | `expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming` | *test; its name states the checked behavior* |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L160) | test | `invalid_templates_have_stable_diagnostics_and_in_bounds_utf8_spans` | *test; its name states the checked behavior* |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L188) | test | `generated_spans_and_gensyms_are_deterministic_and_source_local` | *test; its name states the checked behavior* |
| [204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L204) | fn | `check` | *undocumented* |
| [230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L230) | test | `explicit_core_profile_preserves_caller_overrides_and_plain_resolver_is_empty` | *test; its name states the checked behavior* |
| [247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L247) | test | `invalid_metadata_cannot_hide_inside_unquote_or_precede_missing_operands` | *test; its name states the checked behavior* |

## Items

### `dump`

**fn** · `private` · [lines 5–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L5-L12)

```rust
fn dump(source: &str) -> String
```

*undocumented.*

### `syntax_quote_list_vector_and_unquote_expansion`

**test** · `private` · [lines 15–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L15-L18)

```rust
fn syntax_quote_list_vector_and_unquote_expansion()
```

*test; its name states the checked behavior.*

### `syntax_quote_scalars_empty_collections_and_outside_unquote`

**test** · `private` · [lines 21–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L21-L35)

```rust
fn syntax_quote_scalars_empty_collections_and_outside_unquote()
```

*test; its name states the checked behavior.*

### `syntax_quote_preserves_explicit_metadata`

**test** · `private` · [lines 38–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L38-L40)

```rust
fn syntax_quote_preserves_explicit_metadata()
```

*test; its name states the checked behavior.*

### `source_resolution_tracks_static_bindings_without_leaking_namespaces`

**test** · `private` · [lines 43–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L43-L73)

```rust
fn source_resolution_tracks_static_bindings_without_leaking_namespaces()
```

*test; its name states the checked behavior.*

### `source_resolution_honors_core_exclusions_and_renamed_refers`

**test** · `private` · [lines 76–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L76-L89)

```rust
fn source_resolution_honors_core_exclusions_and_renamed_refers()
```

*test; its name states the checked behavior.*

### `canonicalize`

**fn** · `private` · [lines 91–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L91-L129)

```rust
fn canonicalize(
    form: &mut clojure_syntax::SForm,
    identities: &mut std::collections::BTreeMap<String, String>,
)
```

*undocumented.*

### `expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming`

**test** · `private` · [lines 132–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L132-L157)

```rust
fn expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming()
```

*test; its name states the checked behavior.*

### `invalid_templates_have_stable_diagnostics_and_in_bounds_utf8_spans`

**test** · `private` · [lines 160–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L160-L185)

```rust
fn invalid_templates_have_stable_diagnostics_and_in_bounds_utf8_spans()
```

*test; its name states the checked behavior.*

### `generated_spans_and_gensyms_are_deterministic_and_source_local`

**test** · `private` · [lines 188–227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L188-L227)

```rust
fn generated_spans_and_gensyms_are_deterministic_and_source_local()
```

*test; its name states the checked behavior.*

### `check`

**fn** · `private` · [lines 204–223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L204-L223)

```rust
fn check(form: &SForm, source: &str, unquoted: &mut bool)
```

*undocumented.*

### `explicit_core_profile_preserves_caller_overrides_and_plain_resolver_is_empty`

**test** · `private` · [lines 230–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L230-L244)

```rust
fn explicit_core_profile_preserves_caller_overrides_and_plain_resolver_is_empty()
```

*test; its name states the checked behavior.*

### `invalid_metadata_cannot_hide_inside_unquote_or_precede_missing_operands`

**test** · `private` · [lines 247–255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L247-L255)

```rust
fn invalid_metadata_cannot_hide_inside_unquote_or_precede_missing_operands()
```

*test; its name states the checked behavior.*
