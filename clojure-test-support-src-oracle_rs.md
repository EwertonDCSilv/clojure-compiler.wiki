# `src/compiler/clojure-test-support/src/oracle.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [oracle.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs) · **Language:** Rust · **Lines:** 317 · **Functions:** 3 (1 documented)

## Overview

Optional Clojure/JVM oracle: checking or refreshing eligible expectations.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L17) | enum | `OracleMode` | Operation performed by the optional Clojure/JVM oracle. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L26) | struct | `OracleOptions` | Paths, JVM configuration, and selectors for `run_oracle`. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L54) | fn | `run_oracle` | Runs the explicit Clojure/JVM comparison or blessing workflow. |
| [205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L205) | fn | `verify_oracle_version` | *undocumented* |
| [234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L234) | fn | `oracle_result` | *undocumented* |

## Items

### `OracleMode`

**enum** · `pub` · [lines 17–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L17-L22)

```rust
pub enum OracleMode
```

Operation performed by the optional Clojure/JVM oracle.

| Member | Description |
| --- | --- |
| `Check` | Compare JVM results with committed expectations without modifying them. |
| `Bless` | Replace eligible committed expectations with JVM results. |

### `OracleOptions`

**struct** · `pub` · [lines 26–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L26-L41)

```rust
pub struct OracleOptions
```

Paths, JVM configuration, and selectors for `run_oracle`.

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

**fn** · `pub` · [lines 54–203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L54-L203)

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

### `verify_oracle_version`

**fn** · `pub(crate)` · [lines 205–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L205-L232)

```rust
pub(crate) fn verify_oracle_version(options: &OracleOptions) -> Result<(), String>
```

*undocumented.*

### `oracle_result`

**fn** · `pub(crate)` · [lines 234–316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L234-L316)

```rust
pub(crate) fn oracle_result(
    mode: OracleMode,
    case: &Case,
    stdout: &[u8],
) -> Result<(ResultKind, String, Option<String>), String>
```

*undocumented.*
