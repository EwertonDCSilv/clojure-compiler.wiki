# `src/compiler/clojure-analyzer/src/lib.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs) · **Language:** Rust · **Lines:** 72 · **Functions:** 0 (0 documented)

## Overview

Semantic analysis and closure conversion for the compilable subset.

`analyze` expands supported core macros, resolves lexical locals, captures,
top-level functions, protocols, records, and multimethods, validates call and
`recur` arities, and produces a backend-oriented `Program`. Closure
conversion assigns numeric frame slots and explicit capture vectors.
Unsupported source constructs become stable diagnostics; code generation
never needs to recover source-level binding rules.

This crate is split by responsibility: `ast` (the backend-oriented AST and
primitive table), `top_level` (top-level form recognition: `def`/`defn`/
`defrecord`/`defprotocol`/`extend-type`/`defmulti`/`defmethod`), `analysis`
(scopes, captures, and the expression analyzer -- the cohesive core, not
split further), `destructure` (vector and map binding patterns rewritten during
expansion), `optimizations` (the transient-accumulator rewrite),
`primitives` (the primitive name table and arity checks), and `host_classes`/
`interop` (the ADR-0021 host-class registry and Java interop lowering). Submodules share
crate-internal helpers freely; only the historical public surface below is
re-exported outside the crate.
