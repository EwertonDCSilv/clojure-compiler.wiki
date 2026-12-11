# `scripts/pre-commit.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [pre-commit.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-commit.sh) · **Language:** Shell · **Lines:** 190 · **Functions:** 2 (2 documented)

## Overview

Orchestrate repository checks based on the files staged for commit.

## At a glance

- **Defines:** 2 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-commit.sh#L135) | shell function | `run_step` | Runs a labelled check ($1, then the command), printing ok or failed; a failure sets `status`. |
| [148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-commit.sh#L148) | shell function | `lint_shell_files` | Syntax-checks each selected shell file with `bash -n`. |

## Items

### `run_step`

**shell function** · [lines 135–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-commit.sh#L135-L145)

```bash
run_step()
```

Runs a labelled check ($1, then the command), printing ok or failed; a
failure sets `status`.

**Used by** (1): `(top level)` in [pre-commit.sh](scripts-pre-commit_sh) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-commit.sh#L156))  

### `lint_shell_files`

**shell function** · [lines 148–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-commit.sh#L148-L154)

```bash
lint_shell_files()
```

Syntax-checks each selected shell file with `bash -n`.

**Used by** (1): `(top level)` in [pre-commit.sh](scripts-pre-commit_sh) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-commit.sh#L167))
