# `src/compiler/clojure-test-support/src/oracle.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [oracle.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs) · **Language:** Rust · **Lines:** 332 · **Functions:** 3 (3 documented)

## Overview

Optional Clojure/JVM oracle: checking or refreshing eligible expectations.

## At a glance

- **Defines:** 1 enum, 3 fn, 1 struct
- **Entry points** (public or exported): `run_oracle`
- **Used by:** [main.rs](clojure-test-support-src-main_rs) (5), [lib.rs](clojure-test-support-src-lib_rs) (2)
- **Depends on:** [execution.rs](clojure-test-support-src-execution_rs) (13), [manifest.rs](clojure-test-support-src-manifest_rs) (10), [report.rs](clojure-test-support-src-report_rs) (3), [checksum.rs](clojure-test-support-src-checksum_rs) (2), [workspace.rs](clojure-test-support-src-workspace_rs) (2), [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) (1), [comparison.rs](clojure-test-support-src-comparison_rs) (1)
- **Exercised by tests in:** [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) (12), [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L17) | enum | `OracleMode` | Operation performed by the optional Clojure/JVM oracle. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L26) | struct | `OracleOptions` | Paths, JVM configuration, and selectors for `run_oracle`. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L54) | fn | `run_oracle` | Runs the explicit Clojure/JVM comparison or blessing workflow. |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L211) | fn | `verify_oracle_version` | Checks that the oracle classpath runs Clojure/JVM 1.12.5. |
| [249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L249) | fn | `oracle_result` | Compares the oracle's stdout with the case's expected file, or rewrites that file in bless mode. |

## Items

### `OracleMode`

**enum** · `pub` · [lines 17–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L17-L22)

```rust
pub enum OracleMode
```

Operation performed by the optional Clojure/JVM oracle.

**Used by** (6): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L45)), `(top level)` in [main.rs](clojure-test-support-src-main_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L11)), `run` in [main.rs](clojure-test-support-src-main_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L96)), `OracleOptions` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L28)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L187)), `oracle_result` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L250))  
**Exercised by tests** (4): `fixture` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L28)), `oracle_expected_differences_are_never_blessed` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L96)), `text_oracle_streams_reject_invalid_utf8_in_either_direction` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L304)), `manual_oracle_checks_version_and_can_bless` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L715](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L715))  

| Member | Description |
| --- | --- |
| `Check` | Compare JVM results with committed expectations without modifying them. |
| `Bless` | Replace eligible committed expectations with JVM results. |

### `OracleOptions`

**struct** · `pub` · [lines 26–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L26-L41)

```rust
pub struct OracleOptions
```

Paths, JVM configuration, and selectors for `run_oracle`.

**Used by** (5): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L45)), `(top level)` in [main.rs](clojure-test-support-src-main_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L11)), `run` in [main.rs](clojure-test-support-src-main_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L109)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L54)), `verify_oracle_version` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L211))  
**Calls** (2): [`Filters`](clojure-test-support-src-manifest_rs), [`OracleMode`](clojure-test-support-src-oracle_rs)  
**Exercised by tests** (2): `fixture` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L6)), `manual_oracle_checks_version_and_can_bless` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L714](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L714))  

| Member | Description |
| --- | --- |
| `mode` | Whether expectations are checked or rewritten. |
| `root` | Conformance suite root. |
| `report_directory` | Directory that receives oracle JSON and text reports. |
| `classpath` | Classpath containing the pinned Clojure/JVM distribution. |
| `java` | Java launcher executable. |
| `helper` | Clojure helper script invoked in the JVM process. |
| `filters` | Case selectors applied before oracle eligibility rules. |

### `run_oracle`

**fn** · `pub` · [lines 54–203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L54-L203)

```rust
pub fn run_oracle(options: &OracleOptions) -> Result<VerifyReport, String>
```

Runs the explicit Clojure/JVM comparison or blessing workflow.

Pending cases, cases with `Oracle::NotApplicable`, and targets other than
reader or build-and-run are skipped. The function verifies the oracle's
Clojure version before processing fixtures.

#### Errors

Returns an error for missing JVM configuration, a version mismatch, fixture
validation failures, process failures, unsafe blessing targets, or report
I/O errors. Per-case semantic differences are represented in the report.

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L109))  
**Calls** (26): [`reader`](clojure-test-support-examples-generate_suite_rs), [`update_checksums`](clojure-test-support-src-checksum_rs), [`verify_checksums`](clojure-test-support-src-checksum_rs), [`CaseReport`](clojure-test-support-src-execution_rs), [`ResultKind`](clojure-test-support-src-execution_rs), [`compare_stream`](clojure-test-support-src-execution_rs), [`error_category`](clojure-test-support-src-execution_rs), [`normalize_text`](clojure-test-support-src-execution_rs), [`output_text`](clojure-test-support-src-execution_rs), [`platform_matches`](clojure-test-support-src-execution_rs), [`run_process_with_stdin`](clojure-test-support-src-execution_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`matches`](clojure-test-support-src-manifest_rs), [`safe_join`](clojure-test-support-src-manifest_rs), [`OracleMode`](clojure-test-support-src-oracle_rs), [`OracleOptions`](clojure-test-support-src-oracle_rs), [`oracle_result`](clojure-test-support-src-oracle_rs) and 6 more  
**Exercised by tests** (8): `oracle_preserves_binary_streams_nested_files_and_symlinks` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L56)), `oracle_reports_transport_and_snapshot_failures` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L77)), `oracle_expected_differences_are_never_blessed` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L93)), `oracle_rejects_missing_configuration_and_unusable_report_paths` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L110)), `oracle_distinguishes_mismatches_from_unexpected_passes` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L221)), `oracle_reports_launcher_failures_before_running_cases` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L234)), `oracle_timeout_is_a_blocking_case_failure` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L292)), `manual_oracle_checks_version_and_can_bless` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L723](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L723))  

### `verify_oracle_version`

**fn** · `pub(crate)` · [lines 211–238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L211-L238)

```rust
pub(crate) fn verify_oracle_version(options: &OracleOptions) -> Result<(), String>
```

Checks that the oracle classpath runs Clojure/JVM 1.12.5.

#### Errors

Returns a message when Java cannot run within ten seconds or reports
another version.

**Used by** (1): `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L67))  
**Calls** (4): [`normalize_newlines`](clojure-test-support-src-execution_rs), [`output_text`](clojure-test-support-src-execution_rs), [`run_process`](clojure-test-support-src-execution_rs), [`OracleOptions`](clojure-test-support-src-oracle_rs)  

### `oracle_result`

**fn** · `pub(crate)` · [lines 249–331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L249-L331)

```rust
pub(crate) fn oracle_result(
    mode: OracleMode,
    case: &Case,
    stdout: &[u8],
) -> Result<(ResultKind, String, Option<String>), String>
```

Compares the oracle's stdout with the case's expected file, or rewrites that
file in bless mode.

Binary files compare bytes, reader cases compare forms structurally, and
other cases compare text after newline normalization.

#### Errors

Returns a message when the expected file cannot be read or written.

**Used by** (1): `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L174))  
**Calls** (7): [`structurally_equal`](clojure-test-support-src-comparison_rs), [`ResultKind`](clojure-test-support-src-execution_rs), [`normalize_newlines`](clojure-test-support-src-execution_rs), [`Case`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs), [`OracleMode`](clojure-test-support-src-oracle_rs)  
**Exercised by tests** (1): `text_oracle_streams_reject_invalid_utf8_in_either_direction` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L304))
