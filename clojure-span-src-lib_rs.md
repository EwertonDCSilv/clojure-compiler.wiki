# `src/compiler/clojure-span/src/lib.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-span/src](clojure-span-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs) · **Language:** Rust · **Lines:** 317 · **Functions:** 18 (18 documented)

## Overview

Source locations shared by the compiler frontend.

`Span` and `Spanned` preserve half-open UTF-8 byte ranges as source text
moves from the reader into syntax and diagnostics. `SourceMap` owns the
corresponding source buffers and converts byte offsets to one-based
character columns for human-readable diagnostics. This crate has no
dependency on Clojure syntax and is the lowest layer of the frontend.

## At a glance

- **Defines:** 3 fn, 15 method, 5 struct, 2 trait impl method, 1 type
- **Entry points** (public or exported): `Span::new`, `Span::point`, `Span::to`, `Span::len`, `Span::is_empty`, `Spanned::new`, `Spanned::map`, `Spanned::as_ref`, `line_col_of`, `SourceMap::new`, `SourceMap::add`, `SourceMap::name`, `SourceMap::text`, `SourceMap::snippet`, `SourceMap::line_col` and 1 more
- **Used by:** [lib.rs](clojure-interp-src-lib_rs) (39), [lib.rs](clojure-reader-src-lib_rs) (37), [analysis.rs](clojure-analyzer-src-analysis_rs) (32), [interop.rs](clojure-analyzer-src-interop_rs) (22), [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) (22), [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) (19), [top_level.rs](clojure-analyzer-src-top_level_rs) (18), [primitives.rs](clojure-interp-src-primitives_rs) (17), [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) (17), [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) (16), [records.rs](clojure-analyzer-src-records_rs) (16), [conditional.rs](clojure-analyzer-src-conditional_rs) (15) and 82 more files
- **Exercised by tests in:** [mod.rs](clojure-span-tests-unit-lib-mod_rs) (34), [mod.rs](clojure-reader-tests-unit-lib-mod_rs) (32), [mod.rs](clojure-syntax-tests-unit-lib-mod_rs) (13), [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) (12), [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) (10), [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) (9), [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) (8), [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) (7), [regex.rs](clojure-reader-tests-regex_rs) (7), [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) (6), [mod.rs](clojure-analyzer-tests-unit-refers-mod_rs) (5), [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) (5) and 57 more files

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L15) | type | `SourceId` | Numeric handle for a source registered in a `SourceMap`. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L22) | struct | `Span` | Half-open UTF-8 byte range `[start, end)` within one source. |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L46) | method | `Span::new` | Creates a source range. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L54) | method | `Span::point` | Creates an empty range at `at`. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L66) | method | `Span::to` | Returns the smallest range covering `self` and `other`. |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L75) | method | `Span::len` | Returns the range length in bytes. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L80) | method | `Span::is_empty` | Returns whether the range contains no bytes. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L86) | trait impl method | `Span::fmt` | *trait implementation; see the trait's documentation* |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L93) | struct | `Spanned` | Value annotated with the source range that produced it. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L102) | method | `Spanned::new` | Associates `node` with `span`. |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L107) | method | `Spanned::map` | Transforms the node while preserving its source range. |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L115) | method | `Spanned::as_ref` | Borrows the node while copying its source range. |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L124) | trait impl method | `Spanned::fmt` | *trait implementation; see the trait's documentation* |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L135) | struct | `LineCol` | One-based line and character-column location. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L143) | struct | `Source` | Registered source buffer and its precomputed line index. |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L154) | fn | `compute_line_starts` | Builds a byte-offset index in one linear pass over the source. |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L170) | fn | `locate` | Resolves `offset` to a one-based line and character column in `starts`. |
| [197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L197) | fn | `line_col_of` | Resolves a byte `offset` of `text` to a one-based line and column without registering the text in a `SourceMap`. |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L211) | struct | `SourceMap` | Owns compiler source buffers and resolves their byte locations. |
| [217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L217) | method | `SourceMap::new` | Creates an empty source registry. |
| [238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L238) | method | `SourceMap::add` | Registers source text and returns its stable identifier. |
| [255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L255) | method | `SourceMap::name` | Returns the registered display name. |
| [264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L264) | method | `SourceMap::text` | Returns the complete registered UTF-8 source text. |
| [274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L274) | method | `SourceMap::snippet` | Returns the source slice covered by `span`. |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L288) | method | `SourceMap::line_col` | Resolves a byte offset to a one-based line and character column. |
| [299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L299) | method | `SourceMap::line_text` | Returns the complete line containing `offset`, without its LF, CR, or CRLF terminator. |

