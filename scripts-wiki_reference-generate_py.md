# `scripts/wiki_reference/generate.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts/wiki_reference](scripts-wiki_reference) · **Source:** [generate.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py) · **Language:** Python · **Lines:** 290 · **Functions:** 18 (18 documented)

## Overview

Generate the GitHub wiki code reference from a source checkout.

Usage:
    python3 scripts/wiki_reference/generate.py --source <checkout> --out <wiki clone>

The reference has one page per folder and per code file. Each file page lists
every function, method, type, macro and test, with its signature, visibility,
line range permalink and the documentation comment found in the source. Pages
from a previous run that carry the generated banner are removed before writing,
so renamed or deleted files do not leave stale pages.

The tool is read-only for the source checkout except for the rustdoc JSON build
in `--target-dir` (default: `<source>/target/wiki-reference`).

## At a glance

- **Defines:** 18 py function
- **Entry points** (public or exported): `tracked_files`, `data_root`, `owning_folder`, `is_code_file`, `build_folders`, `ensure_folder`, `extract`, `describe_folders`, `readme_paragraph`, `file_summaries`, `index_page`, `percent`, `language_rows`, `tree_lines`, `sidebar` and 3 more
- **Depends on:** [pages.py](scripts-wiki_reference-pages_py) (13), [model.py](scripts-wiki_reference-model_py) (3), [pre-release-check.py](scripts-pre-release-check_py) (2), [rust_items.py](scripts-wiki_reference-rust_items_py) (1)
- **Exercised by tests in:** [wiki_reference.py](tests-scripts-wiki_reference_py) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L45) | py function | `tracked_files` | Return tracked files of the checkout, excluding agent configuration. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L53) | py function | `data_root` | Return the data root containing `path` and its folder depth allowance. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L65) | py function | `owning_folder` | Return the folder whose page lists `path`, collapsing deep data trees. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L77) | py function | `is_code_file` | Whether a file gets its own reference page. |
| [88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L88) | py function | `build_folders` | Create the folder tree and assign each file to its owning folder. |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L103) | py function | `ensure_folder` | Create `path` and its ancestors, linking each to its parent. |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L114) | py function | `extract` | Run the language extractors over every code file. |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L127) | py function | `describe_folders` | Fill folder descriptions from README files or crate root documentation. |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L141) | py function | `readme_paragraph` | Return the first prose paragraph of a README. |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L150) | py function | `file_summaries` | Return line counts for all files and titles for Markdown documents. |
| [166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L166) | py function | `index_page` | Render the Code-Reference landing page with totals and the folder tree. |
| [193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L193) | py function | `percent` | Format a percentage with one decimal place. |
| [198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L198) | py function | `language_rows` | Aggregate function coverage per language. |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L211) | py function | `tree_lines` | Render the nested folder list for the index page. |
| [223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L223) | py function | `sidebar` | Render the wiki sidebar with guide pages and top-level reference folders. |
| [239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L239) | py function | `remove_stale` | Delete pages produced by a previous run of this generator. |
| [246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L246) | py function | `write_pages` | Write pages, refusing to overwrite a hand-written page of the same name. |
| [256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L256) | py function | `main` | Parse arguments, extract every file and write the reference pages. |

## Items

### `tracked_files`

**py function** · `public` · [lines 45–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L45-L50)

```python
def tracked_files(root: Path) -> list[str]:
```

Return tracked files of the checkout, excluding agent configuration.

**Used by** (1): `main` in [generate.py](scripts-wiki_reference-generate_py) ([L266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L266))  
**Calls** (1): [`git`](scripts-pre-release-check_py)  

### `data_root`

**py function** · `public` · [lines 53–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L53-L62)

```python
def data_root(path: str) -> tuple[str, int] | None:
```

Return the data root containing `path` and its folder depth allowance.

**Used by** (3): `owning_folder` in [generate.py](scripts-wiki_reference-generate_py) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L68)), `is_code_file` in [generate.py](scripts-wiki_reference-generate_py) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L82)), `build_folders` in [generate.py](scripts-wiki_reference-generate_py) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L95))  

