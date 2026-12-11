# `src/compiler/clojure-diagnostics/src/lib.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-diagnostics/src](clojure-diagnostics-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs) · **Language:** Rust · **Lines:** 206 · **Functions:** 12 (11 documented)

## Overview

Structured compiler diagnostics and terminal-oriented rendering.

Frontend and backend stages return stable diagnostic codes instead of
printing directly. A `Diagnostic` may carry a primary `Span`, notes, and
help; `Diagnostics` groups multiple reports at a pipeline boundary.
Rendering uses a `SourceMap` to add source name, one-based location,
source line, and caret. User-facing text remains in Portuguese.

## At a glance

- **Defines:** 1 enum, 12 method, 2 struct, 1 trait impl method
- **Entry points** (public or exported): `Diagnostic::error`, `Diagnostic::warning`, `Diagnostic::with_span`, `Diagnostic::with_help`, `Diagnostic::with_note`, `Diagnostic::render`, `Diagnostics::new`, `Diagnostics::push`, `Diagnostics::is_empty`, `Diagnostics::has_errors`, `Diagnostics::render`
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (53), [analysis.rs](clojure-analyzer-src-analysis_rs) (31), [lib.rs](clojure-reader-src-lib_rs) (29), [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) (24), [interop.rs](clojure-analyzer-src-interop_rs) (17), [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) (14), [destructure.rs](clojure-analyzer-src-destructure_rs) (11), [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) (11), [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) (11), [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) (10), [string_literal.rs](clojure-reader-src-string_literal_rs) (10), [primitives.rs](clojure-analyzer-src-primitives_rs) (9) and 44 more files
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (7)
- **Exercised by tests in:** [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) (18), [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) (4), [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) (1), [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) (1), [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) (1), [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) (1), [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) (1), [mod.rs](clojure-reader-tests-unit-lib-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L14) | enum | `Severity` | Classification that determines the diagnostic label and failure semantics. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L22) | method | `Severity::label` | *undocumented* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L35) | struct | `Diagnostic` | One structured compiler report. |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L52) | method | `Diagnostic::error` | Creates an error without a source range. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L64) | method | `Diagnostic::warning` | Creates a warning without a source range. |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L76) | method | `Diagnostic::with_span` | Sets the primary source range. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L82) | method | `Diagnostic::with_help` | Sets the corrective-help line. |
| [88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L88) | method | `Diagnostic::with_note` | Appends one contextual note. |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L115) | method | `Diagnostic::render` | Renders this report against `sm`, including a source line and caret. |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L156) | struct | `Diagnostics` | Ordered collection returned when a pipeline stage emits reports. |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L163) | method | `Diagnostics::new` | Creates an empty collection. |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L168) | method | `Diagnostics::push` | Appends a report. |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L173) | method | `Diagnostics::is_empty` | Returns whether the collection contains no reports. |
| [178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L178) | method | `Diagnostics::has_errors` | Returns whether at least one report has `Severity::Error`. |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L188) | method | `Diagnostics::render` | Renders all reports separated by one blank line. |
| [198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L198) | trait impl method | `Diagnostics::from` | *trait implementation; see the trait's documentation* |

## Items

### `Severity`

**enum** · `pub` · [lines 14–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L14-L19)

```rust
pub enum Severity
```

Classification that determines the diagnostic label and failure semantics.

**Used by** (6): `(top level)` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L21)), `label` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L24)), `Diagnostic` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L39)), `error` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L55)), `warning` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L67)), `has_errors` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L179))  

| Member | Description |
| --- | --- |
| `Error` | A condition that prevents the requested compilation stage from finishing. |
| `Warning` | A report that does not by itself make the pipeline fail. |

### `Severity::label`

**method** · `pub(crate)` · in `impl Severity` · [lines 22–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L22-L27)

```rust
fn label(self) -> &'static str
```

*undocumented.*

**Calls** (3): [`Severity`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`warning`](clojure-diagnostics-src-lib_rs)  

### `Diagnostic`

**struct** · `pub` · [lines 35–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L35-L48)

```rust
pub struct Diagnostic
```

One structured compiler report.

Diagnostic codes are stable machine-readable identifiers. Message, note, and
help text are intended for users and remain Portuguese.

