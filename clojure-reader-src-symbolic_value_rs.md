# `src/compiler/clojure-reader/src/symbolic_value.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [symbolic_value.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/symbolic_value.rs) · **Language:** Rust · **Lines:** 59 · **Functions:** 2 (2 documented)

## Overview

Reads the symbolic floating-point values `##Inf`, `##-Inf`, and `##NaN`.

As in Clojure 1.12.5 `LispReader.SymbolicValueReader`, `##` is followed by
one complete form, so trivia and metadata may precede the name. Only an
unqualified symbol naming one of the three values is accepted; any other
symbol or form is E0030 over the whole `##...` range. The values become
ordinary `Form::Float` literals, so later stages see no new form kind.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/symbolic_value.rs#L22) | method | `crate::Reader::read_symbolic_value` | Reads the form after `##` and converts it into its float value. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/symbolic_value.rs#L47) | fn | `symbolic_value` | Maps a documented symbolic name to its IEEE-754 value. |

## Items

### `crate::Reader::read_symbolic_value`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 22–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/symbolic_value.rs#L22-L41)

```rust
pub(super) fn read_symbolic_value(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Reads the form after `##` and converts it into its float value.

#### Errors

E0033 over `##` when the source ends before a form; otherwise
propagates the error of the following form, and reports E0030 for a
non-symbol or an unknown name.

### `symbolic_value`

**fn** · `pub(in ::symbolic_value)` · [lines 47–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/symbolic_value.rs#L47-L54)

```rust
fn symbolic_value(name: &str) -> Option<f64>
```

Maps a documented symbolic name to its IEEE-754 value.

Names are case-sensitive and unqualified: `inf` or `foo/Inf` are unknown.
