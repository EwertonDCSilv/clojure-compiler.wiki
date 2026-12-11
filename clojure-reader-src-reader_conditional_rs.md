# `src/compiler/clojure-reader/src/reader_conditional.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [reader_conditional.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs) · **Language:** Rust · **Lines:** 204 · **Functions:** 8 (8 documented)

## Overview

Reader conditionals `#?(...)` and `#?@(...)`, read as Clojure 1.12.5
`LispReader$ConditionalReader` does with `{:read-cond :allow}`.

The native platform features are `:cljn` and `:clj`, and `:default` always
matches: native-specific branches can come first, and `.cljc` libraries keep
their JVM-dialect `:clj` code (ADR-0024). The first branch in source order
whose feature matches is selected. After it, the remaining forms are read and
dropped without further checks, as on the JVM. Every unselected form is still
read completely, but under suppression: a tagged literal or record constructor
reads as its value instead of failing (E0034) or being lowered, and its `#()`
placeholders still count toward the anonymous function's arity.

The enclosing reader treats a conditional as trivia that may queue forms in
`Reader::pending`: one that selects nothing reads as nothing, `#?` queues the
selected form, and `#?@` queues the elements of the selected list or vector
into the enclosing collection. Whitespace and commas, but not comments, may
separate `#?` or `#?@` from its list. Native sources accept reader
conditionals in `.clj` files too, where Clojure/JVM `load` accepts them only
in `.cljc` files.

Errors: E0041 for a missing list, a feature that is not a keyword, a reserved
feature (`:else`, `:none`) or a selected feature without a form; E0042 for
`#?@` outside any collection or whose value is not a list or vector; E0004
and E0005 for an unclosed or mismatched list; E0033 at the end of the source.
Unlike the JVM, `#?@` directly after a prefix such as `'` at the top level is
E0042.

## At a glance

- **Defines:** 2 const, 1 fn, 7 method
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (1)
- **Depends on:** [lib.rs](clojure-diagnostics-src-lib_rs) (10), [lib.rs](clojure-reader-src-lib_rs) (8), [lib.rs](clojure-syntax-src-lib_rs) (7), [prefix_form.rs](clojure-reader-src-prefix_form_rs) (1), [trivia.rs](clojure-reader-src-trivia_rs) (1)
- **Exercised by tests in:** [generator.rs](clojure-reader-tests-fuzz-generator_rs) (1), [mod.rs](clojure-reader-tests-unit-reader_conditional-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L33) | const | `NATIVE_FEATURES` | Unqualified feature keywords that select a branch in native sources. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L36) | const | `RESERVED_FEATURES` | Unqualified feature keywords that Clojure reserves and rejects. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L39) | fn | `is_native_feature` | Whether the unqualified feature keyword `name` selects a branch. |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L50) | method | `crate::Reader::read_conditional` | Reads the conditional whose `#?` is next and queues its selected forms. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L82) | method | `crate::Reader::read_branches` | Reads the feature/form pairs through `)` and returns the selected form. |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L105) | method | `crate::Reader::read_suppressed` | Reads and drops one unselected form, keeping its `#()` placeholders. |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L121) | method | `crate::Reader::feature_matches` | Whether the keyword `feature` selects its branch. |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L154) | method | `crate::Reader::splice` | Queues the elements of the selected list or vector `form` of the `#?@` that starts at `start`. |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L176) | method | `crate::Reader::missing_list` | Builds E0041 when no list follows `syntax`, which starts at `start`. |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L188) | method | `crate::Reader::missing_value` | Builds E0041 for the selected `feature`, which has no form after it. |

## Items

### `NATIVE_FEATURES`

**const** · `pub(in ::reader_conditional)` · [lines 33–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L33)

```rust
const NATIVE_FEATURES: [&str; 3]
```

Unqualified feature keywords that select a branch in native sources.

**Used by** (1): `is_native_feature` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L40))  

### `RESERVED_FEATURES`

**const** · `pub(in ::reader_conditional)` · [lines 36–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L36)

```rust
const RESERVED_FEATURES: [&str; 2]
```

Unqualified feature keywords that Clojure reserves and rejects.

**Used by** (1): `feature_matches` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L135))  

### `is_native_feature`

**fn** · `pub(in ::reader_conditional)` · [lines 39–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L39-L41)

```rust
fn is_native_feature(name: &str) -> bool
```

Whether the unqualified feature keyword `name` selects a branch.

