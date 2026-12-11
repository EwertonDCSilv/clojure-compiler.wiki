# `src/compiler/clojure-test-support/src/report.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [report.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs) · **Language:** Rust · **Lines:** 114 · **Functions:** 3 (1 documented)

## Overview

Versioned JSON/text reports and the human-readable summary line.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L11) | struct | `VerifyReport` | Versioned report emitted by verification and oracle operations. |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L24) | fn | `summarize` | *undocumented* |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L47) | fn | `write_report` | *undocumented* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L98) | fn | `human_summary` | Formats a one-line, stable human summary of a verification report. |

## Items

### `VerifyReport`

**struct** · `pub` · [lines 11–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L11-L22)

```rust
pub struct VerifyReport
```

Versioned report emitted by verification and oracle operations.

| Member | Description |
| --- | --- |
| `schema_version` | Report-schema revision for downstream consumers. |
| `checksum` | SHA-256 digest of the committed checksum manifest. |
| `success` | Whether there are zero failures and zero unexpected passes. |
| `summary` | Aggregate counters and duration. |
| `cases` | Per-case results sorted by case identifier. |

### `summarize`

**fn** · `pub(crate)` · [lines 24–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L24-L45)

```rust
pub(crate) fn summarize(cases: &[CaseReport]) -> Summary
```

*undocumented.*

### `write_report`

**fn** · `pub(crate)` · [lines 47–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L47-L95)

```rust
pub(crate) fn write_report(
    report_directory: &Path,
    stem: &str,
    report: &VerifyReport,
) -> Result<(), String>
```

*undocumented.*

### `human_summary`

**fn** · `pub` · [lines 98–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L98-L113)

```rust
pub fn human_summary(report: &VerifyReport) -> String
```

Formats a one-line, stable human summary of a verification report.
