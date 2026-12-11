# `benchmarks/cormen/compare-ir.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks/cormen](benchmarks-cormen) · **Source:** [compare-ir.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cormen/compare-ir.sh) · **Language:** Shell · **Lines:** 256 · **Functions:** 4 (4 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 4 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cormen/compare-ir.sh#L22) | shell function | `usage` | Prints the Portuguese usage text. |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cormen/compare-ir.sh#L173) | shell function | `cleanup` | Removes the temporary directory on exit, only when it is under /tmp. |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cormen/compare-ir.sh#L186) | shell function | `append_samples` | Appends the rows of one run's CSV ($1) to the raw sample file, tagged with repetition ($2), order ($3) and profile ($4). |
| [204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cormen/compare-ir.sh#L204) | shell function | `run_profile` | Runs the suite once for a profile with its IR mode, experiment and compiler, then appends its samples; fails when the runner fails. |

## Items

### `usage`

**shell function** · [lines 22–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cormen/compare-ir.sh#L22-L41)

```bash
usage()
```

Prints the Portuguese usage text.

### `cleanup`

**shell function** · [lines 173–177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cormen/compare-ir.sh#L173-L177)

```bash
cleanup()
```

Removes the temporary directory on exit, only when it is under /tmp.

### `append_samples`

**shell function** · [lines 186–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cormen/compare-ir.sh#L186-L200)

```bash
append_samples()
```

Appends the rows of one run's CSV ($1) to the raw sample file, tagged with
repetition ($2), order ($3) and profile ($4).

**Used by** (1): `run_profile` in [compare-ir.sh](benchmarks-cormen-compare-ir_sh) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cormen/compare-ir.sh#L222))  

### `run_profile`

**shell function** · [lines 204–223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cormen/compare-ir.sh#L204-L223)

```bash
run_profile()
```

Runs the suite once for a profile with its IR mode, experiment and compiler,
then appends its samples; fails when the runner fails.

**Used by** (1): `(top level)` in [compare-ir.sh](benchmarks-cormen-compare-ir_sh) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cormen/compare-ir.sh#L227))  
**Calls** (1): [`append_samples`](benchmarks-cormen-compare-ir_sh)
