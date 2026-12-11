# `src/compiler/clojure-reader/tests/unit/form_reader/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/form_reader](clojure-reader-tests-unit-form_reader) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs) · **Language:** Rust · **Lines:** 130 · **Functions:** 2 (2 documented)

## Overview

Unit tests for form_reader.rs.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L9) | fn | `drain` | Reads every form of `reader` one at a time until end of input. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L18) | fn | `printed` | Prints forms with their byte ranges, so spans take part in comparisons. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L26) | test | `sequential_reads_match_read_all` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L43) | test | `end_of_input_is_distinct_from_a_nil_form` | *test; its name states the checked behavior* |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L64) | test | `cursor_stops_right_after_each_form` | *test; its name states the checked behavior* |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L81) | test | `input_ending_inside_a_form_is_an_error_not_end_of_input` | *test; its name states the checked behavior* |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L94) | test | `a_failed_reader_repeats_its_error` | *test; its name states the checked behavior* |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L103) | test | `spans_keep_line_and_column_across_line_endings` | *test; its name states the checked behavior* |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L115) | test | `source_mode_applies_namespace_declarations_between_reads` | *test; its name states the checked behavior* |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L126) | test | `explicit_context_resolves_auto_keywords` | *test; its name states the checked behavior* |

## Items

### `drain`

**fn** · `private` · [lines 9–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L9-L15)

```rust
fn drain(mut reader: FormReader<'_>) -> Result<Vec<SForm>, Diagnostic>
```

Reads every form of `reader` one at a time until end of input.

### `printed`

**fn** · `private` · [lines 18–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L18-L23)

```rust
fn printed(forms: &[SForm]) -> Vec<String>
```

Prints forms with their byte ranges, so spans take part in comparisons.

### `sequential_reads_match_read_all`

**test** · `private` · [lines 26–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L26-L40)

```rust
fn sequential_reads_match_read_all()
```

*test; its name states the checked behavior.*

### `end_of_input_is_distinct_from_a_nil_form`

**test** · `private` · [lines 43–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L43-L61)

```rust
fn end_of_input_is_distinct_from_a_nil_form()
```

*test; its name states the checked behavior.*

### `cursor_stops_right_after_each_form`

**test** · `private` · [lines 64–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L64-L78)

```rust
fn cursor_stops_right_after_each_form()
```

*test; its name states the checked behavior.*

### `input_ending_inside_a_form_is_an_error_not_end_of_input`

**test** · `private` · [lines 81–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L81-L91)

```rust
fn input_ending_inside_a_form_is_an_error_not_end_of_input()
```

*test; its name states the checked behavior.*

### `a_failed_reader_repeats_its_error`

**test** · `private` · [lines 94–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L94-L100)

```rust
fn a_failed_reader_repeats_its_error()
```

*test; its name states the checked behavior.*

### `spans_keep_line_and_column_across_line_endings`

**test** · `private` · [lines 103–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L103-L112)

```rust
fn spans_keep_line_and_column_across_line_endings()
```

*test; its name states the checked behavior.*

### `source_mode_applies_namespace_declarations_between_reads`

**test** · `private` · [lines 115–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L115-L123)

```rust
fn source_mode_applies_namespace_declarations_between_reads()
```

*test; its name states the checked behavior.*

### `explicit_context_resolves_auto_keywords`

**test** · `private` · [lines 126–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L126-L130)

```rust
fn explicit_context_resolves_auto_keywords()
```

*test; its name states the checked behavior.*
