# `tests/scripts/unit_test_layout.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [unit_test_layout.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/unit_test_layout.py) · **Language:** Python · **Lines:** 47 · **Functions:** 1 (1 documented)

## Overview

The unit-test layout guard accepts nested mirrors and still rejects broken ones.

## At a glance

- **Defines:** 1 py function, 5 test
- **Entry points** (public or exported): `check`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/unit_test_layout.py#L13) | test | `UnitTestLayout` | *test; its name states the checked behavior* |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/unit_test_layout.py#L14) | test | `setUp` | *test; its name states the checked behavior* |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/unit_test_layout.py#L28) | py function | `check` | Run the layout guard and return its result. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/unit_test_layout.py#L32) | test | `test_nested_mirror_is_accepted` | *test; its name states the checked behavior* |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/unit_test_layout.py#L36) | test | `test_missing_nested_mirror_is_rejected` | *test; its name states the checked behavior* |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/unit_test_layout.py#L42) | test | `test_inline_module_remains_rejected` | *test; its name states the checked behavior* |

## Items

### `UnitTestLayout`

**test** · `public` · [lines 13–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/unit_test_layout.py#L13-L46)

```python
class UnitTestLayout(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `setUp`

**test** · `public` · [lines 14–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/unit_test_layout.py#L14-L26)

```python
def setUp(self):
```

*test; its name states the checked behavior.*

### `check`

**py function** · `public` · [lines 28–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/unit_test_layout.py#L28-L30)

```python
def check(self):
```

Run the layout guard and return its result.

### `test_nested_mirror_is_accepted`

**test** · `public` · [lines 32–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/unit_test_layout.py#L32-L34)

```python
def test_nested_mirror_is_accepted(self):
```

*test; its name states the checked behavior.*

### `test_missing_nested_mirror_is_rejected`

**test** · `public` · [lines 36–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/unit_test_layout.py#L36-L40)

```python
def test_missing_nested_mirror_is_rejected(self):
```

*test; its name states the checked behavior.*

### `test_inline_module_remains_rejected`

**test** · `public` · [lines 42–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/unit_test_layout.py#L42-L46)

```python
def test_inline_module_remains_rejected(self):
```

*test; its name states the checked behavior.*