## Items

### `SourceId`

**type** · `pub` · [lines 15–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L15)

```rust
pub type SourceId = u32;
```

Numeric handle for a source registered in a `SourceMap`.

Handles are local to the map that allocated them and are assigned in
insertion order.

**Used by** (18): `(top level)` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/form_reader.rs#L23)), `new` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/form_reader.rs#L54)), `with_context` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/form_reader.rs#L64)), `for_source` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/form_reader.rs#L74)), `(top level)` in [lib.rs](clojure-reader-src-lib_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L22)), `read_all` in [lib.rs](clojure-reader-src-lib_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L77)), `read_all_with_context` in [lib.rs](clojure-reader-src-lib_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L92)), `read_source` in [lib.rs](clojure-reader-src-lib_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L112)), `Reader` in [lib.rs](clojure-reader-src-lib_rs) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L132)), `new` in [lib.rs](clojure-reader-src-lib_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L162)), `Span` in [lib.rs](clojure-span-src-lib_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L24)), `new` in [lib.rs](clojure-span-src-lib_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L46)) and 6 more  

### `Span`

**struct** · `pub` · [lines 22–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L22-L29)

```rust
pub struct Span
```

Half-open UTF-8 byte range `[start, end)` within one source.

Offsets are bytes, not Unicode scalar values or display columns. Consumers
that slice source text must keep them on UTF-8 boundaries.

**Used by** (235): `(top level)` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L14)), `analyze_body` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L132)), `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L202)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L275)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L476)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L552)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L593)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L642](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L642)), `analyze_methods` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L673](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L673)), `make_lambda` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L726](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L726)), `analyze_try` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L752](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L752)), `analyze_with_open` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L785](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L785)) and 223 more  
**Calls** (1): [`SourceId`](clojure-span-src-lib_rs)  
**Exercised by tests** (70): `(top level)` in [mod.rs](clojure-analyzer-tests-unit-jvm_interop-mod_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L4)), `span` in [mod.rs](clojure-analyzer-tests-unit-jvm_interop-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L6)), `respan_moves_every_node_to_the_use_site` in [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L35)), `conj_outside_arity_two_rewrites_to_binary_calls` in [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L49)), `diagnostics_carry_the_code_of_their_class` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L105)), `a_valid_literal_lowers_to_a_call_keyed_by_its_site` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L117)), `a_rejected_literal_reports_at_its_span` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L128)), `threaded` in [mod.rs](clojure-analyzer-tests-unit-threading-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L8)), `test_forms_call_predicates_or_compare_types` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L103)), `var_form_interns_by_qualified_name_with_a_qualified_getter` in [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L29)), `with_bindings_expands_to_with_bindings_star_with_a_thunk` in [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L44)), `render_has_location_and_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L10)) and 58 more  

| Member | Description |
| --- | --- |
| `source` | Source containing this range. |
| `start` | Inclusive start byte offset. |
| `end` | Exclusive end byte offset. |

### `Span::new`

**method** · `pub` · in `impl Span` · [lines 46–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L46-L49)

```rust
pub fn new(source: SourceId, start: u32, end: u32) -> Self
```

Creates a source range.

#### Panics

Debug builds panic when `start > end`.

#### Examples

```rust
use clojure_span::Span;

let span = Span::new(0, 4, 7);
assert_eq!(span.len(), 3);
```

