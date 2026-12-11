# `scripts/wiki_reference/c_items.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts/wiki_reference](scripts-wiki_reference) · **Source:** [c_items.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py) · **Language:** Python · **Lines:** 187 · **Functions:** 14 (14 documented)

## Overview

C runtime extraction: subsystem headers, functions, macros and types.

The runtime is written in a regular style: top-level definitions start in
column 0 and contract comments sit immediately above the definition. The scanner
masks comments and literals before matching braces, so braces inside strings or
comments do not end a function early.

## At a glance

- **Defines:** 14 py function
- **Entry points** (public or exported): `mask`, `scan_c_file`, `scan_line`, `function_or_prototype`, `parameter_list_end`, `brace_end`, `continuation_end`, `type_name`, `first_enumerator`, `declaration_comment`, `comment_above`, `trailing_comment`, `clean_block`, `leading_comment`
- **Depends on:** [model.py](scripts-wiki_reference-model_py) (4)
- **Exercised by tests in:** [wiki_reference.py](tests-scripts-wiki_reference_py) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L22) | py function | `mask` | Replace comments, strings and char literals with spaces, keeping newlines. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L28) | py function | `scan_c_file` | Extract the header comment and every top-level definition of a C file. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L40) | py function | `scan_line` | Recognize a definition at `number`, append it, and return the next line. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L67) | py function | `function_or_prototype` | Append a function definition; skip prototypes and declarations. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L91) | py function | `parameter_list_end` | Return the offset of the `)` closing `name`'s parameter list, or -1. |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L107) | py function | `brace_end` | Return the line that closes the first brace block opened at or after `start`. |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L119) | py function | `continuation_end` | Return the last line of a backslash-continued preprocessor directive. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L126) | py function | `type_name` | Read the typedef name after the last closing brace, e.g. |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L132) | py function | `first_enumerator` | Name an anonymous enum after its first enumerator, e.g. |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L138) | py function | `declaration_comment` | Comment for a macro or type: the block directly above, or a trailing one. |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L147) | py function | `comment_above` | Return the block or line comment immediately above a definition. |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L169) | py function | `trailing_comment` | Return a `/* ... |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L175) | py function | `clean_block` | Strip `/*`, `*/` and leading `*` decoration from a block comment. |
| [183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L183) | py function | `leading_comment` | Return the first block comment of a file, the subsystem header. |

## Items

### `mask`

**py function** · `public` · [lines 22–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L22-L25)

```python
def mask(text: str) -> str:
```

Replace comments, strings and char literals with spaces, keeping newlines.

**Used by** (1): `scan_c_file` in [c_items.py](scripts-wiki_reference-c_items_py) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L32))  

### `scan_c_file`

**py function** · `public` · [lines 28–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L28-L37)

```python
def scan_c_file(root: Path, path: str) -> SourceFile:
```

Extract the header comment and every top-level definition of a C file.

**Calls** (4): [`leading_comment`](scripts-wiki_reference-c_items_py), [`mask`](scripts-wiki_reference-c_items_py), [`scan_line`](scripts-wiki_reference-c_items_py), [`SourceFile`](scripts-wiki_reference-model_py)  
**Exercised by tests** (2): `test_functions_prototypes_and_comments` in [wiki_reference.py](tests-scripts-wiki_reference_py) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L46)), `test_python_test_cases_and_c_test_functions` in [wiki_reference.py](tests-scripts-wiki_reference_py) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L102))  

### `scan_line`

**py function** · `public` · [lines 40–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L40-L64)

```python
def scan_line(lines: list[str], masked: list[str], number: int, source: SourceFile) -> int:
```

Recognize a definition at `number`, append it, and return the next line.

**Used by** (1): `scan_c_file` in [c_items.py](scripts-wiki_reference-c_items_py) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L36))  
**Calls** (7): [`brace_end`](scripts-wiki_reference-c_items_py), [`continuation_end`](scripts-wiki_reference-c_items_py), [`declaration_comment`](scripts-wiki_reference-c_items_py), [`first_enumerator`](scripts-wiki_reference-c_items_py), [`function_or_prototype`](scripts-wiki_reference-c_items_py), [`Item`](scripts-wiki_reference-model_py), [`SourceFile`](scripts-wiki_reference-model_py)  

### `function_or_prototype`

**py function** · `public` · [lines 67–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L67-L88)

