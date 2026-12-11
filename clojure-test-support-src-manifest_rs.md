# `src/compiler/clojure-test-support/src/manifest.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [manifest.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs) · **Language:** Rust · **Lines:** 559 · **Functions:** 12 (12 documented)

## Overview

Manifest schema, path safety, and case discovery.

## At a glance

- **Defines:** 5 enum, 10 fn, 2 method, 5 struct
- **Entry points** (public or exported): `Filters::matches`, `parse_level`, `parse_status`, `discover_cases`, `list_cases`
- **Used by:** [execution.rs](clojure-test-support-src-execution_rs) (14), [oracle.rs](clojure-test-support-src-oracle_rs) (10), [lib.rs](clojure-test-support-src-lib_rs) (9), [main.rs](clojure-test-support-src-main_rs) (7), [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) (7), [workspace.rs](clojure-test-support-src-workspace_rs) (4), [checksum.rs](clojure-test-support-src-checksum_rs) (1), [report.rs](clojure-test-support-src-report_rs) (1)
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (3)
- **Exercised by tests in:** [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) (38), [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) (18), [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) (7)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L11) | enum | `Level` | Progressive conformance tier assigned to a case. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L26) | method | `Level::directory` | Top-level suite directory of this level. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L40) | enum | `CaseStatus` | Lifecycle state of a conformance case. |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L52) | enum | `CaseClass` | Source or intent of a conformance expectation. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L66) | enum | `Target` | Compiler operation exercised by a case. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L80) | enum | `Oracle` | Relationship between a committed expectation and Clojure/JVM. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L92) | struct | `SymlinkFixture` | A symbolic link to create or require relative to a case sandbox. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L102) | struct | `RunConfig` | Process and filesystem settings for an executable case. |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L135) | struct | `CaseManifest` | Validated contents of a fixture's `case.toml`. |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L168) | struct | `Case` | A discovered manifest together with its fixture directory. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L179) | struct | `Filters` | Optional selectors applied after fixture discovery and validation. |
| [192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L192) | method | `Filters::matches` | Returns whether `case` satisfies every configured selector. |
| [220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L220) | fn | `parse_level` | Parses a conformance level accepted by the command-line interface. |
| [238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L238) | fn | `parse_status` | Parses a manifest lifecycle status. |
| [259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L259) | fn | `discover_cases` | Recursively discovers and validates every `case.toml` below `root`. |
| [304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L304) | fn | `collect_manifests` | Appends every `case.toml` below `directory` to `output`, in path order. |
| [324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L324) | fn | `load_case` | Parses and validates one manifest and resolves its source roots. |
| [349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L349) | fn | `resolve_source_roots` | Resolves `run.source_roots` against the parent of the conformance `root`. |
| [378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L378) | fn | `validate_manifest` | Checks the manifest rules that the schema cannot express. |
| [516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L516) | fn | `validate_relative_path` | Accepts only a non-empty path made of normal components: not absolute and without `.` or `..`. |
| [538](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L538) | fn | `safe_join` | `base` joined with a validated relative path, which cannot leave `base`. |
| [551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L551) | fn | `list_cases` | Discovers the complete suite and returns cases selected by `filters`. |

## Items

### `Level`

**enum** · `pub` · [lines 11–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L11-L22)

```rust
pub enum Level
```

Progressive conformance tier assigned to a case.

| Member | Description |
| --- | --- |
| `A` | Reader and surface-syntax behavior. |
| `B` | Core language semantics. |
| `C` | Compiled standard-library behavior. |
| `D` | Pure third-party library behavior. |
| `E` | Ecosystem and application-level behavior. |

### `Level::directory`

**method** · `pub(crate)` · in `impl Level` · [lines 26–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L26-L34)

```rust
pub(crate) fn directory(self) -> &'static str
```

Top-level suite directory of this level.

