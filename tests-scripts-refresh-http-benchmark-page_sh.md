# `tests/scripts/refresh-http-benchmark-page.sh`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [refresh-http-benchmark-page.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/refresh-http-benchmark-page.sh) · **Language:** Shell · **Lines:** 71 · **Functions:** 2 (2 documented)

## Overview

Tests scripts/refresh-http-benchmark-page.sh with fake make, compiler, gate,
round and collector: step order, paired alternation, sweep, publication, and
that an invalid run publishes nothing.

## At a glance

- **Defines:** 2 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/refresh-http-benchmark-page.sh#L13) | shell function | `fake` | Write an executable fake named $1 whose body is the remaining arguments. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/refresh-http-benchmark-page.sh#L26) | shell function | `refresh` | Run the refresh with the fakes into results directory $1. |

## Items

### `fake`

**shell function** · [lines 13–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/refresh-http-benchmark-page.sh#L13-L18)

```bash
fake()
```

Write an executable fake named $1 whose body is the remaining arguments.

**Exercised by tests** (2): `(top level)` in [refresh-http-benchmark-page.sh](tests-scripts-refresh-http-benchmark-page_sh) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/refresh-http-benchmark-page.sh#L19)), `refresh` in [refresh-http-benchmark-page.sh](tests-scripts-refresh-http-benchmark-page_sh) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/refresh-http-benchmark-page.sh#L29))  

### `refresh`

**shell function** · [lines 26–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/refresh-http-benchmark-page.sh#L26-L33)

```bash
refresh()
```

Run the refresh with the fakes into results directory $1.

**Calls** (1): [`fake`](tests-scripts-refresh-http-benchmark-page_sh)  
**Exercised by tests** (1): `(top level)` in [refresh-http-benchmark-page.sh](tests-scripts-refresh-http-benchmark-page_sh) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/refresh-http-benchmark-page.sh#L35))
