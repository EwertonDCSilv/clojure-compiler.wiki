# `src/compiler/clojure-reader/src/symbolic_value.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [symbolic_value.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbolic_value.rs) · **Language:** Rust · **Lines:** 59 · **Functions:** 2 (2 documented)

## Overview

Reads the symbolic floating-point values `##Inf`, `##-Inf`, and `##NaN`.

As in Clojure 1.12.5 `LispReader.SymbolicValueReader`, `##` is followed by
one complete form, so trivia and metadata may precede the name. Only an
unqualified symbol naming one of the three values is accepted; any other
symbol or form is E0030 over the whole `##...` range. The values become
ordinary `Form::Float` literals, so later stages see no new form kind.

## At a glance

- **Defines:** 1 fn, 1 method
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (3), [lib.rs](clojure-reader-src-lib_rs) (2), [lib.rs](clojure-span-src-lib_rs) (2), [lib.rs](clojure-diagnostics-src-lib_rs) (1), [prefix_form.rs](clojure-reader-src-prefix_form_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-symbolic_value-mod_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbolic_value.rs#L22) | method | `crate::Reader::read_symbolic_value` | Reads the form after `##` and converts it into its float value. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbolic_value.rs#L47) | fn | `symbolic_value` | Maps a documented symbolic name to its IEEE-754 value. |

## Items

### `crate::Reader::read_symbolic_value`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 22–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbolic_value.rs#L22-L41)

```rust
pub(super) fn read_symbolic_value(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Reads the form after `##` and converts it into its float value.

#### Errors

E0033 over `##` when the source ends before a form; otherwise
propagates the error of the following form, and reports E0030 for a
non-symbol or an unknown name.

**Used by** (1): `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L303))  
**Calls** (10): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`read_required_form`](clojure-reader-src-prefix_form_rs), [`symbolic_value`](clojure-reader-src-symbolic_value_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `symbolic_value`

**fn** · `pub(in ::symbolic_value)` · [lines 47–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbolic_value.rs#L47-L54)

```rust
fn symbolic_value(name: &str) -> Option<f64>
```

Maps a documented symbolic name to its IEEE-754 value.

Names are case-sensitive and unqualified: `inf` or `foo/Inf` are unknown.

**Used by** (1): `read_symbolic_value` in [symbolic_value.rs](clojure-reader-src-symbolic_value_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/symbolic_value.rs#L32))  
**Exercised by tests** (2): `maps_the_three_documented_names` in [mod.rs](clojure-reader-tests-unit-symbolic_value-mod_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/symbolic_value/mod.rs#L7)), `rejects_other_spellings` in [mod.rs](clojure-reader-tests-unit-symbolic_value-mod_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/symbolic_value/mod.rs#L15))
