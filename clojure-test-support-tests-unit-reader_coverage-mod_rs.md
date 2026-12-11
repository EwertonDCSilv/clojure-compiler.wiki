# `src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/tests/unit/reader_coverage](clojure-test-support-tests-unit-reader_coverage) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs) · **Language:** Rust · **Lines:** 137 · **Functions:** 2 (2 documented)

## Overview

Unit tests for reader_coverage.rs.

## At a glance

- **Defines:** 2 fn, 3 test
- **Depends on:** [manifest.rs](clojure-test-support-src-manifest_rs) (14), [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) (12)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L9) | fn | `case` | A level-A reader case with the given identifier, status and oracle. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L36) | test | `counts_catalog_scenarios_instead_of_fixture_count` | *test; its name states the checked behavior* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L72) | test | `rejects_unknown_and_orphan_level_a_fixtures` | *test; its name states the checked behavior* |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L101) | test | `excluded_scenario_is_not_part_of_the_denominator` | *test; its name states the checked behavior* |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L133) | fn | `compile_time_schema_contract` | Fails to compile if the signature of `measure_reader_coverage` changes. |

## Items

### `case`

**fn** · `private` · [lines 9–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L9-L33)

```rust
fn case(id: &str, status: CaseStatus, oracle: Oracle) -> Case
```

A level-A reader case with the given identifier, status and oracle.

**Calls** (7): [`Case`](clojure-test-support-src-manifest_rs), [`CaseClass`](clojure-test-support-src-manifest_rs), [`CaseManifest`](clojure-test-support-src-manifest_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`RunConfig`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs)  

### `counts_catalog_scenarios_instead_of_fixture_count`

**test** · `private` · [lines 36–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L36-L69)

```rust
fn counts_catalog_scenarios_instead_of_fixture_count()
```

*test; its name states the checked behavior.*

**Calls** (5): [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`Capability`](clojure-test-support-src-reader_coverage_rs), [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`measure_reader_coverage`](clojure-test-support-src-reader_coverage_rs)  

### `rejects_unknown_and_orphan_level_a_fixtures`

**test** · `private` · [lines 72–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L72-L98)

```rust
fn rejects_unknown_and_orphan_level_a_fixtures()
```

*test; its name states the checked behavior.*

**Calls** (5): [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`Capability`](clojure-test-support-src-reader_coverage_rs), [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`measure_reader_coverage`](clojure-test-support-src-reader_coverage_rs)  

### `excluded_scenario_is_not_part_of_the_denominator`

**test** · `private` · [lines 101–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L101-L129)

```rust
fn excluded_scenario_is_not_part_of_the_denominator()
```

*test; its name states the checked behavior.*

**Calls** (6): [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`Capability`](clojure-test-support-src-reader_coverage_rs), [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`ScenarioName`](clojure-test-support-src-reader_coverage_rs), [`measure_reader_coverage`](clojure-test-support-src-reader_coverage_rs)  

### `compile_time_schema_contract`

**fn** · `private` · [lines 133–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/reader_coverage/mod.rs#L133-L137)

```rust
fn compile_time_schema_contract()
```

Fails to compile if the signature of `measure_reader_coverage` changes.

**Calls** (3): [`Case`](clojure-test-support-src-manifest_rs), [`ReaderCatalog`](clojure-test-support-src-reader_coverage_rs), [`ReaderCoverageReport`](clojure-test-support-src-reader_coverage_rs)
