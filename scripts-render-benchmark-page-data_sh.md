# `scripts/render-benchmark-page-data.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [render-benchmark-page-data.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/render-benchmark-page-data.sh) · **Language:** Shell · **Lines:** 101 · **Functions:** 1 (1 documented)

## Overview

Render the benchmark values consumed by docs/index.html from comparison CSVs.

## At a glance

- **Defines:** 1 shell function
- **Used by:** [aggregate-benchmark-runs.sh](scripts-aggregate-benchmark-runs_sh) (1), [refresh-benchmark-page.sh](scripts-refresh-benchmark-page_sh) (1)
- **Exercised by tests in:** [aggregate-benchmark-runs.sh](tests-scripts-aggregate-benchmark-runs_sh) (1), [refresh-benchmark-page.sh](tests-scripts-refresh-benchmark-page_sh) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/render-benchmark-page-data.sh#L19) | shell function | `aggregate` | Prints the Native and JVM wall and CPU totals and memory medians of comparison CSV $1; fails on an unexpected header or a case that is not OK. |

## Items

### `aggregate`

**shell function** · [lines 19–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/render-benchmark-page-data.sh#L19-L69)

```bash
aggregate()
```

Prints the Native and JVM wall and CPU totals and memory medians of
comparison CSV $1; fails on an unexpected header or a case that is not OK.

**Used by** (3): `(top level)` in [aggregate-benchmark-runs.sh](scripts-aggregate-benchmark-runs_sh) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/aggregate-benchmark-runs.sh#L7)), `(top level)` in [refresh-benchmark-page.sh](scripts-refresh-benchmark-page_sh) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/refresh-benchmark-page.sh#L8)), `(top level)` in [render-benchmark-page-data.sh](scripts-render-benchmark-page-data_sh) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/render-benchmark-page-data.sh#L73))  
**Exercised by tests** (2): `(top level)` in [aggregate-benchmark-runs.sh](tests-scripts-aggregate-benchmark-runs_sh) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/aggregate-benchmark-runs.sh#L28)), `(top level)` in [refresh-benchmark-page.sh](tests-scripts-refresh-benchmark-page_sh) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/refresh-benchmark-page.sh#L28))
