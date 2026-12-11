# `scripts/wiki_reference/rust_items.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts/wiki_reference](scripts-wiki_reference) · **Source:** [rust_items.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py) · **Language:** Python · **Lines:** 281 · **Functions:** 17 (17 documented)

## Overview

Rust item extraction from rustdoc JSON, with a lexical fallback for test files.

`rustdoc_items` runs `cargo rustdoc --output-format json --document-private-items`
for every library, binary and example target and maps each local item to its
source file. JSON output is a nightly format; `RUSTC_BOOTSTRAP=1` enables it on
the pinned stable toolchain for this read-only documentation build.

Files that rustdoc does not see (integration tests, `#[cfg(test)]` modules,
benchmark tools) go through `scan_rust_file`, a lexical scanner that recovers
`//!` headers, `///` docs and `fn` signatures.

## At a glance

- **Defines:** 17 py function
- **Entry points** (public or exported): `rustdoc_targets`, `run_rustdoc`, `rustdoc_items`, `collect_document`, `file_entry`, `parent_labels`, `type_name`, `make_item`, `visibility`, `members`, `source_signature`, `declaration_end`, `dedent`, `module_header`, `scan_rust_file` and 2 more
- **Used by:** [generate.py](scripts-wiki_reference-generate_py) (1)
- **Depends on:** [model.py](scripts-wiki_reference-model_py) (7)
- **Exercised by tests in:** [wiki_reference.py](tests-scripts-wiki_reference_py) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L29) | py function | `rustdoc_targets` | List (package, target kind, target name) for lib, bin and example targets. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L43) | py function | `run_rustdoc` | Build rustdoc JSON for one target and return the parsed document. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L55) | py function | `rustdoc_items` | Extract items for every Rust file reachable from a rustdoc target. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L66) | py function | `collect_document` | Merge one rustdoc JSON document into the per-file map. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L89) | py function | `file_entry` | Return the SourceFile for a path, creating it on first use. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L98) | py function | `parent_labels` | Map impl and trait member ids to a readable parent label. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L122) | py function | `type_name` | Render the head of a rustdoc type for impl labels. |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L135) | py function | `make_item` | Build an Item from a rustdoc entry, reading its signature from source. |
| [151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L151) | py function | `visibility` | Render rustdoc visibility as source-like text. |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L162) | py function | `members` | List documented fields or variants of a struct, enum or union. |
| [182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L182) | py function | `source_signature` | Return the declaration text of an item, without attributes or body. |
| [195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L195) | py function | `declaration_end` | Find where a declaration's body or initializer starts. |
| [213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L213) | py function | `dedent` | Remove common leading indentation from every line. |
| [221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L221) | py function | `module_header` | Collect the leading `//!` block of a Rust file. |
| [236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L236) | py function | `scan_rust_file` | Lexically scan a Rust file that rustdoc does not cover (tests, tools). |
| [253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L253) | py function | `preceding_docs` | Collect `///` docs and attributes immediately above a line. |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L269) | py function | `block_end` | Approximate the last line of a brace-delimited item starting at `start`. |

## Items

### `rustdoc_targets`

**py function** · `public` · [lines 29–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L29-L40)

```python
def rustdoc_targets(root: Path) -> list[tuple[str, str, str]]:
```

List (package, target kind, target name) for lib, bin and example targets.

**Used by** (1): `rustdoc_items` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L58))  

### `run_rustdoc`

**py function** · `public` · [lines 43–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L43-L52)

```python
def run_rustdoc(root: Path, target_dir: Path, package: str, kind: str, name: str) -> dict:
```

Build rustdoc JSON for one target and return the parsed document.

**Used by** (1): `rustdoc_items` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L59))  

### `rustdoc_items`

**py function** · `public` · [lines 55–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L55-L63)

```python
def rustdoc_items(root: Path, target_dir: Path) -> dict[str, SourceFile]:
```

Extract items for every Rust file reachable from a rustdoc target.

**Used by** (1): `extract` in [generate.py](scripts-wiki_reference-generate_py) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L116))  
**Calls** (4): [`SourceFile`](scripts-wiki_reference-model_py), [`collect_document`](scripts-wiki_reference-rust_items_py), [`run_rustdoc`](scripts-wiki_reference-rust_items_py), [`rustdoc_targets`](scripts-wiki_reference-rust_items_py)  

### `collect_document`

**py function** · `public` · [lines 66–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L66-L86)

```python
def collect_document(root: Path, doc: dict, files: dict[str, SourceFile]) -> None:
```

Merge one rustdoc JSON document into the per-file map.

**Used by** (1): `rustdoc_items` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L60))  
**Calls** (4): [`SourceFile`](scripts-wiki_reference-model_py), [`file_entry`](scripts-wiki_reference-rust_items_py), [`make_item`](scripts-wiki_reference-rust_items_py), [`parent_labels`](scripts-wiki_reference-rust_items_py)  

