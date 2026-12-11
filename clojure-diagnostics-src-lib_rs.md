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

### `Diagnostic`

**struct** · `pub` · [lines 35–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L35-L48)

```rust
pub struct Diagnostic
```

One structured compiler report.

Diagnostic codes are stable machine-readable identifiers. Message, note, and
help text are intended for users and remain Portuguese.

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

### `Diagnostic::warning`

**method** · `pub` · in `impl Diagnostic` · [lines 64–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L64-L73)

```rust
pub fn warning(code: &'static str, message: impl Into<String>) -> Self
```

Creates a warning without a source range.

### `Diagnostic::with_span`

**method** · `pub` · in `impl Diagnostic` · [lines 76–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L76-L79)

```rust
pub fn with_span(mut self, span: Span) -> Self
```

Sets the primary source range.

### `Diagnostic::with_help`

**method** · `pub` · in `impl Diagnostic` · [lines 82–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L82-L85)

```rust
pub fn with_help(mut self, help: impl Into<String>) -> Self
```

Sets the corrective-help line.

### `Diagnostic::with_note`

**method** · `pub` · in `impl Diagnostic` · [lines 88–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L88-L91)

```rust
pub fn with_note(mut self, note: impl Into<String>) -> Self
```

Appends one contextual note.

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

### `Diagnostics`

**struct** · `pub` · [lines 156–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L156-L159)

```rust
pub struct Diagnostics
```

Ordered collection returned when a pipeline stage emits reports.

A collection may contain warnings only; callers use `Self::has_errors` to
decide whether compilation can continue.

| Member | Description |
| --- | --- |
| `items` | Reports in emission order. |

### `Diagnostics::new`

**method** · `pub` · in `impl Diagnostics` · [lines 163–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L163-L165)

```rust
pub fn new() -> Self
```

Creates an empty collection.

### `Diagnostics::push`

**method** · `pub` · in `impl Diagnostics` · [lines 168–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L168-L170)

```rust
pub fn push(&mut self, d: Diagnostic)
```

Appends a report.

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

### `Diagnostics::render`

**method** · `pub` · in `impl Diagnostics` · [lines 188–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L188-L194)

```rust
pub fn render(&self, sm: &SourceMap) -> String
```

Renders all reports separated by one blank line.

#### Panics

Panics when a contained span is invalid for `sm`; see
`Diagnostic::render`.

### `Diagnostics::from`

**trait impl method** · `private` · in `impl From for Diagnostics` · [lines 198–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-diagnostics/src/lib.rs#L198-L200)

```rust
fn from(d: Diagnostic) -> Self
```

*trait implementation; see the trait's documentation.*
