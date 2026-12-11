# `scripts/lint-clojure.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [lint-clojure.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/lint-clojure.sh) · **Language:** Shell · **Lines:** 68 · **Functions:** 1 (1 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 1 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/lint-clojure.sh#L21) | shell function | `lint_scope` | Runs clj-kondo on the given paths with the repository configuration, failing on warnings. |

## Items

### `lint_scope`

**shell function** · [lines 21–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/lint-clojure.sh#L21-L27)

```bash
lint_scope()
```

Runs clj-kondo on the given paths with the repository configuration, failing
on warnings.

**Used by** (1): `(top level)` in [lint-clojure.sh](scripts-lint-clojure_sh) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/lint-clojure.sh#L34))
