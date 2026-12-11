# `src/compiler/clojure-test-support/src/execution.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [execution.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs) · **Language:** Rust · **Lines:** 710 · **Functions:** 15 (3 documented)

## Overview

Case execution: process spawning, comparison dispatch, and summarization.

## At a glance

- **Defines:** 2 enum, 15 fn, 4 struct
- **Entry points** (public or exported): `verify`, `normalize_newlines`, `error_category`
- **Used by:** [oracle.rs](clojure-test-support-src-oracle_rs) (13), [report.rs](clojure-test-support-src-report_rs) (5), [lib.rs](clojure-test-support-src-lib_rs) (3), [main.rs](clojure-test-support-src-main_rs) (1)
- **Depends on:** [manifest.rs](clojure-test-support-src-manifest_rs) (14), [lib.rs](clojure-span-src-lib_rs) (3), [report.rs](clojure-test-support-src-report_rs) (3), [workspace.rs](clojure-test-support-src-workspace_rs) (2), [checksum.rs](clojure-test-support-src-checksum_rs) (1), [comparison.rs](clojure-test-support-src-comparison_rs) (1), [lib.rs](clojure-test-support-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) (12), [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) (5), [cli.rs](clojure-test-support-tests-cli_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L23) | struct | `VerifyOptions` | Paths, concurrency, and selection settings for `verify`. |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L46) | enum | `ResultKind` | Interpreted outcome of one conformance case. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L63) | struct | `CaseReport` | Machine-readable result for one case. |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L84) | struct | `Summary` | Aggregate counters for a verification or oracle run. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L108) | struct | `ProcessOutput` | *undocumented* |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L116) | enum | `MatchResult` | *undocumented* |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L135) | fn | `verify` | Executes selected fixtures and writes versioned JSON and text reports. |
| [195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L195) | fn | `execute_case` | *undocumented* |
| [260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L260) | fn | `platform_matches` | *undocumented* |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L267) | fn | `execute_target` | *undocumented* |
| [289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L289) | fn | `execute_reader` | *undocumented* |
| [341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L341) | fn | `execute_build_run` | *undocumented* |
| [459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L459) | fn | `compare_stream` | *undocumented* |
| [501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L501) | fn | `execute_build_error` | *undocumented* |
| [577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L577) | fn | `run_process` | *undocumented* |
| [584](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L584) | fn | `run_process_with_stdin` | *undocumented* |
| [662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L662) | fn | `read_pipe` | *undocumented* |
| [668](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L668) | fn | `output_text` | *undocumented* |
| [676](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L676) | fn | `normalize_newlines` | Converts CRLF and lone carriage returns to line feeds. |
| [680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L680) | fn | `normalize_text` | *undocumented* |
| [690](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L690) | fn | `error_category` | Extracts the stable category used in conformance reports. |

## Items

### `VerifyOptions`

**struct** · `pub` · [lines 23–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L23-L41)

```rust
pub struct VerifyOptions
```

Paths, concurrency, and selection settings for `verify`.

**Calls** (1): [`Filters`](clojure-test-support-src-manifest_rs)  

| Member | Description |
| --- | --- |
| `root` | Root directory containing level directories and [`crate::CHECKSUM_FILE`]. |
| `compiler` | Native compiler executable used for build targets. |
| `report_directory` | Directory that receives JSON and text reports. |
| `jobs` | Worker count in the inclusive range `1..=MAX_JOBS`. |
| `filters` | Case selectors applied before execution. |
| `ir_optimization` | Optional compiler-owned IR profile passed to build targets. |
| `ir_experiment` | Optional candidate bundle forwarded only to native build targets. |

### `ResultKind`

**enum** · `pub` · [lines 46–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L46-L59)

```rust
pub enum ResultKind
```

Interpreted outcome of one conformance case.

**Used by** (6): `CaseReport` in [execution.rs](clojure-test-support-src-execution_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L73)), `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L208)), `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L39)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L84)), `oracle_result` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L238)), `summarize` in [report.rs](clojure-test-support-src-report_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L36))  
**Exercised by tests** (5): `oracle_expected_differences_are_never_blessed` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L98)), `oracle_distinguishes_mismatches_from_unexpected_passes` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L212)), `oracle_timeout_is_a_blocking_case_failure` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L294)), `status_transitions_are_counted` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L485)), `report` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L741](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L741))  

