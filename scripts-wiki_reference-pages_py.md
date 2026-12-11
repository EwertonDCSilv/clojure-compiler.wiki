# `scripts/wiki_reference/pages.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts/wiki_reference](scripts-wiki_reference) · **Source:** [pages.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py) · **Language:** Python · **Lines:** 300 · **Functions:** 18 (18 documented)

## Overview

Render the code reference as GitHub wiki Markdown pages.

Page names are derived from repository paths: `/` becomes `-` and `.` becomes
`_`, because the wiki serves URLs with a file extension as raw files. Crate
paths drop the `src/compiler/` prefix to keep names short.

## At a glance

- **Defines:** 1 class, 18 py function
- **Entry points** (public or exported): `page_name`, `blob`, `render_docs`, `rewrite_prose`, `audit_line`, `file_page`, `undocumented_label`, `qualified`, `item_section`, `folder_stats`, `folder_page`, `file_row`, `at_a_glance`, `is_entry_point`, `is_test_path` and 3 more
- **Used by:** [generate.py](scripts-wiki_reference-generate_py) (14)
- **Depends on:** [model.py](scripts-wiki_reference-model_py) (16), [xref.py](scripts-wiki_reference-xref_py) (6)
- **Exercised by tests in:** [wiki_reference.py](tests-scripts-wiki_reference_py) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L23) | class | `Folder` | A directory in the reference tree with its files and subfolders. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L33) | py function | `page_name` | Return the wiki page name for a repository path. |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L45) | py function | `blob` | Return a permalink to a file, optionally to a line range. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L53) | py function | `render_docs` | Adapt source documentation to wiki Markdown. |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L84) | py function | `rewrite_prose` | Demote headings and turn rustdoc intra-doc links into inline code. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L96) | py function | `audit_line` | Return the audit banner shared by every generated page. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L102) | py function | `file_page` | Render the reference page of one source file. |
| [125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L125) | py function | `undocumented_label` | Explain a missing doc comment according to the item kind. |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L134) | py function | `qualified` | Return the display name of an item, qualified by its impl or trait. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L143) | py function | `item_section` | Render the detailed section of one item. |
| [166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L166) | py function | `folder_stats` | Return (files, functions, documented functions) for a folder, recursively. |
| [181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L181) | py function | `folder_page` | Render the reference page of one folder. |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L211) | py function | `file_row` | Render one row of a folder's file table. |
| [228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L228) | py function | `at_a_glance` | Summarize what a file defines, who uses it and what it depends on. |
| [251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L251) | py function | `is_entry_point` | Whether an item is part of the file's outward-facing surface. |
| [258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L258) | py function | `is_test_path` | Whether a path belongs to a test tree. |
| [263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L263) | py function | `file_list` | Render a ranked list of related files with reference counts. |
| [274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L274) | py function | `relations` | Render callers, callees and tests of one item. |
| [292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L292) | py function | `ref_links` | Render reference sites as `item` in file (line) links. |

## Items

### `Folder`

**class** · `public` · [lines 23–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L23-L30)

```python
class Folder:
```

A directory in the reference tree with its files and subfolders.

**Used by** (11): `(top level)` in [generate.py](scripts-wiki_reference-generate_py) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L29)), `build_folders` in [generate.py](scripts-wiki_reference-generate_py) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L88)), `ensure_folder` in [generate.py](scripts-wiki_reference-generate_py) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L103)), `describe_folders` in [generate.py](scripts-wiki_reference-generate_py) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L127)), `index_page` in [generate.py](scripts-wiki_reference-generate_py) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L179)), `tree_lines` in [generate.py](scripts-wiki_reference-generate_py) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L211)), `sidebar` in [generate.py](scripts-wiki_reference-generate_py) ([L223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L223)), `(top level)` in [pages.py](scripts-wiki_reference-pages_py) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L18)), `file_page` in [pages.py](scripts-wiki_reference-pages_py) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L106)), `folder_stats` in [pages.py](scripts-wiki_reference-pages_py) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L166)), `folder_page` in [pages.py](scripts-wiki_reference-pages_py) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L181))  

### `page_name`

**py function** · `public` · [lines 33–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L33-L42)

```python
def page_name(path: str) -> str:
```

Return the wiki page name for a repository path.

**Used by** (9): `tree_lines` in [generate.py](scripts-wiki_reference-generate_py) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L218)), `sidebar` in [generate.py](scripts-wiki_reference-generate_py) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L229)), `main` in [generate.py](scripts-wiki_reference-generate_py) ([L275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L275)), `file_page` in [pages.py](scripts-wiki_reference-pages_py) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L106)), `folder_page` in [pages.py](scripts-wiki_reference-pages_py) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L187)), `file_row` in [pages.py](scripts-wiki_reference-pages_py) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L219)), `file_list` in [pages.py](scripts-wiki_reference-pages_py) ([L268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L268)), `relations` in [pages.py](scripts-wiki_reference-pages_py) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L284)), `ref_links` in [pages.py](scripts-wiki_reference-pages_py) ([L295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L295))  
**Exercised by tests** (1): `test_page_names_avoid_extensions` in [wiki_reference.py](tests-scripts-wiki_reference_py) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L139))  

