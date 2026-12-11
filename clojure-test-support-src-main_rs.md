# `src/compiler/clojure-test-support/src/main.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [main.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs) · **Language:** Rust · **Lines:** 266 · **Functions:** 5 (0 documented)

## Overview

`clojure-conformance` command-line interface.

The executable exposes deterministic fixture verification and listing as
normal offline operations. JVM comparison and blessing are explicit oracle
commands that require the pinned Clojure classpath. All commands delegate
schema, isolation, comparison, checksum, and report behavior to
`clojure_test_support`.

## At a glance

- **Defines:** 5 fn, 2 struct
- **Depends on:** [manifest.rs](clojure-test-support-src-manifest_rs) (6), [lib.rs](clojure-span-src-lib_rs) (4), [oracle.rs](clojure-test-support-src-oracle_rs) (3), [reader_coverage.rs](clojure-test-support-src-reader_coverage_rs) (2), [execution.rs](clojure-test-support-src-execution_rs) (1), [lib.rs](clojure-test-support-src-lib_rs) (1), [report.rs](clojure-test-support-src-report_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L18) | struct | `Common` | *undocumented* |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L30) | fn | `main` | *undocumented* |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L41) | fn | `run` | *undocumented* |
| [144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L144) | struct | `ReaderCoverageOptions` | *undocumented* |
| [151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L151) | fn | `parse_reader_coverage` | *undocumented* |
| [181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L181) | fn | `parse_common` | *undocumented* |
| [246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L246) | fn | `print_usage` | *undocumented* |

## Items

### `Common`

**struct** · `pub(crate)` · [lines 18–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L18-L28)

```rust
struct Common
```

*undocumented.*

**Used by** (1): `parse_common` in [main.rs](clojure-test-support-src-main_rs) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L181))  
**Calls** (1): [`Filters`](clojure-test-support-src-manifest_rs)  

| Member | Description |
| --- | --- |
| `root` | — |
| `report_directory` | — |
| `filters` | — |
| `compiler` | — |
| `jobs` | — |
| `classpath` | — |
| `java` | — |
| `ir_optimization` | — |
| `ir_experiment` | — |

### `main`

**fn** · `pub(crate)` · [lines 30–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L30-L39)

```rust
fn main() -> ExitCode
```

*undocumented.*

### `run`

**fn** · `pub(crate)` · [lines 41–142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L41-L142)

```rust
fn run(args: Vec<String>) -> Result<bool, String>
```

*undocumented.*

**Calls** (12): [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`verify`](clojure-test-support-src-execution_rs), [`parse_common`](clojure-test-support-src-main_rs), [`parse_reader_coverage`](clojure-test-support-src-main_rs), [`list_cases`](clojure-test-support-src-manifest_rs), [`OracleMode`](clojure-test-support-src-oracle_rs), [`OracleOptions`](clojure-test-support-src-oracle_rs), [`run_oracle`](clojure-test-support-src-oracle_rs), [`load_reader_coverage`](clojure-test-support-src-reader_coverage_rs), [`reader_coverage_summary`](clojure-test-support-src-reader_coverage_rs), [`human_summary`](clojure-test-support-src-report_rs)  

### `ReaderCoverageOptions`

**struct** · `pub(crate)` · [lines 144–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L144-L149)

```rust
struct ReaderCoverageOptions
```

*undocumented.*

**Used by** (1): `parse_reader_coverage` in [main.rs](clojure-test-support-src-main_rs) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L151))  

| Member | Description |
| --- | --- |
| `root` | — |
| `catalog` | — |
| `report_directory` | — |
| `json` | — |

### `parse_reader_coverage`

**fn** · `pub(crate)` · [lines 151–179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L151-L179)

```rust
fn parse_reader_coverage(args: &[String]) -> Result<ReaderCoverageOptions, String>
```

*undocumented.*

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L112))  
**Calls** (2): [`len`](clojure-span-src-lib_rs), [`ReaderCoverageOptions`](clojure-test-support-src-main_rs)  

### `parse_common`

**fn** · `pub(crate)` · [lines 181–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L181-L244)

```rust
fn parse_common(args: &[String]) -> Result<Common, String>
```

*undocumented.*

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L52))  
**Calls** (6): [`len`](clojure-span-src-lib_rs), [`MAX_JOBS`](clojure-test-support-src-lib_rs), [`Common`](clojure-test-support-src-main_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`parse_level`](clojure-test-support-src-manifest_rs), [`parse_status`](clojure-test-support-src-manifest_rs)  

### `print_usage`

**fn** · `pub(crate)` · [lines 246–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L246-L265)

```rust
fn print_usage()
```

*undocumented.*

**Calls** (1): [`Filters`](clojure-test-support-src-manifest_rs)
