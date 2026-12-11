# `src/compiler/clojure-diagnostics/src/lib.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-diagnostics/src](clojure-diagnostics-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs) · **Language:** Rust · **Lines:** 207 · **Functions:** 12 (12 documented)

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
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L14) | enum | `Severity` | Classification that determines the diagnostic label and failure semantics. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L23) | method | `Severity::label` | The severity's word in rendered output. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L36) | struct | `Diagnostic` | One structured compiler report. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L53) | method | `Diagnostic::error` | Creates an error without a source range. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L65) | method | `Diagnostic::warning` | Creates a warning without a source range. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L77) | method | `Diagnostic::with_span` | Sets the primary source range. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L83) | method | `Diagnostic::with_help` | Sets the corrective-help line. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L89) | method | `Diagnostic::with_note` | Appends one contextual note. |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L116) | method | `Diagnostic::render` | Renders this report against `sm`, including a source line and caret. |
| [157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L157) | struct | `Diagnostics` | Ordered collection returned when a pipeline stage emits reports. |
| [164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L164) | method | `Diagnostics::new` | Creates an empty collection. |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L169) | method | `Diagnostics::push` | Appends a report. |
| [174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L174) | method | `Diagnostics::is_empty` | Returns whether the collection contains no reports. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L179) | method | `Diagnostics::has_errors` | Returns whether at least one report has `Severity::Error`. |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L189) | method | `Diagnostics::render` | Renders all reports separated by one blank line. |
| [199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L199) | trait impl method | `Diagnostics::from` | *trait implementation; see the trait's documentation* |

## Items

### `Severity`

**enum** · `pub` · [lines 14–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L14-L19)

```rust
pub enum Severity
```

Classification that determines the diagnostic label and failure semantics.

**Used by** (6): `(top level)` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L21)), `label` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L25)), `Diagnostic` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L40)), `error` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L56)), `warning` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L68)), `has_errors` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L180))  

| Member | Description |
| --- | --- |
| `Error` | A condition that prevents the requested compilation stage from finishing. |
| `Warning` | A report that does not by itself make the pipeline fail. |

### `Severity::label`

**method** · `pub(crate)` · in `impl Severity` · [lines 23–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L23-L28)

```rust
fn label(self) -> &'static str
```

The severity's word in rendered output.

**Calls** (3): [`Severity`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`warning`](clojure-diagnostics-src-lib_rs)  

### `Diagnostic`

**struct** · `pub` · [lines 36–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L36-L49)

```rust
pub struct Diagnostic
```

One structured compiler report.

Diagnostic codes are stable machine-readable identifiers. Message, note, and
help text are intended for users and remain Portuguese.

**Used by** (290): `(top level)` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L13)), `analyze_body` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L134)), `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L154)), `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L203)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L277)), `core_extremum_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L451)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L477)), `analyze_seq` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L542)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L554](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L554)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L595)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L644)), `analyze_methods` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L674](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L674)) and 278 more  
**Calls** (2): [`Severity`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (7): `located` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L40)), `rewritten` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L8)), `render_has_location_and_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L9)), `warning_with_notes_is_not_an_error` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L22)), `diagnostics_from_error_and_multiple_rendering` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L40)), `zero_width_span_still_renders_one_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L54)), `drain` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L9))  

| Member | Description |
| --- | --- |
| `code` | Stable identifier such as `E0004`. |
| `severity` | Whether the report is fatal to the current pipeline stage. |
| `message` | Primary user-facing explanation. |
| `span` | Optional primary source range. |
| `notes` | Additional contextual statements, in display order. |
| `help` | Optional action the user can take. |

### `Diagnostic::error`

**method** · `pub` · in `impl Diagnostic` · [lines 53–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L53-L62)

```rust
pub fn error(code: &'static str, message: impl Into<String>) -> Self
```

Creates an error without a source range.

**Used by** (36): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L261)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L310)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L517)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L559](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L559)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L600)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L646)), `malformed` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L291)), `SLF4J_LOGGER` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L367)), `unsupported_class` in [interop.rs](clojure-analyzer-src-interop_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L84)), `unsupported_member` in [interop.rs](clojure-analyzer-src-interop_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L91)), `check_prim_arity` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L495](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L495)), `unsupported` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L506)) and 24 more  
**Calls** (2): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Severity`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (4): `slf4j_classes_need_import_and_cover_the_pedestal_log_members` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L202)), `render_has_location_and_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L9)), `diagnostics_from_error_and_multiple_rendering` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L40)), `zero_width_span_still_renders_one_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L54))  

### `Diagnostic::warning`

**method** · `pub` · in `impl Diagnostic` · [lines 65–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L65-L74)

```rust
pub fn warning(code: &'static str, message: impl Into<String>) -> Self
```

Creates a warning without a source range.

