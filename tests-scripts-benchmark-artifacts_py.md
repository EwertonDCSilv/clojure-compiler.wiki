# `tests/scripts/benchmark-artifacts.py`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [benchmark-artifacts.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py) · **Language:** Python · **Lines:** 137 · **Functions:** 11 (0 documented)

## Overview

Contracts for retaining measured native executables in the benchmark runner (#657).

`benchmarks/cracking/run.sh` runs against a fake compiler whose "executables" are
shell scripts with per-build content, so the retained bytes can be compared with
the bytes that actually ran after the runner deleted its temporary directory.

## At a glance

- **Defines:** 1 class, 11 py function
- **Entry points** (public or exported): `sha256`, `setUp`, `tearDown`, `run_suite`, `manifest`, `test_measured_bytes_survive_the_temporary_cleanup`, `test_a_row_records_the_build_inputs_and_profiles`, `test_identical_bytes_are_stored_once_across_rounds`, `test_an_exhausted_budget_is_recorded_instead_of_retained`, `test_a_corrupt_retained_copy_fails_the_case`, `test_without_an_artifact_directory_nothing_is_retained`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L33) | py function | `sha256` | *undocumented* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L37) | class | `Retention` | *undocumented* |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L38) | py function | `setUp` | *undocumented* |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L53) | py function | `tearDown` | *undocumented* |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L56) | py function | `run_suite` | *undocumented* |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L70) | py function | `manifest` | *undocumented* |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L74) | py function | `test_measured_bytes_survive_the_temporary_cleanup` | *undocumented* |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L85) | py function | `test_a_row_records_the_build_inputs_and_profiles` | *undocumented* |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L102) | py function | `test_identical_bytes_are_stored_once_across_rounds` | *undocumented* |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L110) | py function | `test_an_exhausted_budget_is_recorded_instead_of_retained` | *undocumented* |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L116) | py function | `test_a_corrupt_retained_copy_fails_the_case` | *undocumented* |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L129) | py function | `test_without_an_artifact_directory_nothing_is_retained` | *undocumented* |

## Items

### `sha256`

**py function** · `public` · [lines 33–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L33-L34)

```python
def sha256(path):
```

*undocumented.*

### `Retention`

**class** · `public` · [lines 37–132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L37-L132)

```python
class Retention(unittest.TestCase):
```

*undocumented.*

### `setUp`

**py function** · `public` · [lines 38–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L38-L51)

```python
def setUp(self):
```

*undocumented.*

### `tearDown`

**py function** · `public` · [lines 53–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L53-L54)

```python
def tearDown(self):
```

*undocumented.*

### `run_suite`

**py function** · `public` · [lines 56–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L56-L68)

```python
def run_suite(self, round_label="round-01", max_mb=None, retain=True, *extra):
```

*undocumented.*

### `manifest`

**py function** · `public` · [lines 70–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L70-L72)

```python
def manifest(self):
```

*undocumented.*

### `test_measured_bytes_survive_the_temporary_cleanup`

**py function** · `public` · [lines 74–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L74-L83)

```python
def test_measured_bytes_survive_the_temporary_cleanup(self):
```

*undocumented.*

### `test_a_row_records_the_build_inputs_and_profiles`

**py function** · `public` · [lines 85–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L85-L100)

```python
def test_a_row_records_the_build_inputs_and_profiles(self):
```

*undocumented.*

### `test_identical_bytes_are_stored_once_across_rounds`

**py function** · `public` · [lines 102–108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L102-L108)

```python
def test_identical_bytes_are_stored_once_across_rounds(self):
```

*undocumented.*

### `test_an_exhausted_budget_is_recorded_instead_of_retained`

**py function** · `public` · [lines 110–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L110-L114)

```python
def test_an_exhausted_budget_is_recorded_instead_of_retained(self):
```

*undocumented.*

### `test_a_corrupt_retained_copy_fails_the_case`

**py function** · `public` · [lines 116–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L116-L127)

```python
def test_a_corrupt_retained_copy_fails_the_case(self):
```

*undocumented.*

### `test_without_an_artifact_directory_nothing_is_retained`

**py function** · `public` · [lines 129–132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/benchmark-artifacts.py#L129-L132)

```python
def test_without_an_artifact_directory_nothing_is_retained(self):
```

*undocumented.*
