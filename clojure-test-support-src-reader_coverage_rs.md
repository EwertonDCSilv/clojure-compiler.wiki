# `src/compiler/clojure-test-support/src/reader_coverage.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [reader_coverage.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs) · **Language:** Rust · **Lines:** 407 · **Functions:** 7 (2 documented)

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
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L13) | const | `SCHEMA_VERSION` | *undocumented* |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L14) | const | `GAP_ISSUE_BASE_URL` | *undocumented* |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L18) | struct | `ReaderCatalog` | *undocumented* |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L28) | struct | `Capability` | *undocumented* |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L47) | enum | `ScenarioName` | *undocumented* |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L54) | method | `ScenarioName::label` | *undocumented* |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L65) | struct | `ReaderCoverageReport` | Machine-readable reader coverage result. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L90) | struct | `CapabilityCoverage` | Completion state for catalog capabilities. |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L103) | struct | `ScenarioCoverage` | Counts for the frozen normal/boundary/error scenario denominator. |
| [130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L130) | fn | `load_reader_coverage` | Loads, validates, and measures a reader coverage catalog. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L143) | fn | `reader_coverage_summary` | Formats the stable human-readable reader coverage summary. |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L173) | fn | `measure_reader_coverage` | *undocumented* |
| [321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L321) | fn | `validate_catalog_header` | *undocumented* |
| [342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L342) | fn | `validate_capability` | *undocumented* |
| [396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L396) | fn | `percentage` | *undocumented* |

## Items

### `SCHEMA_VERSION`

**const** · `pub(in ::reader_coverage)` · [lines 13–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L13)

```rust
const SCHEMA_VERSION: u32
```

*undocumented.*

**Used by** (1): `validate_catalog_header` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L322))  

### `GAP_ISSUE_BASE_URL`

**const** · `pub(in ::reader_coverage)` · [lines 14–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L14)

```rust
const GAP_ISSUE_BASE_URL: &str
```

*undocumented.*

**Used by** (1): `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L315))  

### `ReaderCatalog`

**struct** · `pub(in ::reader_coverage)` · [lines 18–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L18-L24)

```rust
struct ReaderCatalog
```

*undocumented.*

**Used by** (3): `load_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L136)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L174)), `validate_catalog_header` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L321))  
**Calls** (1): [`Capability`](clojure-test-support-src-reader_coverage_rs)  
**Exercised by tests** (4): `counts_catalog_scenarios_instead_of_fixture_count` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L36)), `rejects_unknown_and_orphan_level_a_fixtures` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L72)), `excluded_scenario_is_not_part_of_the_denominator` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L101)), `compile_time_schema_contract` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L132))  

| Member | Description |
| --- | --- |
| `schema_version` | — |
| `clojure_version` | — |
| `reference` | — |
| `capabilities` | — |

### `Capability`

**struct** · `pub(in ::reader_coverage)` · [lines 28–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L28-L43)

```rust
struct Capability
```

*undocumented.*

**Used by** (2): `ReaderCatalog` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L23)), `validate_capability` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L343))  
**Calls** (1): [`ScenarioName`](clojure-test-support-src-reader_coverage_rs)  
**Exercised by tests** (3): `counts_catalog_scenarios_instead_of_fixture_count` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L40)), `rejects_unknown_and_orphan_level_a_fixtures` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L76)), `excluded_scenario_is_not_part_of_the_denominator` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L105))  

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

**enum** · `pub(in ::reader_coverage)` · [lines 47–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L47-L51)

```rust
enum ScenarioName
```

*undocumented.*

**Used by** (3): `Capability` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L42)), `(top level)` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L53)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L196))  
**Exercised by tests** (1): `excluded_scenario_is_not_part_of_the_denominator` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L117))  

| Member | Description |
| --- | --- |
| `Normal` | — |
| `Boundary` | — |
| `Error` | — |

### `ScenarioName::label`

**method** · `pub(in ::reader_coverage)` · in `impl ScenarioName` · [lines 54–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L54-L60)

```rust
fn label(self) -> &'static str
```

*undocumented.*

### `ReaderCoverageReport`

**struct** · `pub` · [lines 65–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L65-L86)

```rust
pub struct ReaderCoverageReport
```

Machine-readable reader coverage result.