### `blob`

**py function** · `public` · [lines 45–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L45-L50)

```python
def blob(commit: str, path: str, start: int | None = None, end: int | None = None) -> str:
```

Return a permalink to a file, optionally to a line range.

**Used by** (4): `file_page` in [pages.py](scripts-wiki_reference-pages_py) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L107)), `item_section` in [pages.py](scripts-wiki_reference-pages_py) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L150)), `file_row` in [pages.py](scripts-wiki_reference-pages_py) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L222)), `ref_links` in [pages.py](scripts-wiki_reference-pages_py) ([L296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L296))  

### `render_docs`

**py function** · `public` · [lines 53–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L53-L81)

```python
def render_docs(text: str, language: str) -> str:
```

Adapt source documentation to wiki Markdown.

Headings are demoted below item headings, hidden doctest lines are removed,
and rustdoc intra-doc links become inline code because they have no wiki target.

**Used by** (3): `file_page` in [pages.py](scripts-wiki_reference-pages_py) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L110)), `item_section` in [pages.py](scripts-wiki_reference-pages_py) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L154)), `file_row` in [pages.py](scripts-wiki_reference-pages_py) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L218))  
**Calls** (1): [`rewrite_prose`](scripts-wiki_reference-pages_py)  
**Exercised by tests** (1): `test_rustdoc_markup_becomes_wiki_markdown` in [wiki_reference.py](tests-scripts-wiki_reference_py) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L153))  

### `rewrite_prose`

**py function** · `public` · [lines 84–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L84-L93)

```python
def rewrite_prose(line: str) -> str:
```

Demote headings and turn rustdoc intra-doc links into inline code.

**Used by** (1): `render_docs` in [pages.py](scripts-wiki_reference-pages_py) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L80))  

### `audit_line`

**py function** · `public` · [lines 96–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L96-L99)

```python
def audit_line(commit: str) -> str:
```

Return the audit banner shared by every generated page.

### `file_page`

**py function** · `public` · [lines 102–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L102-L122)

```python
def file_page(source: SourceFile, commit: str, folder: str, xrefs: CrossReferences) -> str:
```

Render the reference page of one source file.

**Used by** (1): `main` in [generate.py](scripts-wiki_reference-generate_py) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L280))  
**Calls** (11): [`SourceFile`](scripts-wiki_reference-model_py), [`first_sentence`](scripts-wiki_reference-model_py), [`Folder`](scripts-wiki_reference-pages_py), [`at_a_glance`](scripts-wiki_reference-pages_py), [`blob`](scripts-wiki_reference-pages_py), [`item_section`](scripts-wiki_reference-pages_py), [`page_name`](scripts-wiki_reference-pages_py), [`qualified`](scripts-wiki_reference-pages_py), [`render_docs`](scripts-wiki_reference-pages_py), [`undocumented_label`](scripts-wiki_reference-pages_py), [`CrossReferences`](scripts-wiki_reference-xref_py)  

### `undocumented_label`

**py function** · `public` · [lines 125–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L125-L131)

```python
def undocumented_label(item: Item) -> str:
```

Explain a missing doc comment according to the item kind.

**Used by** (2): `file_page` in [pages.py](scripts-wiki_reference-pages_py) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L116)), `item_section` in [pages.py](scripts-wiki_reference-pages_py) ([L155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L155))  
**Calls** (1): [`Item`](scripts-wiki_reference-model_py)  

### `qualified`

**py function** · `public` · [lines 134–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L134-L140)

```python
def qualified(item: Item) -> str:
```

Return the display name of an item, qualified by its impl or trait.

**Used by** (2): `file_page` in [pages.py](scripts-wiki_reference-pages_py) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L118)), `at_a_glance` in [pages.py](scripts-wiki_reference-pages_py) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L237))  
**Calls** (1): [`Item`](scripts-wiki_reference-model_py)  

### `item_section`

**py function** · `public` · [lines 143–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L143-L163)

```python
def item_section(item: Item, source: SourceFile, commit: str, xrefs: CrossReferences) -> list[str]:
```

Render the detailed section of one item.

**Used by** (1): `file_page` in [pages.py](scripts-wiki_reference-pages_py) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L121))  
**Calls** (9): [`Item`](scripts-wiki_reference-model_py), [`Member`](scripts-wiki_reference-model_py), [`SourceFile`](scripts-wiki_reference-model_py), [`first_sentence`](scripts-wiki_reference-model_py), [`blob`](scripts-wiki_reference-pages_py), [`relations`](scripts-wiki_reference-pages_py), [`render_docs`](scripts-wiki_reference-pages_py), [`undocumented_label`](scripts-wiki_reference-pages_py), [`CrossReferences`](scripts-wiki_reference-xref_py)  

### `folder_stats`

**py function** · `public` · [lines 166–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L166-L178)

```python
def folder_stats(folder: str, folders: dict[str, Folder], sources: dict[str, SourceFile]) -> tuple[int, int, int]:
```

