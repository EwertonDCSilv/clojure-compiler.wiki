# `scripts/coverage-report.sh`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [coverage-report.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh) · **Language:** Shell · **Lines:** 141 · **Functions:** 5 (0 documented)

## Overview

Produces and validates deterministic coverage reports from cargo-llvm-cov JSON.

## At a glance

- **Defines:** 5 shell function
- **Used by:** [coverage.sh](scripts-coverage_sh) (1)
- **Exercised by tests in:** [coverage-report.sh](tests-scripts-coverage-report_sh) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L5) | shell function | `usage` | *undocumented* |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L12) | shell function | `die` | *undocumented* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L39) | shell function | `summarize` | *undocumented* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L72) | shell function | `check_ratchet` | *undocumented* |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L101) | shell function | `check_diff` | *undocumented* |

## Items

### `usage`

**shell function** · [lines 5–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L5-L10)

```bash
usage()
```

*undocumented.*

**Calls** (1): [`summarize`](scripts-coverage-report_sh)  

### `die`

**shell function** · [lines 12–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L12-L15)

```bash
die()
```

*undocumented.*

### `summarize`

**shell function** · [lines 39–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L39-L70)

```bash
summarize()
```

*undocumented.*

**Used by** (4): `usage` in [coverage-report.sh](scripts-coverage-report_sh) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L7)), `check_ratchet` in [coverage-report.sh](scripts-coverage-report_sh) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L77)), `(top level)` in [coverage-report.sh](scripts-coverage-report_sh) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L137)), `(top level)` in [coverage.sh](scripts-coverage_sh) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage.sh#L47))  
**Exercised by tests** (1): `(top level)` in [coverage-report.sh](tests-scripts-coverage-report_sh) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/coverage-report.sh#L33))  

### `check_ratchet`

**shell function** · [lines 72–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L72-L99)

```bash
check_ratchet()
```

*undocumented.*

**Used by** (1): `(top level)` in [coverage-report.sh](scripts-coverage-report_sh) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L138))  
**Calls** (1): [`summarize`](scripts-coverage-report_sh)  

### `check_diff`

**shell function** · [lines 101–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L101-L134)

```bash
check_diff()
```

*undocumented.*

**Used by** (1): `(top level)` in [coverage-report.sh](scripts-coverage-report_sh) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/coverage-report.sh#L139))
