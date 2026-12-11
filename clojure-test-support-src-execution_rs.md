# `src/compiler/clojure-test-support/src/execution.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [execution.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs) · **Language:** Rust · **Lines:** 763 · **Functions:** 15 (15 documented)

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
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L23) | struct | `VerifyOptions` | Paths, concurrency, and selection settings for `verify`. |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L46) | enum | `ResultKind` | Interpreted outcome of one conformance case. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L63) | struct | `CaseReport` | Machine-readable result for one case. |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L84) | struct | `Summary` | Aggregate counters for a verification or oracle run. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L109) | struct | `ProcessOutput` | Captured result of a child process run with a timeout. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L122) | enum | `MatchResult` | Outcome of comparing one execution with its fixture contract. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L143) | fn | `verify` | Executes selected fixtures and writes versioned JSON and text reports. |
| [209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L209) | fn | `execute_case` | Runs one case and classifies the result against its status. |
| [276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L276) | fn | `platform_matches` | Whether the case may run on this host: `platforms` is empty or names the current OS. |
| [284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L284) | fn | `execute_target` | Dispatches the case to the runner of its target, with the manifest timeout. |
| [308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L308) | fn | `execute_reader` | Runs `clojure-native read input.clj` and compares its output structurally with `expected.edn`. |
| [365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L365) | fn | `execute_build_run` | Builds `input.clj`, runs the executable in a prepared work directory and checks the whole process contract. |
| [492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L492) | fn | `compare_stream` | Compares one output stream with its expected file. |
| [536](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L536) | fn | `execute_build_error` | Builds `input.clj`, which must fail, and checks that the normalized compiler stderr contains every non-empty line of `expected.stderr`. |
| [613](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L613) | fn | `run_process` | Runs `command` with closed stdin; see `run_process_with_stdin`. |
| [629](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L629) | fn | `run_process_with_stdin` | Runs `command`, feeding `stdin` when given, and kills it at `timeout`. |
| [712](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L712) | fn | `read_pipe` | Reads `pipe` to its end. |
| [719](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L719) | fn | `output_text` | Process output as text, replacing invalid UTF-8. |
| [727](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L727) | fn | `normalize_newlines` | Converts CRLF and lone carriage returns to line feeds. |
| [733](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L733) | fn | `normalize_text` | Normalizes newlines, replaces the case directory with `<case>` and uses `/` as path separator, so diagnostics compare across hosts. |
| [743](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L743) | fn | `error_category` | Extracts the stable category used in conformance reports. |

## Items

### `VerifyOptions`

**struct** · `pub` · [lines 23–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L23-L41)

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

**enum** · `pub` · [lines 46–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L46-L59)

```rust
pub enum ResultKind
```

Interpreted outcome of one conformance case.

**Used by** (6): `CaseReport` in [execution.rs](clojure-test-support-src-execution_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L73)), `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L222)), `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L39)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L84)), `oracle_result` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L253)), `summarize` in [report.rs](clojure-test-support-src-report_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/report.rs#L37))  
**Exercised by tests** (5): `oracle_expected_differences_are_never_blessed` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L98)), `oracle_distinguishes_mismatches_from_unexpected_passes` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L212)), `oracle_timeout_is_a_blocking_case_failure` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L294)), `status_transitions_are_counted` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L491)), `report` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L748](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L748))  

| Member | Description |
| --- | --- |
| `Pass` | Required behavior matched its expectation. |
| `ExpectedFailure` | An `xfail` or declared difference failed as expected. |
| `Pending` | The case is declared but not executable. |
| `Skipped` | The case does not target the current platform. |
| `Fail` | Required behavior did not match its expectation. |
| `UnexpectedPass` | An expected failure passed and should be reviewed for promotion. |

### `CaseReport`

**struct** · `pub` · [lines 63–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L63-L80)

```rust
pub struct CaseReport
```

Machine-readable result for one case.

**Used by** (5): `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L214)), `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L39)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L79)), `VerifyReport` in [report.rs](clojure-test-support-src-report_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/report.rs#L21)), `summarize` in [report.rs](clojure-test-support-src-report_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/report.rs#L25))  
**Calls** (2): [`ResultKind`](clojure-test-support-src-execution_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (1): `report` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L748](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L748))  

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

