# `src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/destructure](clojure-analyzer-tests-unit-destructure) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs) · **Language:** Rust · **Lines:** 311 · **Functions:** 4 (2 documented)

## Overview

Unit tests for destructure.rs.

## At a glance

- **Defines:** 4 fn, 11 test
- **Depends on:** [destructure.rs](clojure-analyzer-src-destructure_rs) (13), [lib.rs](clojure-syntax-src-lib_rs) (7), [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) (4), [lib.rs](clojure-reader-src-lib_rs) (2), [lib.rs](clojure-diagnostics-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L5) | fn | `form` | *undocumented* |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L11) | fn | `items` | *undocumented* |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L24) | fn | `map_with_repeated_keys` | Builds the map pattern `source` without the reader's duplicate-key check. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L40) | fn | `located` | Returns the diagnostic code and the source text the diagnostic points at. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L49) | test | `validate_accepts_the_vector_grammar_with_nesting_and_metadata` | *test; its name states the checked behavior* |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L69) | test | `validate_reports_the_offending_element` | *test; its name states the checked behavior* |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L105) | test | `validate_reports_a_repeated_map_directive` | *test; its name states the checked behavior* |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L119) | test | `binding_error_distinguishes_invalid_patterns_from_let_star` | *test; its name states the checked behavior* |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L136) | test | `definition_and_fn_errors_prefer_parameter_diagnostics` | *test; its name states the checked behavior* |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L175) | test | `expansions_without_patterns_or_with_malformed_bindings_return_none` | *test; its name states the checked behavior* |
| [199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L199) | test | `expansions_propagate_the_first_pattern_error` | *test; its name states the checked behavior* |
| [222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L222) | test | `rest_after_skipped_items_uses_a_bound_sequence_local` | *test; its name states the checked behavior* |
| [240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L240) | test | `generated_bindings_keep_the_spans_of_their_source_elements` | *test; its name states the checked behavior* |
| [262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L262) | test | `map_patterns_read_with_get_and_attach_or_defaults_to_symbol_targets` | *test; its name states the checked behavior* |
| [294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L294) | test | `keyword_arguments_after_rest_are_accepted_and_coerced` | *test; its name states the checked behavior* |

## Items

### `form`

**fn** · `private` · [lines 5–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L5-L9)

```rust
fn form(source: &str) -> SForm
```

*undocumented.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `items`

**fn** · `private` · [lines 11–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L11-L16)

```rust
fn items(source: &str) -> Vec<SForm>
```

*undocumented.*

**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (7): `definition_and_fn_errors_prefer_parameter_diagnostics` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L138)), `expansions_without_patterns_or_with_malformed_bindings_return_none` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L179)), `expansions_propagate_the_first_pattern_error` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L202)), `rest_after_skipped_items_uses_a_bound_sequence_local` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L228)), `generated_bindings_keep_the_spans_of_their_source_elements` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L242)), `map_patterns_read_with_get_and_attach_or_defaults_to_symbol_targets` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L268)), `keyword_arguments_after_rest_are_accepted_and_coerced` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L303))  

### `map_with_repeated_keys`

**fn** · `private` · [lines 24–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L24-L37)

```rust
fn map_with_repeated_keys(source: &str) -> SForm
```

Builds the map pattern `source` without the reader's duplicate-key check.

The reader rejects a map literal that repeats a key (E0031, as in Clojure
1.12.5), so only a form that did not come from the reader can repeat a
directive. Reading the entries between brackets keeps every span at its
offset in `source`.

**Calls** (3): [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `validate_reports_a_repeated_map_directive` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L109))  

### `located`

**fn** · `private` · [lines 40–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L40-L46)

```rust
fn located(source: &str, diagnostic: Diagnostic) -> (&'static str, String)
```

Returns the diagnostic code and the source text the diagnostic points at.

**Calls** (1): [`Diagnostic`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (4): `validate_reports_the_offending_element` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L97)), `validate_reports_a_repeated_map_directive` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L111)), `binding_error_distinguishes_invalid_patterns_from_let_star` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L122)), `definition_and_fn_errors_prefer_parameter_diagnostics` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L141))  

### `validate_accepts_the_vector_grammar_with_nesting_and_metadata`

**test** · `private` · [lines 49–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L49-L66)

```rust
fn validate_accepts_the_vector_grammar_with_nesting_and_metadata()
```

*test; its name states the checked behavior.*

**Calls** (1): [`validate`](clojure-analyzer-src-destructure-pattern_rs)  

### `validate_reports_the_offending_element`

**test** · `private` · [lines 69–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L69-L102)

