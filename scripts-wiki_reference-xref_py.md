# `scripts/wiki_reference/xref.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts/wiki_reference](scripts-wiki_reference) · **Source:** [xref.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py) · **Language:** Python · **Lines:** 233 · **Functions:** 17 (17 documented)

## Overview

Cross-references between documented items: callers, callees and tests.

References are lexical. A name is tracked only when exactly one item of a
language defines it, so common names such as `new` or `fmt` are not guessed.
Comments are removed before scanning; string literals are kept because the
Rust ABI table names C runtime functions as strings. An occurrence counts as a
reference from the innermost item whose line range contains it.

## At a glance

- **Defines:** 3 class, 17 py function
- **Entry points** (public or exported): `file_users`, `file_dependencies`, `key`, `crate_dependencies`, `build`, `lookup`, `owner`, `clojure_namespaces`, `ns_allows`, `crate_allows`, `visible`, `used_as_reference`, `blank`, `unique_definitions`, `record` and 1 more
- **Used by:** [pages.py](scripts-wiki_reference-pages_py) (8), [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) (2)
- **Depends on:** [model.py](scripts-wiki_reference-model_py) (13)
- **Exercised by tests in:** [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) (3), [benchmark-artifacts.py](tests-scripts-benchmark-artifacts_py) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L32) | class | `Ref` | One reference site: the referring file, item (if any) and line. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L42) | class | `CrossReferences` | Callers and callees per item, keyed by (path, item name, line). |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L48) | py function | `file_users` | Count references from other files to items defined in `source`. |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L57) | py function | `file_dependencies` | Count references from `source` to items defined in other files. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L67) | py function | `key` | Return the identity of an item across the reference index. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L72) | py function | `crate_dependencies` | Map each compiler crate directory to the crate directories it may reference. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L82) | py function | `build` | Scan every code file and record references to uniquely named items. |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L112) | py function | `lookup` | Resolve a token in its own language; Rust also reaches `cljn_*` C symbols. |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L120) | py function | `owner` | Return the crate directory or top-level folder that owns a path. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L129) | py function | `clojure_namespaces` | Map each Clojure file to its namespace and the namespaces its `ns` form names. |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L146) | py function | `ns_allows` | A Clojure file sees its own definitions, the compiled core and required namespaces. |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L154) | py function | `crate_allows` | Rust may only reference crates it depends on; C stays inside its crate. |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L162) | py function | `visible` | Apply visibility: test helpers per file, private items per crate or file. |
| [174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L174) | py function | `used_as_reference` | Require call or path syntax for functions; any use counts for types and data. |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L189) | py function | `blank` | Replace a comment by spaces, preserving line numbers. |
| [194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L194) | py function | `unique_definitions` | Map (language family, name) to its single defining item. |
| [205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L205) | py function | `record` | Store one reference in both directions. |
| [217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L217) | class | `Enclosing` | Find the innermost item of a file that contains a line. |
| [220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L220) | py function | `__init__` | Index the items of `source` by their line ranges. |
| [224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L224) | py function | `at` | Return the innermost item whose range contains `line`. |

## Items

### `Ref`

**class** · `public` · [lines 32–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L32-L38)

```python
class Ref:
```

One reference site: the referring file, item (if any) and line.

**Used by** (4): `(top level)` in [pages.py](scripts-wiki_reference-pages_py) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L14)), `ref_links` in [pages.py](scripts-wiki_reference-pages_py) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L292)), `CrossReferences` in [xref.py](scripts-wiki_reference-xref_py) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L45)), `record` in [xref.py](scripts-wiki_reference-xref_py) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L211))  

### `CrossReferences`

**class** · `public` · [lines 42–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L42-L64)

```python
class CrossReferences:
```

Callers and callees per item, keyed by (path, item name, line).

**Used by** (7): `(top level)` in [pages.py](scripts-wiki_reference-pages_py) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L14)), `file_page` in [pages.py](scripts-wiki_reference-pages_py) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L102)), `item_section` in [pages.py](scripts-wiki_reference-pages_py) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L143)), `at_a_glance` in [pages.py](scripts-wiki_reference-pages_py) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L228)), `relations` in [pages.py](scripts-wiki_reference-pages_py) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L274)), `build` in [xref.py](scripts-wiki_reference-xref_py) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L82)), `record` in [xref.py](scripts-wiki_reference-xref_py) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L205))  
**Calls** (1): [`Ref`](scripts-wiki_reference-xref_py)  

