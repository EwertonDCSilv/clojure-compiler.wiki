# `src/compiler/clojure-reader/tests/unit/lib/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/unit/lib](clojure-reader-tests-unit-lib) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs) · **Language:** Rust · **Lines:** 843 · **Functions:** 3 (1 documented)

## Overview

Unit tests for lib.rs.

## At a glance

- **Defines:** 3 fn, 46 test
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (32), [lib.rs](clojure-reader-src-lib_rs) (30), [lib.rs](clojure-syntax-src-lib_rs) (17), [lib.rs](clojure-diagnostics-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L5) | fn | `read1` | *undocumented* |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L11) | fn | `dump` | *undocumented* |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L21) | test | `atoms` | *test; its name states the checked behavior* |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L34) | test | `strings_and_chars` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L43) | test | `collections` | *test; its name states the checked behavior* |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L52) | test | `reader_macros_desugar` | *test; its name states the checked behavior* |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L61) | test | `macro_boundaries_preserve_symbol_and_keyword_tokens` | *test; its name states the checked behavior* |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L75) | test | `macro_boundaries_numbers_stop_at_nonterminating_symbol_macros` | *test; its name states the checked behavior* |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L90) | test | `macro_boundaries_matrix_consumes_each_token_once` | *test; its name states the checked behavior* |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L125) | test | `macro_boundaries_preserve_utf8_spans_and_eof_errors` | *test; its name states the checked behavior* |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L142) | test | `discard_and_comments` | *test; its name states the checked behavior* |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L149) | test | `metadata_quote_unquote_and_symbolic_prefixes_at_end_of_file_report_e0033` | *test; its name states the checked behavior* |
| [177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L177) | test | `arbitrary_precision_suffixes_follow_the_clojure_number_grammar` | *test; its name states the checked behavior* |
| [205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L205) | fn | `string_source` | Builds a string literal source, writing each `\|` as a backslash so the escapes stay readable. |
| [210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L210) | test | `string_escapes_follow_the_clojure_string_reader` | *test; its name states the checked behavior* |
| [235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L235) | test | `invalid_string_escapes_report_the_escape_span` | *test; its name states the checked behavior* |
| [260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L260) | test | `character_literals_consume_the_whole_token` | *test; its name states the checked behavior* |
| [280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L280) | test | `supplementary_and_surrogate_characters_are_not_clojure_chars` | *test; its name states the checked behavior* |
| [295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L295) | test | `discard_at_end_of_file_reports_e0033_at_the_discard` | *test; its name states the checked behavior* |
| [308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L308) | test | `discarded_placeholders_still_set_the_anonymous_function_arity` | *test; its name states the checked behavior* |
| [321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L321) | test | `metadata` | *test; its name states the checked behavior* |
| [327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L327) | test | `errors_have_spans` | *test; its name states the checked behavior* |
| [335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L335) | test | `radix_integers_read_as_i64_values` | *test; its name states the checked behavior* |
| [347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L347) | test | `invalid_radix_integers_report_over_the_whole_token` | *test; its name states the checked behavior* |
| [366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L366) | test | `prefix_reader_macros_wrap_exactly_one_form` | *test; its name states the checked behavior* |
| [384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L384) | test | `prefix_reader_macros_at_end_of_file_report_e0033_at_the_prefix` | *test; its name states the checked behavior* |
| [407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L407) | test | `unsupported_are_diagnosed` | *test; its name states the checked behavior* |
| [414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L414) | test | `shebang_commas_unicode_and_nested_discard_are_trivia_safe` | *test; its name states the checked behavior* |
| [420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L420) | test | `line_comments_end_at_cr_lf_crlf_or_eof_in_every_collection` | *test; its name states the checked behavior* |
| [432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L432) | test | `whitespace_follows_the_java_character_is_whitespace_domain` | *test; its name states the checked behavior* |
| [447](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L447) | test | `trivia_keeps_the_spans_of_adjacent_forms` | *test; its name states the checked behavior* |
| [454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L454) | test | `named_and_unicode_characters` | *test; its name states the checked behavior* |
| [464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L464) | test | `octal_characters_read_one_to_three_digits_up_to_377` | *test; its name states the checked behavior* |
| [483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L483) | test | `invalid_octal_characters_report_e0016_over_the_whole_token` | *test; its name states the checked behavior* |
| [505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L505) | test | `legacy_metadata_reads_like_caret_metadata` | *test; its name states the checked behavior* |
| [526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L526) | test | `legacy_metadata_errors_match_caret_metadata` | *test; its name states the checked behavior* |
| [552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L552) | test | `symbolic_values_read_as_floats` | *test; its name states the checked behavior* |
| [565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L565) | test | `unknown_symbolic_values_report_e0030` | *test; its name states the checked behavior* |
| [592](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L592) | test | `duplicate_map_keys_and_set_elements_report_e0031` | *test; its name states the checked behavior* |
| [668](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L668) | test | `duplicates_are_found_in_large_and_nested_literals` | *test; its name states the checked behavior* |
| [679](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L679) | test | `distinct_literal_entries_are_accepted` | *test; its name states the checked behavior* |
| [697](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L697) | test | `reader_eval_is_rejected_before_its_form_is_read` | *test; its name states the checked behavior* |
| [720](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L720) | test | `structural_errors_have_stable_codes` | *test; its name states the checked behavior* |
| [751](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L751) | test | `unreadable_form_is_rejected_at_its_prefix` | *test; its name states the checked behavior* |
| [778](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L778) | test | `unreadable_form_is_not_hidden_by_discard` | *test; its name states the checked behavior* |
| [786](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L786) | test | `anonymous_function_tracks_positional_and_rest_arguments` | *test; its name states the checked behavior* |
| [794](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L794) | test | `qualified_keywords_and_numeric_forms` | *test; its name states the checked behavior* |
| [806](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L806) | test | `collection_diagnostics_name_the_complete_opener` | *test; its name states the checked behavior* |
| [836](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L836) | test | `a_collection_reads_nothing_past_its_closing_delimiter` | *test; its name states the checked behavior* |