### `file_entry`

**py function** · `public` · [lines 89–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L89-L95)

```python
def file_entry(root: Path, path: str, files: dict[str, SourceFile]) -> SourceFile:
```

Return the SourceFile for a path, creating it on first use.

**Used by** (1): `collect_document` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L76))  
**Calls** (2): [`SourceFile`](scripts-wiki_reference-model_py), [`module_header`](scripts-wiki_reference-rust_items_py)  

### `parent_labels`

**py function** · `public` · [lines 98–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L98-L119)

```python
def parent_labels(index: dict) -> dict[str, str]:
```

Map impl and trait member ids to a readable parent label.

**Used by** (1): `collect_document` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L69))  

### `type_name`

**py function** · `public` · [lines 122–132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L122-L132)

```python
def type_name(ty: dict | None) -> str:
```

Render the head of a rustdoc type for impl labels.

### `make_item`

**py function** · `public` · [lines 135–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L135-L148)

```python
def make_item(root: Path, index: dict, item_id: str, entry: dict, inner_kind: str,
parents: dict[str, str]) -> Item:
```

Build an Item from a rustdoc entry, reading its signature from source.

**Used by** (1): `collect_document` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L85))  
**Calls** (4): [`Item`](scripts-wiki_reference-model_py), [`members`](scripts-wiki_reference-rust_items_py), [`source_signature`](scripts-wiki_reference-rust_items_py), [`visibility`](scripts-wiki_reference-rust_items_py)  

### `visibility`

**py function** · `public` · [lines 151–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L151-L159)

```python
def visibility(value) -> str:
```

Render rustdoc visibility as source-like text.

**Used by** (1): `make_item` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L147))  

### `members`

**py function** · `public` · [lines 162–179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L162-L179)

```python
def members(index: dict, inner: dict) -> list[Member]:
```

List documented fields or variants of a struct, enum or union.

**Used by** (1): `make_item` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L148))  
**Calls** (1): [`Member`](scripts-wiki_reference-model_py)  

### `source_signature`

**py function** · `public` · [lines 182–192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L182-L192)

```python
def source_signature(lines: list[str], begin: int, end: int, kind: str) -> str:
```

Return the declaration text of an item, without attributes or body.

**Used by** (2): `make_item` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L146)), `scan_rust_file` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L247))  
**Calls** (2): [`declaration_end`](scripts-wiki_reference-rust_items_py), [`dedent`](scripts-wiki_reference-rust_items_py)  

### `declaration_end`

**py function** · `public` · [lines 195–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L195-L210)

```python
def declaration_end(text: str, kind: str) -> int:
```

Find where a declaration's body or initializer starts.

**Used by** (1): `source_signature` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L187))  

### `dedent`

**py function** · `public` · [lines 213–218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L213-L218)

```python
def dedent(text: str) -> str:
```

Remove common leading indentation from every line.

**Used by** (1): `source_signature` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L192))  

### `module_header`

**py function** · `public` · [lines 221–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L221-L230)

```python
def module_header(text: str) -> str:
```

Collect the leading `//!` block of a Rust file.

**Used by** (2): `file_entry` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L94)), `scan_rust_file` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L240))  

### `scan_rust_file`

**py function** · `public` · [lines 236–250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L236-L250)

```python
def scan_rust_file(root: Path, path: str) -> SourceFile:
```

Lexically scan a Rust file that rustdoc does not cover (tests, tools).

**Calls** (6): [`Item`](scripts-wiki_reference-model_py), [`SourceFile`](scripts-wiki_reference-model_py), [`block_end`](scripts-wiki_reference-rust_items_py), [`module_header`](scripts-wiki_reference-rust_items_py), [`preceding_docs`](scripts-wiki_reference-rust_items_py), [`source_signature`](scripts-wiki_reference-rust_items_py)  
**Exercised by tests** (3): `test_rust_tests_and_shell_functions` in [wiki_reference.py](tests-scripts-wiki_reference_py) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L77)), `test_calls_respect_syntax_visibility_and_crates` in [wiki_reference.py](tests-scripts-wiki_reference_py) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L117)), `test_crate_without_dependency_is_not_linked` in [wiki_reference.py](tests-scripts-wiki_reference_py) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L130))  

### `preceding_docs`

**py function** · `public` · [lines 253–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L253-L266)

```python
def preceding_docs(lines: list[str], index: int) -> tuple[str, list[str]]:
```

Collect `///` docs and attributes immediately above a line.

**Used by** (1): `scan_rust_file` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L245))  

### `block_end`

**py function** · `public` · [lines 269–280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L269-L280)

```python
def block_end(lines: list[str], start: int) -> int:
```

Approximate the last line of a brace-delimited item starting at `start`.

**Used by** (1): `scan_rust_file` in [rust_items.py](scripts-wiki_reference-rust_items_py) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/rust_items.py#L248))