**Used by** (1): `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L464))  

### `CaseStatus`

**enum** · `pub` · [lines 40–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L40-L47)

```rust
pub enum CaseStatus
```

Lifecycle state of a conformance case.

**Used by** (11): `CaseReport` in [execution.rs](clojure-test-support-src-execution_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L71)), `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L216)), `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L43)), `CaseManifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L143)), `Filters` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L185)), `parse_status` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L238)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L471)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L73)), `(top level)` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L7)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L270)), `summarize` in [report.rs](clojure-test-support-src-report_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/report.rs#L32))  
**Exercised by tests** (12): `parses_filters_and_rejects_invalid_values` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L73)), `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L206)), `tracked_levels_d_and_e_are_not_pending_only` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L247)), `tracked_pedestal_target_has_an_http_project_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L277)), `tracked_io_gate_has_three_scenarios_per_native_api` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L310)), `status_transitions_are_counted` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L491)), `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L600)), `report` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L748](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L748)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L9)), `counts_catalog_scenarios_instead_of_fixture_count` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L57)), `rejects_unknown_and_orphan_level_a_fixtures` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L92)), `excluded_scenario_is_not_part_of_the_denominator` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L121))  

| Member | Description |
| --- | --- |
| `Active` | Required behavior that must pass. |
| `Xfail` | Known failure that must continue to fail until explicitly promoted. |
| `Pending` | Declared coverage that is not executed yet. |

### `CaseClass`

**enum** · `pub` · [lines 52–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L52-L61)

```rust
pub enum CaseClass
```

Source or intent of a conformance expectation.

**Used by** (3): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L42)), `CaseManifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L145)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L471))  
**Exercised by tests** (3): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L207)), `(top level)` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L4)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L17))  

| Member | Description |
| --- | --- |
| `Spec` | Behavior required by the language specification or project contract. |
| `Official` | Behavior copied from an official Clojure test or example. |
| `ExpectedDiff` | Intentional difference from Clojure/JVM. |
| `Unsupported` | Capability outside the native compiler's supported surface. |

### `Target`

**enum** · `pub` · [lines 66–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L66-L75)

```rust
pub enum Target
```

Compiler operation exercised by a case.

**Used by** (6): `execute_target` in [execution.rs](clojure-test-support-src-execution_rs) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L292)), `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L43)), `CaseManifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L147)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L424)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L75)), `oracle_result` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L255))  
**Exercised by tests** (5): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L208)), `tracked_levels_d_and_e_are_not_pending_only` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L262)), `tracked_pedestal_target_has_an_http_project_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L278)), `(top level)` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L4)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L21))  

| Member | Description |
| --- | --- |
| `Reader` | Parse forms and compare their structural representation. |
| `BuildRun` | Build a native executable, run it, and compare its effects. |
| `BuildError` | Build a source file and compare the expected diagnostic failure. |
| `Project` | Build and run a multi-file project fixture. |

### `Oracle`

**enum** · `pub` · [lines 80–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L80-L87)

```rust
pub enum Oracle
```

Relationship between a committed expectation and Clojure/JVM.

**Used by** (7): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L43)), `CaseManifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L149)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L474](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L474)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L74)), `oracle_result` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L263)), `(top level)` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L7)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L276))  
**Exercised by tests** (6): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L209)), `tracked_io_gate_has_three_scenarios_per_native_api` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L312)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L9)), `counts_catalog_scenarios_instead_of_fixture_count` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L57)), `rejects_unknown_and_orphan_level_a_fixtures` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L92)), `excluded_scenario_is_not_part_of_the_denominator` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L121))  

| Member | Description |
| --- | --- |
| `Equal` | The JVM result must equal the committed expectation. |
| `ExpectedDiff` | A documented JVM/native difference is expected. |
| `NotApplicable` | The case cannot be meaningfully evaluated by the JVM oracle. |

### `SymlinkFixture`

**struct** · `pub` · [lines 92–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L92-L97)

```rust
pub struct SymlinkFixture
```

A symbolic link to create or require relative to a case sandbox.

**Used by** (3): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L43)), `RunConfig` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L120)), `create_fixture_symlink` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L90))  
**Exercised by tests** (1): `workspace_preserves_files_when_directory_or_symlink_creation_fails` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L249))  

| Member | Description |
| --- | --- |
| `path` | Relative link path. |
| `target` | Link target as stored in the symbolic link. |