**Used by** (1): `label` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L26))  
**Calls** (2): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Severity`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (2): `warning_with_notes_is_not_an_error` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L22)), `diagnostics_from_error_and_multiple_rendering` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L41))  

### `Diagnostic::with_span`

**method** · `pub` · in `impl Diagnostic` · [lines 77–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L77-L80)

```rust
pub fn with_span(mut self, span: Span) -> Self
```

Sets the primary source range.

**Used by** (23): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L265)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L314)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L521)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L559](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L559)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L600)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L646)), `malformed` in [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/pattern.rs#L291)), `unsupported_class` in [interop.rs](clojure-analyzer-src-interop_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L85)), `unsupported_member` in [interop.rs](clojure-analyzer-src-interop_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L95)), `check_prim_arity` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L499)), `unsupported` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L507)), `analyze_protocol_interface_call` in [protocol_interop.rs](clojure-analyzer-src-protocol_interop_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/protocol_interop.rs#L84)) and 11 more  
**Calls** (1): [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (2): `render_has_location_and_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L10)), `zero_width_span_still_renders_one_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L55))  

### `Diagnostic::with_help`

**method** · `pub` · in `impl Diagnostic` · [lines 83–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L83-L86)

```rust
pub fn with_help(mut self, help: impl Into<String>) -> Self
```

Sets the corrective-help line.

**Used by** (31): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L266)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L538](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L538)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L652](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L652)), `unsupported_class` in [interop.rs](clojure-analyzer-src-interop_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L86)), `unsupported_member` in [interop.rs](clojure-analyzer-src-interop_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L96)), `unsupported` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L508](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L508)), `diagnostic` in [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/regex_dialect.rs#L188)), `invalid_placeholder` in [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/anon_fn_args.rs#L86)), `nested_anon_fn` in [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/anon_fn_args.rs#L100)), `arbitrary_precision_suffix` in [decimal_literal.rs](clojure-reader-src-decimal_literal_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/decimal_literal.rs#L64)), `radix_error` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/integer_literal.rs#L129)), `unreadable_form` in [lib.rs](clojure-reader-src-lib_rs) ([L323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L323)) and 19 more  
**Exercised by tests** (2): `render_has_location_and_cursor` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L11)), `warning_with_notes_is_not_an_error` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L24))  

### `Diagnostic::with_note`

**method** · `pub` · in `impl Diagnostic` · [lines 89–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L89-L92)

```rust
pub fn with_note(mut self, note: impl Into<String>) -> Self
```

Appends one contextual note.

**Used by** (2): `expansion_failure` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L386)), `reject_duplicates` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/duplicates.rs#L53))  
**Exercised by tests** (1): `warning_with_notes_is_not_an_error` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L23))  

### `Diagnostic::render`

**method** · `pub` · in `impl Diagnostic` · [lines 116–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L116-L149)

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

**struct** · `pub` · [lines 157–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L157-L160)

```rust
pub struct Diagnostics
```

Ordered collection returned when a pipeline stage emits reports.

A collection may contain warnings only; callers use `Self::has_errors` to
decide whether compilation can continue.

**Used by** (19): `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L67)), `(top level)` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L10)), `analyze` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L24)), `analyze_with` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L42)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L55)), `(top level)` in [diagnostics.rs](clojure-codegen-src-diagnostics_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/diagnostics.rs#L4)), `single` in [diagnostics.rs](clojure-codegen-src-diagnostics_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/diagnostics.rs#L7)), `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L40)), `compile_object` in [lib.rs](clojure-codegen-src-lib_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L145)), `compile_object_with_options` in [lib.rs](clojure-codegen-src-lib_rs) ([L163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L163)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L174)), `(top level)` in [lib.rs](clojure-diagnostics-src-lib_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L162)) and 7 more  
**Calls** (1): [`Diagnostic`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (7): `err` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L9)), `warning_with_notes_is_not_an_error` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L25)), `diagnostics_from_error_and_multiple_rendering` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L40)), `(top level)` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L10)), `read_incrementally` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L74)), `render` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L84)), `check_result` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L99))  

| Member | Description |
| --- | --- |
| `items` | Reports in emission order. |

### `Diagnostics::new`

**method** · `pub` · in `impl Diagnostics` · [lines 164–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L164-L166)

```rust
pub fn new() -> Self
```

Creates an empty collection.

**Calls** (1): [`Diagnostics`](clojure-diagnostics-src-lib_rs)  

### `Diagnostics::push`

**method** · `pub` · in `impl Diagnostics` · [lines 169–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L169-L171)

```rust
pub fn push(&mut self, d: Diagnostic)
```

Appends a report.

**Calls** (1): [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `Diagnostics::is_empty`

**method** · `pub` · in `impl Diagnostics` · [lines 174–176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L174-L176)

```rust
pub fn is_empty(&self) -> bool
```

Returns whether the collection contains no reports.

### `Diagnostics::has_errors`

**method** · `pub` · in `impl Diagnostics` · [lines 179–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L179-L181)

```rust
pub fn has_errors(&self) -> bool
```

Returns whether at least one report has `Severity::Error`.

**Used by** (2): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L337)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L419))  
**Calls** (1): [`Severity`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (3): `warning_with_notes_is_not_an_error` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L30)), `diagnostics_from_error_and_multiple_rendering` in [mod.rs](clojure-diagnostics-tests-unit-lib-mod_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/tests/unit/lib/mod.rs#L43)), `errors_have_spans` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L329))  

### `Diagnostics::render`

**method** · `pub` · in `impl Diagnostics` · [lines 189–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L189-L195)

```rust
pub fn render(&self, sm: &SourceMap) -> String
```

Renders all reports separated by one blank line.

#### Panics

Panics when a contained span is invalid for `sm`; see
`Diagnostic::render`.

**Calls** (1): [`map`](clojure-span-src-lib_rs)  

### `Diagnostics::from`

**trait impl method** · `private` · in `impl From for Diagnostics` · [lines 199–201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-diagnostics/src/lib.rs#L199-L201)

```rust
fn from(d: Diagnostic) -> Self
```

*trait implementation; see the trait's documentation.*

**Calls** (2): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Diagnostics`](clojure-diagnostics-src-lib_rs)
