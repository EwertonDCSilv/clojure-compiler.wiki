# `scripts/wiki_reference/script_items.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts/wiki_reference](scripts-wiki_reference) · **Source:** [script_items.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py) · **Language:** Python · **Lines:** 121 · **Functions:** 8 (8 documented)

## Overview

Extraction for repository tooling: Python modules and shell scripts.

Python uses the standard `ast` module for module and function docstrings. Shell
scripts contribute the comment block after the shebang and each `name() {`
function with the comment lines directly above it.

## At a glance

- **Defines:** 8 py function
- **Entry points** (public or exported): `scan_python_file`, `python_tests`, `base_name`, `python_item`, `scan_shell_file`, `shell_header`, `comments_above`, `shell_function_end`
- **Depends on:** [model.py](scripts-wiki_reference-model_py) (4)
- **Exercised by tests in:** [wiki_reference.py](tests-scripts-wiki_reference_py) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L19) | py function | `scan_python_file` | Extract module, class and function docstrings from a Python file. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L40) | py function | `python_tests` | Return the test nodes of a module: top-level `test_*` functions, and test classes (`unittest.TestCase` subclasses or classes with `test*` methods) with their `… |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L60) | py function | `base_name` | Return the final name of a base class expression such as `unittest.TestCase`. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L67) | py function | `python_item` | Build an Item for a Python function or class definition; `is_test` marks a test case. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L79) | py function | `scan_shell_file` | Extract the header comment and functions of a shell script. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L92) | py function | `shell_header` | Return the comment block following the shebang. |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L103) | py function | `comments_above` | Return `#` comment lines immediately above line `number`. |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L113) | py function | `shell_function_end` | Return the line of the closing brace that matches a function's indentation. |

## Items

### `scan_python_file`

**py function** · `public` · [lines 19–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L19-L34)

```python
def scan_python_file(root: Path, path: str) -> SourceFile:
```

Extract module, class and function docstrings from a Python file.

**Calls** (3): [`SourceFile`](scripts-wiki_reference-model_py), [`python_item`](scripts-wiki_reference-script_items_py), [`python_tests`](scripts-wiki_reference-script_items_py)  
**Exercised by tests** (1): `test_python_test_cases_and_c_test_functions` in [wiki_reference.py](tests-scripts-wiki_reference_py) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L97))  

### `python_tests`

**py function** · `public` · [lines 40–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L40-L57)

```python
def python_tests(tree: ast.Module) -> set[ast.AST]:
```

Return the test nodes of a module: top-level `test_*` functions, and test
classes (`unittest.TestCase` subclasses or classes with `test*` methods) with
their `test*` methods and fixtures. Other methods remain helpers.

**Used by** (1): `scan_python_file` in [script_items.py](scripts-wiki_reference-script_items_py) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L29))  
**Calls** (1): [`base_name`](scripts-wiki_reference-script_items_py)  

### `base_name`

**py function** · `public` · [lines 60–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L60-L64)

```python
def base_name(base: ast.expr) -> str:
```

Return the final name of a base class expression such as `unittest.TestCase`.

**Used by** (1): `python_tests` in [script_items.py](scripts-wiki_reference-script_items_py) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L54))  

### `python_item`

**py function** · `public` · [lines 67–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L67-L76)

```python
def python_item(node, lines: list[str], is_test: bool = False) -> Item:
```

Build an Item for a Python function or class definition; `is_test` marks a test case.

**Used by** (1): `scan_python_file` in [script_items.py](scripts-wiki_reference-script_items_py) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L32))  
**Calls** (1): [`Item`](scripts-wiki_reference-model_py)  

### `scan_shell_file`

**py function** · `public` · [lines 79–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L79-L89)

```python
def scan_shell_file(root: Path, path: str) -> SourceFile:
```

Extract the header comment and functions of a shell script.

**Calls** (5): [`Item`](scripts-wiki_reference-model_py), [`SourceFile`](scripts-wiki_reference-model_py), [`comments_above`](scripts-wiki_reference-script_items_py), [`shell_function_end`](scripts-wiki_reference-script_items_py), [`shell_header`](scripts-wiki_reference-script_items_py)  
**Exercised by tests** (1): `test_rust_tests_and_shell_functions` in [wiki_reference.py](tests-scripts-wiki_reference_py) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L82))  

### `shell_header`

**py function** · `public` · [lines 92–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L92-L100)

```python
def shell_header(lines: list[str]) -> str:
```

Return the comment block following the shebang.

**Used by** (1): `scan_shell_file` in [script_items.py](scripts-wiki_reference-script_items_py) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L82))  

### `comments_above`

**py function** · `public` · [lines 103–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L103-L110)

```python
def comments_above(lines: list[str], number: int) -> str:
```

Return `#` comment lines immediately above line `number`.

**Used by** (1): `scan_shell_file` in [script_items.py](scripts-wiki_reference-script_items_py) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L88))  

### `shell_function_end`

**py function** · `public` · [lines 113–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L113-L120)

```python
def shell_function_end(lines: list[str], number: int) -> int:
```

Return the line of the closing brace that matches a function's indentation.

**Used by** (1): `scan_shell_file` in [script_items.py](scripts-wiki_reference-script_items_py) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/script_items.py#L87))
