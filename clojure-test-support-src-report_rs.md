# `src/compiler/clojure-test-support/src/report.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [report.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs) · **Language:** Rust · **Lines:** 114 · **Functions:** 3 (1 documented)

## Overview

Versioned JSON/text reports and the human-readable summary line.

## At a glance

- **Defines:** 3 fn, 1 struct
- **Entry points** (public or exported): `human_summary`
- **Used by:** [execution.rs](clojure-test-support-src-execution_rs) (3), [oracle.rs](clojure-test-support-src-oracle_rs) (3), [lib.rs](clojure-test-support-src-lib_rs) (1), [main.rs](clojure-test-support-src-main_rs) (1)
- **Depends on:** [execution.rs](clojure-test-support-src-execution_rs) (5), [lib.rs](clojure-span-src-lib_rs) (1), [manifest.rs](clojure-test-support-src-manifest_rs) (1)
- **Exercised by tests in:** [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) (2), [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) (2)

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

**Used by** (5): `verify` in [execution.rs](clojure-test-support-src-execution_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L135)), `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L46)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L54)), `write_report` in [report.rs](clojure-test-support-src-report_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L50)), `human_summary` in [report.rs](clojure-test-support-src-report_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L98))  
**Calls** (2): [`CaseReport`](clojure-test-support-src-execution_rs), [`Summary`](clojure-test-support-src-execution_rs)  
**Exercised by tests** (1): `report_io_errors_distinguish_json_and_summary_destinations` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L194))  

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

**Used by** (2): `verify` in [execution.rs](clojure-test-support-src-execution_rs) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L181)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L191))  
**Calls** (5): [`len`](clojure-span-src-lib_rs), [`CaseReport`](clojure-test-support-src-execution_rs), [`ResultKind`](clojure-test-support-src-execution_rs), [`Summary`](clojure-test-support-src-execution_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (1): `status_transitions_are_counted` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L491))  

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

**Used by** (2): `verify` in [execution.rs](clojure-test-support-src-execution_rs) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L191)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L201))  
**Calls** (1): [`VerifyReport`](clojure-test-support-src-report_rs)  
**Exercised by tests** (1): `report_io_errors_distinguish_json_and_summary_destinations` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L201))  

### `human_summary`

**fn** · `pub` · [lines 98–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L98-L113)

```rust
pub fn human_summary(report: &VerifyReport) -> String
```

Formats a one-line, stable human summary of a verification report.

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L62))  
**Calls** (1): [`VerifyReport`](clojure-test-support-src-report_rs)  
**Exercised by tests** (1): `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L602](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L602))
