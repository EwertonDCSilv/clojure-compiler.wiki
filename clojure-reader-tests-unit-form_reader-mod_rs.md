# `src/compiler/clojure-reader/tests/unit/form_reader/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/form_reader](clojure-reader-tests-unit-form_reader) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs) · **Language:** Rust · **Lines:** 130 · **Functions:** 2 (2 documented)

## Overview

Unit tests for form_reader.rs.

## At a glance

- **Defines:** 2 fn, 8 test
- **Depends on:** [form_reader.rs](clojure-reader-src-form_reader_rs) (15), [lib.rs](clojure-span-src-lib_rs) (5), [context.rs](clojure-reader-src-context_rs) (3), [lib.rs](clojure-syntax-src-lib_rs) (3), [lib.rs](clojure-diagnostics-src-lib_rs) (1), [lib.rs](clojure-reader-src-lib_rs) (1)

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

**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`FormReader`](clojure-reader-src-form_reader_rs), [`read_one`](clojure-reader-src-form_reader_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (5): `sequential_reads_match_read_all` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L36)), `input_ending_inside_a_form_is_an_error_not_end_of_input` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L88)), `spans_keep_line_and_column_across_line_endings` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L105)), `source_mode_applies_namespace_declarations_between_reads` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L118)), `explicit_context_resolves_auto_keywords` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L129))  

### `printed`

**fn** · `private` · [lines 18–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L18-L23)

```rust
fn printed(forms: &[SForm]) -> Vec<String>
```

Prints forms with their byte ranges, so spans take part in comparisons.

**Calls** (2): [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `sequential_reads_match_read_all`

**test** · `private` · [lines 26–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L26-L40)

```rust
fn sequential_reads_match_read_all()
```

*test; its name states the checked behavior.*

**Calls** (3): [`FormReader`](clojure-reader-src-form_reader_rs), [`read_all`](clojure-reader-src-lib_rs), [`drain`](clojure-reader-tests-unit-form_reader-mod_rs)  

### `end_of_input_is_distinct_from_a_nil_form`

**test** · `private` · [lines 43–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L43-L61)

```rust
fn end_of_input_is_distinct_from_a_nil_form()
```

*test; its name states the checked behavior.*

**Calls** (3): [`FormReader`](clojure-reader-src-form_reader_rs), [`read_one`](clojure-reader-src-form_reader_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `cursor_stops_right_after_each_form`

**test** · `private` · [lines 64–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L64-L78)

```rust
fn cursor_stops_right_after_each_form()
```

*test; its name states the checked behavior.*

**Calls** (3): [`FormReader`](clojure-reader-src-form_reader_rs), [`read_one`](clojure-reader-src-form_reader_rs), [`len`](clojure-span-src-lib_rs)  

### `input_ending_inside_a_form_is_an_error_not_end_of_input`

**test** · `private` · [lines 81–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L81-L91)

```rust
fn input_ending_inside_a_form_is_an_error_not_end_of_input()
```

*test; its name states the checked behavior.*

**Calls** (2): [`FormReader`](clojure-reader-src-form_reader_rs), [`drain`](clojure-reader-tests-unit-form_reader-mod_rs)  

### `a_failed_reader_repeats_its_error`

**test** · `private` · [lines 94–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L94-L100)

```rust
fn a_failed_reader_repeats_its_error()
```

*test; its name states the checked behavior.*

**Calls** (2): [`FormReader`](clojure-reader-src-form_reader_rs), [`read_one`](clojure-reader-src-form_reader_rs)  

### `spans_keep_line_and_column_across_line_endings`

**test** · `private` · [lines 103–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L103-L112)

```rust
fn spans_keep_line_and_column_across_line_endings()
```

*test; its name states the checked behavior.*

**Calls** (5): [`FormReader`](clojure-reader-src-form_reader_rs), [`drain`](clojure-reader-tests-unit-form_reader-mod_rs), [`LineCol`](clojure-span-src-lib_rs), [`line_col_of`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `source_mode_applies_namespace_declarations_between_reads`

**test** · `private` · [lines 115–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L115-L123)

```rust
fn source_mode_applies_namespace_declarations_between_reads()
```

*test; its name states the checked behavior.*

**Calls** (4): [`Resolver`](clojure-reader-src-context_rs), [`FormReader`](clojure-reader-src-form_reader_rs), [`for_source`](clojure-reader-src-form_reader_rs), [`drain`](clojure-reader-tests-unit-form_reader-mod_rs)  

### `explicit_context_resolves_auto_keywords`

**test** · `private` · [lines 126–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L126-L130)

```rust
fn explicit_context_resolves_auto_keywords()
```

*test; its name states the checked behavior.*

**Calls** (5): [`ReaderContext`](clojure-reader-src-context_rs), [`Resolver`](clojure-reader-src-context_rs), [`FormReader`](clojure-reader-src-form_reader_rs), [`with_context`](clojure-reader-src-form_reader_rs), [`drain`](clojure-reader-tests-unit-form_reader-mod_rs)
