# `src/compiler/clojure-test-support/src/manifest.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [manifest.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs) · **Language:** Rust · **Lines:** 527 · **Functions:** 12 (6 documented)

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
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L11) | enum | `Level` | Progressive conformance tier assigned to a case. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L25) | method | `Level::directory` | *undocumented* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L39) | enum | `CaseStatus` | Lifecycle state of a conformance case. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L51) | enum | `CaseClass` | Source or intent of a conformance expectation. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L65) | enum | `Target` | Compiler operation exercised by a case. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L79) | enum | `Oracle` | Relationship between a committed expectation and Clojure/JVM. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L91) | struct | `SymlinkFixture` | A symbolic link to create or require relative to a case sandbox. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L101) | struct | `RunConfig` | Process and filesystem settings for an executable case. |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L134) | struct | `CaseManifest` | Validated contents of a fixture's `case.toml`. |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L167) | struct | `Case` | A discovered manifest together with its fixture directory. |
| [178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L178) | struct | `Filters` | Optional selectors applied after fixture discovery and validation. |
| [191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L191) | method | `Filters::matches` | Returns whether `case` satisfies every configured selector. |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L219) | fn | `parse_level` | Parses a conformance level accepted by the command-line interface. |
| [237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L237) | fn | `parse_status` | Parses a manifest lifecycle status. |
| [258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L258) | fn | `discover_cases` | Recursively discovers and validates every `case.toml` below `root`. |
| [298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L298) | fn | `collect_manifests` | *undocumented* |
| [312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L312) | fn | `load_case` | *undocumented* |
| [337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L337) | fn | `resolve_source_roots` | Resolves `run.source_roots` against the parent of the conformance `root`. |
| [357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L357) | fn | `validate_manifest` | *undocumented* |
| [489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L489) | fn | `validate_relative_path` | *undocumented* |
| [506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L506) | fn | `safe_join` | *undocumented* |
| [519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L519) | fn | `list_cases` | Discovers the complete suite and returns cases selected by `filters`. |

## Items

### `Level`

**enum** · `pub` · [lines 11–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L11-L22)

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

**method** · `pub(crate)` · in `impl Level` · [lines 25–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L25-L33)

```rust
pub(crate) fn directory(self) -> &'static str
```

*undocumented.*

**Used by** (1): `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L443))  

### `CaseStatus`

**enum** · `pub` · [lines 39–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L39-L46)

```rust
pub enum CaseStatus
```

Lifecycle state of a conformance case.

**Used by** (11): `CaseReport` in [execution.rs](clojure-test-support-src-execution_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L71)), `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L202)), `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L43)), `CaseManifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L142)), `Filters` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L184)), `parse_status` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L237)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L450)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L73)), `(top level)` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L7)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L254)), `summarize` in [report.rs](clojure-test-support-src-report_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/report.rs#L31))  
**Exercised by tests** (12): `parses_filters_and_rejects_invalid_values` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L67)), `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L200)), `tracked_levels_d_and_e_are_not_pending_only` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L241)), `tracked_pedestal_target_has_an_http_project_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L271)), `tracked_io_gate_has_three_scenarios_per_native_api` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L304)), `status_transitions_are_counted` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L485)), `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L594](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L594)), `report` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L741](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L741)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L8)), `counts_catalog_scenarios_instead_of_fixture_count` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L56)), `rejects_unknown_and_orphan_level_a_fixtures` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L91)), `excluded_scenario_is_not_part_of_the_denominator` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L120))  

| Member | Description |
| --- | --- |
| `Active` | Required behavior that must pass. |
| `Xfail` | Known failure that must continue to fail until explicitly promoted. |
| `Pending` | Declared coverage that is not executed yet. |

### `CaseClass`

**enum** · `pub` · [lines 51–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L51-L60)

```rust
pub enum CaseClass
```

Source or intent of a conformance expectation.

**Used by** (3): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L42)), `CaseManifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L144)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L450))  
**Exercised by tests** (3): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L201)), `(top level)` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L4)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L16))  

