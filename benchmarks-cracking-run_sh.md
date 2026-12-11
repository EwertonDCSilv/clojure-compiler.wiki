# `benchmarks/cracking/run.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks/cracking](benchmarks-cracking) · **Source:** [run.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/run.sh) · **Language:** Shell · **Lines:** 321 · **Functions:** 3 (3 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 3 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/run.sh#L24) | shell function | `usage` | Prints the Portuguese usage text. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/run.sh#L179) | shell function | `cleanup` | Removes the temporary build directory on exit when it is under /tmp, or keeps it and prints its path under --keep-binaries. |
| [216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/run.sh#L216) | shell function | `emit_row` | Prints CSV row $1, and also writes it to descriptor 3 when --csv is set. |

## Items

### `usage`

**shell function** · [lines 24–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/run.sh#L24-L43)

```bash
usage()
```

Prints the Portuguese usage text.

### `cleanup`

**shell function** · [lines 179–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/run.sh#L179-L185)

```bash
cleanup()
```

Removes the temporary build directory on exit when it is under /tmp, or
keeps it and prints its path under --keep-binaries.

### `emit_row`

**shell function** · [lines 216–221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/cracking/run.sh#L216-L221)

```bash
emit_row()
```

Prints CSV row $1, and also writes it to descriptor 3 when --csv is set.
