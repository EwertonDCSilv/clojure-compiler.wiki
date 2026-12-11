# `src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/tests/unit/reader_coverage](clojure-test-support-tests-unit-reader_coverage) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs) · **Language:** Rust · **Lines:** 135 · **Functions:** 2 (0 documented)

## Overview

Unit tests for reader_coverage.rs.

## At a glance

- **Defines:** 2 fn, 3 test
- **Depends on:** [manifest.rs](clojure-test-support-src-manifest_rs) (14), [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) (12)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L8) | fn | `case` | *undocumented* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L35) | test | `counts_catalog_scenarios_instead_of_fixture_count` | *test; its name states the checked behavior* |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L71) | test | `rejects_unknown_and_orphan_level_a_fixtures` | *test; its name states the checked behavior* |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L100) | test | `excluded_scenario_is_not_part_of_the_denominator` | *test; its name states the checked behavior* |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L131) | fn | `compile_time_schema_contract` | *undocumented* |

## Items

### `case`

**fn** · `private` · [lines 8–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L8-L32)

```rust
fn case(id: &str, status: CaseStatus, oracle: Oracle) -> Case
```

*undocumented.*

**Calls** (7): [`Case`](clojure-test-support-src-manifest_rs), [`CaseClass`](clojure-test-support-src-manifest_rs), [`CaseManifest`](clojure-test-support-src-manifest_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`RunConfig`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs)  

### `counts_catalog_scenarios_instead_of_fixture_count`

**test** · `private` · [lines 35–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L35-L68)

```rust
fn counts_catalog_scenarios_instead_of_fixture_count()
```

*test; its name states the checked behavior.*

**Calls** (5): [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`Capability`](clojure-test-support-src-reader_coverage_rs), [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`measure_reader_coverage`](clojure-test-support-src-reader_coverage_rs)  

### `rejects_unknown_and_orphan_level_a_fixtures`

**test** · `private` · [lines 71–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L71-L97)

```rust
fn rejects_unknown_and_orphan_level_a_fixtures()
```

*test; its name states the checked behavior.*

**Calls** (5): [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`Capability`](clojure-test-support-src-reader_coverage_rs), [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`measure_reader_coverage`](clojure-test-support-src-reader_coverage_rs)  

### `excluded_scenario_is_not_part_of_the_denominator`

**test** · `private` · [lines 100–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L100-L128)

```rust
fn excluded_scenario_is_not_part_of_the_denominator()
```

*test; its name states the checked behavior.*

**Calls** (6): [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`Capability`](clojure-test-support-src-reader_coverage_rs), [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`ScenarioName`](clojure-test-support-src-reader_coverage_rs), [`measure_reader_coverage`](clojure-test-support-src-reader_coverage_rs)  

### `compile_time_schema_contract`

**fn** · `private` · [lines 131–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L131-L135)

```rust
fn compile_time_schema_contract()
```

*undocumented.*

**Calls** (3): [`Case`](clojure-test-support-src-manifest_rs), [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`ReaderCoverageReport`](clojure-test-support-src-reader_coverage_rs)
