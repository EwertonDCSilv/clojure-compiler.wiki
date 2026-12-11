# `src/compiler/clojure-interp/src/`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Parent:** [src/compiler/clojure-interp](clojure-interp) · **Source:** [src/compiler/clojure-interp/src](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src) · **Files:** 14 · **Functions:** 182 (182 documented)

## Overview

Bootstrap interpreter for the source-level subset.

## Folders

| Folder | Files | Functions | Documented |
| --- | ---: | ---: | ---: |
| [pattern/](clojure-interp-src-pattern) | 2 | 30 | 30 |

## Files

| File | Lines | Functions | Summary |
| --- | ---: | ---: | --- |
| [core.clj](clojure-interp-src-core_clj) | 122 | 20 (20 doc) | core.clj: the part of the bootstrap clojure.core written in the interpreted dialect. |
| [destructure.rs](clojure-interp-src-destructure_rs) | 406 | 17 (17 doc) | Vector and map destructuring for the bootstrap interpreter (issue #245). |
| [gensym.rs](clojure-interp-src-gensym_rs) | 81 | 3 (3 doc) | Generated-name numbering for `gensym` and internal macro expansions (#247). |
| [host.rs](clojure-interp-src-host_rs) | 109 | 4 (4 doc) | Build-time host functions and macros for user macros (issue #268). |
| [lib.rs](clojure-interp-src-lib_rs) | 920 | 36 (36 doc) | Bootstrap interpreter for the source-level subset. |
| [namespace.rs](clojure-interp-src-namespace_rs) | 79 | 5 (5 doc) | Current-namespace state of the bootstrap interpreter (`*ns*`, issue #256). |
| [pattern.rs](clojure-interp-src-pattern_rs) | 81 | 3 (3 doc) | Build-time regex matching for the bootstrap interpreter (#429). |
| [primitives.rs](clojure-interp-src-primitives_rs) | 797 | 35 (35 doc) | Rust primitives installed into the bootstrap `clojure.core`. |
| [strings.clj](clojure-interp-src-strings_clj) | 20 | 0 (0 doc) | strings.clj — clojure.string/replace for the bootstrap interpreter (#429). |
| [strings.rs](clojure-interp-src-strings_rs) | 322 | 24 (24 doc) | Build-time `clojure.string` for macro helpers (#429). |
| [tests.rs](clojure-interp-src-tests_rs) | 223 | 3 (3 doc) | Behavioral tests for bootstrap evaluation, macro expansion, and primitives. |
| [to_form.rs](clojure-interp-src-to_form_rs) | 59 | 2 (2 doc) | Conversion of bootstrap values back to source forms. |
