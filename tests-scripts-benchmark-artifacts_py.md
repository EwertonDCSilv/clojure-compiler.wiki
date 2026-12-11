# `tests/scripts/benchmark-artifacts.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [benchmark-artifacts.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py) · **Language:** Python · **Lines:** 142 · **Functions:** 3 (3 documented)

## Overview

Contracts for retaining measured native executables in the benchmark runner (#657).

`benchmarks/cracking/run.sh` runs against a fake compiler whose "executables" are
shell scripts with per-build content, so the retained bytes can be compared with
the bytes that actually ran after the runner deleted its temporary directory.

## At a glance

- **Defines:** 3 py function, 9 test
- **Entry points** (public or exported): `sha256`, `run_suite`, `manifest`
- **Depends on:** [xref.py](scripts-wiki_reference-xref_py) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L33) | py function | `sha256` | Hex SHA-256 of the file at `path`. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L38) | test | `Retention` | *test; its name states the checked behavior* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L39) | test | `setUp` | *test; its name states the checked behavior* |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L54) | test | `tearDown` | *test; its name states the checked behavior* |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L57) | py function | `run_suite` | Run the cracking runner over the fixture suite, retaining artifacts unless `retain` is false, and assert that it succeeds. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L74) | py function | `manifest` | The rows of the artifact manifest. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L79) | test | `test_measured_bytes_survive_the_temporary_cleanup` | *test; its name states the checked behavior* |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L90) | test | `test_a_row_records_the_build_inputs_and_profiles` | *test; its name states the checked behavior* |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L107) | test | `test_identical_bytes_are_stored_once_across_rounds` | *test; its name states the checked behavior* |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L115) | test | `test_an_exhausted_budget_is_recorded_instead_of_retained` | *test; its name states the checked behavior* |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L121) | test | `test_a_corrupt_retained_copy_fails_the_case` | *test; its name states the checked behavior* |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L134) | test | `test_without_an_artifact_directory_nothing_is_retained` | *test; its name states the checked behavior* |

## Items

### `sha256`

**py function** · `public` · [lines 33–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L33-L35)

```python
def sha256(path):
```

Hex SHA-256 of the file at `path`.

### `Retention`

**test** · `public` · [lines 38–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L38-L137)

```python
class Retention(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `setUp`

**test** · `public` · [lines 39–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L39-L52)

```python
def setUp(self):
```

*test; its name states the checked behavior.*

### `tearDown`

**test** · `public` · [lines 54–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L54-L55)

```python
def tearDown(self):
```

*test; its name states the checked behavior.*

### `run_suite`

**py function** · `public` · [lines 57–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L57-L72)

```python
def run_suite(self, round_label="round-01", max_mb=None, retain=True, *extra):
```

Run the cracking runner over the fixture suite, retaining artifacts unless
`retain` is false, and assert that it succeeds.

### `manifest`

**py function** · `public` · [lines 74–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L74-L77)

```python
def manifest(self):
```

The rows of the artifact manifest.

### `test_measured_bytes_survive_the_temporary_cleanup`

**test** · `public` · [lines 79–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L79-L88)

```python
def test_measured_bytes_survive_the_temporary_cleanup(self):
```

*test; its name states the checked behavior.*

### `test_a_row_records_the_build_inputs_and_profiles`

**test** · `public` · [lines 90–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L90-L105)

```python
def test_a_row_records_the_build_inputs_and_profiles(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`build`](scripts-wiki_reference-xref_py)  

### `test_identical_bytes_are_stored_once_across_rounds`

**test** · `public` · [lines 107–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L107-L113)

```python
def test_identical_bytes_are_stored_once_across_rounds(self):
```

*test; its name states the checked behavior.*

### `test_an_exhausted_budget_is_recorded_instead_of_retained`

**test** · `public` · [lines 115–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L115-L119)

```python
def test_an_exhausted_budget_is_recorded_instead_of_retained(self):
```

*test; its name states the checked behavior.*

### `test_a_corrupt_retained_copy_fails_the_case`

**test** · `public` · [lines 121–132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L121-L132)

```python
def test_a_corrupt_retained_copy_fails_the_case(self):
```

*test; its name states the checked behavior.*

### `test_without_an_artifact_directory_nothing_is_retained`

**test** · `public` · [lines 134–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L134-L137)

```python
def test_without_an_artifact_directory_nothing_is_retained(self):
```

*test; its name states the checked behavior.*