**Used by** (4): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L24)), `load_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L133)), `reader_coverage_summary` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L143)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L176))  
**Calls** (2): [`CapabilityCoverage`](clojure-test-support-src-reader_coverage_rs), [`ScenarioCoverage`](clojure-test-support-src-reader_coverage_rs)  
**Exercised by tests** (1): `compile_time_schema_contract` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L132))  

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

**struct** · `pub` · [lines 90–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L90-L99)

```rust
pub struct CapabilityCoverage
```

Completion state for catalog capabilities.

**Used by** (3): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L24)), `ReaderCoverageReport` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L73)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L186))  

| Member | Description |
| --- | --- |
| `total` | Number of cataloged capabilities. |
| `complete` | Capabilities whose applicable scenarios are all active. |
| `partial` | Capabilities with at least one, but not all, active scenarios. |
| `missing` | Capabilities with no active scenario. |

### `ScenarioCoverage`

**struct** · `pub` · [lines 103–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L103-L122)

```rust
pub struct ScenarioCoverage
```

Counts for the frozen normal/boundary/error scenario denominator.

**Used by** (3): `(top level)` in [lib.rs](clojure-test-support-src-lib_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L25)), `ReaderCoverageReport` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L75)), `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L190))  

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

**fn** · `pub` · [lines 130–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L130-L140)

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

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L113))  
**Calls** (4): [`discover_cases`](clojure-test-support-src-manifest_rs), [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`ReaderCoverageReport`](clojure-test-support-src-reader_coverage_rs), [`measure_reader_coverage`](clojure-test-support-src-reader_coverage_rs)  

### `reader_coverage_summary`

**fn** · `pub` · [lines 143–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L143-L171)

```rust
pub fn reader_coverage_summary(report: &ReaderCoverageReport) -> String
```

Formats the stable human-readable reader coverage summary.

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L114))  
**Calls** (1): [`ReaderCoverageReport`](clojure-test-support-src-reader_coverage_rs)  

### `measure_reader_coverage`

**fn** · `pub(in ::reader_coverage)` · [lines 173–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L173-L319)

```rust
fn measure_reader_coverage(
    catalog: ReaderCatalog,
    cases: &[Case],
) -> Result<ReaderCoverageReport, String>
```

*undocumented.*

**Used by** (1): `load_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L139))  
**Calls** (14): [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Case`](clojure-test-support-src-manifest_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`CapabilityCoverage`](clojure-test-support-src-reader_coverage_rs), [`GAP_ISSUE_BASE_URL`](clojure-test-support-src-reader_coverage_rs), [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`ReaderCoverageReport`](clojure-test-support-src-reader_coverage_rs), [`ScenarioCoverage`](clojure-test-support-src-reader_coverage_rs), [`ScenarioName`](clojure-test-support-src-reader_coverage_rs), [`percentage`](clojure-test-support-src-reader_coverage_rs), [`validate_capability`](clojure-test-support-src-reader_coverage_rs), [`validate_catalog_header`](clojure-test-support-src-reader_coverage_rs)  
**Exercised by tests** (3): `counts_catalog_scenarios_instead_of_fixture_count` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L61)), `rejects_unknown_and_orphan_level_a_fixtures` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L93)), `excluded_scenario_is_not_part_of_the_denominator` in [mod.rs](clojure-test-support-tests-unit-reader_coverage-mod_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L122))  

### `validate_catalog_header`

**fn** · `pub(in ::reader_coverage)` · [lines 321–340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L321-L340)

```rust
fn validate_catalog_header(catalog: &ReaderCatalog, errors: &mut Vec<String>)
```

*undocumented.*

**Used by** (1): `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L178))  
**Calls** (2): [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`SCHEMA_VERSION`](clojure-test-support-src-reader_coverage_rs)  

### `validate_capability`

**fn** · `pub(in ::reader_coverage)` · [lines 342–394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L342-L394)

```rust
fn validate_capability(
    capability: &Capability,
    ids: &mut HashSet<String>,
    errors: &mut Vec<String>,
)
```

*undocumented.*

**Used by** (1): `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L193))  
**Calls** (2): [`len`](clojure-span-src-lib_rs), [`Capability`](clojure-test-support-src-reader_coverage_rs)  

### `percentage`

**fn** · `pub(in ::reader_coverage)` · [lines 396–402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L396-L402)

```rust
fn percentage(numerator: usize, denominator: usize) -> f64
```

*undocumented.*

**Used by** (1): `measure_reader_coverage` in [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) ([L311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L311))