Return (files, functions, documented functions) for a folder, recursively.

**Used by** (3): `index_page` in [generate.py](scripts-wiki_reference-generate_py) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L168)), `tree_lines` in [generate.py](scripts-wiki_reference-generate_py) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L215)), `folder_page` in [pages.py](scripts-wiki_reference-pages_py) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L185))  
**Calls** (2): [`SourceFile`](scripts-wiki_reference-model_py), [`Folder`](scripts-wiki_reference-pages_py)  

### `folder_page`

**py function** · `public` · [lines 181–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L181-L208)

```python
def folder_page(folder: Folder, folders: dict[str, Folder], sources: dict[str, SourceFile],
line_counts: dict[str, int], commit: str, summaries: dict[str, str]) -> str:
```

Render the reference page of one folder.

**Used by** (1): `main` in [generate.py](scripts-wiki_reference-generate_py) ([L275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L275))  
**Calls** (5): [`SourceFile`](scripts-wiki_reference-model_py), [`Folder`](scripts-wiki_reference-pages_py), [`file_row`](scripts-wiki_reference-pages_py), [`folder_stats`](scripts-wiki_reference-pages_py), [`page_name`](scripts-wiki_reference-pages_py)  

### `file_row`

**py function** · `public` · [lines 211–222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L211-L222)

```python
def file_row(path: str, sources: dict[str, SourceFile], line_counts: dict[str, int], commit: str,
summaries: dict[str, str]) -> str:
```

Render one row of a folder's file table.

**Used by** (1): `folder_page` in [pages.py](scripts-wiki_reference-pages_py) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L202))  
**Calls** (5): [`SourceFile`](scripts-wiki_reference-model_py), [`first_sentence`](scripts-wiki_reference-model_py), [`blob`](scripts-wiki_reference-pages_py), [`page_name`](scripts-wiki_reference-pages_py), [`render_docs`](scripts-wiki_reference-pages_py)  

### `at_a_glance`

**py function** · `public` · [lines 228–248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L228-L248)

```python
def at_a_glance(source: SourceFile, xrefs: CrossReferences) -> list[str]:
```

Summarize what a file defines, who uses it and what it depends on.

**Used by** (1): `file_page` in [pages.py](scripts-wiki_reference-pages_py) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L112))  
**Calls** (6): [`SourceFile`](scripts-wiki_reference-model_py), [`file_list`](scripts-wiki_reference-pages_py), [`is_entry_point`](scripts-wiki_reference-pages_py), [`is_test_path`](scripts-wiki_reference-pages_py), [`qualified`](scripts-wiki_reference-pages_py), [`CrossReferences`](scripts-wiki_reference-xref_py)  

### `is_entry_point`

**py function** · `public` · [lines 251–255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L251-L255)

```python
def is_entry_point(item: Item) -> bool:
```

Whether an item is part of the file's outward-facing surface.

**Used by** (1): `at_a_glance` in [pages.py](scripts-wiki_reference-pages_py) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L237))  
**Calls** (1): [`Item`](scripts-wiki_reference-model_py)  

### `is_test_path`

**py function** · `public` · [lines 258–260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L258-L260)

```python
def is_test_path(path: str) -> bool:
```

Whether a path belongs to a test tree.

**Used by** (2): `at_a_glance` in [pages.py](scripts-wiki_reference-pages_py) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L243)), `relations` in [pages.py](scripts-wiki_reference-pages_py) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L277))  

### `file_list`

**py function** · `public` · [lines 263–271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L263-L271)

```python
def file_list(label: str, counts: dict[str, int]) -> list[str]:
```

Render a ranked list of related files with reference counts.

**Used by** (1): `at_a_glance` in [pages.py](scripts-wiki_reference-pages_py) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L245))  
**Calls** (1): [`page_name`](scripts-wiki_reference-pages_py)  

### `relations`

**py function** · `public` · [lines 274–289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L274-L289)

```python
def relations(item: Item, source: SourceFile, commit: str, xrefs: CrossReferences) -> list[str]:
```

Render callers, callees and tests of one item.

**Used by** (1): `item_section` in [pages.py](scripts-wiki_reference-pages_py) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L156))  
**Calls** (7): [`Item`](scripts-wiki_reference-model_py), [`SourceFile`](scripts-wiki_reference-model_py), [`is_test_path`](scripts-wiki_reference-pages_py), [`page_name`](scripts-wiki_reference-pages_py), [`ref_links`](scripts-wiki_reference-pages_py), [`CrossReferences`](scripts-wiki_reference-xref_py), [`key`](scripts-wiki_reference-xref_py)  

### `ref_links`

**py function** · `public` · [lines 292–299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L292-L299)

```python
def ref_links(refs: list[Ref], commit: str) -> str:
```

Render reference sites as `item` in file (line) links.

**Used by** (1): `relations` in [pages.py](scripts-wiki_reference-pages_py) ([L281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L281))  
**Calls** (3): [`blob`](scripts-wiki_reference-pages_py), [`page_name`](scripts-wiki_reference-pages_py), [`Ref`](scripts-wiki_reference-xref_py)
