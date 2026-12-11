# `src/compiler/clojure-reader/src/reader_eval.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [reader_eval.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/reader_eval.rs) · **Language:** Rust · **Lines:** 30 · **Functions:** 1 (1 documented)

## Overview

Rejects Clojure reader-eval `#=form`.

Clojure 1.12.5 `LispReader.EvalReader` evaluates the form after `#=` while
reading, so data could run code. The security policy rejects `#=` in every
mode (#83): the reader reports E0032 at the prefix and never reads,
resolves, or evaluates the form that follows. The runtime readers enforce
the same policy (`specs/IO_SPEC.md`).

## At a glance

- **Defines:** 1 method
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (1)
- **Depends on:** [lib.rs](clojure-diagnostics-src-lib_rs) (2), [lib.rs](clojure-reader-src-lib_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/reader_eval.rs#L20) | method | `crate::Reader::reject_reader_eval` | Rejects the reader-eval prefix `#=` with E0032. |

## Items

### `crate::Reader::reject_reader_eval`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 20–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/reader_eval.rs#L20-L28)

```rust
pub(super) fn reject_reader_eval(&mut self, start: u32) -> Diagnostic
```

Rejects the reader-eval prefix `#=` with E0032.

The caller has consumed `#` at `start` and peeked `=`.

INVARIANT: only `#=` is consumed and spanned. The following form is
never read, so a malformed form cannot replace E0032 and nothing after
the prefix is resolved or evaluated.

**Used by** (1): `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L287))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs)
