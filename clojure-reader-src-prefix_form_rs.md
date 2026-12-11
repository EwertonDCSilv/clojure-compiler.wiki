# `src/compiler/clojure-reader/src/prefix_form.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [prefix_form.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs) · **Language:** Rust · **Lines:** 112 · **Functions:** 5 (5 documented)

## Overview

Reads the prefix reader macros that wrap exactly one following form.

As in Clojure 1.12.5 `LispReader`, quote `'form` reads as `(quote form)`,
deref `@form` as `(clojure.core/deref form)`, and var-quote `#'form` as
`(var form)`. Trivia and discarded forms may separate the prefix from its
form. The operator is a synthetic symbol at the prefix offset; the list
spans the prefix through the wrapped form. The reader does not check the
wrapped form: `#'1` reads as `(var 1)`, and later stages reject it.

A prefix with no form before the end of the source is E0033 over the prefix
itself, instead of the generic end-of-file error E0002. Every other prefix
that requires a form (`#_`, `^`, syntax-quote, `~`, `~@`, and `##`) reads it
through `Reader::read_required_form` and reports the same diagnostic.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L22) | enum | `PrefixForm` | A reader macro that wraps the next form in a call. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L33) | method | `PrefixForm::syntax` | The source text of the prefix, as diagnostics quote it. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L42) | method | `PrefixForm::operator` | The operator the wrapped form is called with. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L61) | method | `crate::Reader::read_prefix_form` | Reads `prefix`, which starts at `start`, and the one form it wraps. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L86) | method | `crate::Reader::read_required_form` | Reads the form required by the prefix `syntax`, which starts at `prefix_start` and has been consumed. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L101) | method | `crate::Reader::missing_form` | Builds E0033 for the prefix `syntax` at `prefix_span`, which reached the end of the source without the one form it requires. |

## Items

### `PrefixForm`

**enum** · `pub(crate)` · [lines 22–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L22-L29)

```rust
pub(crate) enum PrefixForm
```

A reader macro that wraps the next form in a call.

| Member | Description |
| --- | --- |
| `Quote` | `'form`, read as `(quote form)`. |
| `Deref` | `@form`, read as `(clojure.core/deref form)`. |
| `VarQuote` | `#'form`, read as `(var form)`. |

### `PrefixForm::syntax`

**method** · `pub(in ::prefix_form)` · in `impl PrefixForm` · [lines 33–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L33-L39)

```rust
fn syntax(self) -> &'static str
```

The source text of the prefix, as diagnostics quote it.

### `PrefixForm::operator`

**method** · `pub(in ::prefix_form)` · in `impl PrefixForm` · [lines 42–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L42-L48)

```rust
fn operator(self) -> Form
```

The operator the wrapped form is called with.

### `crate::Reader::read_prefix_form`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 61–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L61-L73)

```rust
pub(super) fn read_prefix_form(
    &mut self,
    start: u32,
    prefix: PrefixForm,
) -> Result<SForm, Diagnostic>
```

Reads `prefix`, which starts at `start`, and the one form it wraps.

The caller has consumed every prefix character but the last, so `#`
of `#'` but not `'`.

#### Errors

E0033 over the prefix when only trivia or discarded forms follow it
before the end of the source; otherwise any error of the wrapped form.

### `crate::Reader::read_required_form`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 86–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L86-L97)

```rust
pub(crate) fn read_required_form(
    &mut self,
    syntax: &str,
    prefix_start: u32,
) -> Result<SForm, Diagnostic>
```

Reads the form required by the prefix `syntax`, which starts at
`prefix_start` and has been consumed.

Trivia and discarded forms may come first. The prefix span runs from
`prefix_start` to the current position, so it includes anything the
caller read after the prefix itself, such as the metadata of `^:m`.

#### Errors

E0033 over the prefix span when the source ends before a form;
otherwise any error of the form.

### `crate::Reader::missing_form`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 101–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L101-L110)

```rust
pub(crate) fn missing_form(&self, syntax: &str, prefix_span: Span) -> Diagnostic
```

Builds E0033 for the prefix `syntax` at `prefix_span`, which reached the
end of the source without the one form it requires.
