# `src/compiler/clojure-test-support/src/main.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [main.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs) · **Language:** Rust · **Lines:** 291 · **Functions:** 5 (5 documented)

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
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L19) | struct | `Common` | Options shared by the `verify`, `list` and `oracle` commands. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L32) | fn | `main` | Entry point: exits successfully only when the command succeeded. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L51) | fn | `run` | Runs the command named by the first argument. |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L155) | struct | `ReaderCoverageOptions` | Options of the `reader-coverage` command. |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L168) | fn | `parse_reader_coverage` | Parses the `reader-coverage` options; paths default to the repository's suite, reader catalog and report directory. |
| [205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L205) | fn | `parse_common` | Parses the shared options and filters, with repository defaults for the suite, compiler and report directory. |
| [271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L271) | fn | `print_usage` | Prints the command-line usage. |

## Items

### `Common`

**struct** · `pub(crate)` · [lines 19–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L19-L29)

```rust
struct Common
```

Options shared by the `verify`, `list` and `oracle` commands.

**Used by** (1): `parse_common` in [main.rs](clojure-test-support-src-main_rs) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L205))  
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

**fn** · `pub(crate)` · [lines 32–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L32-L41)

```rust
fn main() -> ExitCode
```

Entry point: exits successfully only when the command succeeded.

### `run`

**fn** · `pub(crate)` · [lines 51–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L51-L152)

```rust
fn run(args: Vec<String>) -> Result<bool, String>
```

Runs the command named by the first argument.

Returns whether the command succeeded; without a command it prints the usage
and fails.

#### Errors

Returns a message for invalid options or a failed run.

**Calls** (12): [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`verify`](clojure-test-support-src-execution_rs), [`parse_common`](clojure-test-support-src-main_rs), [`parse_reader_coverage`](clojure-test-support-src-main_rs), [`list_cases`](clojure-test-support-src-manifest_rs), [`OracleMode`](clojure-test-support-src-oracle_rs), [`OracleOptions`](clojure-test-support-src-oracle_rs), [`run_oracle`](clojure-test-support-src-oracle_rs), [`load_reader_coverage`](clojure-test-support-src-reader_coverage_rs), [`reader_coverage_summary`](clojure-test-support-src-reader_coverage_rs), [`human_summary`](clojure-test-support-src-report_rs)  

### `ReaderCoverageOptions`

**struct** · `pub(crate)` · [lines 155–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L155-L160)

```rust
struct ReaderCoverageOptions
```

Options of the `reader-coverage` command.

**Used by** (1): `parse_reader_coverage` in [main.rs](clojure-test-support-src-main_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L168))  

| Member | Description |
| --- | --- |
| `root` | — |
| `catalog` | — |
| `report_directory` | — |
| `json` | — |

### `parse_reader_coverage`

**fn** · `pub(crate)` · [lines 168–196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L168-L196)

```rust
fn parse_reader_coverage(args: &[String]) -> Result<ReaderCoverageOptions, String>
```

Parses the `reader-coverage` options; paths default to the repository's suite,
reader catalog and report directory.

#### Errors

Returns a message for an unknown option or a missing value.

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L122))  
**Calls** (2): [`len`](clojure-span-src-lib_rs), [`ReaderCoverageOptions`](clojure-test-support-src-main_rs)  

### `parse_common`

**fn** · `pub(crate)` · [lines 205–268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L205-L268)

```rust
fn parse_common(args: &[String]) -> Result<Common, String>
```

Parses the shared options and filters, with repository defaults for the
suite, compiler and report directory.

#### Errors

Returns a message for an unknown option, a missing or invalid value, or
a job count outside 1 to 4.

**Used by** (1): `run` in [main.rs](clojure-test-support-src-main_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L62))  
**Calls** (6): [`len`](clojure-span-src-lib_rs), [`MAX_JOBS`](clojure-test-support-src-lib_rs), [`Common`](clojure-test-support-src-main_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`parse_level`](clojure-test-support-src-manifest_rs), [`parse_status`](clojure-test-support-src-manifest_rs)  

### `print_usage`

**fn** · `pub(crate)` · [lines 271–290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/main.rs#L271-L290)

```rust
fn print_usage()
```

Prints the command-line usage.

**Calls** (1): [`Filters`](clojure-test-support-src-manifest_rs)
