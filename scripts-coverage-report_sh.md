# `scripts/coverage-report.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [coverage-report.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh) · **Language:** Shell · **Lines:** 148 · **Functions:** 5 (5 documented)

## Overview

Produces and validates deterministic coverage reports from cargo-llvm-cov JSON.

## At a glance

- **Defines:** 5 shell function
- **Used by:** [coverage.sh](scripts-coverage_sh) (1)
- **Exercised by tests in:** [coverage-report.sh](tests-scripts-coverage-report_sh) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L6) | shell function | `usage` | Prints the usage text. |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L14) | shell function | `die` | Prints a coverage report error and exits with status 2. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L43) | shell function | `summarize` | Writes to --output the line, function and region coverage of each crate, module and baseline group of the llvm-cov report. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L77) | shell function | `check_ratchet` | Fails when a crate, module or group falls below its baseline minimum. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L108) | shell function | `check_diff` | Fails when less than --minimum percent of the production Rust lines changed since --base are covered; passes when no such line changed. |

## Items

### `usage`

**shell function** · [lines 6–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L6-L11)

```bash
usage()
```

Prints the usage text.

**Calls** (1): [`summarize`](scripts-coverage-report_sh)  

### `die`

**shell function** · [lines 14–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L14-L17)

```bash
die()
```

Prints a coverage report error and exits with status 2.

### `summarize`

**shell function** · [lines 43–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L43-L74)

```bash
summarize()
```

Writes to --output the line, function and region coverage of each crate,
module and baseline group of the llvm-cov report.

**Used by** (4): `usage` in [coverage-report.sh](scripts-coverage-report_sh) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L8)), `check_ratchet` in [coverage-report.sh](scripts-coverage-report_sh) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L82)), `(top level)` in [coverage-report.sh](scripts-coverage-report_sh) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L144)), `(top level)` in [coverage.sh](scripts-coverage_sh) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage.sh#L47))  
**Exercised by tests** (1): `(top level)` in [coverage-report.sh](tests-scripts-coverage-report_sh) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/coverage-report.sh#L33))  

### `check_ratchet`

**shell function** · [lines 77–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L77-L104)

```bash
check_ratchet()
```

Fails when a crate, module or group falls below its baseline minimum.

**Used by** (1): `(top level)` in [coverage-report.sh](scripts-coverage-report_sh) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L145))  
**Calls** (1): [`summarize`](scripts-coverage-report_sh)  

### `check_diff`

**shell function** · [lines 108–141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L108-L141)

```bash
check_diff()
```

Fails when less than --minimum percent of the production Rust lines changed
since --base are covered; passes when no such line changed.

**Used by** (1): `(top level)` in [coverage-report.sh](scripts-coverage-report_sh) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/coverage-report.sh#L146))
