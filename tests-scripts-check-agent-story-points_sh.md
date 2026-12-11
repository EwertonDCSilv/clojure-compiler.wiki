# `tests/scripts/check-agent-story-points.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [check-agent-story-points.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/check-agent-story-points.sh) · **Language:** Shell · **Lines:** 106 · **Functions:** 1 (1 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 1 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/check-agent-story-points.sh#L11) | shell function | `run_guard` | Runs the guard with a fake gh returning Roadmap row $3 and counts a failure unless it exits with status $1 and prints text $2. |

## Items

### `run_guard`

**shell function** · [lines 11–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/check-agent-story-points.sh#L11-L40)

```bash
run_guard()
```

Runs the guard with a fake gh returning Roadmap row $3 and counts a failure
unless it exits with status $1 and prints text $2.

**Exercised by tests** (1): `(top level)` in [check-agent-story-points.sh](tests-scripts-check-agent-story-points_sh) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/check-agent-story-points.sh#L42))
