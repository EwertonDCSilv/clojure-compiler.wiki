# `src/compiler/clojure-reader/src/record_literal.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [record_literal.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs) · **Language:** Rust · **Lines:** 134 · **Functions:** 5 (5 documented)

## Overview

Record constructor literals `#pkg.Rec[...]` and `#pkg.Rec{...}`.

Clojure 1.12.5 `LispReader.CtorReader` builds the record at read time: a
vector body calls the positional constructor and a map body calls the static
`create`, with the body's forms as data, never evaluated. Native records are
not JVM classes, so this reader lowers the literal to a call of the factory
the record defines in its namespace, with every argument quoted:

- `#my_app.rec.Point[1 x]` reads as `(my-app.rec/->Point (quote 1) (quote x))`;
- `#my_app.rec.Point{:x 1}` reads as `(my-app.rec/map->Point (quote {:x 1}))`.

The namespace is the class package with every `_` read back as `-`, the
inverse of the munging `defrecord` applies to a namespace name. The analyzer
resolves the factory, so an unknown record is its unresolved-function error
and a positional arity mismatch its arity error. A `deftype` constructor uses
the same `->Type` factory and fails the same way until native types exist.

INVARIANT: the lowering is a call, so it only builds a record where the
literal is evaluated; a quoted or syntax-quoted `#pkg.Rec[...]` stays the
call form instead of a record, unlike the JVM.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L29) | enum | `Body` | Body shape of a record constructor literal. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L38) | fn | `factory_name` | Returns the factory that builds a record of class `class` from a `body` literal, or `None` when `class` has no package or no simple name. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L55) | fn | `quoted` | Wraps `form` as `(quote form)` over the form's own span, with the synthetic `quote` empty at its start. |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L70) | method | `crate::Reader::record_literal` | Lowers the constructor literal `#name value`, whose tag spans `tag_span`, to the record factory call described in the module documentation. |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L93) | method | `crate::Reader::record_body` | Classifies `value` as a constructor body for the tag `name`. |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L121) | method | `crate::Reader::invalid_record_class` | Builds E0035 for a constructor tag that names no record class. |

## Items

### `Body`

**enum** · `pub(crate)` · [lines 29–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L29-L34)

```rust
pub(crate) enum Body
```

Body shape of a record constructor literal.

| Member | Description |
| --- | --- |
| `Positional` | `#pkg.Rec[args]`, the positional constructor. |
| `Keyed` | `#pkg.Rec{map}`, the map factory. |

### `factory_name`

**fn** · `pub(crate)` · [lines 38–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L38-L51)

```rust
pub(crate) fn factory_name(class: &str, body: Body) -> Option<Name>
```

Returns the factory that builds a record of class `class` from a `body`
literal, or `None` when `class` has no package or no simple name.

### `quoted`

**fn** · `pub(in ::record_literal)` · [lines 55–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L55-L59)

```rust
fn quoted(form: SForm) -> SForm
```

Wraps `form` as `(quote form)` over the form's own span, with the synthetic
`quote` empty at its start.

### `crate::Reader::record_literal`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 70–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L70-L90)

```rust
pub(crate) fn record_literal(
    &self,
    name: &Name,
    value: SForm,
    tag_span: Span,
) -> Result<SForm, Diagnostic>
```

Lowers the constructor literal `#name value`, whose tag spans `tag_span`,
to the record factory call described in the module documentation.

#### Errors

E0035 over the tag when `name` is namespace-qualified or lacks a package
or simple name; E0043 over the tag for a body that is neither a vector nor
a map, or over the first map key that is not a keyword.

### `crate::Reader::record_body`

**method** · `pub(in ::record_literal)` · in `impl crate::Reader` · [lines 93–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L93-L118)

```rust
fn record_body(&self, name: &Name, value: &SForm, tag_span: Span) -> Result<Body, Diagnostic>
```

Classifies `value` as a constructor body for the tag `name`.

### `crate::Reader::invalid_record_class`

**method** · `pub(in ::record_literal)` · in `impl crate::Reader` · [lines 121–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L121-L128)

```rust
fn invalid_record_class(&self, name: &Name, tag_span: Span) -> Diagnostic
```

Builds E0035 for a constructor tag that names no record class.