**struct** · `pub` · [lines 84–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L84-L105)

```rust
pub struct Summary
```

Aggregate counters for a verification or oracle run.

**Used by** (3): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L39)), `VerifyReport` in [report.rs](clojure-test-support-src-report_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/report.rs#L19)), `summarize` in [report.rs](clojure-test-support-src-report_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/report.rs#L25))  
**Exercised by tests** (1): `report_io_errors_distinguish_json_and_summary_destinations` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L198))  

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

**struct** · `pub(crate)` · [lines 109–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L109-L118)

```rust
pub(crate) struct ProcessOutput
```

Captured result of a child process run with a timeout.

**Used by** (2): `run_process` in [execution.rs](clojure-test-support-src-execution_rs) ([L616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L616)), `run_process_with_stdin` in [execution.rs](clojure-test-support-src-execution_rs) ([L633](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L633))  

| Member | Description |
| --- | --- |
| `status` | Exit status; after a timeout, the status of the killed process. |
| `stdout` | Complete standard output. |
| `stderr` | Complete standard error. |
| `timed_out` | Whether the process was killed at the timeout. |

### `MatchResult`

**enum** · `pub(crate)` · [lines 122–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L122-L127)

```rust
pub(crate) enum MatchResult
```

Outcome of comparing one execution with its fixture contract.

**Used by** (5): `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L246)), `execute_target` in [execution.rs](clojure-test-support-src-execution_rs) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L289)), `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L308)), `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L371)), `execute_build_error` in [execution.rs](clojure-test-support-src-execution_rs) ([L542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L542))  

| Member | Description |
| --- | --- |
| `Match` | The contract holds; the text describes what matched. |
| `Mismatch` | The contract does not hold: the explanation and the report's error category. |

### `verify`

**fn** · `pub` · [lines 143–201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L143-L201)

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

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L61))  
**Calls** (8): [`verify_checksums`](clojure-test-support-src-checksum_rs), [`execute_case`](clojure-test-support-src-execution_rs), [`MAX_JOBS`](clojure-test-support-src-lib_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`matches`](clojure-test-support-src-manifest_rs), [`VerifyReport`](clojure-test-support-src-report_rs), [`summarize`](clojure-test-support-src-report_rs), [`write_report`](clojure-test-support-src-report_rs)  
**Exercised by tests** (7): `verify_reports_an_empty_selection_without_compiler_work` in [cli.rs](clojure-test-support-tests-cli_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/cli.rs#L147)), `verification_rejects_invalid_worker_counts_and_missing_compilers` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L277)), `build_run_applies_stdin_args_env_exit_and_filesystem_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L451)), `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L580](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L580)), `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L644)), `xfail_that_passes_fails_the_suite` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L678](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L678)), `build_run_passes_each_source_root_to_the_compiler` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L821](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L821))  

### `execute_case`

**fn** · `pub(crate)` · [lines 209–272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L209-L272)

```rust
pub(crate) fn execute_case(
    case: &Case,
    compiler: &Path,
    ir_optimization: Option<&str>,
    ir_experiment: Option<&str>,
) -> CaseReport
```

Runs one case and classifies the result against its status.

Pending cases and cases for other platforms are reported without running.
An active case passes on a match; an xfail case reports an unexpected pass on
a match and an expected failure otherwise. The optional IR profile and
experiment are passed to every build.

**Used by** (1): `verify` in [execution.rs](clojure-test-support-src-execution_rs) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L178))  
**Calls** (7): [`CaseReport`](clojure-test-support-src-execution_rs), [`MatchResult`](clojure-test-support-src-execution_rs), [`ResultKind`](clojure-test-support-src-execution_rs), [`execute_target`](clojure-test-support-src-execution_rs), [`platform_matches`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs)  

### `platform_matches`

**fn** · `pub(crate)` · [lines 276–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L276-L281)

```rust
pub(crate) fn platform_matches(platforms: &[String]) -> bool
```

Whether the case may run on this host: `platforms` is empty or names the
current OS.