```rust
fn validate_reports_the_offending_element()
```

*test; its name states the checked behavior.*

**Calls** (2): [`validate`](clojure-analyzer-src-destructure-pattern_rs), [`located`](clojure-analyzer-tests-unit-destructure-mod_rs)  

### `validate_reports_a_repeated_map_directive`

**test** · `private` · [lines 105–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L105-L116)

```rust
fn validate_reports_a_repeated_map_directive()
```

*test; its name states the checked behavior.*

**Calls** (4): [`validate`](clojure-analyzer-src-destructure-pattern_rs), [`located`](clojure-analyzer-tests-unit-destructure-mod_rs), [`map_with_repeated_keys`](clojure-analyzer-tests-unit-destructure-mod_rs), [`read_all`](clojure-reader-src-lib_rs)  

### `binding_error_distinguishes_invalid_patterns_from_let_star`

**test** · `private` · [lines 119–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L119-L133)

```rust
fn binding_error_distinguishes_invalid_patterns_from_let_star()
```

*test; its name states the checked behavior.*

**Calls** (2): [`binding_error`](clojure-analyzer-src-destructure_rs), [`located`](clojure-analyzer-tests-unit-destructure-mod_rs)  

### `definition_and_fn_errors_prefer_parameter_diagnostics`

**test** · `private` · [lines 136–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L136-L172)

```rust
fn definition_and_fn_errors_prefer_parameter_diagnostics()
```

*test; its name states the checked behavior.*

**Calls** (4): [`definition_error`](clojure-analyzer-src-destructure_rs), [`fn_form_error`](clojure-analyzer-src-destructure_rs), [`items`](clojure-analyzer-tests-unit-destructure-mod_rs), [`located`](clojure-analyzer-tests-unit-destructure-mod_rs)  

### `expansions_without_patterns_or_with_malformed_bindings_return_none`

**test** · `private` · [lines 175–196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L175-L196)

```rust
fn expansions_without_patterns_or_with_malformed_bindings_return_none()
```

*test; its name states the checked behavior.*

**Calls** (4): [`expand_fn`](clojure-analyzer-src-destructure_rs), [`expand_let`](clojure-analyzer-src-destructure_rs), [`expand_loop`](clojure-analyzer-src-destructure_rs), [`items`](clojure-analyzer-tests-unit-destructure-mod_rs)  

### `expansions_propagate_the_first_pattern_error`

**test** · `private` · [lines 199–219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L199-L219)

```rust
fn expansions_propagate_the_first_pattern_error()
```

*test; its name states the checked behavior.*

**Calls** (4): [`expand_fn`](clojure-analyzer-src-destructure_rs), [`expand_let`](clojure-analyzer-src-destructure_rs), [`expand_loop`](clojure-analyzer-src-destructure_rs), [`items`](clojure-analyzer-tests-unit-destructure-mod_rs)  

### `rest_after_skipped_items_uses_a_bound_sequence_local`

**test** · `private` · [lines 222–237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L222-L237)

```rust
fn rest_after_skipped_items_uses_a_bound_sequence_local()
```

*test; its name states the checked behavior.*

**Calls** (2): [`expand_let`](clojure-analyzer-src-destructure_rs), [`items`](clojure-analyzer-tests-unit-destructure-mod_rs)  

### `generated_bindings_keep_the_spans_of_their_source_elements`

**test** · `private` · [lines 240–259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L240-L259)

```rust
fn generated_bindings_keep_the_spans_of_their_source_elements()
```

*test; its name states the checked behavior.*

**Calls** (4): [`expand_let`](clojure-analyzer-src-destructure_rs), [`items`](clojure-analyzer-tests-unit-destructure-mod_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `map_patterns_read_with_get_and_attach_or_defaults_to_symbol_targets`

**test** · `private` · [lines 262–291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L262-L291)

```rust
fn map_patterns_read_with_get_and_attach_or_defaults_to_symbol_targets()
```

*test; its name states the checked behavior.*

**Calls** (2): [`expand_let`](clojure-analyzer-src-destructure_rs), [`items`](clojure-analyzer-tests-unit-destructure-mod_rs)  

### `keyword_arguments_after_rest_are_accepted_and_coerced`

**test** · `private` · [lines 294–311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L294-L311)

```rust
fn keyword_arguments_after_rest_are_accepted_and_coerced()
```

*test; its name states the checked behavior.*

**Calls** (3): [`expand_fn`](clojure-analyzer-src-destructure_rs), [`validate`](clojure-analyzer-src-destructure-pattern_rs), [`items`](clojure-analyzer-tests-unit-destructure-mod_rs)