### `RunConfig`

**struct** · `pub` · [lines 102–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L102-L130)

```rust
pub struct RunConfig
```

Process and filesystem settings for an executable case.

**Used by** (3): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L43)), `CaseManifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L163)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L424))  
**Calls** (1): [`SymlinkFixture`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (3): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L215)), `(top level)` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L4)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L28))  

| Member | Description |
| --- | --- |
| `args` | Command-line arguments passed after the generated executable path. |
| `env` | Additional environment variables for the generated executable. |
| `stdin` | Optional UTF-8 data written to standard input. |
| `expected_exit` | Expected process exit code. |
| `platforms` | Optional platform allowlist using the suite's platform identifiers. |
| `setup_symlinks` | Symbolic links created before the executable runs. |
| `expected_symlinks` | Symbolic links that must exist after the executable exits. |
| `source_roots` | Extra source roots for namespaces outside the case directory, such as the pinned Pedestal corpus, relative to the directory that contains the conformance root (`tests/`). |

### `CaseManifest`

**struct** · `pub` · [lines 135–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L135-L164)

```rust
pub struct CaseManifest
```

Validated contents of a fixture's `case.toml`.

**Used by** (4): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L42)), `Case` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L170)), `load_case` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L327)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L381))  
**Calls** (5): [`CaseClass`](clojure-test-support-src-manifest_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`RunConfig`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (3): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L202)), `(top level)` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L4)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L11))  

| Member | Description |
| --- | --- |
| `id` | Globally unique, stable case identifier. |
| `level` | Progressive conformance tier. |
| `area` | Slash-separated feature area used for filtering and reporting. |
| `status` | Lifecycle state controlling pass/fail interpretation. |
| `class` | Provenance or compatibility class. |
| `target` | Compiler operation exercised by the fixture. |
| `oracle` | Required relationship with the optional JVM oracle. |
| `timeout_ms` | Per-process timeout in milliseconds. |
| `gc_stress` | Whether generated programs run with the runtime's GC stress mode enabled. |
| `reason` | Human-readable rationale, required for non-active cases. |
| `tracking` | Issue, specification, or source reference that tracks the case. |
| `namespace` | Optional project namespace used by namespace filters. |
| `run` | Execution settings; defaults are used by non-executable cases. |

### `Case`

**struct** · `pub` · [lines 168–175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L168-L175)

```rust
pub struct Case
```

A discovered manifest together with its fixture directory.

**Used by** (17): `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L210)), `execute_target` in [execution.rs](clojure-test-support-src-execution_rs) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L285)), `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L308)), `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L366)), `compare_stream` in [execution.rs](clojure-test-support-src-execution_rs) ([L493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L493)), `execute_build_error` in [execution.rs](clojure-test-support-src-execution_rs) ([L537](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L537)), `normalize_text` in [execution.rs](clojure-test-support-src-execution_rs) ([L733](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L733)), `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L42)), `matches` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L192)), `discover_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L259)), `load_case` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L324)), `list_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L551)) and 5 more  
**Calls** (1): [`CaseManifest`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (3): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L201)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L9)), `compile_time_schema_contract` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L134))  

| Member | Description |
| --- | --- |
| `manifest` | Parsed and validated manifest. |
| `directory` | Absolute or caller-relative directory containing the fixture. |
| `source_roots` | Resolved `run.source_roots` directories, in manifest order. |

### `Filters`

**struct** · `pub` · [lines 179–188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L179-L188)

```rust
pub struct Filters
```

Optional selectors applied after fixture discovery and validation.

**Used by** (9): `VerifyOptions` in [execution.rs](clojure-test-support-src-execution_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L33)), `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L43)), `(top level)` in [main.rs](clojure-test-support-src-main_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L11)), `Common` in [main.rs](clojure-test-support-src-main_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L22)), `parse_common` in [main.rs](clojure-test-support-src-main_rs) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L210)), `print_usage` in [main.rs](clojure-test-support-src-main_rs) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L280)), `(top level)` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L190)), `list_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L551)), `OracleOptions` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L40))  
**Calls** (1): [`CaseStatus`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (9): `fixture` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L34)), `verification_rejects_invalid_worker_counts_and_missing_compilers` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L271)), `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L220)), `build_run_applies_stdin_args_env_exit_and_filesystem_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L456)), `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L585](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L585)), `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L649](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L649)), `xfail_that_passes_fails_the_suite` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L683](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L683)), `manual_oracle_checks_version_and_can_bless` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L721](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L721)), `build_run_passes_each_source_root_to_the_compiler` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L826](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L826))  

| Member | Description |
| --- | --- |
| `level` | Exact level to retain. |
| `area` | Substring that must occur in the case area. |
| `status` | Exact lifecycle status to retain. |
| `namespace` | Substring that must occur in the optional namespace. |

### `Filters::matches`

**method** · `pub` · in `impl Filters` · [lines 192–211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L192-L211)

```rust
pub fn matches(&self, case: &Case) -> bool
```

Returns whether `case` satisfies every configured selector.

**Used by** (3): `verify` in [execution.rs](clojure-test-support-src-execution_rs) ([L160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L160)), `list_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L555)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L72))  
**Calls** (1): [`Case`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (1): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L226))  

