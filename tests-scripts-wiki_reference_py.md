# `tests/scripts/wiki_reference.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [wiki_reference.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py) · **Language:** Python · **Lines:** 159 · **Functions:** 1 (1 documented)

## Overview

Extraction and rendering contracts of the wiki code-reference generator.

## At a glance

- **Defines:** 1 py function, 17 test
- **Entry points** (public or exported): `write`
- **Depends on:** [rust_items.py](scripts-wiki_reference-rust_items_py) (3), [c_items.py](scripts-wiki_reference-c_items_py) (2), [generate.py](scripts-wiki_reference-generate_py) (2), [pages.py](scripts-wiki_reference-pages_py) (2), [script_items.py](scripts-wiki_reference-script_items_py) (2), [pre-release-check.py](scripts-pre-release-check_py) (1), [clj_items.py](scripts-wiki_reference-clj_items_py) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L20) | test | `SourceFixture` | Write small source files into a temporary checkout. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L23) | test | `setUp` | *test; its name states the checked behavior* |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L28) | py function | `write` | Create `path` under the temporary root and return its relative path. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L36) | test | `CExtraction` | C definitions, including one-line bodies with casts, keep their contracts. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L39) | test | `test_functions_prototypes_and_comments` | *test; its name states the checked behavior* |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L54) | test | `ClojureExtraction` | Clojure definitions keep docstrings, arities and private markers. |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L57) | test | `test_definitions` | *test; its name states the checked behavior* |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L71) | test | `RustAndShellFallback` | Files outside rustdoc targets are still enumerated with their docs. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L74) | test | `test_rust_tests_and_shell_functions` | *test; its name states the checked behavior* |
| [88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L88) | test | `TestClassification` | Python and C test cases are tests, not undocumented functions; helpers stay functions. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L91) | test | `test_python_test_cases_and_c_test_functions` | *test; its name states the checked behavior* |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L106) | test | `CrossReferenceRules` | Callers are recorded only where the reference is lexically and structurally valid. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L109) | test | `test_calls_respect_syntax_visibility_and_crates` | *test; its name states the checked behavior* |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L125) | test | `test_crate_without_dependency_is_not_linked` | *test; its name states the checked behavior* |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L135) | test | `Pages` | Page names, folder collapsing and doc rendering follow the wiki contract. |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L138) | test | `test_page_names_avoid_extensions` | *test; its name states the checked behavior* |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L143) | test | `test_data_trees_collapse` | *test; its name states the checked behavior* |
| [151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L151) | test | `test_rustdoc_markup_becomes_wiki_markdown` | *test; its name states the checked behavior* |

## Items

### `SourceFixture`

**test** · `public` · [lines 20–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L20-L33)

```python
class SourceFixture(unittest.TestCase):
```

Write small source files into a temporary checkout.

### `setUp`

**test** · `public` · [lines 23–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L23-L26)

```python
def setUp(self):
```

*test; its name states the checked behavior.*

### `write`

**py function** · `public` · [lines 28–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L28-L33)

```python
def write(self, path, text):
```

Create `path` under the temporary root and return its relative path.

### `CExtraction`

**test** · `public` · [lines 36–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L36-L51)

```python
class CExtraction(SourceFixture):
```

C definitions, including one-line bodies with casts, keep their contracts.

### `test_functions_prototypes_and_comments`

**test** · `public` · [lines 39–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L39-L51)

```python
def test_functions_prototypes_and_comments(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`scan_c_file`](scripts-wiki_reference-c_items_py)  

### `ClojureExtraction`

**test** · `public` · [lines 54–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L54-L68)

```python
class ClojureExtraction(SourceFixture):
```

Clojure definitions keep docstrings, arities and private markers.

### `test_definitions`

**test** · `public` · [lines 57–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L57-L68)

```python
def test_definitions(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`scan_clj_file`](scripts-wiki_reference-clj_items_py)  

### `RustAndShellFallback`

**test** · `public` · [lines 71–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L71-L85)

```python
class RustAndShellFallback(SourceFixture):
```

Files outside rustdoc targets are still enumerated with their docs.

### `test_rust_tests_and_shell_functions`

**test** · `public` · [lines 74–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L74-L85)

```python
def test_rust_tests_and_shell_functions(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`say`](scripts-pre-release-check_py), [`scan_rust_file`](scripts-wiki_reference-rust_items_py), [`scan_shell_file`](scripts-wiki_reference-script_items_py)  

### `TestClassification`

**test** · `public` · [lines 88–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L88-L103)

```python
class TestClassification(SourceFixture):
```

Python and C test cases are tests, not undocumented functions; helpers stay functions.

### `test_python_test_cases_and_c_test_functions`

**test** · `public` · [lines 91–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L91-L103)

```python
def test_python_test_cases_and_c_test_functions(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`scan_c_file`](scripts-wiki_reference-c_items_py), [`scan_python_file`](scripts-wiki_reference-script_items_py)  

### `CrossReferenceRules`

**test** · `public` · [lines 106–132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L106-L132)

```python
class CrossReferenceRules(SourceFixture):
```

Callers are recorded only where the reference is lexically and structurally valid.

### `test_calls_respect_syntax_visibility_and_crates`

**test** · `public` · [lines 109–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L109-L123)

```python
def test_calls_respect_syntax_visibility_and_crates(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`scan_rust_file`](scripts-wiki_reference-rust_items_py)  

### `test_crate_without_dependency_is_not_linked`

**test** · `public` · [lines 125–132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L125-L132)

```python
def test_crate_without_dependency_is_not_linked(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`scan_rust_file`](scripts-wiki_reference-rust_items_py)  

### `Pages`

**test** · `public` · [lines 135–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L135-L154)

```python
class Pages(unittest.TestCase):
```

Page names, folder collapsing and doc rendering follow the wiki contract.

### `test_page_names_avoid_extensions`

**test** · `public` · [lines 138–141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L138-L141)

```python
def test_page_names_avoid_extensions(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`page_name`](scripts-wiki_reference-pages_py)  

### `test_data_trees_collapse`

**test** · `public` · [lines 143–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L143-L149)

```python
def test_data_trees_collapse(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`build_folders`](scripts-wiki_reference-generate_py), [`owning_folder`](scripts-wiki_reference-generate_py)  

### `test_rustdoc_markup_becomes_wiki_markdown`

**test** · `public` · [lines 151–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L151-L154)

```python
def test_rustdoc_markup_becomes_wiki_markdown(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`render_docs`](scripts-wiki_reference-pages_py)
