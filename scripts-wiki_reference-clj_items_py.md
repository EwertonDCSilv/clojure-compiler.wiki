# `scripts/wiki_reference/clj_items.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts/wiki_reference](scripts-wiki_reference) · **Source:** [clj_items.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py) · **Language:** Python · **Lines:** 249 · **Functions:** 17 (17 documented)

## Overview

Clojure extraction: namespace docstring and top-level definitions.

A small tokenizer reads top-level forms well enough to recover definition heads,
docstrings, arglists and protocol method signatures. It is not a full reader:
reader conditionals and tagged literals are skipped as opaque tokens, which is
sufficient for definition headers in this repository.

## At a glance

- **Defines:** 1 class, 17 py function
- **Entry points** (public or exported): `skip_trivia`, `next_token`, `dispatch`, `string_end`, `form_end`, `scan_clj_file`, `leading_comments`, `read_top_level`, `list_tokens`, `token_text`, `docstring_after`, `unescape`, `definition_item`, `signature_of`, `protocol_methods` and 1 more
- **Depends on:** [model.py](scripts-wiki_reference-model_py) (4)
- **Exercised by tests in:** [wiki_reference.py](tests-scripts-wiki_reference_py) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L22) | class | `Reader` | Cursor over Clojure text that yields tokens with their offsets. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L25) | py function | `__init__` | Start reading `text` at offset 0. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L30) | py function | `skip_trivia` | Skip whitespace, commas and line comments. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L43) | py function | `next_token` | Return (kind, start, end) of the next token, skipping `#_` forms. |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L70) | py function | `dispatch` | Read a `#` dispatch form as one opaque token. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L83) | py function | `string_end` | Return the offset after the string literal that starts at `start`. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L96) | py function | `form_end` | Return the offset after the balanced collection that starts at `start`. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L108) | py function | `scan_clj_file` | Extract the namespace docstring and top-level definitions of a file. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L122) | py function | `leading_comments` | Return the `;` comment block that opens a file, used when it has no `ns` docstring. |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L134) | py function | `read_top_level` | Interpret one top-level list as `ns` or a definition. |
| [152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L152) | py function | `list_tokens` | Return the direct child tokens of the list at [start, end). |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L165) | py function | `token_text` | Return the source text of a token. |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L170) | py function | `docstring_after` | Return the docstring at `tokens`index``, if it is a string literal. |
| [177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L177) | py function | `unescape` | Decode the escapes used in docstrings and drop docstring indentation. |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L186) | py function | `definition_item` | Build an Item for a `def*` form. |
| [209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L209) | py function | `signature_of` | Render `(head name args...)` lines for each arity of a function form. |
| [230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L230) | py function | `protocol_methods` | List `(method [args...] "doc")` signatures of a protocol. |
| [246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L246) | py function | `compact` | Collapse whitespace inside an argument vector. |

## Items

### `Reader`

**class** · `public` · [lines 22–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L22-L80)

```python
class Reader:
```

Cursor over Clojure text that yields tokens with their offsets.

**Used by** (3): `form_end` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L98)), `scan_clj_file` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L112)), `list_tokens` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L154))  

### `__init__`

**py function** · `private` · [lines 25–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L25-L28)

```python
def __init__(self, text: str):
```

Start reading `text` at offset 0.

### `skip_trivia`

**py function** · `public` · [lines 30–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L30-L41)

```python
def skip_trivia(self) -> None:
```

Skip whitespace, commas and line comments.

### `next_token`

**py function** · `public` · [lines 43–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L43-L68)

```python
def next_token(self) -> tuple[str, int, int] | None:
```

Return (kind, start, end) of the next token, skipping `#_` forms.

**Calls** (2): [`form_end`](scripts-wiki_reference-clj_items_py), [`string_end`](scripts-wiki_reference-clj_items_py)  

### `dispatch`

**py function** · `public` · [lines 70–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L70-L80)

```python
def dispatch(self, start: int) -> tuple[str, int, int]:
```

Read a `#` dispatch form as one opaque token.

### `string_end`

**py function** · `public` · [lines 83–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L83-L93)

```python
def string_end(text: str, start: int) -> int:
```

Return the offset after the string literal that starts at `start`.

**Used by** (1): `next_token` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L50))  

### `form_end`

**py function** · `public` · [lines 96–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L96-L105)

```python
def form_end(text: str, start: int) -> int:
```

Return the offset after the balanced collection that starts at `start`.

**Used by** (1): `next_token` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L53))  
**Calls** (1): [`Reader`](scripts-wiki_reference-clj_items_py)  

### `scan_clj_file`

**py function** · `public` · [lines 108–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L108-L119)

```python
def scan_clj_file(root: Path, path: str) -> SourceFile:
```

Extract the namespace docstring and top-level definitions of a file.