### `parse_level`

**fn** · `pub` · [lines 220–231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L220-L231)

```rust
pub fn parse_level(value: &str) -> Result<Level, String>
```

Parses a conformance level accepted by the command-line interface.

#### Errors

Returns a message when `value` is not one of `A` through `E`,
case-insensitively.

**Used by** (1): `parse_common` in [main.rs](clojure-test-support-src-main_rs) ([L233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L233))  
**Exercised by tests** (1): `parses_filters_and_rejects_invalid_values` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L70))  

### `parse_status`

**fn** · `pub` · [lines 238–247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L238-L247)

```rust
pub fn parse_status(value: &str) -> Result<CaseStatus, String>
```

Parses a manifest lifecycle status.

#### Errors

Returns a message unless `value` is `active`, `xfail`, or `pending`.

**Used by** (1): `parse_common` in [main.rs](clojure-test-support-src-main_rs) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L235))  
**Calls** (1): [`CaseStatus`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (1): `parses_filters_and_rejects_invalid_values` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L73))  

### `discover_cases`

**fn** · `pub` · [lines 259–297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L259-L297)

```rust
pub fn discover_cases(root: &Path) -> Result<Vec<Case>, String>
```

Recursively discovers and validates every `case.toml` below `root`.

Discovery order is deterministic. The function rejects an empty suite,
duplicate identifiers, unknown TOML fields, invalid paths, inconsistent
target files, and manifests stored under the wrong level directory.

#### Errors

Returns all manifest-validation errors joined by newlines, or an I/O error
if the suite cannot be traversed.

**Used by** (5): `checksum_entries` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L20)), `verify` in [execution.rs](clojure-test-support-src-execution_rs) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L157)), `list_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L552)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L68)), `load_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L144))  
**Calls** (4): [`len`](clojure-span-src-lib_rs), [`Case`](clojure-test-support-src-manifest_rs), [`collect_manifests`](clojure-test-support-src-manifest_rs), [`load_case`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (14): `workspace_rejects_file_destinations_and_missing_snapshot_roots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L130)), `workspace_reports_nested_copy_failures_and_escaped_snapshots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L154)), `workspace_preserves_files_when_directory_or_symlink_creation_fails` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L243)), `text_oracle_streams_reject_invalid_utf8_in_either_direction` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L302)), `discovers_and_sorts_valid_cases` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L88)), `rejects_duplicate_ids_and_missing_required_files` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L102)), `rejects_unknown_toml_fields_and_wrong_level_directories` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L115)), `validates_process_contract_schema_and_rejects_unsafe_paths` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L147)), `compares_binary_stream_expectations` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L178)), `tracked_levels_d_and_e_are_not_pending_only` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L237)), `tracked_pedestal_target_has_an_http_project_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L270)), `tracked_io_gate_has_three_scenarios_per_native_api` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L298)) and 2 more  

### `collect_manifests`

**fn** · `pub(crate)` · [lines 304–316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L304-L316)

```rust
pub(crate) fn collect_manifests(directory: &Path, output: &mut Vec<PathBuf>) -> io::Result<()>
```

Appends every `case.toml` below `directory` to `output`, in path order.

#### Errors

Returns the I/O error of the first unreadable directory.

**Used by** (1): `discover_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L267))  