**Used by** (1): `feature_matches` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L145))  
**Calls** (1): [`NATIVE_FEATURES`](clojure-reader-src-reader_conditional_rs)  
**Exercised by tests** (1): `native_features_and_default_match_in_source_order` in [mod.rs](clojure-reader-tests-unit-reader_conditional-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/reader_conditional/mod.rs#L25))  

### `crate::Reader::read_conditional`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 50–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L50-L79)

```rust
pub(crate) fn read_conditional(&mut self) -> Result<(), Diagnostic>
```

Reads the conditional whose `#?` is next and queues its selected forms.

#### Errors

The module's E0041, E0042, E0004, E0005 and E0033 cases, and any error
of a form read inside the conditional.

**Used by** (1): `skip_trivia` in [lib.rs](clojure-reader-src-lib_rs) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L237))  
**Calls** (8): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`missing_form`](clojure-reader-src-prefix_form_rs), [`missing_list`](clojure-reader-src-reader_conditional_rs), [`read_branches`](clojure-reader-src-reader_conditional_rs), [`splice`](clojure-reader-src-reader_conditional_rs), [`skip_separators`](clojure-reader-src-trivia_rs)  

### `crate::Reader::read_branches`

**method** · `pub(in ::reader_conditional)` · in `impl crate::Reader` · [lines 82–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L82-L102)

```rust
fn read_branches(&mut self, start: u32, open: &str) -> Result<Option<SForm>, Diagnostic>
```

Reads the feature/form pairs through `)` and returns the selected form.

**Used by** (1): `read_conditional` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L69))  
**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`at_coll_end`](clojure-reader-src-lib_rs), [`read_form`](clojure-reader-src-lib_rs), [`feature_matches`](clojure-reader-src-reader_conditional_rs), [`missing_value`](clojure-reader-src-reader_conditional_rs), [`read_suppressed`](clojure-reader-src-reader_conditional_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::read_suppressed`

**method** · `pub(in ::reader_conditional)` · in `impl crate::Reader` · [lines 105–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L105-L114)

```rust
fn read_suppressed(&mut self) -> Result<(), Diagnostic>
```

Reads and drops one unselected form, keeping its `#()` placeholders.

**Used by** (1): `read_branches` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L86))  
**Calls** (3): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`collect_pct`](clojure-reader-src-lib_rs), [`read_form`](clojure-reader-src-lib_rs)  

### `crate::Reader::feature_matches`

**method** · `pub(in ::reader_conditional)` · in `impl crate::Reader` · [lines 121–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L121-L146)

```rust
fn feature_matches(&self, feature: &SForm) -> Result<bool, Diagnostic>
```

Whether the keyword `feature` selects its branch.

#### Errors

E0041 when `feature` is not a keyword or is reserved.

**Used by** (1): `read_branches` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L90))  
**Calls** (5): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`RESERVED_FEATURES`](clojure-reader-src-reader_conditional_rs), [`is_native_feature`](clojure-reader-src-reader_conditional_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::splice`

**method** · `pub(in ::reader_conditional)` · in `impl crate::Reader` · [lines 154–173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L154-L173)

```rust
fn splice(&mut self, form: SForm, start: u32) -> Result<(), Diagnostic>
```

Queues the elements of the selected list or vector `form` of the `#?@`
that starts at `start`.

#### Errors

E0042 when `form` is not a list or vector, or at the top level.

**Used by** (1): `read_conditional` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L75))  
**Calls** (6): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `mutate` in [generator.rs](clojure-reader-tests-fuzz-generator_rs) ([L278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L278))  

### `crate::Reader::missing_list`

**method** · `pub(in ::reader_conditional)` · in `impl crate::Reader` · [lines 176–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L176-L185)

```rust
fn missing_list(&self, syntax: &str, start: u32) -> Diagnostic
```

Builds E0041 when no list follows `syntax`, which starts at `start`.

**Used by** (1): `read_conditional` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L64))  
**Calls** (3): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs)  

### `crate::Reader::missing_value`

**method** · `pub(in ::reader_conditional)` · in `impl crate::Reader` · [lines 188–198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L188-L198)

```rust
fn missing_value(&self, feature: &SForm) -> Diagnostic
```

Builds E0041 for the selected `feature`, which has no form after it.

**Used by** (1): `read_branches` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/reader_conditional.rs#L92))  
**Calls** (3): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
