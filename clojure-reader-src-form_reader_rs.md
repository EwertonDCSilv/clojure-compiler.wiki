# `src/compiler/clojure-reader/src/form_reader.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [form_reader.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs) · **Language:** Rust · **Lines:** 126 · **Functions:** 6 (6 documented)

## Overview

Incremental reading of one source buffer, one top-level form at a time.

`FormReader` owns the cursor that `crate::read_all`,
`crate::read_all_with_context`, and `crate::read_source` drive to the end
of input, so reading forms one by one yields exactly the forms, spans, and
first error of reading them all at once.

The end-of-input contract separates three outcomes. `Ok(Some(form))` is a
form, including `nil`; `Ok(None)` is end of input reached through trivia
only, and repeats on every later call; an input that ends inside a form is
that form's error (E0004 for an open collection, E0033 for a prefix without
its form, E0007 for an open string). The reader never reads past the form it
returns: the cursor stops right after the form's last character, so trailing
trivia is consumed by the next call. Spans are byte ranges of the whole
buffer, so line and column stay continuous across reads through
`clojure_span::line_col_of`.

Reading stops at the first error: the reader keeps that diagnostic and
returns it again on every later call instead of resuming mid-form.

## At a glance

- **Defines:** 6 method, 1 struct
- **Entry points** (public or exported): `FormReader::new`, `FormReader::with_context`, `FormReader::for_source`, `FormReader::read_one`, `FormReader::offset`
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (8)
- **Depends on:** [context.rs](clojure-reader-src-context_rs) (5), [lib.rs](clojure-reader-src-lib_rs) (5), [lib.rs](clojure-span-src-lib_rs) (4), [lib.rs](clojure-diagnostics-src-lib_rs) (3), [lib.rs](clojure-syntax-src-lib_rs) (2), [source_context.rs](clojure-reader-src-source_context_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) (15), [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L41) | struct | `FormReader` | Reader of top-level forms from one UTF-8 source buffer. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L54) | method | `FormReader::new` | Creates a structural reader over `text`, as `crate::read_all` reads it. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L64) | method | `FormReader::with_context` | Creates a reader with the fixed `context`, as `crate::read_all_with_context` reads; the snapshot is copied once. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L74) | method | `FormReader::for_source` | Creates a reader that applies static namespace declarations between forms, starting from `initial`, as `crate::read_source` reads. |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L87) | method | `FormReader::read_one` | Reads the next top-level form, or `None` at end of input. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L100) | method | `FormReader::offset` | Returns the byte offset of the cursor: just after the last form read, zero before the first read, and the source length at end of input. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L106) | method | `FormReader::next_form` | Skips trivia and reads one form, updating the namespace snapshot after it in source mode. |

## Items

### `FormReader`

**struct** · `pub` · [lines 41–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L41-L47)

```rust
pub struct FormReader<'a>
```

Reader of top-level forms from one UTF-8 source buffer.

#### Examples

```rust
use clojure_reader::FormReader;
use clojure_syntax::Form;

let mut reader = FormReader::new(0, "nil (inc 1)");
assert!(matches!(reader.read_one().unwrap().unwrap().node, Form::Nil));
assert_eq!(reader.offset(), 3);
assert!(reader.read_one().unwrap().is_some());
assert!(reader.read_one().unwrap().is_none());
```