**Calls** (4): [`Reader`](scripts-wiki_reference-clj_items_py), [`leading_comments`](scripts-wiki_reference-clj_items_py), [`read_top_level`](scripts-wiki_reference-clj_items_py), [`SourceFile`](scripts-wiki_reference-model_py)  
**Exercised by tests** (1): `test_definitions` in [wiki_reference.py](tests-scripts-wiki_reference_py) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L62))  

### `leading_comments`

**py function** · `public` · [lines 122–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L122-L131)

```python
def leading_comments(text: str) -> str:
```

Return the `;` comment block that opens a file, used when it has no `ns` docstring.

**Used by** (1): `scan_clj_file` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L111))  

### `read_top_level`

**py function** · `public` · [lines 134–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L134-L149)

```python
def read_top_level(text: str, start: int, end: int, source: SourceFile) -> None:
```

Interpret one top-level list as `ns` or a definition.

**Used by** (1): `scan_clj_file` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L118))  
**Calls** (5): [`definition_item`](scripts-wiki_reference-clj_items_py), [`docstring_after`](scripts-wiki_reference-clj_items_py), [`list_tokens`](scripts-wiki_reference-clj_items_py), [`token_text`](scripts-wiki_reference-clj_items_py), [`SourceFile`](scripts-wiki_reference-model_py)  

### `list_tokens`

**py function** · `public` · [lines 152–162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L152-L162)

```python
def list_tokens(text: str, start: int, end: int) -> list[tuple[str, int, int]]:
```

Return the direct child tokens of the list at [start, end).

**Used by** (3): `read_top_level` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L136)), `signature_of` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L224)), `protocol_methods` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L236))  
**Calls** (1): [`Reader`](scripts-wiki_reference-clj_items_py)  

### `token_text`

**py function** · `public` · [lines 165–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L165-L167)

```python
def token_text(text: str, token: tuple[str, int, int]) -> str:
```

Return the source text of a token.

**Used by** (5): `read_top_level` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L139)), `docstring_after` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L173)), `definition_item` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L190)), `signature_of` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L219)), `protocol_methods` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L239))  

### `docstring_after`

**py function** · `public` · [lines 170–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L170-L174)

```python
def docstring_after(text: str, tokens: list, index: int) -> str:
```

Return the docstring at `tokens`index``, if it is a string literal.

**Used by** (2): `read_top_level` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L143)), `definition_item` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L193))  
**Calls** (2): [`token_text`](scripts-wiki_reference-clj_items_py), [`unescape`](scripts-wiki_reference-clj_items_py)  

### `unescape`

**py function** · `public` · [lines 177–183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L177-L183)

```python
def unescape(value: str) -> str:
```

Decode the escapes used in docstrings and drop docstring indentation.

**Used by** (2): `docstring_after` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L173)), `protocol_methods` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L241))  

### `definition_item`

**py function** · `public` · [lines 186–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L186-L206)

```python
def definition_item(text, tokens, head, line, end_line) -> Item | None:
```

Build an Item for a `def*` form.

**Used by** (1): `read_top_level` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L147))  
**Calls** (5): [`docstring_after`](scripts-wiki_reference-clj_items_py), [`protocol_methods`](scripts-wiki_reference-clj_items_py), [`signature_of`](scripts-wiki_reference-clj_items_py), [`token_text`](scripts-wiki_reference-clj_items_py), [`Item`](scripts-wiki_reference-model_py)  

### `signature_of`

**py function** · `public` · [lines 209–227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L209-L227)

```python
def signature_of(text, tokens, head, name, docs) -> str:
```

Render `(head name args...)` lines for each arity of a function form.

**Used by** (1): `definition_item` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L200))  
**Calls** (3): [`compact`](scripts-wiki_reference-clj_items_py), [`list_tokens`](scripts-wiki_reference-clj_items_py), [`token_text`](scripts-wiki_reference-clj_items_py)  

### `protocol_methods`

**py function** · `public` · [lines 230–243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L230-L243)

```python
def protocol_methods(text: str, tokens: list) -> list[Member]:
```

List `(method [args...] "doc")` signatures of a protocol.

**Used by** (1): `definition_item` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L203))  
**Calls** (5): [`compact`](scripts-wiki_reference-clj_items_py), [`list_tokens`](scripts-wiki_reference-clj_items_py), [`token_text`](scripts-wiki_reference-clj_items_py), [`unescape`](scripts-wiki_reference-clj_items_py), [`Member`](scripts-wiki_reference-model_py)  

### `compact`

**py function** · `public` · [lines 246–248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L246-L248)

```python
def compact(value: str) -> str:
```

Collapse whitespace inside an argument vector.

**Used by** (2): `signature_of` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L219)), `protocol_methods` in [clj_items.py](scripts-wiki_reference-clj_items_py) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/clj_items.py#L240))
