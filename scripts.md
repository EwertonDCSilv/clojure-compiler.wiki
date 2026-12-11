# `scripts/`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Parent:** [Code Reference](Code-Reference) · **Source:** [scripts](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts) · **Files:** 37 · **Functions:** 256 (256 documented)

## Folders

| Folder | Files | Functions | Documented |
| --- | ---: | ---: | ---: |
| [wiki_reference/](scripts-wiki_reference) | 8 | 112 | 112 |

## Files

| File | Lines | Functions | Summary |
| --- | ---: | ---: | --- |
| [aggregate-benchmark-runs.sh](scripts-aggregate-benchmark-runs_sh) | 140 | 0 (0 doc) | Aggregate ten compatible benchmark CSVs into per-case medians. |
| [analyze-osaca-v2.sh](scripts-analyze-osaca-v2_sh) | 586 | 10 (10 doc) | — |
| [analyze-osaca.sh](scripts-analyze-osaca_sh) | 583 | 10 (10 doc) | — |
| [asm-patterns.py](scripts-asm-patterns_py) | 161 | 9 (9 doc) | Count code-generation patterns in the compiled Clojure functions of native binaries. |
| [check-agent-story-points.sh](scripts-check-agent-story-points_sh) | 191 | 1 (1 doc) | Block feature implementation when its Roadmap issue is too large or unestimated. |
| [check-docs.sh](scripts-check-docs_sh) | 163 | 0 (0 doc) | — |
| [check-file-hygiene.sh](scripts-check-file-hygiene_sh) | 107 | 3 (3 doc) | Check maintained text files without rewriting staged content. |
| [check-rust-file-size.sh](scripts-check-rust-file-size_sh) | 48 | 0 (0 doc) | Enforces gradual Rust source-file size limits and grandfathered baselines. |
| [conformance.sh](scripts-conformance_sh) | 26 | 0 (0 doc) | — |
| [coverage-report.sh](scripts-coverage-report_sh) | 148 | 5 (5 doc) | Produces and validates deterministic coverage reports from cargo-llvm-cov JSON. |
| [coverage.sh](scripts-coverage_sh) | 54 | 0 (0 doc) | — |
| [fuzz-http.sh](scripts-fuzz-http_sh) | 35 | 0 (0 doc) | libFuzzer harness for the strict HTTP request parser (ADR-0013 Gate 4). |
| [fuzz-runtime-reader.sh](scripts-fuzz-runtime-reader_sh) | 39 | 0 (0 doc) | libFuzzer harness for the runtime EDN reader behind read-string (#89). |
| [install-clj-kondo.sh](scripts-install-clj-kondo_sh) | 49 | 0 (0 doc) | — |
| [install-git-hooks.sh](scripts-install-git-hooks_sh) | 36 | 0 (0 doc) | Point this checkout at the repository-owned Git hooks without copying files. |
| [lint-c.sh](scripts-lint-c_sh) | 44 | 0 (0 doc) | Compile every maintained C entry point in syntax-only mode with strict warnings. |
| [lint-clojure.sh](scripts-lint-clojure_sh) | 68 | 1 (1 doc) | — |
| [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) | 429 | 19 (19 doc) | Verify and measure the pinned Pedestal corpus without resolving dependencies. |
| [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) | 120 | 5 (5 doc) | Reads an already-resolved local basis and namespace declarations without loading upstream code. |
| [pre-commit.sh](scripts-pre-commit_sh) | 190 | 2 (2 doc) | Orchestrate repository checks based on the files staged for commit. |
| [pre-release-check.py](scripts-pre-release-check_py) | 1238 | 78 (78 doc) | Pre-release gate: run every test and benchmark, judge them against production, publish. |
| [publish-container.sh](scripts-publish-container_sh) | 83 | 0 (0 doc) | Publish tested master/tag images without replacing immutable image references. |
| [reader-resolution-export.clj](scripts-reader-resolution-export_clj) | 12 | 0 (0 doc) | — |
| [refresh-benchmark-page.sh](scripts-refresh-benchmark-page_sh) | 62 | 0 (0 doc) | Run tests, comparative benchmarks, and the deterministic Pages refresh sequence. |
| [refresh-http-benchmark-page.sh](scripts-refresh-http-benchmark-page_sh) | 92 | 0 (0 doc) | Measure the Protobuf HTTP server Native × JVM and refresh its published results, SVG charts and project-page data (#353, epic #333). |
| [render-benchmark-page-data.sh](scripts-render-benchmark-page-data_sh) | 101 | 1 (1 doc) | Render the benchmark values consumed by docs/index.html from comparison CSVs. |
| [test-container.sh](scripts-test-container_sh) | 44 | 0 (0 doc) | Exercise the installed compiler image offline, including mounted output ownership. |
| [test-jvm-bridge.sh](scripts-test-jvm-bridge_sh) | 36 | 0 (0 doc) | Opt-in gate of the generic JVM bridge (ADR-0024, #459). |
| [test-runtime-c.sh](scripts-test-runtime-c_sh) | 18 | 0 (0 doc) | — |