| Member | Description |
| --- | --- |
| `Spec` | Behavior required by the language specification or project contract. |
| `Official` | Behavior copied from an official Clojure test or example. |
| `ExpectedDiff` | Intentional difference from Clojure/JVM. |
| `Unsupported` | Capability outside the native compiler's supported surface. |

### `Target`

**enum** · `pub` · [lines 65–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L65-L74)

```rust
pub enum Target
```

Compiler operation exercised by a case.

**Used by** (6): `execute_target` in [execution.rs](clojure-test-support-src-execution_rs) ([L275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L275)), `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L43)), `CaseManifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L146)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L403)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L75)), `oracle_result` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L240))  
**Exercised by tests** (5): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L202)), `tracked_levels_d_and_e_are_not_pending_only` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L256)), `tracked_pedestal_target_has_an_http_project_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L272)), `(top level)` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L4)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L20))  

| Member | Description |
| --- | --- |
| `Reader` | Parse forms and compare their structural representation. |
| `BuildRun` | Build a native executable, run it, and compare its effects. |
| `BuildError` | Build a source file and compare the expected diagnostic failure. |
| `Project` | Build and run a multi-file project fixture. |

### `Oracle`

**enum** · `pub` · [lines 79–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L79-L86)

```rust
pub enum Oracle
```

Relationship between a committed expectation and Clojure/JVM.

**Used by** (7): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L43)), `CaseManifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L148)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L453)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L74)), `oracle_result` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L248)), `(top level)` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L7)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L260))  
**Exercised by tests** (6): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L203)), `tracked_io_gate_has_three_scenarios_per_native_api` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L306)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L8)), `counts_catalog_scenarios_instead_of_fixture_count` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L56)), `rejects_unknown_and_orphan_level_a_fixtures` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L91)), `excluded_scenario_is_not_part_of_the_denominator` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L120))  

| Member | Description |
| --- | --- |
| `Equal` | The JVM result must equal the committed expectation. |
| `ExpectedDiff` | A documented JVM/native difference is expected. |
| `NotApplicable` | The case cannot be meaningfully evaluated by the JVM oracle. |

### `SymlinkFixture`

**struct** · `pub` · [lines 91–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L91-L96)

```rust
pub struct SymlinkFixture
```

A symbolic link to create or require relative to a case sandbox.

**Used by** (3): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L43)), `RunConfig` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L119)), `create_fixture_symlink` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L69))  
**Exercised by tests** (1): `workspace_preserves_files_when_directory_or_symlink_creation_fails` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L249))  

| Member | Description |
| --- | --- |
| `path` | Relative link path. |
| `target` | Link target as stored in the symbolic link. |

### `RunConfig`

**struct** · `pub` · [lines 101–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L101-L129)

```rust
pub struct RunConfig
```

Process and filesystem settings for an executable case.