| Member | Description |
| --- | --- |
| `Pass` | Required behavior matched its expectation. |
| `ExpectedFailure` | An `xfail` or declared difference failed as expected. |
| `Pending` | The case is declared but not executable. |
| `Skipped` | The case does not target the current platform. |
| `Fail` | Required behavior did not match its expectation. |
| `UnexpectedPass` | An expected failure passed and should be reviewed for promotion. |

### `CaseReport`

**struct** · `pub` · [lines 63–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L63-L80)

```rust
pub struct CaseReport
```

Machine-readable result for one case.

**Used by** (5): `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L200)), `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L39)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L79)), `VerifyReport` in [report.rs](clojure-test-support-src-report_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L21)), `summarize` in [report.rs](clojure-test-support-src-report_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L24))  
**Calls** (2): [`ResultKind`](clojure-test-support-src-execution_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (1): `report` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L741](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L741))  

| Member | Description |
| --- | --- |
| `id` | Stable case identifier. |
| `level` | Conformance tier copied from the manifest. |
| `area` | Feature area copied from the manifest. |
| `status` | Declared lifecycle status. |
| `result` | Outcome after applying status semantics. |
| `duration_ms` | Wall-clock case duration in milliseconds. |
| `message` | Concise comparison or execution explanation. |
| `error_category` | Stable diagnostic category when one can be extracted. |

### `Summary`

**struct** · `pub` · [lines 84–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L84-L105)

```rust
pub struct Summary
```

Aggregate counters for a verification or oracle run.

**Used by** (3): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L39)), `VerifyReport` in [report.rs](clojure-test-support-src-report_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L19)), `summarize` in [report.rs](clojure-test-support-src-report_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L24))  
**Exercised by tests** (1): `report_io_errors_distinguish_json_and_summary_destinations` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L198))  

| Member | Description |
| --- | --- |
| `total` | Number of selected cases. |
| `active` | Number of selected active cases. |
| `xfail` | Number of selected expected-failure cases. |
| `pending` | Number of selected pending cases. |
| `passed` | Number of passing cases. |
| `expected_failures` | Number of failures matching an `xfail` or expected difference. |
| `skipped` | Number of cases excluded by their platform allowlist. |
| `failed` | Number of required cases that failed. |
| `unexpected_passes` | Number of expected failures that now pass. |
| `duration_ms` | Wall-clock duration of the complete run in milliseconds. |

### `ProcessOutput`

**struct** · `pub(crate)` · [lines 108–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L108-L113)

```rust
pub(crate) struct ProcessOutput
```

*undocumented.*

**Used by** (2): `run_process` in [execution.rs](clojure-test-support-src-execution_rs) ([L580](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L580)), `run_process_with_stdin` in [execution.rs](clojure-test-support-src-execution_rs) ([L588](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L588))  

| Member | Description |
| --- | --- |
| `status` | — |
| `stdout` | — |
| `stderr` | — |
| `timed_out` | — |

### `MatchResult`

**enum** · `pub(crate)` · [lines 116–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L116-L119)

```rust
pub(crate) enum MatchResult
```

*undocumented.*

**Used by** (5): `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L232)), `execute_target` in [execution.rs](clojure-test-support-src-execution_rs) ([L272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L272)), `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L289)), `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L347)), `execute_build_error` in [execution.rs](clojure-test-support-src-execution_rs) ([L507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L507))  

| Member | Description |
| --- | --- |
| `Match` | — |
| `Mismatch` | — |

### `verify`

**fn** · `pub` · [lines 135–193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L135-L193)

```rust
pub fn verify(options: &VerifyOptions) -> Result<VerifyReport, String>
```

Executes selected fixtures and writes versioned JSON and text reports.

The checksum and every manifest are validated before worker threads start.
Each executable case runs in an isolated temporary directory. Reports are
sorted by identifier, so worker scheduling cannot affect serialized output.

An `xfail` that passes is reported as `ResultKind::UnexpectedPass` and
makes `VerifyReport::success` false; callers must promote it explicitly.

#### Errors

Returns an error for invalid options, checksum or fixture failures, process
setup failures, and report I/O errors. A compiler or expectation mismatch is
represented in the returned report instead.

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L51))  
**Calls** (8): [`verify_checksums`](clojure-test-support-src-checksum_rs), [`execute_case`](clojure-test-support-src-execution_rs), [`MAX_JOBS`](clojure-test-support-src-lib_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`matches`](clojure-test-support-src-manifest_rs), [`VerifyReport`](clojure-test-support-src-report_rs), [`summarize`](clojure-test-support-src-report_rs), [`write_report`](clojure-test-support-src-report_rs)  
**Exercised by tests** (7): `verify_reports_an_empty_selection_without_compiler_work` in [cli.rs](clojure-test-support-tests-cli_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/cli.rs#L147)), `verification_rejects_invalid_worker_counts_and_missing_compilers` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L277)), `build_run_applies_stdin_args_env_exit_and_filesystem_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L445)), `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L574](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L574)), `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L638](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L638)), `xfail_that_passes_fails_the_suite` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L672](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L672)), `build_run_passes_each_source_root_to_the_compiler` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L814](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L814))  