**Used by** (290): `(top level)` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L13)), `analyze_body` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L121)), `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L137)), `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L186)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L257)), `core_extremum_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L431](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L431)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L457)), `analyze_seq` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L521)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L530)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L569](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L569)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L616)), `analyze_methods` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L646)) and 278 more  
**Calls** (2): [`Severity`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (7): `located` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L40)), `rewritten` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L8)), `render_has_location_and_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L9)), `warning_with_notes_is_not_an_error` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L22)), `diagnostics_from_error_and_multiple_rendering` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L40)), `zero_width_span_still_renders_one_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L54)), `drain` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L9))  

| Member | Description |
| --- | --- |
| `code` | Stable identifier such as `E0004`. |
| `severity` | Whether the report is fatal to the current pipeline stage. |
| `message` | Primary user-facing explanation. |
| `span` | Optional primary source range. |
| `notes` | Additional contextual statements, in display order. |
| `help` | Optional action the user can take. |

### `Diagnostic::error`

**method** · `pub` · in `impl Diagnostic` · [lines 52–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L52-L61)

```rust
pub fn error(code: &'static str, message: impl Into<String>) -> Self
```

Creates an error without a source range.

**Used by** (36): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L244)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L290)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L497)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L535](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L535)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L574](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L574)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L618)), `malformed` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L285)), `SLF4J_LOGGER` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L367)), `unsupported_class` in [interop.rs](clojure-analyzer-src-interop_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L84)), `unsupported_member` in [interop.rs](clojure-analyzer-src-interop_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L91)), `check_prim_arity` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L493)), `unsupported` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L502)) and 24 more  
**Calls** (2): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Severity`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (4): `slf4j_classes_need_import_and_cover_the_pedestal_log_members` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L202)), `render_has_location_and_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L9)), `diagnostics_from_error_and_multiple_rendering` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L40)), `zero_width_span_still_renders_one_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L54))  

### `Diagnostic::warning`

**method** · `pub` · in `impl Diagnostic` · [lines 64–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L64-L73)

```rust
pub fn warning(code: &'static str, message: impl Into<String>) -> Self
```

Creates a warning without a source range.

**Used by** (1): `label` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L25))  
**Calls** (2): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Severity`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (2): `warning_with_notes_is_not_an_error` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L22)), `diagnostics_from_error_and_multiple_rendering` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L41))  

### `Diagnostic::with_span`

**method** · `pub` · in `impl Diagnostic` · [lines 76–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L76-L79)

```rust
pub fn with_span(mut self, span: Span) -> Self
```

Sets the primary source range.

**Used by** (23): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L248)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L294)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L501)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L535](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L535)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L574](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L574)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L618)), `malformed` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L285)), `unsupported_class` in [interop.rs](clojure-analyzer-src-interop_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L85)), `unsupported_member` in [interop.rs](clojure-analyzer-src-interop_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L95)), `check_prim_arity` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L497)), `unsupported` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L503)), `analyze_protocol_interface_call` in [protocol_interop.rs](clojure-analyzer-src-protocol_interop_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interop.rs#L84)) and 11 more  
**Calls** (1): [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (2): `render_has_location_and_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L10)), `zero_width_span_still_renders_one_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L55))  

### `Diagnostic::with_help`

**method** · `pub` · in `impl Diagnostic` · [lines 82–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L82-L85)

```rust
pub fn with_help(mut self, help: impl Into<String>) -> Self
```

Sets the corrective-help line.

**Used by** (31): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L249)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L518](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L518)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L624)), `unsupported_class` in [interop.rs](clojure-analyzer-src-interop_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L86)), `unsupported_member` in [interop.rs](clojure-analyzer-src-interop_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L96)), `unsupported` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L504)), `diagnostic` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/regex_dialect.rs#L187)), `invalid_placeholder` in [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L86)), `nested_anon_fn` in [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L100)), `arbitrary_precision_suffix` in [decimal_literal.rs](clojure-reader-src-decimal_literal_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/decimal_literal.rs#L64)), `radix_error` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L129)), `unreadable_form` in [lib.rs](clojure-reader-src-lib_rs) ([L308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L308)) and 19 more  
**Exercised by tests** (2): `render_has_location_and_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L11)), `warning_with_notes_is_not_an_error` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L24))  

### `Diagnostic::with_note`

**method** · `pub` · in `impl Diagnostic` · [lines 88–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L88-L91)

```rust
pub fn with_note(mut self, note: impl Into<String>) -> Self
```