**Calls** (2): [`SourceId`](clojure-span-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `Span::point`

**method** · `pub` · in `impl Span` · [lines 54–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L54-L60)

```rust
pub fn point(source: SourceId, at: u32) -> Self
```

Creates an empty range at `at`.

Point spans represent synthetic nodes and end-of-file diagnostics.

**Used by** (8): `read_anon_fn` in [lib.rs](clojure-reader-src-lib_rs) ([L357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L357)), `metadata_entries` in [metadata.rs](clojure-reader-src-metadata_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L32)), `read_prefix_form` in [prefix_form.rs](clojure-reader-src-prefix_form_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L68)), `quoted` in [record_literal.rs](clojure-reader-src-record_literal_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/record_literal.rs#L57)), `anchored` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L222)), `core_symbol` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L233)), `quoted` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L249)), `unquote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L276))  
**Calls** (2): [`SourceId`](clojure-span-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (12): `conj_outside_arity_two_rewrites_to_binary_calls` in [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L49)), `threaded` in [mod.rs](clojure-analyzer-tests-unit-threading-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/threading/mod.rs#L8)), `test_forms_call_predicates_or_compare_types` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L103)), `var_form_interns_by_qualified_name_with_a_qualified_getter` in [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L29)), `with_bindings_expands_to_with_bindings_star_with_a_thunk` in [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L44)), `zero_width_span_still_renders_one_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L55)), `entries_of_each_descriptor_kind` in [mod.rs](clojure-reader-tests-unit-metadata-mod_rs) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L127)), `span_and_spanned_helpers_preserve_location` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L33)), `kind_names_cover_every_form_variant` in [mod.rs](clojure-syntax-tests-unit-lib-mod_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L18)), `strip_meta_descends_through_nested_metadata` in [mod.rs](clojure-syntax-tests-unit-lib-mod_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L50)), `displays_collections_escapes_and_named_chars` in [mod.rs](clojure-syntax-tests-unit-lib-mod_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L68)), `metadata_maps_print_like_clojure_print_meta` in [mod.rs](clojure-syntax-tests-unit-lib-mod_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L139))  

### `Span::to`

**method** · `pub` · in `impl Span` · [lines 66–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L66-L72)

```rust
pub fn to(self, other: Span) -> Span
```

Returns the smallest range covering `self` and `other`.

INVARIANT: callers provide spans from the same source. The method does
not check source IDs; mixing them produces a meaningless range.

**Calls** (1): [`Span`](clojure-span-src-lib_rs)  

### `Span::len`

**method** · `pub` · in `impl Span` · [lines 75–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L75-L77)

```rust
pub fn len(self) -> u32
```

Returns the range length in bytes.

**Used by** (149): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L74)), `parse_samples` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L190)), `pair_samples` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L293)), `estimate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L330)), `median` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L353)), `percentile` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L362)), `evaluate_gate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L383](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L383)), `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L526)), `median_u64` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L610)), `run` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L91)), `parse_benchmark` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L181)), `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L315)) and 137 more  
**Exercised by tests** (67): `invalid_rounds_are_dropped_and_medians_pair_by_concurrency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L650](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L650)), `try_splits_body_catches_and_finally_in_order` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L47)), `map_with_repeated_keys` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L25)), `a_park_in_an_opaque_form_is_rejected_at_that_form` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L91)), `analyzes_fn_and_main` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L51)), `closure_captures` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L72)), `extend_protocol_distinguishes_literal_nil_from_a_record_named_nil` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L124)), `extend_protocol_unknown_target_retains_the_source_diagnostic` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L142)), `binary_max_and_min_calls_lower_to_primitives` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L183)), `http_server_open_accepts_an_optional_host` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L237)), `every_variadic_source_reads_as_one_fn_form` in [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L26)), `collections_are_built_without_evaluating_their_elements` in [mod.rs](clojure-analyzer-tests-unit-quote-mod_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L37)) and 55 more  

### `Span::is_empty`

**method** · `pub` · in `impl Span` · [lines 80–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L80-L82)

```rust
pub fn is_empty(self) -> bool
```

Returns whether the range contains no bytes.

### `Span::fmt`

**trait impl method** · `private` · in `impl Debug for Span` · [lines 86–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L86-L88)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `Spanned`

**struct** · `pub` · [lines 93–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L93-L98)

```rust
pub struct Spanned<T>
```

Value annotated with the source range that produced it.

**Used by** (144): `(top level)` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/catch_clauses.rs#L28)), `dispatch` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/catch_clauses.rs#L192)), `(top level)` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L17)), `sym` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L112)), `core` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L117)), `list` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L125)), `comprehension` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L132)), `level` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L152)), `(top level)` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L30)), `assert` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L187)), `thunk_call` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L202)), `string` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/conditional.rs#L245)) and 132 more  
**Calls** (1): [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (10): `guarded_call_evaluates_receiver_and_arguments_once` in [mod.rs](clojure-analyzer-tests-unit-jvm_interop-mod_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L35)), `test_forms_call_predicates_or_compare_types` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L104)), `var_form_interns_by_qualified_name_with_a_qualified_getter` in [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L37)), `entries_of_each_descriptor_kind` in [mod.rs](clojure-reader-tests-unit-metadata-mod_rs) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/metadata/mod.rs#L128)), `at` in [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L11)), `span_and_spanned_helpers_preserve_location` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L38)), `kind_names_cover_every_form_variant` in [mod.rs](clojure-syntax-tests-unit-lib-mod_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L19)), `strip_meta_descends_through_nested_metadata` in [mod.rs](clojure-syntax-tests-unit-lib-mod_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L51)), `displays_collections_escapes_and_named_chars` in [mod.rs](clojure-syntax-tests-unit-lib-mod_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L69)), `metadata_maps_print_like_clojure_print_meta` in [mod.rs](clojure-syntax-tests-unit-lib-mod_rs) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L140))  

| Member | Description |
| --- | --- |
| `node` | Parsed or analyzed value. |
| `span` | Source range associated with `node`. |

### `Spanned::new`

**method** · `pub` · in `impl Spanned` · [lines 102–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L102-L104)

```rust
pub fn new(node: T, span: Span) -> Self
```

Associates `node` with `span`.

**Calls** (1): [`Spanned`](clojure-span-src-lib_rs)  

### `Spanned::map`

**method** · `pub` · in `impl Spanned` · [lines 107–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L107-L112)

```rust
pub fn map<U>(self, f: impl FnOnce(T) -> U) -> Spanned<U>
```

Transforms the node while preserving its source range.

**Used by** (179): `estimate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L324)), `evaluate_gate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L388)), `aggregate_pairs` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L447](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L447)), `chapter_pairs` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L470](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L470)), `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L506)), `load_benchmarks` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L144)), `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L319)), `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L459)), `parse_rounds` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L156)), `series` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L209)), `median_of` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L232)), `nice_ceiling` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L346)) and 167 more  
**Calls** (1): [`Spanned`](clojure-span-src-lib_rs)  
**Exercised by tests** (76): `handler` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L24)), `try_splits_body_catches_and_finally_in_order` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L48)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-comprehension-mod_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs#L20)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-conditional-mod_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L20)), `name` in [mod.rs](clojure-analyzer-tests-unit-core_names-mod_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L7)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-expand-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L9)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-fn_conditions-mod_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L15)), `a_park_in_an_opaque_form_is_rejected_at_that_form` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L92)), `string_resolves_by_short_and_qualified_name_only` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L11)), `throwable_hierarchy_resolves_short_names_in_java_lang_only` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L85)), `throwable_constructors_share_a_family_and_members_are_inherited` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L129)), `class_object_and_thread_members_are_registered` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L154)) and 64 more  

