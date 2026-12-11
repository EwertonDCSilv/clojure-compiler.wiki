# `tests/scripts/asm-patterns.py`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [asm-patterns.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/asm-patterns.py) · **Language:** Python · **Lines:** 76 · **Functions:** 4 (0 documented)

## Overview

Offline contracts for the generated-code pattern counter (scripts/asm-patterns.py).

## At a glance

- **Defines:** 2 class, 4 py function
- **Entry points** (public or exported): `test_compiled_symbols`, `test_counts_patterns_of_compiled_functions_only`, `test_exclude_prefix_and_total`, `test_function_listing`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/asm-patterns.py#L40) | class | `Classification` | *undocumented* |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/asm-patterns.py#L41) | py function | `test_compiled_symbols` | *undocumented* |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/asm-patterns.py#L49) | class | `Counting` | *undocumented* |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/asm-patterns.py#L50) | py function | `test_counts_patterns_of_compiled_functions_only` | *undocumented* |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/asm-patterns.py#L62) | py function | `test_exclude_prefix_and_total` | *undocumented* |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/asm-patterns.py#L68) | py function | `test_function_listing` | *undocumented* |

## Items

### `Classification`

**class** · `public` · [lines 40–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/asm-patterns.py#L40-L46)

```python
class Classification(unittest.TestCase):
```

*undocumented.*

### `test_compiled_symbols`

**py function** · `public` · [lines 41–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/asm-patterns.py#L41-L46)

```python
def test_compiled_symbols(self):
```

*undocumented.*

### `Counting`

**class** · `public` · [lines 49–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/asm-patterns.py#L49-L71)

```python
class Counting(unittest.TestCase):
```

*undocumented.*

### `test_counts_patterns_of_compiled_functions_only`

**py function** · `public` · [lines 50–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/asm-patterns.py#L50-L60)

```python
def test_counts_patterns_of_compiled_functions_only(self):
```

*undocumented.*

### `test_exclude_prefix_and_total`

**py function** · `public` · [lines 62–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/asm-patterns.py#L62-L66)

```python
def test_exclude_prefix_and_total(self):
```

*undocumented.*

### `test_function_listing`

**py function** · `public` · [lines 68–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/asm-patterns.py#L68-L71)

```python
def test_function_listing(self):
```

*undocumented.*
