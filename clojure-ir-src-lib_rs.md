# `src/compiler/clojure-ir/src/lib.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/lib.rs) · **Language:** Rust · **Lines:** 24 · **Functions:** 0 (0 documented)

## Overview

Backend-neutral control-flow IR for optional compiler-owned optimization.

The crate receives semantically analyzed operations through `FunctionBuilder`,
verifies explicit control flow, representations, effects, and safepoint root
plans, then applies deterministic conservative passes. It contains no Cranelift
types; final machine lowering remains owned by `clojure-codegen`.
