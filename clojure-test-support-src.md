# `src/compiler/clojure-test-support/src/`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Parent:** [src/compiler/clojure-test-support](clojure-test-support) · **Source:** [src/compiler/clojure-test-support/src](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src) · **Files:** 10 · **Functions:** 62 (62 documented)

## Overview

Execution engine and manifest model for the compiler conformance suite.

## Files

| File | Lines | Functions | Summary |
| --- | ---: | ---: | --- |
| [checksum.rs](clojure-test-support-src-checksum_rs) | 167 | 6 (6 doc) | SHA-256 fixture-integrity manifest (checksums.sha256). |
| [comparison.rs](clojure-test-support-src-comparison_rs) | 93 | 4 (4 doc) | Structural comparison of Clojure source forms, ignoring incidental formatting. |
| [execution.rs](clojure-test-support-src-execution_rs) | 763 | 15 (15 doc) | Case execution: process spawning, comparison dispatch, and summarization. |
| [lib.rs](clojure-test-support-src-lib_rs) | 77 | 0 (0 doc) | Execution engine and manifest model for the compiler conformance suite. |
| [main.rs](clojure-test-support-src-main_rs) | 291 | 5 (5 doc) | `clojure-conformance` command-line interface. |
| [manifest.rs](clojure-test-support-src-manifest_rs) | 559 | 12 (12 doc) | Manifest schema, path safety, and case discovery. |
| [oracle.rs](clojure-test-support-src-oracle_rs) | 332 | 3 (3 doc) | Optional Clojure/JVM oracle: checking or refreshing eligible expectations. |
| [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) | 428 | 7 (7 doc) | Measures Clojure 1.12.5 reader coverage against a frozen capability catalog. |
| [report.rs](clojure-test-support-src-report_rs) | 121 | 3 (3 doc) | Versioned JSON/text reports and the human-readable summary line. |
| [workspace.rs](clojure-test-support-src-workspace_rs) | 215 | 7 (7 doc) | Isolated per-case work directories, symlink fixtures, and filesystem snapshots. |