### `file_users`

**py function** · `public` · [lines 48–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L48-L55)

```python
def file_users(self, source: SourceFile) -> dict[str, int]:
```

Count references from other files to items defined in `source`.

**Calls** (2): [`SourceFile`](scripts-wiki_reference-model_py), [`key`](scripts-wiki_reference-xref_py)  

### `file_dependencies`

**py function** · `public` · [lines 57–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L57-L64)

```python
def file_dependencies(self, source: SourceFile) -> dict[str, int]:
```

Count references from `source` to items defined in other files.

**Calls** (2): [`SourceFile`](scripts-wiki_reference-model_py), [`key`](scripts-wiki_reference-xref_py)  

### `key`

**py function** · `public` · [lines 67–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L67-L69)

```python
def key(path: str, item: Item) -> tuple:
```

Return the identity of an item across the reference index.

**Used by** (4): `relations` in [pages.py](scripts-wiki_reference-pages_py) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/pages.py#L276)), `file_users` in [xref.py](scripts-wiki_reference-xref_py) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L52)), `file_dependencies` in [xref.py](scripts-wiki_reference-xref_py) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L61)), `record` in [xref.py](scripts-wiki_reference-xref_py) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L211))  
**Calls** (1): [`Item`](scripts-wiki_reference-model_py)  

### `crate_dependencies`

**py function** · `public` · [lines 72–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L72-L79)

```python
def crate_dependencies(root: Path) -> dict[str, set[str]]:
```

Map each compiler crate directory to the crate directories it may reference.

**Used by** (1): `build` in [xref.py](scripts-wiki_reference-xref_py) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L85))  

### `build`

**py function** · `public` · [lines 82–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L82-L109)

```python
def build(root: Path, sources: dict[str, SourceFile]) -> CrossReferences:
```

Scan every code file and record references to uniquely named items.

**Used by** (2): `measure` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L336)), `audit` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L367))  
**Calls** (12): [`SourceFile`](scripts-wiki_reference-model_py), [`CrossReferences`](scripts-wiki_reference-xref_py), [`Enclosing`](scripts-wiki_reference-xref_py), [`clojure_namespaces`](scripts-wiki_reference-xref_py), [`crate_allows`](scripts-wiki_reference-xref_py), [`crate_dependencies`](scripts-wiki_reference-xref_py), [`lookup`](scripts-wiki_reference-xref_py), [`ns_allows`](scripts-wiki_reference-xref_py), [`record`](scripts-wiki_reference-xref_py), [`unique_definitions`](scripts-wiki_reference-xref_py), [`used_as_reference`](scripts-wiki_reference-xref_py), [`visible`](scripts-wiki_reference-xref_py)  
**Exercised by tests** (4): `test_a_row_records_the_build_inputs_and_profiles` in [benchmark-artifacts.py](tests-scripts-benchmark-artifacts_py) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/benchmark-artifacts.py#L105)), `test_crash_and_timeout_are_tool_failures` in [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L120)), `test_build_uses_the_corpus_as_source_root` in [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L236)), `test_measure_records_gaps_from_the_untruncated_diagnostic` in [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) ([L404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L404))  

### `lookup`

**py function** · `public` · [lines 112–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L112-L117)

```python
def lookup(definitions: dict, language: str, name: str) -> tuple[str, Item] | None:
```

Resolve a token in its own language; Rust also reaches `cljn_*` C symbols.

**Used by** (1): `build` in [xref.py](scripts-wiki_reference-xref_py) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L95))  
**Calls** (1): [`Item`](scripts-wiki_reference-model_py)  

### `owner`

**py function** · `public` · [lines 120–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L120-L123)

```python
def owner(path: str) -> str:
```

Return the crate directory or top-level folder that owns a path.

**Used by** (2): `crate_allows` in [xref.py](scripts-wiki_reference-xref_py) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L156)), `visible` in [xref.py](scripts-wiki_reference-xref_py) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L168))  