### `Spanned::as_ref`

**method** · `pub` · in `impl Spanned` · [lines 115–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L115-L120)

```rust
pub fn as_ref(&self) -> Spanned<&T>
```

Borrows the node while copying its source range.

**Used by** (13): `install_natives` in [host.rs](clojure-interp-src-host_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs#L50)), `seq_items` in [lib.rs](clojure-interp-src-lib_rs) ([L910](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L910)), `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L382)), `conj` in [primitives.rs](clojure-interp-src-primitives_rs) ([L598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L598)), `assoc` in [primitives.rs](clojure-interp-src-primitives_rs) ([L724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L724)), `seq_items_opt` in [primitives.rs](clojure-interp-src-primitives_rs) ([L791](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L791)), `value_to_form` in [to_form.rs](clojure-interp-src-to_form_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/to_form.rs#L31)), `resolve_own` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L302)), `next_form` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/form_reader.rs#L114)), `read_keyword` in [lib.rs](clojure-reader-src-lib_rs) ([L490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L490)), `resolve_map_namespace` in [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/namespaced_map.rs#L81)), `quoted_symbol` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L162)) and 1 more  
**Calls** (1): [`Spanned`](clojure-span-src-lib_rs)  
**Exercised by tests** (5): `extend_protocol_distinguishes_literal_nil_from_a_record_named_nil` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L120)), `extend_type_accepts_literal_nil_with_the_existing_dispatch_key` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L134)), `a_record_name_as_a_value_is_its_dispatch_key_unless_shadowed` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L158)), `regex_identity_and_explicit_string_conversion_match_bootstrap_contract` in [regex.rs](clojure-interp-tests-regex_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/regex.rs#L37)), `span_and_spanned_helpers_preserve_location` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L42))  

### `Spanned::fmt`

**trait impl method** · `private` · in `impl Debug for Spanned` · [lines 124–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L124-L127)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `LineCol`

**struct** · `pub` · [lines 135–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L135-L140)

```rust
pub struct LineCol
```

One-based line and character-column location.

Columns count Unicode scalar values from the start of the line, rather than
UTF-8 bytes or terminal display cells.

**Used by** (3): `locate` in [lib.rs](clojure-span-src-lib_rs) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L170)), `line_col_of` in [lib.rs](clojure-span-src-lib_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L197)), `line_col` in [lib.rs](clojure-span-src-lib_rs) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L288))  
**Exercised by tests** (7): `(top level)` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L5)), `spans_keep_line_and_column_across_line_endings` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L106)), `line_col_basic` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L9)), `source_map_exposes_name_text_and_unicode_columns` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L52)), `source_map_handles_exact_line_boundaries_and_eof` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L62)), `cr_lf_and_crlf_each_end_one_line` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L76)), `line_col_of_moves_offsets_inside_a_character_back_to_its_start` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L102))  

