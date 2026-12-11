# `benchmarks/cracking/compare-clojure.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks/cracking](benchmarks-cracking) · **Source:** [compare-clojure.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/compare-clojure.sh) · **Language:** Shell · **Lines:** 334 · **Functions:** 5 (5 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 5 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/compare-clojure.sh#L23) | shell function | `usage` | Prints the Portuguese usage text. |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/compare-clojure.sh#L114) | shell function | `download_jar` | Downloads URL $1 to $2 unless it exists, through a partial file renamed on success; exits when curl is missing or the download fails. |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/compare-clojure.sh#L168) | shell function | `cleanup` | Removes the temporary output directory on exit, only under /tmp. |
| [199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/compare-clojure.sh#L199) | shell function | `emit_row` | Prints CSV row $1 to stdout and to the CSV file on descriptor 3. |
| [205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/compare-clojure.sh#L205) | shell function | `ratio` | Prints $1 / $2 with three decimals, or nothing when $2 is not positive. |

## Items

### `usage`

**shell function** · [lines 23–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/compare-clojure.sh#L23-L37)

```bash
usage()
```

Prints the Portuguese usage text.

### `download_jar`

**shell function** · [lines 114–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/compare-clojure.sh#L114-L133)

```bash
download_jar()
```

Downloads URL $1 to $2 unless it exists, through a partial file renamed on
success; exits when curl is missing or the download fails.

**Used by** (1): `(top level)` in [compare-clojure.sh](benchmarks-cracking-compare-clojure_sh) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/compare-clojure.sh#L143))  

### `cleanup`

**shell function** · [lines 168–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/compare-clojure.sh#L168-L172)

```bash
cleanup()
```

Removes the temporary output directory on exit, only under /tmp.

### `emit_row`

**shell function** · [lines 199–202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/compare-clojure.sh#L199-L202)

```bash
emit_row()
```

Prints CSV row $1 to stdout and to the CSV file on descriptor 3.

### `ratio`

**shell function** · [lines 205–212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/compare-clojure.sh#L205-L212)

```bash
ratio()
```

Prints $1 / $2 with three decimals, or nothing when $2 is not positive.

**Used by** (1): `(top level)` in [compare-clojure.sh](benchmarks-cracking-compare-clojure_sh) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/compare-clojure.sh#L307))
