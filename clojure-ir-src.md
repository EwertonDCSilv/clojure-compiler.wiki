# `src/compiler/clojure-ir/src/`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Parent:** [src/compiler/clojure-ir](clojure-ir) · **Source:** [src/compiler/clojure-ir/src](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src) · **Files:** 7 · **Functions:** 54 (28 documented)

## Overview

Backend-neutral control-flow IR for optional compiler-owned optimization.

## Files

| File | Lines | Functions | Summary |
| --- | ---: | ---: | --- |
| [analysis.rs](clojure-ir-src-analysis_rs) | 131 | 2 (2 doc) | Backward liveness and conservative fixed shadow-stack root planning. |
| [builder.rs](clojure-ir-src-builder_rs) | 138 | 10 (8 doc) | Deterministic construction helpers for valid-by-construction identifiers. |
| [lib.rs](clojure-ir-src-lib_rs) | 24 | 0 (0 doc) | Backend-neutral control-flow IR for optional compiler-owned optimization. |
| [model.rs](clojure-ir-src-model_rs) | 421 | 15 (15 doc) | Core identifiers, effects, values, instructions, and CFG containers. |
| [passes.rs](clojure-ir-src-passes_rs) | 373 | 10 (1 doc) | Deterministic conservative passes admitted to the initial local profile. |
| [print.rs](clojure-ir-src-print_rs) | 174 | 8 (1 doc) | Deterministic textual IR printer used by structural tests and diagnostics. |
| [verify.rs](clojure-ir-src-verify_rs) | 361 | 9 (1 doc) | Structural, dominance, representation, and GC-root verification. |
