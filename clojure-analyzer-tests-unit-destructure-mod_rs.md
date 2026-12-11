# `src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/destructure](clojure-analyzer-tests-unit-destructure) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs) · **Language:** Rust · **Lines:** 311 · **Functions:** 4 (2 documented)

## Overview

Unit tests for destructure.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L5) | fn | `form` | *undocumented* |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L11) | fn | `items` | *undocumented* |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L24) | fn | `map_with_repeated_keys` | Builds the map pattern `source` without the reader's duplicate-key check. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L40) | fn | `located` | Returns the diagnostic code and the source text the diagnostic points at. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L49) | test | `validate_accepts_the_vector_grammar_with_nesting_and_metadata` | *test; its name states the checked behavior* |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L69) | test | `validate_reports_the_offending_element` | *test; its name states the checked behavior* |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L105) | test | `validate_reports_a_repeated_map_directive` | *test; its name states the checked behavior* |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L119) | test | `binding_error_distinguishes_invalid_patterns_from_let_star` | *test; its name states the checked behavior* |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L136) | test | `definition_and_fn_errors_prefer_parameter_diagnostics` | *test; its name states the checked behavior* |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L175) | test | `expansions_without_patterns_or_with_malformed_bindings_return_none` | *test; its name states the checked behavior* |
| [199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L199) | test | `expansions_propagate_the_first_pattern_error` | *test; its name states the checked behavior* |
| [222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L222) | test | `rest_after_skipped_items_uses_a_bound_sequence_local` | *test; its name states the checked behavior* |
| [240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L240) | test | `generated_bindings_keep_the_spans_of_their_source_elements` | *test; its name states the checked behavior* |
| [262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L262) | test | `map_patterns_read_with_get_and_attach_or_defaults_to_symbol_targets` | *test; its name states the checked behavior* |
| [294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L294) | test | `keyword_arguments_after_rest_are_accepted_and_coerced` | *test; its name states the checked behavior* |

## Items

### `form`

**fn** · `private` · [lines 5–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L5-L9)

```rust
fn form(source: &str) -> SForm
```

*undocumented.*

### `items`

**fn** · `private` · [lines 11–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L11-L16)

```rust
fn items(source: &str) -> Vec<SForm>
```

*undocumented.*

### `map_with_repeated_keys`

**fn** · `private` · [lines 24–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L24-L37)

```rust
fn map_with_repeated_keys(source: &str) -> SForm
```

Builds the map pattern `source` without the reader's duplicate-key check.

The reader rejects a map literal that repeats a key (E0031, as in Clojure
1.12.5), so only a form that did not come from the reader can repeat a
directive. Reading the entries between brackets keeps every span at its
offset in `source`.

### `located`

**fn** · `private` · [lines 40–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L40-L46)

```rust
fn located(source: &str, diagnostic: Diagnostic) -> (&'static str, String)
```

Returns the diagnostic code and the source text the diagnostic points at.

### `validate_accepts_the_vector_grammar_with_nesting_and_metadata`

**test** · `private` · [lines 49–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L49-L66)

```rust
fn validate_accepts_the_vector_grammar_with_nesting_and_metadata()
```

*test; its name states the checked behavior.*

### `validate_reports_the_offending_element`

**test** · `private` · [lines 69–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L69-L102)

```rust
fn validate_reports_the_offending_element()
```

*test; its name states the checked behavior.*

### `validate_reports_a_repeated_map_directive`

**test** · `private` · [lines 105–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L105-L116)

```rust
fn validate_reports_a_repeated_map_directive()
```

*test; its name states the checked behavior.*

### `binding_error_distinguishes_invalid_patterns_from_let_star`

**test** · `private` · [lines 119–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L119-L133)

```rust
fn binding_error_distinguishes_invalid_patterns_from_let_star()
```

*test; its name states the checked behavior.*

### `definition_and_fn_errors_prefer_parameter_diagnostics`

**test** · `private` · [lines 136–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L136-L172)

```rust
fn definition_and_fn_errors_prefer_parameter_diagnostics()
```

*test; its name states the checked behavior.*

### `expansions_without_patterns_or_with_malformed_bindings_return_none`

**test** · `private` · [lines 175–196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L175-L196)

```rust
fn expansions_without_patterns_or_with_malformed_bindings_return_none()
```

*test; its name states the checked behavior.*

### `expansions_propagate_the_first_pattern_error`

**test** · `private` · [lines 199–219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L199-L219)

```rust
fn expansions_propagate_the_first_pattern_error()
```

*test; its name states the checked behavior.*

### `rest_after_skipped_items_uses_a_bound_sequence_local`

**test** · `private` · [lines 222–237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L222-L237)

```rust
fn rest_after_skipped_items_uses_a_bound_sequence_local()
```

*test; its name states the checked behavior.*

### `generated_bindings_keep_the_spans_of_their_source_elements`

**test** · `private` · [lines 240–259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L240-L259)

```rust
fn generated_bindings_keep_the_spans_of_their_source_elements()
```

*test; its name states the checked behavior.*

### `map_patterns_read_with_get_and_attach_or_defaults_to_symbol_targets`

**test** · `private` · [lines 262–291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L262-L291)

```rust
fn map_patterns_read_with_get_and_attach_or_defaults_to_symbol_targets()
```

*test; its name states the checked behavior.*

### `keyword_arguments_after_rest_are_accepted_and_coerced`

**test** · `private` · [lines 294–311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L294-L311)

```rust
fn keyword_arguments_after_rest_are_accepted_and_coerced()
```

*test; its name states the checked behavior.*
