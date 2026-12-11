# `src/compiler/clojure-test-support/src/reader_coverage.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [reader_coverage.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs) · **Language:** Rust · **Lines:** 428 · **Functions:** 7 (7 documented)

## Overview

Measures Clojure 1.12.5 reader coverage against a frozen capability catalog.

The catalog supplies the denominator independently of the fixtures that
happen to exist. Each capability owns normal, boundary, and error scenarios;
a scenario may be excluded only through an explicit not-applicable decision.

## At a glance

- **Defines:** 2 const, 1 enum, 6 fn, 1 method, 5 struct
- **Entry points** (public or exported): `load_reader_coverage`, `reader_coverage_summary`
- **Used by:** [lib.rs](clojure-test-support-src-lib_rs) (3), [main.rs](clojure-test-support-src-main_rs) (2)
- **Depends on:** [manifest.rs](clojure-test-support-src-manifest_rs) (4), [lib.rs](clojure-span-src-lib_rs) (3)
- **Exercised by tests in:** [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) (12)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L14) | const | `SCHEMA_VERSION` | Supported reader catalog schema version. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L16) | const | `GAP_ISSUE_BASE_URL` | Prefix of the issue link reported for a coverage gap. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L21) | struct | `ReaderCatalog` | The reader capability catalog: its header and every capability. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L32) | struct | `Capability` | One reader capability with its tracking issue and conformance scenarios. |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L52) | enum | `ScenarioName` | The three scenarios every capability is measured on. |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L60) | method | `ScenarioName::label` | Lowercase name used in case identifiers and reports. |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L71) | struct | `ReaderCoverageReport` | Machine-readable reader coverage result. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L96) | struct | `CapabilityCoverage` | Completion state for catalog capabilities. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L109) | struct | `ScenarioCoverage` | Counts for the frozen normal/boundary/error scenario denominator. |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L136) | fn | `load_reader_coverage` | Loads, validates, and measures a reader coverage catalog. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L149) | fn | `reader_coverage_summary` | Formats the stable human-readable reader coverage summary. |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L189) | fn | `measure_reader_coverage` | Measures the catalog against the suite. |
| [339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L339) | fn | `validate_catalog_header` | Records errors for an unsupported schema version, a Clojure version other than 1.12.5 or an empty reference. |
| [362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L362) | fn | `validate_capability` | Records errors for an invalid or repeated identifier, an empty field, a non-positive issue or dependency, or invalid scenario exclusions. |
| [417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L417) | fn | `percentage` | `numerator` as a percentage of `denominator`, 0 when it is 0. |

## Items

### `SCHEMA_VERSION`

**const** · `pub(in ::reader_coverage)` · [lines 14–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L14)

```rust
const SCHEMA_VERSION: u32
```

Supported reader catalog schema version.

**Used by** (1): `validate_catalog_header` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L340))  

### `GAP_ISSUE_BASE_URL`

**const** · `pub(in ::reader_coverage)` · [lines 16–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L16)

```rust
const GAP_ISSUE_BASE_URL: &str
```

Prefix of the issue link reported for a coverage gap.

**Used by** (1): `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L331))  

### `ReaderCatalog`

**struct** · `pub(in ::reader_coverage)` · [lines 21–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L21-L27)

```rust
struct ReaderCatalog
```

The reader capability catalog: its header and every capability.

**Used by** (3): `load_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L142)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L190)), `validate_catalog_header` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L339))  
**Calls** (1): [`Capability`](clojure-test-support-src-reader_coverage_rs)  
**Exercised by tests** (4): `counts_catalog_scenarios_instead_of_fixture_count` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L37)), `rejects_unknown_and_orphan_level_a_fixtures` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L73)), `excluded_scenario_is_not_part_of_the_denominator` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L102)), `compile_time_schema_contract` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L134))  

| Member | Description |
| --- | --- |
| `schema_version` | — |
| `clojure_version` | — |
| `reference` | — |
| `capabilities` | — |

### `Capability`

**struct** · `pub(in ::reader_coverage)` · [lines 32–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L32-L47)

```rust
struct Capability
```

One reader capability with its tracking issue and conformance scenarios.

