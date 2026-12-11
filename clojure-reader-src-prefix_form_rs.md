# `src/compiler/clojure-reader/src/prefix_form.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [prefix_form.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs) · **Language:** Rust · **Lines:** 112 · **Functions:** 5 (5 documented)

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

## At a glance

- **Defines:** 1 enum, 5 method
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (6), [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) (2), [discard.rs](clojure-reader-src-discard_rs) (1), [metadata.rs](clojure-reader-src-metadata_rs) (1), [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) (1), [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) (1), [symbolic_value.rs](clojure-reader-src-symbolic_value_rs) (1), [tagged_literal.rs](clojure-reader-src-tagged_literal_rs) (1)
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (5), [lib.rs](clojure-syntax-src-lib_rs) (5), [lib.rs](clojure-diagnostics-src-lib_rs) (4), [lib.rs](clojure-span-src-lib_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L22) | enum | `PrefixForm` | A reader macro that wraps the next form in a call. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L33) | method | `PrefixForm::syntax` | The source text of the prefix, as diagnostics quote it. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L42) | method | `PrefixForm::operator` | The operator the wrapped form is called with. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L61) | method | `crate::Reader::read_prefix_form` | Reads `prefix`, which starts at `start`, and the one form it wraps. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L86) | method | `crate::Reader::read_required_form` | Reads the form required by the prefix `syntax`, which starts at `prefix_start` and has been consumed. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L101) | method | `crate::Reader::missing_form` | Builds E0033 for the prefix `syntax` at `prefix_span`, which reached the end of the source without the one form it requires. |

## Items

### `PrefixForm`

**enum** · `pub(crate)` · [lines 22–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L22-L29)

```rust
pub(crate) enum PrefixForm
```

A reader macro that wraps the next form in a call.

**Used by** (5): `(top level)` in [lib.rs](clojure-reader-src-lib_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L26)), `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L278)), `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L298)), `(top level)` in [prefix_form.rs](clojure-reader-src-prefix_form_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L31)), `read_prefix_form` in [prefix_form.rs](clojure-reader-src-prefix_form_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L64))  

| Member | Description |
| --- | --- |
| `Quote` | `'form`, read as `(quote form)`. |
| `Deref` | `@form`, read as `(clojure.core/deref form)`. |
| `VarQuote` | `#'form`, read as `(var form)`. |

### `PrefixForm::syntax`

**method** · `pub(in ::prefix_form)` · in `impl PrefixForm` · [lines 33–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L33-L39)

```rust
fn syntax(self) -> &'static str
```

The source text of the prefix, as diagnostics quote it.

**Used by** (1): `read_prefix_form` in [prefix_form.rs](clojure-reader-src-prefix_form_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L67))  

### `PrefixForm::operator`

**method** · `pub(in ::prefix_form)` · in `impl PrefixForm` · [lines 42–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L42-L48)

```rust
fn operator(self) -> Form
```

The operator the wrapped form is called with.

**Used by** (1): `read_prefix_form` in [prefix_form.rs](clojure-reader-src-prefix_form_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L68))  
**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `crate::Reader::read_prefix_form`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 61–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L61-L73)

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

**Used by** (2): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L278)), `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L298))  
**Calls** (12): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`PrefixForm`](clojure-reader-src-prefix_form_rs), [`operator`](clojure-reader-src-prefix_form_rs), [`read_required_form`](clojure-reader-src-prefix_form_rs), [`syntax`](clojure-reader-src-prefix_form_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::read_required_form`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 86–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L86-L97)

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

**Used by** (8): `skip_discarded_form` in [discard.rs](clojure-reader-src-discard_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/discard.rs#L42)), `read_meta` in [metadata.rs](clojure-reader-src-metadata_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/metadata.rs#L114)), `map_namespace` in [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/namespaced_map.rs#L65)), `read_prefix_form` in [prefix_form.rs](clojure-reader-src-prefix_form_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L67)), `read_symbolic_value` in [symbolic_value.rs](clojure-reader-src-symbolic_value_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbolic_value.rs#L24)), `read_syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L22)), `read_unquote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L39)), `read_tagged` in [tagged_literal.rs](clojure-reader-src-tagged_literal_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/tagged_literal.rs#L62))  
**Calls** (6): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`read_form`](clojure-reader-src-lib_rs), [`skip_trivia`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`missing_form`](clojure-reader-src-prefix_form_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::missing_form`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 101–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L101-L110)

```rust
pub(crate) fn missing_form(&self, syntax: &str, prefix_span: Span) -> Diagnostic
```

Builds E0033 for the prefix `syntax` at `prefix_span`, which reached the
end of the source without the one form it requires.

**Used by** (3): `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L308)), `read_required_form` in [prefix_form.rs](clojure-reader-src-prefix_form_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/prefix_form.rs#L94)), `read_conditional` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L62))  
**Calls** (3): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)
