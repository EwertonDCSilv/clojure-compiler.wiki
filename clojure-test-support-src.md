# `src/compiler/clojure-test-support/src/`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Parent:** [src/compiler/clojure-test-support](clojure-test-support) · **Source:** [src/compiler/clojure-test-support/src](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src) · **Files:** 10 · **Functions:** 62 (17 documented)

## Overview

Execution engine and manifest model for the compiler conformance suite.

## Files

| File | Lines | Functions | Summary |
| --- | ---: | ---: | --- |
| [checksum.rs](clojure-test-support-src-checksum_rs) | 152 | 6 (3 doc) | SHA-256 fixture-integrity manifest (checksums.sha256). |
| [comparison.rs](clojure-test-support-src-comparison_rs) | 82 | 4 (1 doc) | Structural comparison of Clojure source forms, ignoring incidental formatting. |
| [execution.rs](clojure-test-support-src-execution_rs) | 710 | 15 (3 doc) | Case execution: process spawning, comparison dispatch, and summarization. |
| [lib.rs](clojure-test-support-src-lib_rs) | 77 | 0 (0 doc) | Execution engine and manifest model for the compiler conformance suite. |
| [main.rs](clojure-test-support-src-main_rs) | 266 | 5 (0 doc) | `clojure-conformance` command-line interface. |
| [manifest.rs](clojure-test-support-src-manifest_rs) | 527 | 12 (6 doc) | Manifest schema, path safety, and case discovery. |
| [oracle.rs](clojure-test-support-src-oracle_rs) | 317 | 3 (1 doc) | Optional Clojure/JVM oracle: checking or refreshing eligible expectations. |
| [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) | 407 | 7 (2 doc) | Measures Clojure 1.12.5 reader coverage against a frozen capability catalog. |
| [report.rs](clojure-test-support-src-report_rs) | 114 | 3 (1 doc) | Versioned JSON/text reports and the human-readable summary line. |
| [workspace.rs](clojure-test-support-src-workspace_rs) | 168 | 7 (0 doc) | Isolated per-case work directories, symlink fixtures, and filesystem snapshots. |
