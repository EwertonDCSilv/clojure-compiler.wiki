# `tests/scripts/http-collect-rounds.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [http-collect-rounds.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/http-collect-rounds.py) · **Language:** Python · **Lines:** 57 · **Functions:** 3 (3 documented)

## Overview

Tests of benchmarks/http/protobuf-ui/collect-rounds.py (#679).

A recorded round (tests/scripts/fixtures/http-round) is copied twice: once as
recorded, before round.json carried `connection_mode`, and once marked `close`.
The collector must report keep-alive for the first, close for the second, and
sort the rows by mode.

## At a glance

- **Defines:** 3 py function
- **Entry points** (public or exported): `write_round`, `collect`, `main`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/http-collect-rounds.py#L22) | py function | `write_round` | Copy the fixture as round `round_number`; `mode` None keeps it legacy. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/http-collect-rounds.py#L33) | py function | `collect` | Run the collector and return its rows. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/http-collect-rounds.py#L42) | py function | `main` | Check that collect-rounds orders rounds by connection mode and keeps them valid. |

## Items

### `write_round`

**py function** · `public` · [lines 22–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/http-collect-rounds.py#L22-L30)

```python
def write_round(results, round_number, mode):
```

Copy the fixture as round `round_number`; `mode` None keeps it legacy.

**Exercised by tests** (1): `main` in [http-collect-rounds.py](tests-scripts-http-collect-rounds_py) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/http-collect-rounds.py#L46))  

### `collect`

**py function** · `public` · [lines 33–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/http-collect-rounds.py#L33-L39)

```python
def collect(results, output):
```

Run the collector and return its rows.

**Exercised by tests** (1): `main` in [http-collect-rounds.py](tests-scripts-http-collect-rounds_py) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/http-collect-rounds.py#L48))  

### `main`

**py function** · `public` · [lines 42–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/http-collect-rounds.py#L42-L52)

```python
def main():
```

Check that collect-rounds orders rounds by connection mode and keeps them valid.

**Calls** (2): [`collect`](tests-scripts-http-collect-rounds_py), [`write_round`](tests-scripts-http-collect-rounds_py)
