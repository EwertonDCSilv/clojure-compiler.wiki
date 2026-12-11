# `src/compiler/clojure-reader/src/tagged_literal.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [tagged_literal.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs) · **Language:** Rust · **Lines:** 111 · **Functions:** 4 (4 documented)

## Overview

Reads `#tag value`, the dispatch Clojure 1.12.5 `LispReader.CtorReader`
handles when no other dispatch macro matches the character after `#`.

As on the JVM, the reader reads the tag form, rejects a tag that is not a
symbol before reading anything else (E0014), and then reads the value
form. Trivia may precede both forms; an error inside the value, such as a
nested `#other` tag, is reported first. A source that ends before the
value is E0033 over `#tag`.

The tag decides what the JVM would do with the value. A dot in the name
component (`#my.Type [1]`, `#a/b.c 1`) is a record constructor, lowered by
`crate::record_literal` (#23). Any other tag, including the default `#inst`
and `#uuid`, needs a reader function this compiler does not provide yet,
E0034 over the complete `#tag`, never a fragment of it. Tagged literals
(#21, #22) are **Planned**; see `specs/conformance/clojure-1.12.5-reader.toml`.

`#:` is never a tag: it starts a namespaced map (#20).

## At a glance

- **Defines:** 1 enum, 1 fn, 3 method
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (1)
- **Depends on:** [lib.rs](clojure-diagnostics-src-lib_rs) (5), [lib.rs](clojure-syntax-src-lib_rs) (4), [lib.rs](clojure-span-src-lib_rs) (3), [lib.rs](clojure-reader-src-lib_rs) (1), [prefix_form.rs](clojure-reader-src-prefix_form_rs) (1), [record_literal.rs](clojure-reader-src-record_literal_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-tagged_literal-mod_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L27) | enum | `TagKind` | What Clojure 1.12.5 does with a symbolic reader tag, decided from its spelling alone. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L38) | fn | `tag_kind` | Classifies `tag` as `CtorReader` does: only the name component is checked for a dot, so `#a.b/c` is a custom tag and `#a/b.c` a record. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L61) | method | `crate::Reader::read_tagged` | Reads the tag and value of `#tag value`, which starts at `start`, and lowers a record constructor or rejects any other tag. |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L81) | method | `crate::Reader::non_symbol_tag` | Builds E0014 for the non-symbolic tag `tag` of `#tag` at `span`. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L92) | method | `crate::Reader::unsupported_tag` | Builds E0034 for a tag of `kind` without a reader function, quoted as `syntax`, whose complete `#tag` spans `tag_span`. |

## Items

### `TagKind`

**enum** · `pub(crate)` · [lines 27–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L27-L34)

```rust
pub(crate) enum TagKind
```

What Clojure 1.12.5 does with a symbolic reader tag, decided from its
spelling alone.

**Used by** (3): `tag_kind` in [tagged_literal.rs](clojure-reader-src-tagged_literal_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L38)), `read_tagged` in [tagged_literal.rs](clojure-reader-src-tagged_literal_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L75)), `unsupported_tag` in [tagged_literal.rs](clojure-reader-src-tagged_literal_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L92))  
**Exercised by tests** (1): `classifies_tags_by_their_name_component` in [mod.rs](clojure-reader-tests-unit-tagged_literal-mod_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L15))  

| Member | Description |
| --- | --- |
| `Record` | A dot in the name component: a record or type constructor. |
| `DefaultReader` | `inst` or `uuid`, which `clojure.core/default-data-readers` provides. |
| `Custom` | Any other tag, resolved through `*data-readers*` on the JVM. |

### `tag_kind`

**fn** · `pub(crate)` · [lines 38–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L38-L46)

```rust
pub(crate) fn tag_kind(tag: &Name) -> TagKind
```

Classifies `tag` as `CtorReader` does: only the name component is checked
for a dot, so `#a.b/c` is a custom tag and `#a/b.c` a record.

**Used by** (1): `read_tagged` in [tagged_literal.rs](clojure-reader-src-tagged_literal_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L74))  
**Calls** (2): [`TagKind`](clojure-reader-src-tagged_literal_rs), [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `classifies_tags_by_their_name_component` in [mod.rs](clojure-reader-tests-unit-tagged_literal-mod_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L15))  

### `crate::Reader::read_tagged`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 61–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L61-L78)

```rust
pub(super) fn read_tagged(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Reads the tag and value of `#tag value`, which starts at `start`, and
lowers a record constructor or rejects any other tag.

The caller has consumed `#` and peeked a character that is not another
dispatch macro.

#### Errors

E0014 for a tag that is not a symbol, E0033 when the source ends before
the value, any error of the value itself, the errors of
`Reader::record_literal` for a record constructor, and E0034 for any
other tag.

**Used by** (1): `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L292))  
**Calls** (11): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`read_required_form`](clojure-reader-src-prefix_form_rs), [`record_literal`](clojure-reader-src-record_literal_rs), [`TagKind`](clojure-reader-src-tagged_literal_rs), [`non_symbol_tag`](clojure-reader-src-tagged_literal_rs), [`tag_kind`](clojure-reader-src-tagged_literal_rs), [`unsupported_tag`](clojure-reader-src-tagged_literal_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::non_symbol_tag`

**method** · `pub(in ::tagged_literal)` · in `impl crate::Reader` · [lines 81–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L81-L88)

```rust
fn non_symbol_tag(&self, tag: &Form, span: Span) -> Diagnostic
```

Builds E0014 for the non-symbolic tag `tag` of `#tag` at `span`.

**Used by** (1): `read_tagged` in [tagged_literal.rs](clojure-reader-src-tagged_literal_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L64))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `crate::Reader::unsupported_tag`

**method** · `pub(in ::tagged_literal)` · in `impl crate::Reader` · [lines 92–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L92-L105)

```rust
fn unsupported_tag(&self, kind: TagKind, syntax: &str, tag_span: Span) -> Diagnostic
```

Builds E0034 for a tag of `kind` without a reader function, quoted as
`syntax`, whose complete `#tag` spans `tag_span`.

**Used by** (1): `read_tagged` in [tagged_literal.rs](clojure-reader-src-tagged_literal_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L76))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`TagKind`](clojure-reader-src-tagged_literal_rs), [`Span`](clojure-span-src-lib_rs)