**Used by** (2): `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L228)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L78))  

### `execute_target`

**fn** · `pub(crate)` · [lines 284–304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L284-L304)

```rust
pub(crate) fn execute_target(
    case: &Case,
    compiler: &Path,
    ir_optimization: Option<&str>,
    ir_experiment: Option<&str>,
) -> MatchResult
```

Dispatches the case to the runner of its target, with the manifest timeout.

**Used by** (1): `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L244))  
**Calls** (6): [`MatchResult`](clojure-test-support-src-execution_rs), [`execute_build_error`](clojure-test-support-src-execution_rs), [`execute_build_run`](clojure-test-support-src-execution_rs), [`execute_reader`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs)  

### `execute_reader`

**fn** · `pub(crate)` · [lines 308–358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L308-L358)

```rust
pub(crate) fn execute_reader(case: &Case, compiler: &Path, timeout: Duration) -> MatchResult
```

Runs `clojure-native read input.clj` and compares its output structurally
with `expected.edn`.

**Used by** (1): `execute_target` in [execution.rs](clojure-test-support-src-execution_rs) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L292))  
**Calls** (8): [`structurally_equal`](clojure-test-support-src-comparison_rs), [`MatchResult`](clojure-test-support-src-execution_rs), [`error_category`](clojure-test-support-src-execution_rs), [`normalize_newlines`](clojure-test-support-src-execution_rs), [`normalize_text`](clojure-test-support-src-execution_rs), [`output_text`](clojure-test-support-src-execution_rs), [`run_process`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs)  

### `execute_build_run`

**fn** · `pub(crate)` · [lines 365–481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L365-L481)

```rust
pub(crate) fn execute_build_run(
    case: &Case,
    compiler: &Path,
    timeout: Duration,
    ir_optimization: Option<&str>,
    ir_experiment: Option<&str>,
) -> MatchResult
```

Builds `input.clj`, runs the executable in a prepared work directory and
checks the whole process contract.

The contract is the exit status, stdout, stderr and the final work directory.
Build failures, timeouts and fixture errors carry their own error category.

**Used by** (1): `execute_target` in [execution.rs](clojure-test-support-src-execution_rs) ([L294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L294))  
**Calls** (11): [`MatchResult`](clojure-test-support-src-execution_rs), [`compare_stream`](clojure-test-support-src-execution_rs), [`error_category`](clojure-test-support-src-execution_rs), [`normalize_text`](clojure-test-support-src-execution_rs), [`output_text`](clojure-test-support-src-execution_rs), [`run_process`](clojure-test-support-src-execution_rs), [`run_process_with_stdin`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs), [`safe_join`](clojure-test-support-src-manifest_rs), [`compare_work_directory`](clojure-test-support-src-workspace_rs), [`prepare_work_directory`](clojure-test-support-src-workspace_rs)  

### `compare_stream`

**fn** · `pub(crate)` · [lines 492–532](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L492-L532)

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

Compares one output stream with its expected file.

A `binary_name` file is compared byte for byte; otherwise `text_name` is
compared as UTF-8 after newline normalization. When `required` is false, a
missing text file accepts empty output.

#### Errors

Returns a message describing the mismatch or the unreadable file.

