# `src/compiler/clojure-codegen/src/`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Parent:** [src/compiler/clojure-codegen](clojure-codegen) · **Source:** [src/compiler/clojure-codegen/src](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src) · **Files:** 23 · **Functions:** 159 (159 documented)

## Overview

Native object generation from an analyzed compiler program.

## Folders

| Folder | Files | Functions | Documented |
| --- | ---: | ---: | ---: |
| [ir_adapter/](clojure-codegen-src-ir_adapter) | 4 | 18 | 18 |
| [runtime_calls/](clojure-codegen-src-runtime_calls) | 3 | 8 | 8 |

## Files

| File | Lines | Functions | Summary |
| --- | ---: | ---: | --- |
| [constants.rs](clojure-codegen-src-constants_rs) | 262 | 9 (9 doc) | ABI tag constants shared with the C runtime, and collection of the literal string/keyword constants a program references (materialized as local object data by… |
| [diagnostics.rs](clojure-codegen-src-diagnostics_rs) | 16 | 2 (2 doc) | Single-diagnostic construction helpers for backend errors, all reported under the stable `E0120` code shared by every codegen-stage failure. |
| [function_constants.rs](clojure-codegen-src-function_constants_rs) | 73 | 4 (4 doc) | Function values kept in the constant cache (#480). |
| [gc_frame.rs](clojure-codegen-src-gc_frame_rs) | 31 | 2 (2 doc) | Pure policy for selecting and emitting generated shadow-stack frames. |
| [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) | 94 | 1 (1 doc) | Analyzer-AST adapter for the optional compiler-owned optimization IR. |
| [jvm_bridge.rs](clojure-codegen-src-jvm_bridge_rs) | 14 | 0 (0 doc) | Sources of the generic JVM bridge (ADR-0024 amendment, #459). |
| [lib.rs](clojure-codegen-src-lib_rs) | 3211 | 94 (94 doc) | Native object generation from an analyzed compiler program. |
| [options.rs](clojure-codegen-src-options_rs) | 123 | 3 (3 doc) | Backend option types: Cranelift optimization level, the optional compiler-owned IR pipeline selection, and the not-yet-admitted IR experiment bundle. |
| [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) | 646 | 1 (1 doc) | Cranelift import declarations for the C runtime ABI: one `Runtime` field per `cljn_*` entry point, declared once per compiled object by `declare_runtime`. |
| [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) | 105 | 2 (2 doc) | Direct runtime calls for HTTP, transient, string-split, runtime-query, mutable-reference, string-builder, host-object, regex and print-hook primitives, binary… |
| [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) | 85 | 4 (4 doc) | Inline shadow-stack frame entry, exit and `argv` addressing (#473). |
| [stats.rs](clojure-codegen-src-stats_rs) | 70 | 1 (1 doc) | Deterministic structural lowering metrics, returned alongside the object bytes by `crate::compile_object_with_options_and_stats`. |
| [strings.rs](clojure-codegen-src-strings_rs) | 35 | 1 (1 doc) | Lowering of the internal string operations behind `clojure.string` (issue #230). |
| [symbols.rs](clojure-codegen-src-symbols_rs) | 115 | 5 (5 doc) | Lowering of keyword/symbol constants and the symbol primitives (issue #214). |
| [value.rs](clojure-codegen-src-value_rs) | 135 | 3 (3 doc) | Static value classification used by `FnGen` to elide GC roots at allocation safepoints and to fast-path primitives whose result never needs boxing. |
| [vector_literal.rs](clojure-codegen-src-vector_literal_rs) | 43 | 1 (1 doc) | Batch construction of short dynamic vector literals (#654). |
