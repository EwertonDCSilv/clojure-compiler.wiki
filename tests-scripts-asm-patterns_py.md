# `tests/scripts/asm-patterns.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [asm-patterns.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/asm-patterns.py) · **Language:** Python · **Lines:** 76 · **Functions:** 0 (0 documented)

## Overview

Offline contracts for the generated-code pattern counter (scripts/asm-patterns.py).

## At a glance

- **Defines:** 6 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/asm-patterns.py#L40) | test | `Classification` | *test; its name states the checked behavior* |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/asm-patterns.py#L41) | test | `test_compiled_symbols` | *test; its name states the checked behavior* |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/asm-patterns.py#L49) | test | `Counting` | *test; its name states the checked behavior* |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/asm-patterns.py#L50) | test | `test_counts_patterns_of_compiled_functions_only` | *test; its name states the checked behavior* |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/asm-patterns.py#L62) | test | `test_exclude_prefix_and_total` | *test; its name states the checked behavior* |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/asm-patterns.py#L68) | test | `test_function_listing` | *test; its name states the checked behavior* |

## Items

### `Classification`

**test** · `public` · [lines 40–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/asm-patterns.py#L40-L46)

```python
class Classification(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `test_compiled_symbols`

**test** · `public` · [lines 41–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/asm-patterns.py#L41-L46)

```python
def test_compiled_symbols(self):
```

*test; its name states the checked behavior.*

### `Counting`

**test** · `public` · [lines 49–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/asm-patterns.py#L49-L71)

```python
class Counting(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `test_counts_patterns_of_compiled_functions_only`

**test** · `public` · [lines 50–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/asm-patterns.py#L50-L60)

```python
def test_counts_patterns_of_compiled_functions_only(self):
```

*test; its name states the checked behavior.*

### `test_exclude_prefix_and_total`

**test** · `public` · [lines 62–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/asm-patterns.py#L62-L66)

```python
def test_exclude_prefix_and_total(self):
```

*test; its name states the checked behavior.*

### `test_function_listing`

**test** · `public` · [lines 68–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/asm-patterns.py#L68-L71)

```python
def test_function_listing(self):
```

*test; its name states the checked behavior.*