## Items

### `read1`

**fn** · `private` · [lines 5–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L5-L9)

```rust
fn read1(text: &str) -> SForm
```

*undocumented.*

**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (14): `atoms` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L22)), `strings_and_chars` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L35)), `macro_boundaries_preserve_symbol_and_keyword_tokens` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L65)), `macro_boundaries_matrix_consumes_each_token_once` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L116)), `string_escapes_follow_the_clojure_string_reader` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L230)), `supplementary_and_surrogate_characters_are_not_clojure_chars` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L281)), `radix_integers_read_as_i64_values` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L340)), `shebang_commas_unicode_and_nested_discard_are_trivia_safe` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L416)), `whitespace_follows_the_java_character_is_whitespace_domain` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L442](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L442)), `named_and_unicode_characters` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L455](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L455)), `octal_characters_read_one_to_three_digits_up_to_377` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L476)), `legacy_metadata_reads_like_caret_metadata` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L522)) and 2 more  

### `dump`

**fn** · `private` · [lines 11–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L11-L18)

```rust
fn dump(text: &str) -> String
```

*undocumented.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `atoms`

**test** · `private` · [lines 21–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L21-L31)

```rust
fn atoms()
```

*test; its name states the checked behavior.*

**Calls** (3): [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `strings_and_chars`

**test** · `private` · [lines 34–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L34-L40)

```rust
fn strings_and_chars()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `collections`

**test** · `private` · [lines 43–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L43-L49)

```rust
fn collections()
```

*test; its name states the checked behavior.*

### `reader_macros_desugar`

**test** · `private` · [lines 52–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L52-L58)

```rust
fn reader_macros_desugar()
```

*test; its name states the checked behavior.*

### `macro_boundaries_preserve_symbol_and_keyword_tokens`

**test** · `private` · [lines 61–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L61-L72)

```rust
fn macro_boundaries_preserve_symbol_and_keyword_tokens()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `macro_boundaries_numbers_stop_at_nonterminating_symbol_macros`

**test** · `private` · [lines 75–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L75-L87)

```rust
fn macro_boundaries_numbers_stop_at_nonterminating_symbol_macros()
```

*test; its name states the checked behavior.*

### `macro_boundaries_matrix_consumes_each_token_once`

**test** · `private` · [lines 90–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L90-L122)

```rust
fn macro_boundaries_matrix_consumes_each_token_once()
```

*test; its name states the checked behavior.*

**Calls** (7): [`Reader`](clojure-reader-src-lib_rs), [`read_all`](clojure-reader-src-lib_rs), [`read_form`](clojure-reader-src-lib_rs), [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `macro_boundaries_preserve_utf8_spans_and_eof_errors`

**test** · `private` · [lines 125–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L125-L139)

```rust
fn macro_boundaries_preserve_utf8_spans_and_eof_errors()
```

*test; its name states the checked behavior.*

**Calls** (4): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `discard_and_comments`

**test** · `private` · [lines 142–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L142-L146)

```rust
fn discard_and_comments()
```

*test; its name states the checked behavior.*

### `metadata_quote_unquote_and_symbolic_prefixes_at_end_of_file_report_e0033`

**test** · `private` · [lines 149–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L149-L174)

```rust
fn metadata_quote_unquote_and_symbolic_prefixes_at_end_of_file_report_e0033()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `arbitrary_precision_suffixes_follow_the_clojure_number_grammar`

**test** · `private` · [lines 177–201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L177-L201)

```rust
fn arbitrary_precision_suffixes_follow_the_clojure_number_grammar()
```

*test; its name states the checked behavior.*

**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs)  

### `string_source`

**fn** · `private` · [lines 205–207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L205-L207)

```rust
fn string_source(body: &str) -> String
```

Builds a string literal source, writing each `|` as a backslash so the
escapes stay readable.

**Exercised by tests** (2): `string_escapes_follow_the_clojure_string_reader` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L229)), `invalid_string_escapes_report_the_escape_span` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L252))  

### `string_escapes_follow_the_clojure_string_reader`

**test** · `private` · [lines 210–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L210-L232)

```rust
fn string_escapes_follow_the_clojure_string_reader()
```

*test; its name states the checked behavior.*

**Calls** (3): [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`string_source`](clojure-reader-tests-unit-lib-mod_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `invalid_string_escapes_report_the_escape_span`

**test** · `private` · [lines 235–257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L235-L257)

```rust
fn invalid_string_escapes_report_the_escape_span()
```

*test; its name states the checked behavior.*

**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`string_source`](clojure-reader-tests-unit-lib-mod_rs), [`Span`](clojure-span-src-lib_rs)  

### `character_literals_consume_the_whole_token`

**test** · `private` · [lines 260–277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L260-L277)

```rust
fn character_literals_consume_the_whole_token()
```

*test; its name states the checked behavior.*

**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs)  

### `supplementary_and_surrogate_characters_are_not_clojure_chars`

**test** · `private` · [lines 280–292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L280-L292)

```rust
fn supplementary_and_surrogate_characters_are_not_clojure_chars()
```

*test; its name states the checked behavior.*

**Calls** (5): [`read_all`](clojure-reader-src-lib_rs), [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `discard_at_end_of_file_reports_e0033_at_the_discard`

**test** · `private` · [lines 295–305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L295-L305)

```rust
fn discard_at_end_of_file_reports_e0033_at_the_discard()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `discarded_placeholders_still_set_the_anonymous_function_arity`

**test** · `private` · [lines 308–318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L308-L318)

```rust
fn discarded_placeholders_still_set_the_anonymous_function_arity()
```

*test; its name states the checked behavior.*

### `metadata`

**test** · `private` · [lines 321–324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L321-L324)

```rust
fn metadata()
```

*test; its name states the checked behavior.*

### `errors_have_spans`

**test** · `private` · [lines 327–332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L327-L332)

```rust
fn errors_have_spans()
```

*test; its name states the checked behavior.*

**Calls** (2): [`has_errors`](clojure-diagnostics-src-lib_rs), [`read_all`](clojure-reader-src-lib_rs)  

### `radix_integers_read_as_i64_values`

**test** · `private` · [lines 335–344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L335-L344)

```rust
fn radix_integers_read_as_i64_values()
```

*test; its name states the checked behavior.*

**Calls** (3): [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `invalid_radix_integers_report_over_the_whole_token`

**test** · `private` · [lines 347–363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L347-L363)

```rust
fn invalid_radix_integers_report_over_the_whole_token()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `prefix_reader_macros_wrap_exactly_one_form`

**test** · `private` · [lines 366–381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L366-L381)

```rust
fn prefix_reader_macros_wrap_exactly_one_form()
```

*test; its name states the checked behavior.*

### `prefix_reader_macros_at_end_of_file_report_e0033_at_the_prefix`

**test** · `private` · [lines 384–404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L384-L404)

```rust
fn prefix_reader_macros_at_end_of_file_report_e0033_at_the_prefix()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `unsupported_are_diagnosed`

**test** · `private` · [lines 407–411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L407-L411)

```rust
fn unsupported_are_diagnosed()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `shebang_commas_unicode_and_nested_discard_are_trivia_safe`

**test** · `private` · [lines 414–417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L414-L417)

```rust
fn shebang_commas_unicode_and_nested_discard_are_trivia_safe()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `line_comments_end_at_cr_lf_crlf_or_eof_in_every_collection`

**test** · `private` · [lines 420–429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L420-L429)

```rust
fn line_comments_end_at_cr_lf_crlf_or_eof_in_every_collection()
```

*test; its name states the checked behavior.*

### `whitespace_follows_the_java_character_is_whitespace_domain`

**test** · `private` · [lines 432–444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L432-L444)

```rust
fn whitespace_follows_the_java_character_is_whitespace_domain()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `trivia_keeps_the_spans_of_adjacent_forms`

**test** · `private` · [lines 447–451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L447-L451)

```rust
fn trivia_keeps_the_spans_of_adjacent_forms()
```

*test; its name states the checked behavior.*

**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `named_and_unicode_characters`

**test** · `private` · [lines 454–461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L454-L461)

```rust
fn named_and_unicode_characters()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `octal_characters_read_one_to_three_digits_up_to_377`

**test** · `private` · [lines 464–480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L464-L480)

```rust
fn octal_characters_read_one_to_three_digits_up_to_377()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `invalid_octal_characters_report_e0016_over_the_whole_token`

**test** · `private` · [lines 483–502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L483-L502)

```rust
fn invalid_octal_characters_report_e0016_over_the_whole_token()
```

*test; its name states the checked behavior.*

**Calls** (3): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs)  

### `legacy_metadata_reads_like_caret_metadata`

**test** · `private` · [lines 505–523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L505-L523)

```rust
fn legacy_metadata_reads_like_caret_metadata()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`Span`](clojure-span-src-lib_rs)  

### `legacy_metadata_errors_match_caret_metadata`

**test** · `private` · [lines 526–549](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L526-L549)

```rust
fn legacy_metadata_errors_match_caret_metadata()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `symbolic_values_read_as_floats`

**test** · `private` · [lines 552–562](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L552-L562)

```rust
fn symbolic_values_read_as_floats()
```

*test; its name states the checked behavior.*

**Calls** (3): [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `unknown_symbolic_values_report_e0030`

**test** · `private` · [lines 565–589](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L565-L589)

```rust
fn unknown_symbolic_values_report_e0030()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `duplicate_map_keys_and_set_elements_report_e0031`

**test** · `private` · [lines 592–665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L592-L665)

```rust
fn duplicate_map_keys_and_set_elements_report_e0031()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `duplicates_are_found_in_large_and_nested_literals`

**test** · `private` · [lines 668–676](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L668-L676)

```rust
fn duplicates_are_found_in_large_and_nested_literals()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `distinct_literal_entries_are_accepted`

**test** · `private` · [lines 679–694](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L679-L694)

```rust
fn distinct_literal_entries_are_accepted()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `reader_eval_is_rejected_before_its_form_is_read`

**test** · `private` · [lines 697–717](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L697-L717)

```rust
fn reader_eval_is_rejected_before_its_form_is_read()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `structural_errors_have_stable_codes`

**test** · `private` · [lines 720–748](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L720-L748)

```rust
fn structural_errors_have_stable_codes()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `unreadable_form_is_rejected_at_its_prefix`

**test** · `private` · [lines 751–775](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L751-L775)

```rust
fn unreadable_form_is_rejected_at_its_prefix()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `unreadable_form_is_not_hidden_by_discard`

**test** · `private` · [lines 778–783](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L778-L783)

```rust
fn unreadable_form_is_not_hidden_by_discard()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `anonymous_function_tracks_positional_and_rest_arguments`

**test** · `private` · [lines 786–791](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L786-L791)

```rust
fn anonymous_function_tracks_positional_and_rest_arguments()
```

*test; its name states the checked behavior.*

### `qualified_keywords_and_numeric_forms`

**test** · `private` · [lines 794–803](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L794-L803)

```rust
fn qualified_keywords_and_numeric_forms()
```

*test; its name states the checked behavior.*

**Calls** (4): [`read_all`](clojure-reader-src-lib_rs), [`read1`](clojure-reader-tests-unit-lib-mod_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `collection_diagnostics_name_the_complete_opener`

**test** · `private` · [lines 806–833](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L806-L833)

```rust
fn collection_diagnostics_name_the_complete_opener()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_all`](clojure-reader-src-lib_rs)  

### `a_collection_reads_nothing_past_its_closing_delimiter`

**test** · `private` · [lines 836–843](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L836-L843)

```rust
fn a_collection_reads_nothing_past_its_closing_delimiter()
```

*test; its name states the checked behavior.*

**Calls** (2): [`read_all`](clojure-reader-src-lib_rs), [`map`](clojure-span-src-lib_rs)
