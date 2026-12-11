# `src/compiler/clojure-codegen/src/strings.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [strings.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/strings.rs) · **Language:** Rust · **Lines:** 35 · **Functions:** 1 (1 documented)

## Overview

Lowering of the internal string operations behind `clojure.string` (issue #230).

Each `StringOp` is a direct call into `runtime/95_strings.c`; arities were
validated by the analyzer. ABI: see the `str_*` fields of
`crate::runtime_abi::Runtime`.

## At a glance

- **Defines:** 1 method
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (1)
- **Depends on:** [lib.rs](clojure-codegen-src-lib_rs) (3), [ast.rs](clojure-analyzer-src-ast_rs) (2), [lib.rs](clojure-diagnostics-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/strings.rs#L17) | method | `crate::FnGen::gen_string_prim` | Lowers one internal string operation to its runtime entry. |

## Items

### `crate::FnGen::gen_string_prim`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 17–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/strings.rs#L17-L33)

```rust
pub(crate) fn gen_string_prim(
    &mut self,
    op: StringOp,
    args: &[Ast],
) -> Result<CValue, Diagnostic>
```

Lowers one internal string operation to its runtime entry.

#### Errors

Propagates operand lowering failures.

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L3098](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3098))  
**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`StringOp`](clojure-analyzer-src-ast_rs), [`bin`](clojure-codegen-src-lib_rs), [`tern`](clojure-codegen-src-lib_rs), [`una`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)