### `execute_case`

**fn** · `pub(crate)` · [lines 195–258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L195-L258)

```rust
pub(crate) fn execute_case(
    case: &Case,
    compiler: &Path,
    ir_optimization: Option<&str>,
    ir_experiment: Option<&str>,
) -> CaseReport
```

*undocumented.*

**Used by** (1): `verify` in [execution.rs](clojure-test-support-src-execution_rs) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L170))  
**Calls** (7): [`CaseReport`](clojure-test-support-src-execution_rs), [`MatchResult`](clojure-test-support-src-execution_rs), [`ResultKind`](clojure-test-support-src-execution_rs), [`execute_target`](clojure-test-support-src-execution_rs), [`platform_matches`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs)  

### `platform_matches`

**fn** · `pub(crate)` · [lines 260–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L260-L265)

```rust
pub(crate) fn platform_matches(platforms: &[String]) -> bool
```

*undocumented.*

**Used by** (2): `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L214)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L78))  

### `execute_target`

**fn** · `pub(crate)` · [lines 267–287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L267-L287)

```rust
pub(crate) fn execute_target(
    case: &Case,
    compiler: &Path,
    ir_optimization: Option<&str>,
    ir_experiment: Option<&str>,
) -> MatchResult
```

*undocumented.*

**Used by** (1): `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L230))  
**Calls** (6): [`MatchResult`](clojure-test-support-src-execution_rs), [`execute_build_error`](clojure-test-support-src-execution_rs), [`execute_build_run`](clojure-test-support-src-execution_rs), [`execute_reader`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs)  

### `execute_reader`

**fn** · `pub(crate)` · [lines 289–339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L289-L339)

```rust
pub(crate) fn execute_reader(case: &Case, compiler: &Path, timeout: Duration) -> MatchResult
```

*undocumented.*

**Used by** (1): `execute_target` in [execution.rs](clojure-test-support-src-execution_rs) ([L275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L275))  
**Calls** (8): [`structurally_equal`](clojure-test-support-src-comparison_rs), [`MatchResult`](clojure-test-support-src-execution_rs), [`error_category`](clojure-test-support-src-execution_rs), [`normalize_newlines`](clojure-test-support-src-execution_rs), [`normalize_text`](clojure-test-support-src-execution_rs), [`output_text`](clojure-test-support-src-execution_rs), [`run_process`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs)  

### `execute_build_run`

**fn** · `pub(crate)` · [lines 341–457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L341-L457)

```rust
pub(crate) fn execute_build_run(
    case: &Case,
    compiler: &Path,
    timeout: Duration,
    ir_optimization: Option<&str>,
    ir_experiment: Option<&str>,
) -> MatchResult
```

*undocumented.*

**Used by** (1): `execute_target` in [execution.rs](clojure-test-support-src-execution_rs) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L277))  
**Calls** (11): [`MatchResult`](clojure-test-support-src-execution_rs), [`compare_stream`](clojure-test-support-src-execution_rs), [`error_category`](clojure-test-support-src-execution_rs), [`normalize_text`](clojure-test-support-src-execution_rs), [`output_text`](clojure-test-support-src-execution_rs), [`run_process`](clojure-test-support-src-execution_rs), [`run_process_with_stdin`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs), [`safe_join`](clojure-test-support-src-manifest_rs), [`compare_work_directory`](clojure-test-support-src-workspace_rs), [`prepare_work_directory`](clojure-test-support-src-workspace_rs)  

### `compare_stream`

**fn** · `pub(crate)` · [lines 459–499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L459-L499)

```rust
pub(crate) fn compare_stream(
    case: &Case,
    label: &str,
    text_name: &str,
    binary_name: &str,
    actual: &[u8],
    required: bool,
) -> Result<(), String>
```

*undocumented.*