### `load_case`

**fn** · `pub(crate)` · [lines 324–341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L324-L341)

```rust
pub(crate) fn load_case(root: &Path, manifest_path: &Path) -> Result<Case, String>
```

Parses and validates one manifest and resolves its source roots.

#### Errors

Returns a message prefixed by the manifest path for an unreadable file,
a schema error or a failed validation.

**Used by** (1): `discover_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L277))  
**Calls** (4): [`Case`](clojure-test-support-src-manifest_rs), [`CaseManifest`](clojure-test-support-src-manifest_rs), [`resolve_source_roots`](clojure-test-support-src-manifest_rs), [`validate_manifest`](clojure-test-support-src-manifest_rs)  

### `resolve_source_roots`

**fn** · `pub(crate)` · [lines 349–367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L349-L367)

```rust
pub(crate) fn resolve_source_roots(root: &Path, roots: &[String]) -> Result<Vec<PathBuf>, String>
```

Resolves `run.source_roots` against the parent of the conformance `root`.

#### Errors

Returns a message for a path that is not made of relative normal components,
a root without a parent directory, or a path that is not an existing directory.

**Used by** (1): `load_case` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L334))  
**Calls** (2): [`map`](clojure-span-src-lib_rs), [`safe_join`](clojure-test-support-src-manifest_rs)  

### `validate_manifest`

**fn** · `pub(crate)` · [lines 378–508](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L378-L508)

```rust
pub(crate) fn validate_manifest(
    root: &Path,
    directory: &Path,
    manifest: &CaseManifest,
) -> Result<(), String>
```

Checks the manifest rules that the schema cannot express.

Among them: identifier syntax, a level matching the directory, a positive
timeout, ``run`` only for build-run cases, relative fixture paths, and the
expected files each target and status requires.

#### Errors

Returns the first violated rule, prefixed by the manifest path.

**Used by** (1): `load_case` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L333))  
**Calls** (9): [`CaseClass`](clojure-test-support-src-manifest_rs), [`CaseManifest`](clojure-test-support-src-manifest_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`RunConfig`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs), [`directory`](clojure-test-support-src-manifest_rs), [`safe_join`](clojure-test-support-src-manifest_rs), [`validate_relative_path`](clojure-test-support-src-manifest_rs)  

### `validate_relative_path`

**fn** · `pub(crate)` · [lines 516–531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L516-L531)

```rust
pub(crate) fn validate_relative_path(value: &str) -> Result<(), String>
```

Accepts only a non-empty path made of normal components: not absolute and
without `.` or `..`.

#### Errors

Returns a message describing the rejected path.

**Used by** (2): `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L440)), `safe_join` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L539))  

### `safe_join`

**fn** · `pub(crate)` · [lines 538–541](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L538-L541)

```rust
pub(crate) fn safe_join(base: &Path, relative: &str) -> Result<PathBuf, String>
```

`base` joined with a validated relative path, which cannot leave `base`.

#### Errors

Returns the message of `validate_relative_path`.

**Used by** (5): `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L423)), `resolve_source_roots` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L359](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L359)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L428)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L130)), `create_fixture_symlink` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L91))  
**Calls** (1): [`validate_relative_path`](clojure-test-support-src-manifest_rs)  

### `list_cases`

**fn** · `pub` · [lines 551–558](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/manifest.rs#L551-L558)

```rust
pub fn list_cases(root: &Path, filters: &Filters) -> Result<Vec<Case>, String>
```

Discovers the complete suite and returns cases selected by `filters`.

Validation always covers the complete suite, including filtered-out cases.

#### Errors

Propagates discovery and manifest-validation failures from
`discover_cases`.

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L77))  
**Calls** (5): [`map`](clojure-span-src-lib_rs), [`Case`](clojure-test-support-src-manifest_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`matches`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (1): `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L597](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L597))
