# `src/compiler/clojure-analyzer/src/record_fields.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [record_fields.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/record_fields.rs) · **Language:** Rust · **Lines:** 69 · **Functions:** 3 (3 documented)

## Overview

Record fields read through interop, `(.field r)` (issue #391).

On the JVM a `defrecord` is a class whose fields are public, so code such as
Pedestal's `print-method` for `Interceptor` reads them with `(.name i)`. A
native record keeps its fields in its map, so `Analyzer::analyze_interop`
asks this module first: `(.member target)` with no arguments, where `member`
is not a registered host instance method but is a field of some record of the
program, becomes `(clojure.core/__cljn-record-field target :member)`. That
function returns the field of a record that has it and throws otherwise, so
the read does not depend on a type hint. A registered host member of the same
name keeps the registry lowering.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/record_fields.rs#L22) | fn | `reads_record_field` | Whether `(.member target)` with `arity` arguments reads a record field: no host instance method claims it and `fields` (all record fields) contains it. |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/record_fields.rs#L31) | fn | `field_read` | `(clojure.core/__cljn-record-field target :field)` at `span`. |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/record_fields.rs#L52) | method | `crate::analysis::Analyzer::analyze_record_field_read` | Analyzes `(.member target)` as a read of record field `member`, or returns `None` to leave the form to the host-class registry. |

## Items

### `reads_record_field`

**fn** · `pub(in ::record_fields)` · [lines 22–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/record_fields.rs#L22-L28)

```rust
fn reads_record_field(
    member: &str,
    arity: usize,
    fields: &std::collections::HashSet<String>,
) -> bool
```

Whether `(.member target)` with `arity` arguments reads a record field: no
host instance method claims it and `fields` (all record fields) contains it.

### `field_read`

**fn** · `pub(in ::record_fields)` · [lines 31–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/record_fields.rs#L31-L42)

```rust
fn field_read(target: &SForm, field: &str, span: Span) -> SForm
```

`(clojure.core/__cljn-record-field target :field)` at `span`.

### `crate::analysis::Analyzer::analyze_record_field_read`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 52–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/record_fields.rs#L52-L63)

```rust
pub(crate) fn analyze_record_field_read(
    &mut self,
    member: &str,
    args: &[SForm],
    span: Span,
) -> Option<Result<Ast, Diagnostic>>
```

Analyzes `(.member target)` as a read of record field `member`, or returns
`None` to leave the form to the host-class registry. `args` includes the
target.

#### Errors

Analysis errors of the target.
