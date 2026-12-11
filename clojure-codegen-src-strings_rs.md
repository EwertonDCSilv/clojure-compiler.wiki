# `src/compiler/clojure-codegen/src/strings.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [strings.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/strings.rs) · **Language:** Rust · **Lines:** 35 · **Functions:** 1 (1 documented)

## Overview

Lowering of the internal string operations behind `clojure.string` (issue #230).

Each `StringOp` is a direct call into `runtime/95_strings.c`; arities were
validated by the analyzer. ABI: see the `str_*` fields of
`crate::runtime_abi::Runtime`.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/strings.rs#L17) | method | `crate::FnGen::gen_string_prim` | Lowers one internal string operation to its runtime entry. |

## Items

### `crate::FnGen::gen_string_prim`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 17–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/strings.rs#L17-L33)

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
