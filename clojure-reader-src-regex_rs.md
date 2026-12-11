# `src/compiler/clojure-reader/src/regex.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [regex.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/regex.rs) · **Language:** Rust · **Lines:** 48 · **Functions:** 2 (1 documented)

## Overview

Reads opaque regex tokens without interpreting the pattern's escape grammar.

Backslash protects exactly the next scalar from delimiter recognition; both
scalars remain in the pattern. Pattern compilation belongs to the future
native regex engine. Every consumed offset remains a UTF-8 source-byte range.

## At a glance

- **Defines:** 2 method
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (1)
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (3), [lib.rs](clojure-diagnostics-src-lib_rs) (2), [lib.rs](clojure-syntax-src-lib_rs) (2), [lib.rs](clojure-span-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/regex.rs#L15) | method | `crate::Reader::read_regex` | Reads the opening quote after `#` through its matching unescaped quote. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/regex.rs#L40) | method | `crate::Reader::regex_eof` | *undocumented* |

## Items

### `crate::Reader::read_regex`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 15–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/regex.rs#L15-L38)

```rust
pub(super) fn read_regex(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Reads the opening quote after `#` through its matching unescaped quote.

**Used by** (1): `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L285))  
**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`regex_eof`](clojure-reader-src-regex_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::regex_eof`

**method** · `pub(in ::regex)` · in `impl crate::Reader` · [lines 40–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/regex.rs#L40-L46)

```rust
fn regex_eof(&self, start: u32) -> Diagnostic
```

*undocumented.*

**Used by** (1): `read_regex` in [regex.rs](clojure-reader-src-regex_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/regex.rs#L31))  
**Calls** (2): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs)