```python
def function_or_prototype(lines, masked, number, name, source) -> int:
```

Append a function definition; skip prototypes and declarations.

**Used by** (1): `scan_line` in [c_items.py](scripts-wiki_reference-c_items_py) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L63))  
**Calls** (4): [`brace_end`](scripts-wiki_reference-c_items_py), [`comment_above`](scripts-wiki_reference-c_items_py), [`parameter_list_end`](scripts-wiki_reference-c_items_py), [`Item`](scripts-wiki_reference-model_py)  

### `parameter_list_end`

**py function** · `public` · [lines 91–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L91-L104)

```python
def parameter_list_end(text: str, name: str) -> int:
```

Return the offset of the `)` closing `name`'s parameter list, or -1.

**Used by** (1): `function_or_prototype` in [c_items.py](scripts-wiki_reference-c_items_py) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L71))  

### `brace_end`

**py function** · `public` · [lines 107–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L107-L116)

```python
def brace_end(masked: list[str], start: int) -> int:
```

Return the line that closes the first brace block opened at or after `start`.

**Used by** (2): `scan_line` in [c_items.py](scripts-wiki_reference-c_items_py) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L55)), `function_or_prototype` in [c_items.py](scripts-wiki_reference-c_items_py) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L82))  

### `continuation_end`

**py function** · `public` · [lines 119–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L119-L123)

```python
def continuation_end(lines: list[str], number: int) -> int:
```

Return the last line of a backslash-continued preprocessor directive.

**Used by** (1): `scan_line` in [c_items.py](scripts-wiki_reference-c_items_py) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L47))  

### `type_name`

**py function** · `public` · [lines 126–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L126-L129)

```python
def type_name(lines: list[str], end: int) -> str:
```

Read the typedef name after the last closing brace, e.g. `} Name;`.

### `first_enumerator`

**py function** · `public` · [lines 132–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L132-L135)

```python
def first_enumerator(line: str) -> str:
```

Name an anonymous enum after its first enumerator, e.g. `T_STR…`.

**Used by** (1): `scan_line` in [c_items.py](scripts-wiki_reference-c_items_py) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L56))  

### `declaration_comment`

**py function** · `public` · [lines 138–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L138-L144)

```python
def declaration_comment(lines: list[str], number: int, end: int | None = None) -> str:
```

Comment for a macro or type: the block directly above, or a trailing one.

A comment above a run of declarations is attributed to the first one only;
the others need their own comment.

**Used by** (1): `scan_line` in [c_items.py](scripts-wiki_reference-c_items_py) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L51))  
**Calls** (2): [`comment_above`](scripts-wiki_reference-c_items_py), [`trailing_comment`](scripts-wiki_reference-c_items_py)  

### `comment_above`

**py function** · `public` · [lines 147–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L147-L166)

```python
def comment_above(lines: list[str], number: int) -> str:
```

Return the block or line comment immediately above a definition.

**Used by** (2): `function_or_prototype` in [c_items.py](scripts-wiki_reference-c_items_py) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L87)), `declaration_comment` in [c_items.py](scripts-wiki_reference-c_items_py) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L144))  
**Calls** (1): [`clean_block`](scripts-wiki_reference-c_items_py)  

### `trailing_comment`

**py function** · `public` · [lines 169–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L169-L172)

```python
def trailing_comment(line: str) -> str:
```

Return a `/* ... */` comment that ends a single-line macro.

**Used by** (1): `declaration_comment` in [c_items.py](scripts-wiki_reference-c_items_py) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L144))  

### `clean_block`

**py function** · `public` · [lines 175–180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L175-L180)

```python
def clean_block(comment: str) -> str:
```

Strip `/*`, `*/` and leading `*` decoration from a block comment.

**Used by** (2): `comment_above` in [c_items.py](scripts-wiki_reference-c_items_py) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L161)), `leading_comment` in [c_items.py](scripts-wiki_reference-c_items_py) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L186))  

### `leading_comment`

**py function** · `public` · [lines 183–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L183-L186)

```python
def leading_comment(text: str) -> str:
```

Return the first block comment of a file, the subsystem header.

**Used by** (1): `scan_c_file` in [c_items.py](scripts-wiki_reference-c_items_py) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/c_items.py#L33))  
**Calls** (1): [`clean_block`](scripts-wiki_reference-c_items_py)
