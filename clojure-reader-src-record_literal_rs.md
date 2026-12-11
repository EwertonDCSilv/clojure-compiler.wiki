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

## At a glance

- **Defines:** 1 enum, 2 fn, 3 method
- **Used by:** [tagged_literal.rs](clojure-reader-src-tagged_literal_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (10), [lib.rs](clojure-span-src-lib_rs) (6), [lib.rs](clojure-diagnostics-src-lib_rs) (5)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-record_literal-mod_rs) (4)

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

**Used by** (3): `factory_name` in [record_literal.rs](clojure-reader-src-record_literal_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L38)), `record_literal` in [record_literal.rs](clojure-reader-src-record_literal_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L77)), `record_body` in [record_literal.rs](clojure-reader-src-record_literal_rs) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L93))  
**Exercised by tests** (2): `class_name_maps_to_the_factory_of_its_demunged_namespace` in [mod.rs](clojure-reader-tests-unit-record_literal-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L25)), `class_name_needs_a_package_and_a_simple_name` in [mod.rs](clojure-reader-tests-unit-record_literal-mod_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L34))  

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

**Used by** (1): `record_literal` in [record_literal.rs](clojure-reader-src-record_literal_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L77))  
**Calls** (2): [`Body`](clojure-reader-src-record_literal_rs), [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (2): `class_name_maps_to_the_factory_of_its_demunged_namespace` in [mod.rs](clojure-reader-tests-unit-record_literal-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L25)), `class_name_needs_a_package_and_a_simple_name` in [mod.rs](clojure-reader-tests-unit-record_literal-mod_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/record_literal/mod.rs#L34))  

### `quoted`

**fn** · `pub(in ::record_literal)` · [lines 55–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L55-L59)

```rust
fn quoted(form: SForm) -> SForm
```

Wraps `form` as `(quote form)` over the form's own span, with the synthetic
`quote` empty at its start.

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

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

**Used by** (1): `read_tagged` in [tagged_literal.rs](clojure-reader-src-tagged_literal_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/tagged_literal.rs#L75))  
**Calls** (10): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Body`](clojure-reader-src-record_literal_rs), [`factory_name`](clojure-reader-src-record_literal_rs), [`invalid_record_class`](clojure-reader-src-record_literal_rs), [`record_body`](clojure-reader-src-record_literal_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::record_body`

**method** · `pub(in ::record_literal)` · in `impl crate::Reader` · [lines 93–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L93-L118)

```rust
fn record_body(&self, name: &Name, value: &SForm, tag_span: Span) -> Result<Body, Diagnostic>
```

Classifies `value` as a constructor body for the tag `name`.

**Used by** (1): `record_literal` in [record_literal.rs](clojure-reader-src-record_literal_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L80))  
**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`Body`](clojure-reader-src-record_literal_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::invalid_record_class`

**method** · `pub(in ::record_literal)` · in `impl crate::Reader` · [lines 121–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L121-L128)

```rust
fn invalid_record_class(&self, name: &Name, tag_span: Span) -> Diagnostic
```

Builds E0035 for a constructor tag that names no record class.

**Used by** (1): `record_literal` in [record_literal.rs](clojure-reader-src-record_literal_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/record_literal.rs#L78))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs)