### `owning_folder`

**py function** · `public` · [lines 65–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L65-L74)

```python
def owning_folder(path: str) -> str:
```

Return the folder whose page lists `path`, collapsing deep data trees.

**Used by** (2): `build_folders` in [generate.py](scripts-wiki_reference-generate_py) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L92)), `main` in [generate.py](scripts-wiki_reference-generate_py) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L280))  
**Calls** (1): [`data_root`](scripts-wiki_reference-generate_py)  
**Exercised by tests** (1): `test_data_trees_collapse` in [wiki_reference.py](tests-scripts-wiki_reference_py) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L144))  

### `is_code_file`

**py function** · `public` · [lines 77–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L77-L85)

```python
def is_code_file(path: str) -> bool:
```

Whether a file gets its own reference page.

**Used by** (2): `build_folders` in [generate.py](scripts-wiki_reference-generate_py) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L95)), `extract` in [generate.py](scripts-wiki_reference-generate_py) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L121))  
**Calls** (1): [`data_root`](scripts-wiki_reference-generate_py)  

### `build_folders`

**py function** · `public` · [lines 88–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L88-L100)

```python
def build_folders(files: list[str]) -> dict[str, Folder]:
```

Create the folder tree and assign each file to its owning folder.

**Used by** (1): `main` in [generate.py](scripts-wiki_reference-generate_py) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L267))  
**Calls** (5): [`data_root`](scripts-wiki_reference-generate_py), [`ensure_folder`](scripts-wiki_reference-generate_py), [`is_code_file`](scripts-wiki_reference-generate_py), [`owning_folder`](scripts-wiki_reference-generate_py), [`Folder`](scripts-wiki_reference-pages_py)  
**Exercised by tests** (1): `test_data_trees_collapse` in [wiki_reference.py](tests-scripts-wiki_reference_py) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L146))  

### `ensure_folder`

**py function** · `public` · [lines 103–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L103-L111)

```python
def ensure_folder(path: str, folders: dict[str, Folder]) -> None:
```

Create `path` and its ancestors, linking each to its parent.

**Used by** (1): `build_folders` in [generate.py](scripts-wiki_reference-generate_py) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L93))  
**Calls** (1): [`Folder`](scripts-wiki_reference-pages_py)  

### `extract`

**py function** · `public` · [lines 114–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L114-L124)

```python
def extract(root: Path, files: list[str], target_dir: Path) -> dict[str, SourceFile]:
```

Run the language extractors over every code file.

**Used by** (1): `main` in [generate.py](scripts-wiki_reference-generate_py) ([L268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L268))  
**Calls** (3): [`is_code_file`](scripts-wiki_reference-generate_py), [`SourceFile`](scripts-wiki_reference-model_py), [`rustdoc_items`](scripts-wiki_reference-rust_items_py)  

### `describe_folders`

**py function** · `public` · [lines 127–138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L127-L138)

```python
def describe_folders(root: Path, folders: dict[str, Folder], sources: dict[str, SourceFile]) -> None:
```

Fill folder descriptions from README files or crate root documentation.

**Used by** (1): `main` in [generate.py](scripts-wiki_reference-generate_py) ([L269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L269))  
**Calls** (3): [`readme_paragraph`](scripts-wiki_reference-generate_py), [`SourceFile`](scripts-wiki_reference-model_py), [`Folder`](scripts-wiki_reference-pages_py)  

### `readme_paragraph`

**py function** · `public` · [lines 141–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L141-L147)

```python
def readme_paragraph(text: str) -> str:
```

Return the first prose paragraph of a README.

**Used by** (1): `describe_folders` in [generate.py](scripts-wiki_reference-generate_py) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L138))  

### `file_summaries`

**py function** · `public` · [lines 150–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L150-L163)

```python
def file_summaries(root: Path, files: list[str]) -> tuple[dict[str, int], dict[str, str]]:
```

Return line counts for all files and titles for Markdown documents.

**Used by** (1): `main` in [generate.py](scripts-wiki_reference-generate_py) ([L270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L270))  

### `index_page`

