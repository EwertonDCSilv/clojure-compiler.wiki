# `src/compiler/clojure-test-support/src/reader_coverage.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [reader_coverage.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs) · **Language:** Rust · **Lines:** 407 · **Functions:** 7 (2 documented)

## Overview

Measures Clojure 1.12.5 reader coverage against a frozen capability catalog.

The catalog supplies the denominator independently of the fixtures that
happen to exist. Each capability owns normal, boundary, and error scenarios;
a scenario may be excluded only through an explicit not-applicable decision.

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

### `GAP_ISSUE_BASE_URL`

**const** · `pub(in ::reader_coverage)` · [lines 14–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L14)

```rust
const GAP_ISSUE_BASE_URL: &str
```

*undocumented.*

### `ReaderCatalog`

**struct** · `pub(in ::reader_coverage)` · [lines 18–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L18-L24)

```rust
struct ReaderCatalog
```

*undocumented.*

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

### `reader_coverage_summary`

**fn** · `pub` · [lines 143–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L143-L171)

```rust
pub fn reader_coverage_summary(report: &ReaderCoverageReport) -> String
```

Formats the stable human-readable reader coverage summary.

### `measure_reader_coverage`

**fn** · `pub(in ::reader_coverage)` · [lines 173–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L173-L319)

```rust
fn measure_reader_coverage(
    catalog: ReaderCatalog,
    cases: &[Case],
) -> Result<ReaderCoverageReport, String>
```

*undocumented.*

### `validate_catalog_header`

**fn** · `pub(in ::reader_coverage)` · [lines 321–340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L321-L340)

```rust
fn validate_catalog_header(catalog: &ReaderCatalog, errors: &mut Vec<String>)
```

*undocumented.*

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

### `percentage`

**fn** · `pub(in ::reader_coverage)` · [lines 396–402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/reader_coverage.rs#L396-L402)

```rust
fn percentage(numerator: usize, denominator: usize) -> f64
```

*undocumented.*
