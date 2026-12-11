# `src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/regex_dialect](clojure-analyzer-tests-unit-regex_dialect) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs) · **Language:** Rust · **Lines:** 132 · **Functions:** 3 (2 documented)

## Overview

Unit tests for regex_dialect.rs.

Every case of the table shared with the runtime's C parser
(`tests/regex/dialect_table.inc`) must classify and describe its pattern as
the table states.

## At a glance

- **Defines:** 3 fn, 6 test
- **Depends on:** [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) (7), [lib.rs](clojure-span-src-lib_rs) (5), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L20) | fn | `c_string` | Reads a C string literal at the start of `text`, returning its value and the rest; only the `\\`, `\"` and `\n` escapes are supported. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L38) | fn | `cases` | *undocumented* |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L56) | fn | `expected` | The table's expected outcome for `case`, in `check`'s terms. |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L73) | test | `every_shared_table_case_is_classified_as_the_runtime_parser_does` | *test; its name states the checked behavior* |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L82) | test | `a_source_above_the_limit_is_invalid` | *test; its name states the checked behavior* |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L93) | test | `shapes_mirror_the_runtime_generator` | *test; its name states the checked behavior* |
| [104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L104) | test | `diagnostics_carry_the_code_of_their_class` | *test; its name states the checked behavior* |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L116) | test | `a_valid_literal_lowers_to_a_call_keyed_by_its_site` | *test; its name states the checked behavior* |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L127) | test | `a_rejected_literal_reports_at_its_span` | *test; its name states the checked behavior* |

## Items

### `c_string`

**fn** · `private` · [lines 20–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L20-L36)

```rust
fn c_string(text: &str) -> (String, &str)
```

Reads a C string literal at the start of `text`, returning its value and the
rest; only the `\\`, `\"` and `\n` escapes are supported.

**Exercised by tests** (1): `cases` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L44))  

### `cases`

**fn** · `private` · [lines 38–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L38-L53)

```rust
fn cases() -> Vec<Case>
```

*undocumented.*

**Calls** (3): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`c_string`](clojure-analyzer-tests-unit-regex_dialect-mod_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `every_shared_table_case_is_classified_as_the_runtime_parser_does` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L74))  

### `expected`

**fn** · `private` · [lines 56–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L56-L70)

```rust
fn expected(case: &Case) -> Result<(), RegexError>
```

The table's expected outcome for `case`, in `check`'s terms.

**Calls** (2): [`RegexError`](clojure-analyzer-src-regex_dialect_rs), [`RegexErrorKind`](clojure-analyzer-src-regex_dialect_rs)  
**Exercised by tests** (1): `every_shared_table_case_is_classified_as_the_runtime_parser_does` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L77))  

### `every_shared_table_case_is_classified_as_the_runtime_parser_does`

**test** · `private` · [lines 73–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L73-L79)

```rust
fn every_shared_table_case_is_classified_as_the_runtime_parser_does()
```

*test; its name states the checked behavior.*

**Calls** (3): [`cases`](clojure-analyzer-tests-unit-regex_dialect-mod_rs), [`expected`](clojure-analyzer-tests-unit-regex_dialect-mod_rs), [`len`](clojure-span-src-lib_rs)  

### `a_source_above_the_limit_is_invalid`

**test** · `private` · [lines 82–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L82-L90)

```rust
fn a_source_above_the_limit_is_invalid()
```

*test; its name states the checked behavior.*

**Calls** (2): [`MAX_SOURCE`](clojure-analyzer-src-regex_dialect_rs), [`RegexErrorKind`](clojure-analyzer-src-regex_dialect_rs)  

### `shapes_mirror_the_runtime_generator`

**test** · `private` · [lines 93–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L93-L101)

```rust
fn shapes_mirror_the_runtime_generator()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Shape`](clojure-analyzer-src-regex_dialect_rs)  

### `diagnostics_carry_the_code_of_their_class`

**test** · `private` · [lines 104–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L104-L113)

```rust
fn diagnostics_carry_the_code_of_their_class()
```

*test; its name states the checked behavior.*

**Calls** (1): [`Span`](clojure-span-src-lib_rs)  

### `a_valid_literal_lowers_to_a_call_keyed_by_its_site`

**test** · `private` · [lines 116–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L116-L124)

```rust
fn a_valid_literal_lowers_to_a_call_keyed_by_its_site()
```

*test; its name states the checked behavior.*

**Calls** (2): [`literal_form`](clojure-analyzer-src-regex_dialect_rs), [`Span`](clojure-span-src-lib_rs)  

### `a_rejected_literal_reports_at_its_span`

**test** · `private` · [lines 127–132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L127-L132)

```rust
fn a_rejected_literal_reports_at_its_span()
```

*test; its name states the checked behavior.*

**Calls** (2): [`literal_form`](clojure-analyzer-src-regex_dialect_rs), [`Span`](clojure-span-src-lib_rs)
