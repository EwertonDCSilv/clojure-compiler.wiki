# `tests/scripts/ci_docs_prerequisites.py`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [ci_docs_prerequisites.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py) · **Language:** Python · **Lines:** 85 · **Functions:** 6 (1 documented)

## Overview

Documentation discovery errors must stop checks before Cargo is invoked.

## At a glance

- **Defines:** 1 class, 6 py function
- **Entry points** (public or exported): `setUp`, `run_check`, `test_missing_ripgrep_cannot_skip_documentation_checks`, `test_failed_rust_discovery_stops_before_cargo`, `test_failed_c_discovery_stops_before_cargo`, `test_successful_contract_checks_reach_rustdoc_and_doctests`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L15) | class | `DocumentationDiscovery` | Run real contract checks with isolated discovery tools and a Cargo recorder. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L18) | py function | `setUp` | *undocumented* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L37) | py function | `run_check` | Select missing, failing, or successful discovery without touching PATH globally. |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L56) | py function | `test_missing_ripgrep_cannot_skip_documentation_checks` | *undocumented* |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L62) | py function | `test_failed_rust_discovery_stops_before_cargo` | *undocumented* |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L68) | py function | `test_failed_c_discovery_stops_before_cargo` | *undocumented* |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L74) | py function | `test_successful_contract_checks_reach_rustdoc_and_doctests` | *undocumented* |

## Items

### `DocumentationDiscovery`

**class** · `public` · [lines 15–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L15-L80)

```python
class DocumentationDiscovery(unittest.TestCase):
```

Run real contract checks with isolated discovery tools and a Cargo recorder.

### `setUp`

**py function** · `public` · [lines 18–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L18-L35)

```python
def setUp(self):
```

*undocumented.*

### `run_check`

**py function** · `public` · [lines 37–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L37-L54)

```python
def run_check(self, failure):
```

Select missing, failing, or successful discovery without touching PATH globally.

### `test_missing_ripgrep_cannot_skip_documentation_checks`

**py function** · `public` · [lines 56–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L56-L60)

```python
def test_missing_ripgrep_cannot_skip_documentation_checks(self):
```

*undocumented.*

### `test_failed_rust_discovery_stops_before_cargo`

**py function** · `public` · [lines 62–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L62-L66)

```python
def test_failed_rust_discovery_stops_before_cargo(self):
```

*undocumented.*

### `test_failed_c_discovery_stops_before_cargo`

**py function** · `public` · [lines 68–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L68-L72)

```python
def test_failed_c_discovery_stops_before_cargo(self):
```

*undocumented.*

### `test_successful_contract_checks_reach_rustdoc_and_doctests`

**py function** · `public` · [lines 74–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/ci_docs_prerequisites.py#L74-L80)

```python
def test_successful_contract_checks_reach_rustdoc_and_doctests(self):
```

*undocumented.*
