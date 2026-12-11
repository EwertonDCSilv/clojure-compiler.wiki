# `scripts/asm-patterns.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [asm-patterns.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py) · **Language:** Python · **Lines:** 161 · **Functions:** 9 (9 documented)

## Overview

Count code-generation patterns in the compiled Clojure functions of native binaries.

The script disassembles each binary with `objdump -d` (AT&T syntax) and classifies
symbols: a compiled Clojure function has a namespace separator (`ns__name`) or is a
`__lambda_N`; C runtime symbols (`cljn_*` without `__`, `gc_*`, libc) are excluded.
For every compiled function it counts:

- `ins`: instructions;
- `lea_gc`: RIP-relative address materializations of `gc_sp`/`gc_stack`;
- `spill_after_lea`: such an address stored to the stack by the next instruction;
- `icall`/`dcall`: indirect (`call *reg`) and direct calls;
- `check_arity`: direct calls to `cljn_check_arity`;
- `rsp_ops`: instructions addressing `(%rsp)` (spills, reloads, argv);
- `frame_bytes`: the `sub $N,%rsp` frame allocation;
- `tag_tests`: `test`/`and` with the 3-bit tag mask `$0x7`.

Usage:

    scripts/asm-patterns.py BINARY...                  # one TSV row per binary
    scripts/asm-patterns.py --exclude-prefix clojure_core__ BINARY...
    scripts/asm-patterns.py --top 15 --sort lea_gc BINARY
    scripts/asm-patterns.py --function cormen_graphs_floyd-warshall__cell BINARY

The counts are structural evidence for generated-code reviews; they do not
measure execution time (see `.claude/rules/performance.md`).

## At a glance

- **Defines:** 9 py function
- **Entry points** (public or exported): `is_compiled`, `count_instruction`, `scan_functions`, `disassemble`, `function_listing`, `total`, `print_rows`, `parse_args`, `main`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L44) | py function | `is_compiled` | Return whether a symbol name belongs to compiled Clojure code. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L53) | py function | `count_instruction` | Add one disassembled instruction line to `counts`; return whether it was a `lea_gc`. |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L76) | py function | `scan_functions` | Map each compiled function in an objdump listing to its pattern counters. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L92) | py function | `disassemble` | Return the `objdump -d` listing of a binary. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L98) | py function | `function_listing` | Return the disassembly lines of one symbol, or an empty list. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L109) | py function | `total` | Sum the counters of all functions, adding the function count. |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L119) | py function | `print_rows` | Print TSV rows with a header. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L126) | py function | `parse_args` | Parse the command line. |
| [140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L140) | py function | `main` | Run the selected report over every binary. |

## Items

### `is_compiled`

**py function** · `public` · [lines 44–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L44-L50)

```python
def is_compiled(name):
```

Return whether a symbol name belongs to compiled Clojure code.

**Used by** (1): `scan_functions` in [asm-patterns.py](scripts-asm-patterns_py) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L84))  

### `count_instruction`

**py function** · `public` · [lines 53–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L53-L73)

```python
def count_instruction(counts, line, after_lea):
```

Add one disassembled instruction line to `counts`; return whether it was a `lea_gc`.

**Used by** (1): `scan_functions` in [asm-patterns.py](scripts-asm-patterns_py) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L88))  

### `scan_functions`

**py function** · `public` · [lines 76–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L76-L89)

```python
def scan_functions(disassembly, exclude_prefixes=()):
```

Map each compiled function in an objdump listing to its pattern counters.

**Used by** (1): `main` in [asm-patterns.py](scripts-asm-patterns_py) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L145))  
**Calls** (2): [`count_instruction`](scripts-asm-patterns_py), [`is_compiled`](scripts-asm-patterns_py)  

### `disassemble`

**py function** · `public` · [lines 92–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L92-L95)

```python
def disassemble(binary):
```

Return the `objdump -d` listing of a binary.

**Used by** (1): `main` in [asm-patterns.py](scripts-asm-patterns_py) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L144))  

### `function_listing`

**py function** · `public` · [lines 98–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L98-L106)

```python
def function_listing(disassembly, name):
```

Return the disassembly lines of one symbol, or an empty list.

**Used by** (1): `main` in [asm-patterns.py](scripts-asm-patterns_py) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L147))  

### `total`

**py function** · `public` · [lines 109–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L109-L116)

```python
def total(functions):
```

Sum the counters of all functions, adding the function count.

**Used by** (1): `main` in [asm-patterns.py](scripts-asm-patterns_py) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L154))  

### `print_rows`

**py function** · `public` · [lines 119–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L119-L123)

```python
def print_rows(rows, keys):
```

Print TSV rows with a header.

**Used by** (1): `main` in [asm-patterns.py](scripts-asm-patterns_py) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L149))  

### `parse_args`

**py function** · `public` · [lines 126–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L126-L137)

```python
def parse_args(argv):
```

Parse the command line.

### `main`

**py function** · `public` · [lines 140–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/asm-patterns.py#L140-L156)

```python
def main(argv=None):
```

Run the selected report over every binary.

**Calls** (5): [`disassemble`](scripts-asm-patterns_py), [`function_listing`](scripts-asm-patterns_py), [`print_rows`](scripts-asm-patterns_py), [`scan_functions`](scripts-asm-patterns_py), [`total`](scripts-asm-patterns_py)
