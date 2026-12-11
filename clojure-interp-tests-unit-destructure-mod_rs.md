# `src/compiler/clojure-interp/tests/unit/destructure/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/tests/unit/destructure](clojure-interp-tests-unit-destructure) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs) · **Language:** Rust · **Lines:** 125 · **Functions:** 3 (0 documented)

## Overview

Unit tests for the pure pattern parsers of `destructure`.

## At a glance

- **Defines:** 3 fn, 6 test
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (9), [destructure.rs](clojure-interp-src-destructure_rs) (8), [lib.rs](clojure-value-src-lib_rs) (7), [lib.rs](clojure-span-src-lib_rs) (5), [lib.rs](clojure-reader-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L6) | fn | `form` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L10) | fn | `vector_items` | *undocumented* |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L17) | fn | `map_entries` | *undocumented* |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L25) | test | `vector_elements_classify_positions_rest_and_as` | *test; its name states the checked behavior* |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L36) | test | `vector_elements_reject_missing_operands_and_bindings_after_rest` | *test; its name states the checked behavior* |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L48) | test | `map_pattern_collects_named_reads_defaults_and_whole_name` | *test; its name states the checked behavior* |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L70) | test | `map_pattern_rejects_malformed_options_and_targets` | *test; its name states the checked behavior* |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L89) | test | `keyword_arguments_coerce_lists_and_keep_other_values` | *test; its name states the checked behavior* |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L110) | test | `parameter_patterns_wrap_only_when_a_pattern_was_seen` | *test; its name states the checked behavior* |

## Items

### `form`

**fn** · `private` · [lines 6–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L6-L8)

```rust
fn form(source: &str) -> SForm
```

*undocumented.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `vector_items`

**fn** · `private` · [lines 10–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L10-L15)

```rust
fn vector_items(source: &str) -> Vec<SForm>
```

*undocumented.*

**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (2): `vector_elements_classify_positions_rest_and_as` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L26)), `vector_elements_reject_missing_operands_and_bindings_after_rest` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L38))  

### `map_entries`

**fn** · `private` · [lines 17–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L17-L22)

```rust
fn map_entries(source: &str) -> Vec<(SForm, SForm)>
```

*undocumented.*

**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (2): `map_pattern_collects_named_reads_defaults_and_whole_name` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L49)), `map_pattern_rejects_malformed_options_and_targets` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L79))  

### `vector_elements_classify_positions_rest_and_as`

**test** · `private` · [lines 25–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L25-L33)

```rust
fn vector_elements_classify_positions_rest_and_as()
```

*test; its name states the checked behavior.*

**Calls** (2): [`vector_elements`](clojure-interp-src-destructure_rs), [`vector_items`](clojure-interp-tests-unit-destructure-mod_rs)  

### `vector_elements_reject_missing_operands_and_bindings_after_rest`

**test** · `private` · [lines 36–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L36-L45)

```rust
fn vector_elements_reject_missing_operands_and_bindings_after_rest()
```

*test; its name states the checked behavior.*

**Calls** (2): [`vector_elements`](clojure-interp-src-destructure_rs), [`vector_items`](clojure-interp-tests-unit-destructure-mod_rs)  

### `map_pattern_collects_named_reads_defaults_and_whole_name`

**test** · `private` · [lines 48–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L48-L67)

```rust
fn map_pattern_collects_named_reads_defaults_and_whole_name()
```

*test; its name states the checked behavior.*

**Calls** (8): [`Key`](clojure-interp-src-destructure_rs), [`map_pattern`](clojure-interp-src-destructure_rs), [`map_entries`](clojure-interp-tests-unit-destructure-mod_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs)  

### `map_pattern_rejects_malformed_options_and_targets`

**test** · `private` · [lines 70–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L70-L86)

```rust
fn map_pattern_rejects_malformed_options_and_targets()
```

*test; its name states the checked behavior.*

**Calls** (2): [`map_pattern`](clojure-interp-src-destructure_rs), [`map_entries`](clojure-interp-tests-unit-destructure-mod_rs)  

### `keyword_arguments_coerce_lists_and_keep_other_values`

**test** · `private` · [lines 89–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L89-L107)

```rust
fn keyword_arguments_coerce_lists_and_keep_other_values()
```

*test; its name states the checked behavior.*

**Calls** (8): [`keyword_arguments`](clojure-interp-src-destructure_rs), [`Span`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs)  

### `parameter_patterns_wrap_only_when_a_pattern_was_seen`

**test** · `private` · [lines 110–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L110-L125)

```rust
fn parameter_patterns_wrap_only_when_a_pattern_was_seen()
```

*test; its name states the checked behavior.*

**Calls** (6): [`ParameterPatterns`](clojure-interp-src-destructure_rs), [`wrap`](clojure-interp-src-destructure_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs)