**Used by** (3): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L43)), `CaseManifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L162)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L403))  
**Calls** (1): [`SymlinkFixture`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (3): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L209)), `(top level)` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L4)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L27))  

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

**struct** · `pub` · [lines 134–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L134-L163)

```rust
pub struct CaseManifest
```

Validated contents of a fixture's `case.toml`.

**Used by** (4): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L42)), `Case` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L169)), `load_case` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L315)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L360))  
**Calls** (5): [`CaseClass`](clojure-test-support-src-manifest_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`RunConfig`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (3): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L196)), `(top level)` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L4)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L10))  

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

**struct** · `pub` · [lines 167–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L167-L174)

```rust
pub struct Case
```

A discovered manifest together with its fixture directory.

**Used by** (17): `execute_case` in [execution.rs](clojure-test-support-src-execution_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L196)), `execute_target` in [execution.rs](clojure-test-support-src-execution_rs) ([L268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L268)), `execute_reader` in [execution.rs](clojure-test-support-src-execution_rs) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L289)), `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L342)), `compare_stream` in [execution.rs](clojure-test-support-src-execution_rs) ([L460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L460)), `execute_build_error` in [execution.rs](clojure-test-support-src-execution_rs) ([L502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L502)), `normalize_text` in [execution.rs](clojure-test-support-src-execution_rs) ([L680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L680)), `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L42)), `matches` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L191)), `discover_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L258)), `load_case` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L312)), `list_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L519)) and 5 more  
**Calls** (1): [`CaseManifest`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (3): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L195)), `case` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L8)), `compile_time_schema_contract` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L132))  

| Member | Description |
| --- | --- |
| `manifest` | Parsed and validated manifest. |
| `directory` | Absolute or caller-relative directory containing the fixture. |
| `source_roots` | Resolved `run.source_roots` directories, in manifest order. |

### `Filters`

**struct** · `pub` · [lines 178–187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L178-L187)

```rust
pub struct Filters
```

Optional selectors applied after fixture discovery and validation.

**Used by** (9): `VerifyOptions` in [execution.rs](clojure-test-support-src-execution_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L33)), `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L43)), `(top level)` in [main.rs](clojure-test-support-src-main_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L11)), `Common` in [main.rs](clojure-test-support-src-main_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L21)), `parse_common` in [main.rs](clojure-test-support-src-main_rs) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L186)), `print_usage` in [main.rs](clojure-test-support-src-main_rs) ([L255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L255)), `(top level)` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L189)), `list_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L519)), `OracleOptions` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L40))  
**Calls** (1): [`CaseStatus`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (9): `fixture` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L34)), `verification_rejects_invalid_worker_counts_and_missing_compilers` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L271)), `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L214)), `build_run_applies_stdin_args_env_exit_and_filesystem_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L450)), `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L579](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L579)), `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L643](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L643)), `xfail_that_passes_fails_the_suite` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L677](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L677)), `manual_oracle_checks_version_and_can_bless` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L715](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L715)), `build_run_passes_each_source_root_to_the_compiler` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L819](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L819))  

| Member | Description |
| --- | --- |
| `level` | Exact level to retain. |
| `area` | Substring that must occur in the case area. |
| `status` | Exact lifecycle status to retain. |
| `namespace` | Substring that must occur in the optional namespace. |

### `Filters::matches`

**method** · `pub` · in `impl Filters` · [lines 191–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L191-L210)

```rust
pub fn matches(&self, case: &Case) -> bool
```

Returns whether `case` satisfies every configured selector.

**Used by** (3): `verify` in [execution.rs](clojure-test-support-src-execution_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L152)), `list_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L523)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L72))  
**Calls** (1): [`Case`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (1): `filters_by_level_area_status_and_namespace` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L220))  

### `parse_level`

**fn** · `pub` · [lines 219–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L219-L230)

```rust
pub fn parse_level(value: &str) -> Result<Level, String>
```

Parses a conformance level accepted by the command-line interface.

#### Errors

Returns a message when `value` is not one of `A` through `E`,
case-insensitively.

**Used by** (1): `parse_common` in [main.rs](clojure-test-support-src-main_rs) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L209))  
**Exercised by tests** (1): `parses_filters_and_rejects_invalid_values` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L64))  

### `parse_status`

**fn** · `pub` · [lines 237–246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L237-L246)

```rust
pub fn parse_status(value: &str) -> Result<CaseStatus, String>
```

Parses a manifest lifecycle status.

#### Errors

Returns a message unless `value` is `active`, `xfail`, or `pending`.

**Used by** (1): `parse_common` in [main.rs](clojure-test-support-src-main_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L211))  
**Calls** (1): [`CaseStatus`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (1): `parses_filters_and_rejects_invalid_values` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L67))  

### `discover_cases`

**fn** · `pub` · [lines 258–296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L258-L296)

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

**Used by** (5): `checksum_entries` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L20)), `verify` in [execution.rs](clojure-test-support-src-execution_rs) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L149)), `list_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L520](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L520)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L68)), `load_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L138))  
**Calls** (4): [`len`](clojure-span-src-lib_rs), [`Case`](clojure-test-support-src-manifest_rs), [`collect_manifests`](clojure-test-support-src-manifest_rs), [`load_case`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (14): `workspace_rejects_file_destinations_and_missing_snapshot_roots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L130)), `workspace_reports_nested_copy_failures_and_escaped_snapshots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L154)), `workspace_preserves_files_when_directory_or_symlink_creation_fails` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L243)), `text_oracle_streams_reject_invalid_utf8_in_either_direction` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L302)), `discovers_and_sorts_valid_cases` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L82)), `rejects_duplicate_ids_and_missing_required_files` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L96)), `rejects_unknown_toml_fields_and_wrong_level_directories` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L109)), `validates_process_contract_schema_and_rejects_unsafe_paths` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L141)), `compares_binary_stream_expectations` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L172)), `tracked_levels_d_and_e_are_not_pending_only` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L231)), `tracked_pedestal_target_has_an_http_project_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L264)), `tracked_io_gate_has_three_scenarios_per_native_api` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L292)) and 2 more  

### `collect_manifests`

**fn** · `pub(crate)` · [lines 298–310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L298-L310)

```rust
pub(crate) fn collect_manifests(directory: &Path, output: &mut Vec<PathBuf>) -> io::Result<()>
```

*undocumented.*

**Used by** (1): `discover_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L266))  

