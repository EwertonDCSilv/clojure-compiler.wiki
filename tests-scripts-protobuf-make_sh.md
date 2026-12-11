# `tests/scripts/protobuf-make.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [protobuf-make.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/protobuf-make.sh) · **Language:** Shell · **Lines:** 116 · **Functions:** 2 (2 documented)

## Overview

Exercise the Protobuf Make targets with fake compiler, systemd, curl and wrk.
No server, systemd session, network access or long-running load is required.

## At a glance

- **Defines:** 2 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/protobuf-make.sh#L48) | shell function | `run_make` | Run a target against the real Makefile with controlled commands and payload. |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/protobuf-make.sh#L57) | shell function | `called` | Assert a command/argument boundary in the mocked call log. |

## Items

### `run_make`

**shell function** · [lines 48–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/protobuf-make.sh#L48-L54)

```bash
run_make()
```

Run a target against the real Makefile with controlled commands and payload.

**Exercised by tests** (1): `(top level)` in [protobuf-make.sh](tests-scripts-protobuf-make_sh) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/protobuf-make.sh#L61))  

### `called`

**shell function** · [lines 57–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/protobuf-make.sh#L57)

```bash
called() { grep -Fq -- "$1" "${log}"; }
```

Assert a command/argument boundary in the mocked call log.

**Exercised by tests** (1): `(top level)` in [protobuf-make.sh](tests-scripts-protobuf-make_sh) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/protobuf-make.sh#L64))