**Used by** (2): `ReaderCatalog` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L26)), `validate_capability` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L363))  
**Calls** (1): [`ScenarioName`](clojure-test-support-src-reader_coverage_rs)  
**Exercised by tests** (3): `counts_catalog_scenarios_instead_of_fixture_count` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L41)), `rejects_unknown_and_orphan_level_a_fixtures` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L77)), `excluded_scenario_is_not_part_of_the_denominator` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L106))  

| Member | Description |
| --- | --- |
| `id` | — |
| `category` | — |
| `syntax` | — |
| `source` | — |
| `behavior` | — |
| `issue` | — |
| `dependencies` | — |
| `decision` | — |
| `normal` | — |
| `boundary` | — |
| `error` | — |
| `not_applicable` | — |

### `ScenarioName`

**enum** · `pub(in ::reader_coverage)` · [lines 52–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L52-L56)

```rust
enum ScenarioName
```

The three scenarios every capability is measured on.

**Used by** (3): `Capability` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L46)), `(top level)` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L58)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L212))  
**Exercised by tests** (1): `excluded_scenario_is_not_part_of_the_denominator` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L118))  

| Member | Description |
| --- | --- |
| `Normal` | — |
| `Boundary` | — |
| `Error` | — |

### `ScenarioName::label`

**method** · `pub(in ::reader_coverage)` · in `impl ScenarioName` · [lines 60–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L60-L66)

```rust
fn label(self) -> &'static str
```

Lowercase name used in case identifiers and reports.

### `ReaderCoverageReport`

**struct** · `pub` · [lines 71–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L71-L92)

```rust
pub struct ReaderCoverageReport
```

Machine-readable reader coverage result.