### `load_case`

**fn** · `pub(crate)` · [lines 312–329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L312-L329)

```rust
pub(crate) fn load_case(root: &Path, manifest_path: &Path) -> Result<Case, String>
```

*undocumented.*

**Used by** (1): `discover_cases` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L276))  
**Calls** (4): [`Case`](clojure-test-support-src-manifest_rs), [`CaseManifest`](clojure-test-support-src-manifest_rs), [`resolve_source_roots`](clojure-test-support-src-manifest_rs), [`validate_manifest`](clojure-test-support-src-manifest_rs)  

### `resolve_source_roots`

**fn** · `pub(crate)` · [lines 337–355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L337-L355)

```rust
pub(crate) fn resolve_source_roots(root: &Path, roots: &[String]) -> Result<Vec<PathBuf>, String>
```

Resolves `run.source_roots` against the parent of the conformance `root`.

#### Errors

Returns a message for a path that is not made of relative normal components,
a root without a parent directory, or a path that is not an existing directory.

**Used by** (1): `load_case` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L322))  
**Calls** (2): [`map`](clojure-span-src-lib_rs), [`safe_join`](clojure-test-support-src-manifest_rs)  

### `validate_manifest`

**fn** · `pub(crate)` · [lines 357–487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L357-L487)

```rust
pub(crate) fn validate_manifest(
    root: &Path,
    directory: &Path,
    manifest: &CaseManifest,
) -> Result<(), String>
```

*undocumented.*

**Used by** (1): `load_case` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L321))  
**Calls** (9): [`CaseClass`](clojure-test-support-src-manifest_rs), [`CaseManifest`](clojure-test-support-src-manifest_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`RunConfig`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs), [`directory`](clojure-test-support-src-manifest_rs), [`safe_join`](clojure-test-support-src-manifest_rs), [`validate_relative_path`](clojure-test-support-src-manifest_rs)  

### `validate_relative_path`

**fn** · `pub(crate)` · [lines 489–504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L489-L504)

```rust
pub(crate) fn validate_relative_path(value: &str) -> Result<(), String>
```

*undocumented.*

**Used by** (2): `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L419)), `safe_join` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L507))  

### `safe_join`

**fn** · `pub(crate)` · [lines 506–509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L506-L509)

```rust
pub(crate) fn safe_join(base: &Path, relative: &str) -> Result<PathBuf, String>
```

*undocumented.*

**Used by** (5): `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L399)), `resolve_source_roots` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L347)), `validate_manifest` in [manifest.rs](clojure-test-support-src-manifest_rs) ([L407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L407)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L130)), `create_fixture_symlink` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L70))  
**Calls** (1): [`validate_relative_path`](clojure-test-support-src-manifest_rs)  

### `list_cases`

**fn** · `pub` · [lines 519–526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L519-L526)

```rust
pub fn list_cases(root: &Path, filters: &Filters) -> Result<Vec<Case>, String>
```

Discovers the complete suite and returns cases selected by `filters`.

Validation always covers the complete suite, including filtered-out cases.

#### Errors

Propagates discovery and manifest-validation failures from
`discover_cases`.

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L67))  
**Calls** (5): [`map`](clojure-span-src-lib_rs), [`Case`](clojure-test-support-src-manifest_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`matches`](clojure-test-support-src-manifest_rs)  
**Exercised by tests** (1): `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L591](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L591))