| Member | Description |
| --- | --- |
| `line` | One-based line number. |
| `col` | One-based Unicode scalar-value column. |

### `Source`

**struct** · `pub(crate)` · [lines 143–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L143-L148)

```rust
struct Source
```

Registered source buffer and its precomputed line index.

**Used by** (2): `SourceMap` in [lib.rs](clojure-span-src-lib_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L212)), `add` in [lib.rs](clojure-span-src-lib_rs) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L242))  

| Member | Description |
| --- | --- |
| `name` | — |
| `text` | — |
| `line_starts` | Byte offset of every line start; the first entry is always zero. |

### `compute_line_starts`

**fn** · `pub(crate)` · [lines 154–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L154-L164)

```rust
fn compute_line_starts(text: &str) -> Vec<u32>
```

Builds a byte-offset index in one linear pass over the source.

LF, CR, and CRLF each end one line, as in Clojure's
`LineNumberingPushbackReader`; the CR of a CRLF pair starts no line.

**Used by** (2): `line_col_of` in [lib.rs](clojure-span-src-lib_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L202)), `add` in [lib.rs](clojure-span-src-lib_rs) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L240))  

### `locate`

**fn** · `pub(crate)` · [lines 170–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L170-L181)

```rust
fn locate(text: &str, starts: &[u32], offset: u32) -> LineCol
```