**Used by** (7): `(top level)` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L49)), `new` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L55)), `(top level)` in [lib.rs](clojure-reader-src-lib_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L52)), `read_all` in [lib.rs](clojure-reader-src-lib_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L78)), `read_all_with_context` in [lib.rs](clojure-reader-src-lib_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L96)), `read_source` in [lib.rs](clojure-reader-src-lib_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L116)), `read_forms` in [lib.rs](clojure-reader-src-lib_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L120))  
**Calls** (3): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Resolver`](clojure-reader-src-context_rs), [`Reader`](clojure-reader-src-lib_rs)  
**Exercised by tests** (11): `(top level)` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L11)), `read_incrementally` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L75)), `drain` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L9)), `sequential_reads_match_read_all` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L36)), `end_of_input_is_distinct_from_a_nil_form` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L44)), `cursor_stops_right_after_each_form` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L66)), `input_ending_inside_a_form_is_an_error_not_end_of_input` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L88)), `a_failed_reader_repeats_its_error` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L95)), `spans_keep_line_and_column_across_line_endings` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L105)), `source_mode_applies_namespace_declarations_between_reads` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L118)), `explicit_context_resolves_auto_keywords` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L128))  

| Member | Description |
| --- | --- |
| `reader` | — |
| `namespaces` | Namespace snapshots declared so far, present only in source mode. |
| `failure` | First error, returned again once reading has failed. |

### `FormReader::new`

**method** · `pub` · in `impl FormReader` · [lines 54–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L54-L60)

```rust
pub fn new(src: SourceId, text: &'a str) -> Self
```

Creates a structural reader over `text`, as `crate::read_all` reads it.

`src` is copied into every span and must identify `text` in the caller's
source map.

**Calls** (3): [`FormReader`](clojure-reader-src-form_reader_rs), [`Reader`](clojure-reader-src-lib_rs), [`SourceId`](clojure-span-src-lib_rs)  

### `FormReader::with_context`

**method** · `pub` · in `impl FormReader` · [lines 64–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L64-L70)

```rust
pub fn with_context(src: SourceId, text: &'a str, context: ReaderContext<'_>) -> Self
```

Creates a reader with the fixed `context`, as
`crate::read_all_with_context` reads; the snapshot is copied once.

**Used by** (2): `for_source` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L75)), `read_all_with_context` in [lib.rs](clojure-reader-src-lib_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L96))  
**Calls** (2): [`ReaderContext`](clojure-reader-src-context_rs), [`SourceId`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `explicit_context_resolves_auto_keywords` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L128))  

### `FormReader::for_source`

**method** · `pub` · in `impl FormReader` · [lines 74–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L74-L79)

```rust
pub fn for_source(src: SourceId, text: &'a str, initial: &Resolver) -> Self
```

Creates a reader that applies static namespace declarations between
forms, starting from `initial`, as `crate::read_source` reads.

**Used by** (1): `read_source` in [lib.rs](clojure-reader-src-lib_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L116))  
**Calls** (5): [`ReaderContext`](clojure-reader-src-context_rs), [`Resolver`](clojure-reader-src-context_rs), [`current_namespace`](clojure-reader-src-context_rs), [`with_context`](clojure-reader-src-form_reader_rs), [`SourceId`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `source_mode_applies_namespace_declarations_between_reads` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L118))  

### `FormReader::read_one`

**method** · `pub` · in `impl FormReader` · [lines 87–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L87-L96)

```rust
pub fn read_one(&mut self) -> Result<Option<SForm>, Diagnostic>
```

Reads the next top-level form, or `None` at end of input.

#### Errors

Returns the first lexical, structural, or resolution error, including an
input that ends inside a form; every later call returns it again.

**Used by** (1): `read_forms` in [lib.rs](clojure-reader-src-lib_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L122))  
**Calls** (3): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`next_form`](clojure-reader-src-form_reader_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (5): `read_incrementally` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L77)), `drain` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L11)), `end_of_input_is_distinct_from_a_nil_form` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L45)), `cursor_stops_right_after_each_form` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L68)), `a_failed_reader_repeats_its_error` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L96))  

### `FormReader::offset`

**method** · `pub` · in `impl FormReader` · [lines 100–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L100-L102)

```rust
pub fn offset(&self) -> u32
```

Returns the byte offset of the cursor: just after the last form read,
zero before the first read, and the source length at end of input.

### `FormReader::next_form`

**method** · `pub(in ::form_reader)` · in `impl FormReader` · [lines 106–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L106-L120)

```rust
fn next_form(&mut self) -> Result<Option<SForm>, Diagnostic>
```

Skips trivia and reads one form, updating the namespace snapshot after
it in source mode.

**Used by** (1): `read_one` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L91))  
**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`at_eof`](clojure-reader-src-lib_rs), [`read_form`](clojure-reader-src-lib_rs), [`skip_trivia`](clojure-reader-src-lib_rs), [`after_form`](clojure-reader-src-source_context_rs), [`as_ref`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
