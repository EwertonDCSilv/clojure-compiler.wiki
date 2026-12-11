# `scripts/wiki_reference/model.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts/wiki_reference](scripts-wiki_reference) · **Source:** [model.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py) · **Language:** Python · **Lines:** 74 · **Functions:** 3 (3 documented)

## Overview

Language-neutral model of documented source files and their items.

Extractors for Rust, C, Clojure, Python and shell produce `SourceFile` values;
`pages.py` renders them as GitHub wiki Markdown. Line numbers are 1-based and
refer to the audited source tree.

## At a glance

- **Defines:** 3 class, 3 py function
- **Entry points** (public or exported): `is_function`, `function_stats`, `first_sentence`
- **Used by:** [pages.py](scripts-wiki_reference-pages_py) (18), [xref.py](scripts-wiki_reference-xref_py) (15), [rust_items.py](scripts-wiki_reference-rust_items_py) (10), [clj_items.py](scripts-wiki_reference-clj_items_py) (7), [c_items.py](scripts-wiki_reference-c_items_py) (6), [script_items.py](scripts-wiki_reference-script_items_py) (6), [generate.py](scripts-wiki_reference-generate_py) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L15) | class | `Member` | A field, enum variant or protocol method listed under its parent item. |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L24) | class | `Item` | A documented code item: function, method, type, macro, constant, test. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L38) | py function | `is_function` | Whether the item counts toward function coverage. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L49) | class | `SourceFile` | One source file, its header documentation and its items. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L58) | py function | `function_stats` | Return (functions, documented functions) for coverage reports. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L64) | py function | `first_sentence` | Return the first sentence of documentation as a one-line summary. |

## Items

### `Member`

**class** · `public` · [lines 15–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L15-L20)

```python
class Member:
```

A field, enum variant or protocol method listed under its parent item.

**Used by** (6): `(top level)` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L14)), `protocol_methods` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L230)), `Item` in [model.py](scripts-wiki_reference-model_py) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L35)), `item_section` in [pages.py](scripts-wiki_reference-pages_py) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L158)), `(top level)` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L21)), `members` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L162))  

### `Item`

**class** · `public` · [lines 24–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L24-L40)

```python
class Item:
```

A documented code item: function, method, type, macro, constant, test.

**Used by** (26): `(top level)` in [c_items.py](scripts-wiki_reference-c_items_py) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L14)), `scan_line` in [c_items.py](scripts-wiki_reference-c_items_py) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L49)), `function_or_prototype` in [c_items.py](scripts-wiki_reference-c_items_py) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L86)), `(top level)` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L14)), `definition_item` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L186)), `SourceFile` in [model.py](scripts-wiki_reference-model_py) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L56)), `(top level)` in [pages.py](scripts-wiki_reference-pages_py) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L13)), `undocumented_label` in [pages.py](scripts-wiki_reference-pages_py) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L125)), `qualified` in [pages.py](scripts-wiki_reference-pages_py) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L134)), `item_section` in [pages.py](scripts-wiki_reference-pages_py) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L143)), `is_entry_point` in [pages.py](scripts-wiki_reference-pages_py) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L251)), `relations` in [pages.py](scripts-wiki_reference-pages_py) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L274)) and 14 more  
**Calls** (1): [`Member`](scripts-wiki_reference-model_py)  

### `is_function`

**py function** · `public` · [lines 38–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L38-L40)

```python
def is_function(self) -> bool:
```

Whether the item counts toward function coverage.

### `SourceFile`

**class** · `public` · [lines 49–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L49-L61)

```python
class SourceFile:
```

One source file, its header documentation and its items.

**Used by** (34): `(top level)` in [c_items.py](scripts-wiki_reference-c_items_py) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L14)), `scan_c_file` in [c_items.py](scripts-wiki_reference-c_items_py) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L28)), `scan_line` in [c_items.py](scripts-wiki_reference-c_items_py) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L40)), `(top level)` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L14)), `scan_clj_file` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L108)), `read_top_level` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L134)), `(top level)` in [generate.py](scripts-wiki_reference-generate_py) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L28)), `extract` in [generate.py](scripts-wiki_reference-generate_py) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L114)), `describe_folders` in [generate.py](scripts-wiki_reference-generate_py) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L127)), `language_rows` in [generate.py](scripts-wiki_reference-generate_py) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L198)), `(top level)` in [model.py](scripts-wiki_reference-model_py) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L3)), `(top level)` in [pages.py](scripts-wiki_reference-pages_py) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L13)) and 22 more  
**Calls** (1): [`Item`](scripts-wiki_reference-model_py)  

### `function_stats`

**py function** · `public` · [lines 58–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L58-L61)

```python
def function_stats(self) -> tuple[int, int]:
```

Return (functions, documented functions) for coverage reports.

### `first_sentence`

**py function** · `public` · [lines 64–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/model.py#L64-L73)

```python
def first_sentence(text: str, limit: int = 160) -> str:
```

Return the first sentence of documentation as a one-line summary.

**Used by** (3): `file_page` in [pages.py](scripts-wiki_reference-pages_py) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L116)), `item_section` in [pages.py](scripts-wiki_reference-pages_py) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L161)), `file_row` in [pages.py](scripts-wiki_reference-pages_py) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L218))