Resolves `offset` to a one-based line and character column in `starts`.

INVARIANT: `starts` is sorted and begins with zero, so the insertion point
is never zero for an in-range offset.

**Used by** (2): `line_col_of` in [lib.rs](clojure-span-src-lib_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L202)), `line_col` in [lib.rs](clojure-span-src-lib_rs) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L290))  
**Calls** (1): [`LineCol`](clojure-span-src-lib_rs)  

### `line_col_of`

**fn** · `pub` · [lines 197–203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L197-L203)

```rust
pub fn line_col_of(text: &str, offset: u32) -> LineCol
```

Resolves a byte `offset` of `text` to a one-based line and column without
registering the text in a `SourceMap`.

Lines end at LF, CR, or CRLF, as in `SourceMap::line_col`. Offsets past
the end clamp to the end of `text`; an offset inside a UTF-8 sequence
counts up to the previous character boundary.

#### Examples

```rust
use clojure_span::{line_col_of, LineCol};

assert_eq!(line_col_of("a\rbc", 3), LineCol { line: 2, col: 2 });
```

**Used by** (1): `line_column` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L141))  
**Calls** (4): [`LineCol`](clojure-span-src-lib_rs), [`compute_line_starts`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`locate`](clojure-span-src-lib_rs)  
**Exercised by tests** (3): `spans_keep_line_and_column_across_line_endings` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L108)), `line_col_of_matches_the_source_map_without_registering` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L92)), `line_col_of_moves_offsets_inside_a_character_back_to_its_start` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L102))  

### `SourceMap`

**struct** · `pub` · [lines 211–213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L211-L213)

```rust
pub struct SourceMap
```

Owns compiler source buffers and resolves their byte locations.

Sources remain stable after insertion, so every `SourceId` and `Span`
stays valid for the lifetime of the map. Line lookup uses a binary search in
the precomputed line-start table.

**Used by** (14): `(top level)` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L9)), `render` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L116)), `(top level)` in [main.rs](clojure-native-cli-src-main_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L10)), `cmd_read` in [main.rs](clojure-native-cli-src-main_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L87)), `core_forms` in [main.rs](clojure-native-cli-src-main_rs) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L190)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L320)), `(top level)` in [project.rs](clojure-native-cli-src-project_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/project.rs#L7)), `load_deps` in [project.rs](clojure-native-cli-src-project_rs) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/project.rs#L205)), `(top level)` in [resources.rs](clojure-native-cli-src-resources_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L16)), `resource_forms` in [resources.rs](clojure-native-cli-src-resources_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L35)), `(top level)` in [lib.rs](clojure-span-src-lib_rs) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L215)), `new` in [lib.rs](clojure-span-src-lib_rs) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L218)) and 2 more  
**Calls** (1): [`Source`](clojure-span-src-lib_rs)  
**Exercised by tests** (12): `render_has_location_and_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L7)), `warning_with_notes_is_not_an_error` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L21)), `diagnostics_from_error_and_multiple_rendering` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L39)), `zero_width_span_still_renders_one_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L52)), `generated_form_reads_back_as_the_resource_map` in [mod.rs](clojure-native-cli-tests-unit-resources-mod_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L51)), `the_first_root_wins_and_empty_roots_generate_no_form` in [mod.rs](clojure-native-cli-tests-unit-resources-mod_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L77)), `line_col_basic` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L7)), `snippet_extracts` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L26)), `source_map_exposes_name_text_and_unicode_columns` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L48)), `source_map_handles_exact_line_boundaries_and_eof` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L60)), `cr_lf_and_crlf_each_end_one_line` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L69)), `line_col_of_matches_the_source_map_without_registering` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L88))  

| Member | Description |
| --- | --- |
| `sources` | — |

### `SourceMap::new`

**method** · `pub` · in `impl SourceMap` · [lines 217–221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L217-L221)

```rust
pub fn new() -> Self
```

