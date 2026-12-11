# `src/compiler/clojure-codegen/src/ir_adapter/`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Parent:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [src/compiler/clojure-codegen/src/ir_adapter](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter) · **Files:** 4 · **Functions:** 18 (18 documented)

## Files

| File | Lines | Functions | Summary |
| --- | ---: | ---: | --- |
| [escape.rs](clojure-codegen-src-ir_adapter-escape_rs) | 107 | 2 (2 doc) | Escape analysis: collects the set of top-level function names that are ever taken as a value (referenced as `FnRef` or captured by a closure) rather than only… |
| [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) | 447 | 5 (5 doc) | Interprocedural fixnum-parameter fact collection: a fixed-point walk over every direct call and `recur` site that proves, for each eligible method (non-multime… |
| [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) | 261 | 5 (5 doc) | Pure scalar constant folding through `clojure-ir`: lowers a self-contained scalar expression (fixnum/boolean/nil literals and arithmetic/comparison primitives… |
| [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) | 359 | 6 (6 doc) | Fixnum representation inference and AST specialization: given a slot environment of proven `Representation`s, rewrites primitive calls whose arguments are all… |