**py function** · `public` · [lines 166–190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L166-L190)

```python
def index_page(folders, sources, commit) -> str:
```

Render the Code-Reference landing page with totals and the folder tree.

**Used by** (1): `main` in [generate.py](scripts-wiki_reference-generate_py) ([L272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L272))  
**Calls** (5): [`language_rows`](scripts-wiki_reference-generate_py), [`percent`](scripts-wiki_reference-generate_py), [`tree_lines`](scripts-wiki_reference-generate_py), [`Folder`](scripts-wiki_reference-pages_py), [`folder_stats`](scripts-wiki_reference-pages_py)  

### `percent`

**py function** · `public` · [lines 193–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L193-L195)

```python
def percent(part: int, whole: int) -> str:
```

Format a percentage with one decimal place.

**Used by** (2): `index_page` in [generate.py](scripts-wiki_reference-generate_py) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L182)), `language_rows` in [generate.py](scripts-wiki_reference-generate_py) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L207))  

### `language_rows`

**py function** · `public` · [lines 198–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L198-L208)

```python
def language_rows(sources: dict[str, SourceFile]) -> list[str]:
```

Aggregate function coverage per language.

**Used by** (1): `index_page` in [generate.py](scripts-wiki_reference-generate_py) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L187))  
**Calls** (2): [`percent`](scripts-wiki_reference-generate_py), [`SourceFile`](scripts-wiki_reference-model_py)  

### `tree_lines`

**py function** · `public` · [lines 211–220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L211-L220)

```python
def tree_lines(path: str, folders: dict[str, Folder], sources, depth: int) -> list[str]:
```

Render the nested folder list for the index page.

**Used by** (1): `index_page` in [generate.py](scripts-wiki_reference-generate_py) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L189))  
**Calls** (3): [`Folder`](scripts-wiki_reference-pages_py), [`folder_stats`](scripts-wiki_reference-pages_py), [`page_name`](scripts-wiki_reference-pages_py)  

### `sidebar`

**py function** · `public` · [lines 223–236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L223-L236)

```python
def sidebar(folders: dict[str, Folder]) -> str:
```

Render the wiki sidebar with guide pages and top-level reference folders.

**Used by** (1): `main` in [generate.py](scripts-wiki_reference-generate_py) ([L272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L272))  
**Calls** (2): [`Folder`](scripts-wiki_reference-pages_py), [`page_name`](scripts-wiki_reference-pages_py)  

### `remove_stale`

**py function** · `public` · [lines 239–243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L239-L243)

```python
def remove_stale(out: Path) -> None:
```

Delete pages produced by a previous run of this generator.

**Used by** (1): `main` in [generate.py](scripts-wiki_reference-generate_py) ([L282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L282))  

### `write_pages`

**py function** · `public` · [lines 246–253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L246-L253)

```python
def write_pages(out: Path, pages: dict[str, str]) -> None:
```

Write pages, refusing to overwrite a hand-written page of the same name.

**Used by** (1): `main` in [generate.py](scripts-wiki_reference-generate_py) ([L283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L283))  

### `main`

**py function** · `public` · [lines 256–285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L256-L285)

```python
def main() -> None:
```

Parse arguments, extract every file and write the reference pages.

**Calls** (14): [`git`](scripts-pre-release-check_py), [`build_folders`](scripts-wiki_reference-generate_py), [`describe_folders`](scripts-wiki_reference-generate_py), [`extract`](scripts-wiki_reference-generate_py), [`file_summaries`](scripts-wiki_reference-generate_py), [`index_page`](scripts-wiki_reference-generate_py), [`owning_folder`](scripts-wiki_reference-generate_py), [`remove_stale`](scripts-wiki_reference-generate_py), [`sidebar`](scripts-wiki_reference-generate_py), [`tracked_files`](scripts-wiki_reference-generate_py), [`write_pages`](scripts-wiki_reference-generate_py), [`file_page`](scripts-wiki_reference-pages_py), [`folder_page`](scripts-wiki_reference-pages_py), [`page_name`](scripts-wiki_reference-pages_py)