**Used by** (2): `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L456)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L153))  
**Calls** (3): [`len`](clojure-span-src-lib_rs), [`normalize_newlines`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (1): `compares_binary_stream_expectations` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L179))  

### `execute_build_error`

**fn** · `pub(crate)` · [lines 536–610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L536-L610)

```rust
pub(crate) fn execute_build_error(
    case: &Case,
    compiler: &Path,
    timeout: Duration,
    ir_optimization: Option<&str>,
    ir_experiment: Option<&str>,
) -> MatchResult
```

Builds `input.clj`, which must fail, and checks that the normalized compiler
stderr contains every non-empty line of `expected.stderr`.

**Used by** (1): `execute_target` in [execution.rs](clojure-test-support-src-execution_rs) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L297))  
**Calls** (7): [`map`](clojure-span-src-lib_rs), [`MatchResult`](clojure-test-support-src-execution_rs), [`error_category`](clojure-test-support-src-execution_rs), [`normalize_text`](clojure-test-support-src-execution_rs), [`output_text`](clojure-test-support-src-execution_rs), [`run_process`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs)  

### `run_process`

**fn** · `pub(crate)` · [lines 613–618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L613-L618)

```rust
pub(crate) fn run_process(
    command: &mut Command,
    timeout: Duration,
) -> Result<ProcessOutput, String>
```

Runs `command` with closed stdin; see `run_process_with_stdin`.

**Used by** (4): `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L312)), `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L394)), `execute_build_error` in [execution.rs](clojure-test-support-src-execution_rs) ([L565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L565)), `verify_oracle_version` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L219))  
**Calls** (2): [`ProcessOutput`](clojure-test-support-src-execution_rs), [`run_process_with_stdin`](clojure-test-support-src-execution_rs)  
**Exercised by tests** (1): `process_timeout_is_enforced` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L405))  

### `run_process_with_stdin`

**fn** · `pub(crate)` · [lines 629–705](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L629-L705)

```rust
pub(crate) fn run_process_with_stdin(
    command: &mut Command,
    timeout: Duration,
    stdin: Option<&[u8]>,
) -> Result<ProcessOutput, String>
```

Runs `command`, feeding `stdin` when given, and kills it at `timeout`.

Stdout and stderr are drained on their own threads, so a full pipe cannot
block the child.

#### Errors

Returns a message when the process cannot start, be waited for or be
killed, or when a pipe thread panics.

**Used by** (3): `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L433)), `run_process` in [execution.rs](clojure-test-support-src-execution_rs) ([L617](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L617)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L135))  
**Calls** (2): [`ProcessOutput`](clojure-test-support-src-execution_rs), [`read_pipe`](clojure-test-support-src-execution_rs)  

### `read_pipe`

**fn** · `pub(crate)` · [lines 712–716](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L712-L716)

```rust
pub(crate) fn read_pipe(mut pipe: impl Read) -> io::Result<Vec<u8>>
```

Reads `pipe` to its end.

#### Errors

Returns the read error.

**Used by** (1): `run_process_with_stdin` in [execution.rs](clojure-test-support-src-execution_rs) ([L667](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L667))  

### `output_text`

**fn** · `pub(crate)` · [lines 719–721](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L719-L721)

```rust
pub(crate) fn output_text(bytes: &[u8]) -> String
```

Process output as text, replacing invalid UTF-8.

**Used by** (5): `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L322)), `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L404)), `execute_build_error` in [execution.rs](clojure-test-support-src-execution_rs) ([L589](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L589)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L147)), `verify_oracle_version` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L224))  

### `normalize_newlines`

**fn** · `pub` · [lines 727–729](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L727-L729)

```rust
pub fn normalize_newlines(text: &str) -> String
```

Converts CRLF and lone carriage returns to line feeds.

This is the only platform-dependent normalization applied before textual
fixture comparison.

**Used by** (5): `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L351)), `compare_stream` in [execution.rs](clojure-test-support-src-execution_rs) ([L524](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L524)), `normalize_text` in [execution.rs](clojure-test-support-src-execution_rs) ([L734](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L734)), `verify_oracle_version` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L227)), `oracle_result` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L273))  
**Exercised by tests** (1): `normalizes_newline_styles` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L351))  

### `normalize_text`

**fn** · `pub(crate)` · [lines 733–737](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L733-L737)

```rust
pub(crate) fn normalize_text(text: &str, case: &Case) -> String
```

Normalizes newlines, replaces the case directory with `<case>` and uses `/`
as path separator, so diagnostics compare across hosts.

**Used by** (4): `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L324)), `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L406)), `execute_build_error` in [execution.rs](clojure-test-support-src-execution_rs) ([L590](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L590)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L150))  
**Calls** (2): [`normalize_newlines`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs)  

### `error_category`

**fn** · `pub` · [lines 743–762](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L743-L762)

```rust
pub fn error_category(stderr: &str) -> Option<String>
```

Extracts the stable category used in conformance reports.

Timeout text has precedence, followed by the first ``Edddd`` compiler
diagnostic code. Other non-empty output is classified as `runtime-error`.

**Used by** (4): `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L325](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L325)), `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L407)), `execute_build_error` in [execution.rs](clojure-test-support-src-execution_rs) ([L599](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L599)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L151))  
**Calls** (1): [`len`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `identifies_diagnostic_and_timeout_categories` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L362))
