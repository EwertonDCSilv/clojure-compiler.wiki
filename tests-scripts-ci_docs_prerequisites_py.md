# `tests/scripts/ci_docs_prerequisites.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [ci_docs_prerequisites.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py) · **Language:** Python · **Lines:** 85 · **Functions:** 1 (1 documented)

## Overview

Documentation discovery errors must stop checks before Cargo is invoked.

## At a glance

- **Defines:** 1 py function, 6 test
- **Entry points** (public or exported): `run_check`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L15) | test | `DocumentationDiscovery` | Run real contract checks with isolated discovery tools and a Cargo recorder. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L18) | test | `setUp` | *test; its name states the checked behavior* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L37) | py function | `run_check` | Select missing, failing, or successful discovery without touching PATH globally. |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L56) | test | `test_missing_ripgrep_cannot_skip_documentation_checks` | *test; its name states the checked behavior* |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L62) | test | `test_failed_rust_discovery_stops_before_cargo` | *test; its name states the checked behavior* |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L68) | test | `test_failed_c_discovery_stops_before_cargo` | *test; its name states the checked behavior* |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L74) | test | `test_successful_contract_checks_reach_rustdoc_and_doctests` | *test; its name states the checked behavior* |

## Items

### `DocumentationDiscovery`

**test** · `public` · [lines 15–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L15-L80)

```python
class DocumentationDiscovery(unittest.TestCase):
```

Run real contract checks with isolated discovery tools and a Cargo recorder.

### `setUp`

**test** · `public` · [lines 18–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L18-L35)

```python
def setUp(self):
```

*test; its name states the checked behavior.*

### `run_check`

**py function** · `public` · [lines 37–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L37-L54)

```python
def run_check(self, failure):
```

Select missing, failing, or successful discovery without touching PATH globally.

### `test_missing_ripgrep_cannot_skip_documentation_checks`

**test** · `public` · [lines 56–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L56-L60)

```python
def test_missing_ripgrep_cannot_skip_documentation_checks(self):
```

*test; its name states the checked behavior.*

### `test_failed_rust_discovery_stops_before_cargo`

**test** · `public` · [lines 62–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L62-L66)

```python
def test_failed_rust_discovery_stops_before_cargo(self):
```

*test; its name states the checked behavior.*

### `test_failed_c_discovery_stops_before_cargo`

**test** · `public` · [lines 68–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L68-L72)

```python
def test_failed_c_discovery_stops_before_cargo(self):
```

*test; its name states the checked behavior.*

### `test_successful_contract_checks_reach_rustdoc_and_doctests`

**test** · `public` · [lines 74–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/ci_docs_prerequisites.py#L74-L80)

```python
def test_successful_contract_checks_reach_rustdoc_and_doctests(self):
```

*test; its name states the checked behavior.*