### `clojure_namespaces`

**py function** · `public` · [lines 129–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L129-L143)

```python
def clojure_namespaces(root: Path, sources: dict[str, SourceFile]) -> dict[str, tuple[str, set[str]]]:
```

Map each Clojure file to its namespace and the namespaces its `ns` form names.

**Used by** (1): `build` in [xref.py](scripts-wiki_reference-xref_py) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L86))  
**Calls** (1): [`SourceFile`](scripts-wiki_reference-model_py)  

### `ns_allows`

**py function** · `public` · [lines 146–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L146-L151)

```python
def ns_allows(namespaces: dict, path: str, target_path: str) -> bool:
```

A Clojure file sees its own definitions, the compiled core and required namespaces.

**Used by** (1): `build` in [xref.py](scripts-wiki_reference-xref_py) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L102))  

### `crate_allows`

**py function** · `public` · [lines 154–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L154-L159)

```python
def crate_allows(deps: dict[str, set[str]], path: str, target_path: str) -> bool:
```

Rust may only reference crates it depends on; C stays inside its crate.

**Used by** (1): `build` in [xref.py](scripts-wiki_reference-xref_py) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L100))  
**Calls** (1): [`owner`](scripts-wiki_reference-xref_py)  

### `visible`

**py function** · `public` · [lines 162–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L162-L171)

```python
def visible(path: str, target: tuple[str, Item]) -> bool:
```

Apply visibility: test helpers per file, private items per crate or file.

**Used by** (1): `build` in [xref.py](scripts-wiki_reference-xref_py) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L98))  
**Calls** (2): [`Item`](scripts-wiki_reference-model_py), [`owner`](scripts-wiki_reference-xref_py)  

### `used_as_reference`

**py function** · `public` · [lines 174–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L174-L186)

```python
def used_as_reference(line: str, match: re.Match, item: Item) -> bool:
```

Require call or path syntax for functions; any use counts for types and data.

**Used by** (1): `build` in [xref.py](scripts-wiki_reference-xref_py) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L98))  
**Calls** (1): [`Item`](scripts-wiki_reference-model_py)  

### `blank`

**py function** · `public` · [lines 189–191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L189-L191)

```python
def blank(match: re.Match) -> str:
```

Replace a comment by spaces, preserving line numbers.

### `unique_definitions`

**py function** · `public` · [lines 194–202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L194-L202)

```python
def unique_definitions(sources: dict[str, SourceFile]) -> dict[tuple, tuple[str, Item]]:
```

Map (language family, name) to its single defining item.

**Used by** (1): `build` in [xref.py](scripts-wiki_reference-xref_py) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L84))  
**Calls** (2): [`Item`](scripts-wiki_reference-model_py), [`SourceFile`](scripts-wiki_reference-model_py)  

### `record`

**py function** · `public` · [lines 205–214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L205-L214)

```python
def record(xrefs: CrossReferences, path: str, caller: Item | None, line: int,
target: tuple[str, Item]) -> None:
```

Store one reference in both directions.

**Used by** (1): `build` in [xref.py](scripts-wiki_reference-xref_py) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L108))  
**Calls** (4): [`Item`](scripts-wiki_reference-model_py), [`CrossReferences`](scripts-wiki_reference-xref_py), [`Ref`](scripts-wiki_reference-xref_py), [`key`](scripts-wiki_reference-xref_py)  

### `Enclosing`

**class** · `public` · [lines 217–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L217-L232)

```python
class Enclosing:
```

Find the innermost item of a file that contains a line.

**Used by** (1): `build` in [xref.py](scripts-wiki_reference-xref_py) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L91))  

### `__init__`

**py function** · `private` · [lines 220–222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L220-L222)

```python
def __init__(self, source: SourceFile):
```

Index the items of `source` by their line ranges.

**Calls** (1): [`SourceFile`](scripts-wiki_reference-model_py)  

### `at`

**py function** · `public` · [lines 224–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/xref.py#L224-L232)

```python
def at(self, line: int) -> Item | None:
```

Return the innermost item whose range contains `line`.

**Calls** (1): [`Item`](scripts-wiki_reference-model_py)