**Used by** (4): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L24)), `load_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L139)), `reader_coverage_summary` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L149)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L192))  
**Calls** (2): [`CapabilityCoverage`](clojure-test-support-src-reader_coverage_rs), [`ScenarioCoverage`](clojure-test-support-src-reader_coverage_rs)  
**Exercised by tests** (1): `compile_time_schema_contract` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L134))  

| Member | Description |
| --- | --- |
| `schema_version` | Catalog schema understood by this runner. |
| `clojure_version` | Clojure version whose reader surface defines the denominator. |
| `reference` | Official source used to freeze the catalog. |
| `capabilities` | Capability-level completion. |
| `scenarios` | Scenario-level lifecycle and oracle evidence. |
| `traceability_percent` | Percentage of applicable scenarios connected to at least one fixture. |
| `native_support_percent` | Percentage of applicable scenarios backed by active native fixtures. |
| `strict_oracle_parity_percent` | Percentage of applicable scenarios backed by active, equal JVM evidence. |
| `strict_remaining` | Applicable scenarios without strict equal JVM evidence. |
| `issue_base_url` | Stable issue URL prefix used by catalog entries. |

### `CapabilityCoverage`

**struct** · `pub` · [lines 96–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L96-L105)

```rust
pub struct CapabilityCoverage
```

Completion state for catalog capabilities.

**Used by** (3): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L24)), `ReaderCoverageReport` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L79)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L202))  

| Member | Description |
| --- | --- |
| `total` | Number of cataloged capabilities. |
| `complete` | Capabilities whose applicable scenarios are all active. |
| `partial` | Capabilities with at least one, but not all, active scenarios. |
| `missing` | Capabilities with no active scenario. |

### `ScenarioCoverage`

**struct** · `pub` · [lines 109–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L109-L128)

```rust
pub struct ScenarioCoverage
```

Counts for the frozen normal/boundary/error scenario denominator.

**Used by** (3): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/lib.rs#L25)), `ReaderCoverageReport` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L81)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L206))  

| Member | Description |
| --- | --- |
| `applicable` | Scenarios included in the denominator. |
| `excluded` | Explicitly justified scenarios excluded from the denominator. |
| `active` | Applicable scenarios whose fixtures are all active. |
| `xfail` | Applicable scenarios containing a known expected-failure fixture. |
| `pending` | Applicable scenarios containing a pending fixture. |
| `missing` | Applicable scenarios without any fixture. |
| `oracle_equal` | Active scenarios whose fixtures all require equality with the JVM. |
| `expected_diff` | Active scenarios containing a declared JVM/native difference. |
| `oracle_not_applicable` | Active scenarios without an applicable JVM oracle. |

### `load_reader_coverage`

**fn** · `pub` · [lines 136–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L136-L146)

```rust
pub fn load_reader_coverage(
    catalog_path: &Path,
    conformance_root: &Path,
) -> Result<ReaderCoverageReport, String>
```

Loads, validates, and measures a reader coverage catalog.

#### Errors

Returns a stable validation error when the catalog is malformed, references
an unknown fixture, or omits an existing level-A fixture.

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L123))  
**Calls** (4): [`discover_cases`](clojure-test-support-src-manifest_rs), [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`ReaderCoverageReport`](clojure-test-support-src-reader_coverage_rs), [`measure_reader_coverage`](clojure-test-support-src-reader_coverage_rs)  

### `reader_coverage_summary`

**fn** · `pub` · [lines 149–177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L149-L177)

```rust
pub fn reader_coverage_summary(report: &ReaderCoverageReport) -> String
```

Formats the stable human-readable reader coverage summary.

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L124))  
**Calls** (1): [`ReaderCoverageReport`](clojure-test-support-src-reader_coverage_rs)  

### `measure_reader_coverage`

**fn** · `pub(in ::reader_coverage)` · [lines 189–335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L189-L335)

```rust
fn measure_reader_coverage(
    catalog: ReaderCatalog,
    cases: &[Case],
) -> Result<ReaderCoverageReport, String>
```

Measures the catalog against the suite.

Each applicable scenario names level-A cases whose statuses and oracles
classify it; a scenario without cases counts as missing. Every level-A case
must be cataloged.

#### Errors

Returns every catalog error, sorted in one message: an unknown, repeated
or non-level-A fixture, or an uncataloged level-A case.

**Used by** (1): `load_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L145))  
**Calls** (14): [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Case`](clojure-test-support-src-manifest_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`CapabilityCoverage`](clojure-test-support-src-reader_coverage_rs), [`GAP_ISSUE_BASE_URL`](clojure-test-support-src-reader_coverage_rs), [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`ReaderCoverageReport`](clojure-test-support-src-reader_coverage_rs), [`ScenarioCoverage`](clojure-test-support-src-reader_coverage_rs), [`ScenarioName`](clojure-test-support-src-reader_coverage_rs), [`percentage`](clojure-test-support-src-reader_coverage_rs), [`validate_capability`](clojure-test-support-src-reader_coverage_rs), [`validate_catalog_header`](clojure-test-support-src-reader_coverage_rs)  
**Exercised by tests** (3): `counts_catalog_scenarios_instead_of_fixture_count` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L62)), `rejects_unknown_and_orphan_level_a_fixtures` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L94)), `excluded_scenario_is_not_part_of_the_denominator` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L123))  

### `validate_catalog_header`

**fn** · `pub(in ::reader_coverage)` · [lines 339–358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L339-L358)

```rust
fn validate_catalog_header(catalog: &ReaderCatalog, errors: &mut Vec<String>)
```

Records errors for an unsupported schema version, a Clojure version other
than 1.12.5 or an empty reference.

**Used by** (1): `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L194))  
**Calls** (2): [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`SCHEMA_VERSION`](clojure-test-support-src-reader_coverage_rs)  

### `validate_capability`

**fn** · `pub(in ::reader_coverage)` · [lines 362–414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L362-L414)

```rust
fn validate_capability(
    capability: &Capability,
    ids: &mut HashSet<String>,
    errors: &mut Vec<String>,
)
```

Records errors for an invalid or repeated identifier, an empty field, a
non-positive issue or dependency, or invalid scenario exclusions.

**Used by** (1): `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L209))  
**Calls** (2): [`len`](clojure-span-src-lib_rs), [`Capability`](clojure-test-support-src-reader_coverage_rs)  

### `percentage`

**fn** · `pub(in ::reader_coverage)` · [lines 417–423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L417-L423)

```rust
fn percentage(numerator: usize, denominator: usize) -> f64
```

`numerator` as a percentage of `denominator`, 0 when it is 0.

**Used by** (1): `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/reader_coverage.rs#L327))