Appends one contextual note.

**Used by** (2): `expansion_failure` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L384)), `reject_duplicates` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L53))  
**Exercised by tests** (1): `warning_with_notes_is_not_an_error` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L23))  

### `Diagnostic::render`

**method** · `pub` · in `impl Diagnostic` · [lines 115–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L115-L148)

```rust
pub fn render(&self, sm: &SourceMap) -> String
```

Renders this report against `sm`, including a source line and caret.

A report without a span contains only its heading, notes, and help.

#### Panics

Panics if the diagnostic span refers to an invalid source or byte offset
in `sm`.

#### Examples

```rust
use clojure_diagnostics::Diagnostic;
use clojure_span::{SourceMap, Span};

let mut sources = SourceMap::new();
let id = sources.add("example.clj", "unknown");
let text = Diagnostic::error("E1001", "símbolo não resolvido")
    .with_span(Span::new(id, 0, 7))
    .render(&sources);
assert!(text.contains("example.clj:1:1"));
```

**Calls** (4): [`SourceMap`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`line_col`](clojure-span-src-lib_rs), [`line_text`](clojure-span-src-lib_rs)  

### `Diagnostics`

**struct** · `pub` · [lines 156–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L156-L159)

```rust
pub struct Diagnostics
```

Ordered collection returned when a pipeline stage emits reports.

A collection may contain warnings only; callers use `Self::has_errors` to
decide whether compilation can continue.

**Used by** (19): `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/lib.rs#L67)), `(top level)` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L10)), `analyze` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L24)), `analyze_with` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L42)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L51)), `(top level)` in [diagnostics.rs](clojure-codegen-src-diagnostics_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/diagnostics.rs#L4)), `single` in [diagnostics.rs](clojure-codegen-src-diagnostics_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/diagnostics.rs#L6)), `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L15)), `compile_object` in [lib.rs](clojure-codegen-src-lib_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L117)), `compile_object_with_options` in [lib.rs](clojure-codegen-src-lib_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L135)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L146)), `(top level)` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L161)) and 7 more  
**Calls** (1): [`Diagnostic`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (7): `err` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L9)), `warning_with_notes_is_not_an_error` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L25)), `diagnostics_from_error_and_multiple_rendering` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L40)), `(top level)` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L10)), `read_incrementally` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L74)), `render` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L84)), `check_result` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L99))  

| Member | Description |
| --- | --- |
| `items` | Reports in emission order. |

### `Diagnostics::new`

**method** · `pub` · in `impl Diagnostics` · [lines 163–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L163-L165)

```rust
pub fn new() -> Self
```

Creates an empty collection.

**Calls** (1): [`Diagnostics`](clojure-diagnostics-src-lib_rs)  

### `Diagnostics::push`

**method** · `pub` · in `impl Diagnostics` · [lines 168–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L168-L170)

```rust
pub fn push(&mut self, d: Diagnostic)
```

Appends a report.

**Calls** (1): [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `Diagnostics::is_empty`

**method** · `pub` · in `impl Diagnostics` · [lines 173–175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L173-L175)

```rust
pub fn is_empty(&self) -> bool
```

Returns whether the collection contains no reports.

### `Diagnostics::has_errors`

**method** · `pub` · in `impl Diagnostics` · [lines 178–180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L178-L180)

```rust
pub fn has_errors(&self) -> bool
```

Returns whether at least one report has `Severity::Error`.

**Used by** (2): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L333)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L391))  
**Calls** (1): [`Severity`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (3): `warning_with_notes_is_not_an_error` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L30)), `diagnostics_from_error_and_multiple_rendering` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L43)), `errors_have_spans` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L329))  

### `Diagnostics::render`

**method** · `pub` · in `impl Diagnostics` · [lines 188–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L188-L194)

```rust
pub fn render(&self, sm: &SourceMap) -> String
```

Renders all reports separated by one blank line.

#### Panics

Panics when a contained span is invalid for `sm`; see
`Diagnostic::render`.

**Calls** (1): [`map`](clojure-span-src-lib_rs)  

### `Diagnostics::from`

**trait impl method** · `private` · in `impl From for Diagnostics` · [lines 198–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L198-L200)

```rust
fn from(d: Diagnostic) -> Self
```

*trait implementation; see the trait's documentation.*

**Calls** (2): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Diagnostics`](clojure-diagnostics-src-lib_rs)