Creates an empty source registry.

**Calls** (1): [`SourceMap`](clojure-span-src-lib_rs)  

### `SourceMap::add`

**method** · `pub` · in `impl SourceMap` · [lines 238–248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L238-L248)

```rust
pub fn add(&mut self, name: impl Into<String>, text: impl Into<String>) -> SourceId
```

Registers source text and returns its stable identifier.

#### Panics

Panics if more than `u32::MAX` sources are registered.

#### Examples

```rust
use clojure_span::{SourceMap, Span};

let mut sources = SourceMap::new();
let id = sources.add("example.clj", "(println :ok)");
assert_eq!(sources.snippet(Span::new(id, 1, 8)), "println");
```

**Calls** (4): [`Source`](clojure-span-src-lib_rs), [`SourceId`](clojure-span-src-lib_rs), [`compute_line_starts`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs)  

### `SourceMap::name`

**method** · `pub` · in `impl SourceMap` · [lines 255–257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L255-L257)

```rust
pub fn name(&self, id: SourceId) -> &str
```

Returns the registered display name.

#### Panics

Panics if `id` does not belong to this map.

**Calls** (1): [`SourceId`](clojure-span-src-lib_rs)  

### `SourceMap::text`

**method** · `pub` · in `impl SourceMap` · [lines 264–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L264-L266)

```rust
pub fn text(&self, id: SourceId) -> &str
```

Returns the complete registered UTF-8 source text.

#### Panics

Panics if `id` does not belong to this map.

**Calls** (1): [`SourceId`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `source_map_exposes_name_text_and_unicode_columns` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L51))  

### `SourceMap::snippet`

**method** · `pub` · in `impl SourceMap` · [lines 274–277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L274-L277)

```rust
pub fn snippet(&self, span: Span) -> &str
```

Returns the source slice covered by `span`.

#### Panics

Panics if the source ID is invalid, either offset is out of bounds, or an
offset is not on a UTF-8 boundary.

**Calls** (1): [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `snippet_extracts` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L28))  

### `SourceMap::line_col`

**method** · `pub` · in `impl SourceMap` · [lines 288–291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L288-L291)

```rust
pub fn line_col(&self, source: SourceId, offset: u32) -> LineCol
```

Resolves a byte offset to a one-based line and character column.

LF, CR, and CRLF each end one line. The lookup is `O(log L + C)`, where `L` is the number of lines and `C`
is the number of Unicode scalar values from the line start to `offset`.

#### Panics

Panics if the source ID is invalid, `offset` is outside the source, or it
is not on a UTF-8 boundary.

**Used by** (1): `render` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L127))  
**Calls** (3): [`LineCol`](clojure-span-src-lib_rs), [`SourceId`](clojure-span-src-lib_rs), [`locate`](clojure-span-src-lib_rs)  
**Exercised by tests** (5): `line_col_basic` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L9)), `source_map_exposes_name_text_and_unicode_columns` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L52)), `source_map_handles_exact_line_boundaries_and_eof` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L62)), `cr_lf_and_crlf_each_end_one_line` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L73)), `line_col_of_matches_the_source_map_without_registering` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L93))  

### `SourceMap::line_text`

**method** · `pub` · in `impl SourceMap` · [lines 299–311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/src/lib.rs#L299-L311)

```rust
pub fn line_text(&self, source: SourceId, offset: u32) -> &str
```

Returns the complete line containing `offset`, without its LF, CR, or
CRLF terminator.

#### Panics

Panics if the source ID is invalid or `offset` is outside the source.

**Used by** (1): `render` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L130))  
**Calls** (3): [`SourceId`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (4): `line_col_basic` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L14)), `source_map_exposes_name_text_and_unicode_columns` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L54)), `source_map_handles_exact_line_boundaries_and_eof` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L64)), `cr_lf_and_crlf_each_end_one_line` in [mod.rs](clojure-span-tests-unit-lib-mod_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-span/tests/unit/lib/mod.rs#L80))