**Used by** (2): `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L432)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L153))  
**Calls** (3): [`len`](clojure-span-src-lib_rs), [`normalize_newlines`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (1): `compares_binary_stream_expectations` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L173))  

### `execute_build_error`

**fn** · `pub(crate)` · [lines 501–575](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L501-L575)

```rust
pub(crate) fn execute_build_error(
    case: &Case,
    compiler: &Path,
    timeout: Duration,
    ir_optimization: Option<&str>,
    ir_experiment: Option<&str>,
) -> MatchResult
```

*undocumented.*

**Used by** (1): `execute_target` in [execution.rs](clojure-test-support-src-execution_rs) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L280))  
**Calls** (7): [`map`](clojure-span-src-lib_rs), [`MatchResult`](clojure-test-support-src-execution_rs), [`error_category`](clojure-test-support-src-execution_rs), [`normalize_text`](clojure-test-support-src-execution_rs), [`output_text`](clojure-test-support-src-execution_rs), [`run_process`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs)  

### `run_process`

**fn** · `pub(crate)` · [lines 577–582](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L577-L582)

```rust
pub(crate) fn run_process(
    command: &mut Command,
    timeout: Duration,
) -> Result<ProcessOutput, String>
```

*undocumented.*

**Used by** (4): `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L293)), `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L370)), `execute_build_error` in [execution.rs](clojure-test-support-src-execution_rs) ([L530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L530)), `verify_oracle_version` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L213))  
**Calls** (2): [`ProcessOutput`](clojure-test-support-src-execution_rs), [`run_process_with_stdin`](clojure-test-support-src-execution_rs)  
**Exercised by tests** (1): `process_timeout_is_enforced` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L399))  

### `run_process_with_stdin`

**fn** · `pub(crate)` · [lines 584–660](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L584-L660)

```rust
pub(crate) fn run_process_with_stdin(
    command: &mut Command,
    timeout: Duration,
    stdin: Option<&[u8]>,
) -> Result<ProcessOutput, String>
```

*undocumented.*

**Used by** (3): `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L409)), `run_process` in [execution.rs](clojure-test-support-src-execution_rs) ([L581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L581)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L135))  
**Calls** (2): [`ProcessOutput`](clojure-test-support-src-execution_rs), [`read_pipe`](clojure-test-support-src-execution_rs)  

### `read_pipe`

**fn** · `pub(crate)` · [lines 662–666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L662-L666)

```rust
pub(crate) fn read_pipe(mut pipe: impl Read) -> io::Result<Vec<u8>>
```

*undocumented.*

**Used by** (1): `run_process_with_stdin` in [execution.rs](clojure-test-support-src-execution_rs) ([L622](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L622))  

### `output_text`

**fn** · `pub(crate)` · [lines 668–670](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L668-L670)

```rust
pub(crate) fn output_text(bytes: &[u8]) -> String
```

*undocumented.*

**Used by** (5): `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L303)), `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L380)), `execute_build_error` in [execution.rs](clojure-test-support-src-execution_rs) ([L554](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L554)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L147)), `verify_oracle_version` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L218))  

### `normalize_newlines`

**fn** · `pub` · [lines 676–678](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L676-L678)

```rust
pub fn normalize_newlines(text: &str) -> String
```

Converts CRLF and lone carriage returns to line feeds.

This is the only platform-dependent normalization applied before textual
fixture comparison.

**Used by** (5): `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L332)), `compare_stream` in [execution.rs](clojure-test-support-src-execution_rs) ([L491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L491)), `normalize_text` in [execution.rs](clojure-test-support-src-execution_rs) ([L681](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L681)), `verify_oracle_version` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L221)), `oracle_result` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L258))  
**Exercised by tests** (1): `normalizes_newline_styles` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L345))  

### `normalize_text`

**fn** · `pub(crate)` · [lines 680–684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L680-L684)

```rust
pub(crate) fn normalize_text(text: &str, case: &Case) -> String
```

*undocumented.*

**Used by** (4): `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L305)), `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L382)), `execute_build_error` in [execution.rs](clojure-test-support-src-execution_rs) ([L555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L555)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L150))  
**Calls** (2): [`normalize_newlines`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs)  

### `error_category`

**fn** · `pub` · [lines 690–709](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L690-L709)

```rust
pub fn error_category(stderr: &str) -> Option<String>
```

Extracts the stable category used in conformance reports.

Timeout text has precedence, followed by the first ``Edddd`` compiler
diagnostic code. Other non-empty output is classified as `runtime-error`.

**Used by** (4): `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L306)), `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L383](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L383)), `execute_build_error` in [execution.rs](clojure-test-support-src-execution_rs) ([L564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L564)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L151))  
**Calls** (1): [`len`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `identifies_diagnostic_and_timeout_categories` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L356))
