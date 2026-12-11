# `src/compiler/clojure-test-support/tests/unit/lib/delivery.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/tests/unit/lib](clojure-test-support-tests-unit-lib) · **Source:** [delivery.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs) · **Language:** Rust · **Lines:** 309 · **Functions:** 1 (1 documented)

## Overview

Oracle transport and filesystem failures are checked without a real JVM.

## At a glance

- **Defines:** 1 fn, 13 test
- **Depends on:** [oracle.rs](clojure-test-support-src-oracle_rs) (12), [workspace.rs](clojure-test-support-src-workspace_rs) (10), [manifest.rs](clojure-test-support-src-manifest_rs) (7), [checksum.rs](clojure-test-support-src-checksum_rs) (6), [execution.rs](clojure-test-support-src-execution_rs) (5), [report.rs](clojure-test-support-src-report_rs) (2), [lib.rs](clojure-test-support-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L6) | fn | `fixture` | Build a disposable build/run oracle fixture with a deterministic launcher. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L41) | test | `oracle_preserves_binary_streams_nested_files_and_symlinks` | Binary stdin/output and nested filesystem snapshots survive oracle isolation. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L67) | test | `oracle_reports_transport_and_snapshot_failures` | Process, stderr and filesystem failures produce distinct case diagnostics. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L86) | test | `oracle_expected_differences_are_never_blessed` | Expected JVM differences remain tracked and cannot rewrite native expectations. |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L107) | test | `oracle_rejects_missing_configuration_and_unusable_report_paths` | Missing setup and unusable report destinations fail before replacing data. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L128) | test | `workspace_rejects_file_destinations_and_missing_snapshot_roots` | Malformed fixture directories must fail instead of silently skipping snapshots. |
| [152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L152) | test | `workspace_reports_nested_copy_failures_and_escaped_snapshots` | Snapshot mismatch diagnostics name expected paths; failed copies stay errors. |
| [182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L182) | test | `report_io_errors_distinguish_json_and_summary_destinations` | Report write failures identify the failed format and preserve occupied paths. |
| [210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L210) | test | `oracle_distinguishes_mismatches_from_unexpected_passes` | A vanished JVM difference is blocking, while a genuine mismatch stays a fail. |
| [228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L228) | test | `oracle_reports_launcher_failures_before_running_cases` | *test; its name states the checked behavior* |
| [241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L241) | test | `workspace_preserves_files_when_directory_or_symlink_creation_fails` | Conflicting fixture destinations must not replace existing files or links. |
| [264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L264) | test | `verification_rejects_invalid_worker_counts_and_missing_compilers` | Worker bounds and missing executables fail before any fixture process starts. |
| [289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L289) | test | `oracle_timeout_is_a_blocking_case_failure` | *test; its name states the checked behavior* |
| [300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L300) | test | `text_oracle_streams_reject_invalid_utf8_in_either_direction` | *test; its name states the checked behavior* |

## Items

### `fixture`

**fn** · `private` · [lines 6–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L6-L37)

```rust
fn fixture(body: &str) -> (TempDir, OracleOptions)
```

Build a disposable build/run oracle fixture with a deterministic launcher.

**Calls** (3): [`Filters`](clojure-test-support-src-manifest_rs), [`OracleMode`](clojure-test-support-src-oracle_rs), [`OracleOptions`](clojure-test-support-src-oracle_rs)  

### `oracle_preserves_binary_streams_nested_files_and_symlinks`

**test** · `private` · [lines 41–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L41-L63)

```rust
fn oracle_preserves_binary_streams_nested_files_and_symlinks()
```

Binary stdin/output and nested filesystem snapshots survive oracle isolation.

**Calls** (2): [`update_checksums`](clojure-test-support-src-checksum_rs), [`run_oracle`](clojure-test-support-src-oracle_rs)  

### `oracle_reports_transport_and_snapshot_failures`

**test** · `private` · [lines 67–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L67-L82)

```rust
fn oracle_reports_transport_and_snapshot_failures()
```

Process, stderr and filesystem failures produce distinct case diagnostics.

**Calls** (2): [`update_checksums`](clojure-test-support-src-checksum_rs), [`run_oracle`](clojure-test-support-src-oracle_rs)  

### `oracle_expected_differences_are_never_blessed`

**test** · `private` · [lines 86–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L86-L103)

```rust
fn oracle_expected_differences_are_never_blessed()
```

Expected JVM differences remain tracked and cannot rewrite native expectations.

**Calls** (4): [`update_checksums`](clojure-test-support-src-checksum_rs), [`ResultKind`](clojure-test-support-src-execution_rs), [`OracleMode`](clojure-test-support-src-oracle_rs), [`run_oracle`](clojure-test-support-src-oracle_rs)  

### `oracle_rejects_missing_configuration_and_unusable_report_paths`

**test** · `private` · [lines 107–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L107-L124)

