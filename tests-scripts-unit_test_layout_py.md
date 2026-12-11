# `tests/scripts/unit_test_layout.py`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [unit_test_layout.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/unit_test_layout.py) · **Language:** Python · **Lines:** 46 · **Functions:** 5 (0 documented)

## Overview

The unit-test layout guard accepts nested mirrors and still rejects broken ones.

## At a glance

- **Defines:** 1 class, 5 py function
- **Entry points** (public or exported): `setUp`, `check`, `test_nested_mirror_is_accepted`, `test_missing_nested_mirror_is_rejected`, `test_inline_module_remains_rejected`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/unit_test_layout.py#L13) | class | `UnitTestLayout` | *undocumented* |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/unit_test_layout.py#L14) | py function | `setUp` | *undocumented* |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/unit_test_layout.py#L28) | py function | `check` | *undocumented* |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/unit_test_layout.py#L31) | py function | `test_nested_mirror_is_accepted` | *undocumented* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/unit_test_layout.py#L35) | py function | `test_missing_nested_mirror_is_rejected` | *undocumented* |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/unit_test_layout.py#L41) | py function | `test_inline_module_remains_rejected` | *undocumented* |

## Items

### `UnitTestLayout`

**class** · `public` · [lines 13–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/unit_test_layout.py#L13-L45)

```python
class UnitTestLayout(unittest.TestCase):
```

*undocumented.*

### `setUp`

**py function** · `public` · [lines 14–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/unit_test_layout.py#L14-L26)

```python
def setUp(self):
```

*undocumented.*

### `check`

**py function** · `public` · [lines 28–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/unit_test_layout.py#L28-L29)

```python
def check(self):
```

*undocumented.*

### `test_nested_mirror_is_accepted`

**py function** · `public` · [lines 31–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/unit_test_layout.py#L31-L33)

```python
def test_nested_mirror_is_accepted(self):
```

*undocumented.*

### `test_missing_nested_mirror_is_rejected`

**py function** · `public` · [lines 35–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/unit_test_layout.py#L35-L39)

```python
def test_missing_nested_mirror_is_rejected(self):
```

*undocumented.*

### `test_inline_module_remains_rejected`

**py function** · `public` · [lines 41–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/unit_test_layout.py#L41-L45)

```python
def test_inline_module_remains_rejected(self):
```

*undocumented.*
