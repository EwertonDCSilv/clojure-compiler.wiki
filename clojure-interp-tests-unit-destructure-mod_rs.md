# `src/compiler/clojure-interp/tests/unit/destructure/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/tests/unit/destructure](clojure-interp-tests-unit-destructure) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs) · **Language:** Rust · **Lines:** 125 · **Functions:** 3 (0 documented)

## Overview

Unit tests for the pure pattern parsers of `destructure`.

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

### `vector_items`

**fn** · `private` · [lines 10–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L10-L15)

```rust
fn vector_items(source: &str) -> Vec<SForm>
```

*undocumented.*

### `map_entries`

**fn** · `private` · [lines 17–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L17-L22)

```rust
fn map_entries(source: &str) -> Vec<(SForm, SForm)>
```

*undocumented.*

### `vector_elements_classify_positions_rest_and_as`

**test** · `private` · [lines 25–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L25-L33)

```rust
fn vector_elements_classify_positions_rest_and_as()
```

*test; its name states the checked behavior.*

### `vector_elements_reject_missing_operands_and_bindings_after_rest`

**test** · `private` · [lines 36–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L36-L45)

```rust
fn vector_elements_reject_missing_operands_and_bindings_after_rest()
```

*test; its name states the checked behavior.*

### `map_pattern_collects_named_reads_defaults_and_whole_name`

**test** · `private` · [lines 48–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L48-L67)

```rust
fn map_pattern_collects_named_reads_defaults_and_whole_name()
```

*test; its name states the checked behavior.*

### `map_pattern_rejects_malformed_options_and_targets`

**test** · `private` · [lines 70–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L70-L86)

```rust
fn map_pattern_rejects_malformed_options_and_targets()
```

*test; its name states the checked behavior.*

### `keyword_arguments_coerce_lists_and_keep_other_values`

**test** · `private` · [lines 89–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L89-L107)

```rust
fn keyword_arguments_coerce_lists_and_keep_other_values()
```

*test; its name states the checked behavior.*

### `parameter_patterns_wrap_only_when_a_pattern_was_seen`

**test** · `private` · [lines 110–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L110-L125)

```rust
fn parameter_patterns_wrap_only_when_a_pattern_was_seen()
```

*test; its name states the checked behavior.*