```rust
fn oracle_rejects_missing_configuration_and_unusable_report_paths()
```

Missing setup and unusable report destinations fail before replacing data.

**Calls** (2): [`update_checksums`](clojure-test-support-src-checksum_rs), [`run_oracle`](clojure-test-support-src-oracle_rs)  

### `workspace_rejects_file_destinations_and_missing_snapshot_roots`

**test** · `private` · [lines 128–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L128-L148)

```rust
fn workspace_rejects_file_destinations_and_missing_snapshot_roots()
```

Malformed fixture directories must fail instead of silently skipping snapshots.

**Calls** (5): [`discover_cases`](clojure-test-support-src-manifest_rs), [`compare_work_directory`](clojure-test-support-src-workspace_rs), [`copy_directory_contents`](clojure-test-support-src-workspace_rs), [`prepare_work_directory`](clojure-test-support-src-workspace_rs), [`snapshot_directory`](clojure-test-support-src-workspace_rs)  

### `workspace_reports_nested_copy_failures_and_escaped_snapshots`

**test** · `private` · [lines 152–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L152-L178)

```rust
fn workspace_reports_nested_copy_failures_and_escaped_snapshots()
```

Snapshot mismatch diagnostics name expected paths; failed copies stay errors.

**Calls** (4): [`discover_cases`](clojure-test-support-src-manifest_rs), [`collect_snapshot`](clojure-test-support-src-workspace_rs), [`compare_work_directory`](clojure-test-support-src-workspace_rs), [`copy_directory_contents`](clojure-test-support-src-workspace_rs)  

### `report_io_errors_distinguish_json_and_summary_destinations`

**test** · `private` · [lines 182–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L182-L206)

```rust
fn report_io_errors_distinguish_json_and_summary_destinations()
```

Report write failures identify the failed format and preserve occupied paths.

**Calls** (3): [`Summary`](clojure-test-support-src-execution_rs), [`VerifyReport`](clojure-test-support-src-report_rs), [`write_report`](clojure-test-support-src-report_rs)  

### `oracle_distinguishes_mismatches_from_unexpected_passes`

**test** · `private` · [lines 210–225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L210-L225)

```rust
fn oracle_distinguishes_mismatches_from_unexpected_passes()
```

A vanished JVM difference is blocking, while a genuine mismatch stays a fail.

**Calls** (3): [`update_checksums`](clojure-test-support-src-checksum_rs), [`ResultKind`](clojure-test-support-src-execution_rs), [`run_oracle`](clojure-test-support-src-oracle_rs)  

### `oracle_reports_launcher_failures_before_running_cases`

**test** · `private` · [lines 228–237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L228-L237)

```rust
fn oracle_reports_launcher_failures_before_running_cases()
```

*test; its name states the checked behavior.*

**Calls** (1): [`run_oracle`](clojure-test-support-src-oracle_rs)  

### `workspace_preserves_files_when_directory_or_symlink_creation_fails`

**test** · `private` · [lines 241–260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L241-L260)

```rust
fn workspace_preserves_files_when_directory_or_symlink_creation_fails()
```

Conflicting fixture destinations must not replace existing files or links.

**Calls** (5): [`SymlinkFixture`](clojure-test-support-src-manifest_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`create_fixture_symlink`](clojure-test-support-src-workspace_rs), [`create_symlink`](clojure-test-support-src-workspace_rs), [`prepare_work_directory`](clojure-test-support-src-workspace_rs)  

### `verification_rejects_invalid_worker_counts_and_missing_compilers`

**test** · `private` · [lines 264–286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L264-L286)

```rust
fn verification_rejects_invalid_worker_counts_and_missing_compilers()
```

Worker bounds and missing executables fail before any fixture process starts.

**Calls** (3): [`verify`](clojure-test-support-src-execution_rs), [`MAX_JOBS`](clojure-test-support-src-lib_rs), [`Filters`](clojure-test-support-src-manifest_rs)  

### `oracle_timeout_is_a_blocking_case_failure`

**test** · `private` · [lines 289–297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L289-L297)

```rust
fn oracle_timeout_is_a_blocking_case_failure()
```

*test; its name states the checked behavior.*

**Calls** (3): [`update_checksums`](clojure-test-support-src-checksum_rs), [`ResultKind`](clojure-test-support-src-execution_rs), [`run_oracle`](clojure-test-support-src-oracle_rs)  

### `text_oracle_streams_reject_invalid_utf8_in_either_direction`

**test** · `private` · [lines 300–309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L300-L309)

```rust
fn text_oracle_streams_reject_invalid_utf8_in_either_direction()
```

*test; its name states the checked behavior.*

**Calls** (3): [`discover_cases`](clojure-test-support-src-manifest_rs), [`OracleMode`](clojure-test-support-src-oracle_rs), [`oracle_result`](clojure-test-support-src-oracle_rs)
