# `src/compiler/clojure-analyzer/src/`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Parent:** [src/compiler/clojure-analyzer](clojure-analyzer) · **Source:** [src/compiler/clojure-analyzer/src](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src) · **Files:** 42 · **Functions:** 373 (317 documented)

## Overview

Semantic analysis and closure conversion for the compilable subset.

## Folders

| Folder | Files | Functions | Documented |
| --- | ---: | ---: | ---: |
| [destructure/](clojure-analyzer-src-destructure) | 2 | 31 | 21 |
| [go_blocks/](clojure-analyzer-src-go_blocks) | 1 | 22 | 17 |
| [host_classes/](clojure-analyzer-src-host_classes) | 3 | 2 | 2 |
| [regex_dialect/](clojure-analyzer-src-regex_dialect) | 1 | 33 | 31 |

## Files

| File | Lines | Functions | Summary |
| --- | ---: | ---: | --- |
| [analysis.rs](clojure-analyzer-src-analysis_rs) | 844 | 22 (11 doc) | Scope, capture, and expression analysis: the `Frame`/`Analyzer` core that resolves lexical locals and captures, assigns closure-conversion frame slots, and val… |
| [ast.rs](clojure-analyzer-src-ast_rs) | 781 | 9 (9 doc) | Backend-oriented AST, primitive table, and closure-related structures produced by `crate::analyze`. |
| [binding.rs](clojure-analyzer-src-binding_rs) | 188 | 4 (4 doc) | `binding` of dynamic Vars in compiled code. |
| [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) | 292 | 6 (6 doc) | `try` clauses and class-based `catch` dispatch (ADR-0021 slice 3, #325). |
| [comprehension.rs](clojure-analyzer-src-comprehension_rs) | 203 | 9 (7 doc) | `for` and `doseq` comprehensions (issue #227). |
| [conditional.rs](clojure-analyzer-src-conditional_rs) | 290 | 19 (12 doc) | Binding-conditional, conditional-threading and `condp` macros (issue #226). |
| [core_names.rs](clojure-analyzer-src-core_names_rs) | 35 | 3 (3 doc) | `clojure.core`-qualified names in the compiled pipeline. |
| [destructure.rs](clojure-analyzer-src-destructure_rs) | 295 | 12 (12 doc) | Sequential and associative destructuring for the compiled pipeline. |
| [expand.rs](clojure-analyzer-src-expand_rs) | 347 | 8 (6 doc) | Deterministic core-macro expansion for the compiled pipeline. |
| [fn_conditions.rs](clojure-analyzer-src-fn_conditions_rs) | 151 | 8 (8 doc) | Condition maps of `fn`, `defn`, and `defn-` (issue #392). |
| [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) | 230 | 12 (10 doc) | The `clojure.core.async` `go` macro in compiled code (ADR-0023, #369). |
| [host_classes.rs](clojure-analyzer-src-host_classes_rs) | 590 | 11 (11 doc) | The closed registry of basic JDK classes compiled natively (ADR-0021, #323). |
| [interop.rs](clojure-analyzer-src-interop_rs) | 388 | 20 (20 doc) | Java interop forms lowered through the host-class registry (ADR-0021, #323). |
| [jvm_interop.rs](clojure-analyzer-src-jvm_interop_rs) | 132 | 5 (5 doc) | Generic JVM-bridge lowering of Java interop (ADR-0024 amendment, #459). |
| [letfn.rs](clojure-analyzer-src-letfn_rs) | 193 | 9 (5 doc) | `letfn`: mutually recursive local functions (issue #465). |
| [lib.rs](clojure-analyzer-src-lib_rs) | 72 | 0 (0 doc) | Semantic analysis and closure conversion for the compilable subset. |
| [loops.rs](clojure-analyzer-src-loops_rs) | 105 | 7 (7 doc) | Imperative loop macros `dotimes` and `while` (issue #349). |
| [named_fn.rs](clojure-analyzer-src-named_fn_rs) | 97 | 2 (2 doc) | Self-reference of a named `fn` (issue #308). |
| [optimizations.rs](clojure-analyzer-src-optimizations_rs) | 390 | 14 (12 doc) | Transient-accumulator auto-optimization: rewrites eligible persistent accumulation loops into transient/`conj!`-based ones (ADR-0009/0010). |
| [prim_values.rs](clojure-analyzer-src-prim_values_rs) | 167 | 7 (7 doc) | Variadic primitives used as first-class values (issue #233). |
| [primitives.rs](clojure-analyzer-src-primitives_rs) | 514 | 6 (3 doc) | Primitive name table and arity checks for the fixed set of backend primitives recognized directly by the analyzer. |
| [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) | 169 | 9 (9 doc) | Protocol interfaces as `extend-type` targets (issue #416). |
| [protocol_interop.rs](clojure-analyzer-src-protocol_interop_rs) | 96 | 4 (4 doc) | Protocol methods called through their generated interface (issue #393). |
| [queries.rs](clojure-analyzer-src-queries_rs) | 51 | 1 (1 doc) | `satisfies?` for native protocols (issue #290). |
| [quote.rs](clojure-analyzer-src-quote_rs) | 84 | 3 (2 doc) | Lowering of `quote` to constant-data construction (issue #214). |
| [record_fields.rs](clojure-analyzer-src-record_fields_rs) | 69 | 3 (3 doc) | Record fields read through interop, `(.field r)` (issue #391). |
| [records.rs](clojure-analyzer-src-records_rs) | 168 | 7 (6 doc) | Inline protocol implementations of `defrecord` (issue #303). |
| [refers.rs](clojure-analyzer-src-refers_rs) | 171 | 8 (6 doc) | `:refer` and `:use` resolution for compiled code (issue #244). |
| [reflection.rs](clojure-analyzer-src-reflection_rs) | 173 | 7 (7 doc) | Namespace reflection in compiled code: `resolve`, `requiring-resolve` and `find-ns` (issues #266 and #281). |
| [regex_dialect.rs](clojure-analyzer-src-regex_dialect_rs) | 237 | 9 (8 doc) | Build-time recognizer for regex literals (ADR-0022 §1, §4 and §8). |
| [reify.rs](clojure-analyzer-src-reify_rs) | 124 | 4 (4 doc) | `reify` of `clojure.lang.IReduceInit` (issue #462). |
| [threading.rs](clojure-analyzer-src-threading_rs) | 53 | 1 (1 doc) | Threading macros for the user-macro stage (issue #379). |
| [top_level.rs](clojure-analyzer-src-top_level_rs) | 753 | 19 (18 doc) | Top-level form recognition: `def`, `defn`, `defrecord`, `defprotocol`, `extend-type`, `defmulti`, and `defmethod`, plus the `analyze`/ `analyze_expanded` entry… |
| [type_names.rs](clojure-analyzer-src-type_names_rs) | 352 | 11 (11 doc) | Native meaning of JVM type names in `extend-type` and `instance?` (#321). |
| [var_objects.rs](clojure-analyzer-src-var_objects_rs) | 158 | 6 (6 doc) | The `var` special form (`#'x`) in compiled code (issue #366). |
