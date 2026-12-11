# `src/compiler/clojure-codegen/src/runtime_calls/equality.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src/runtime_calls](clojure-codegen-src-runtime_calls) · **Source:** [equality.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs) · **Language:** Rust · **Lines:** 70 · **Functions:** 3 (3 documented)

## Overview

Lowering of binary `=` (#652).

When one operand is a fixnum literal, the result is decided inline without a
runtime call: only the same fixnum or, inside the Byte range, the Byte of the
same value is equal to it (see `fixnum_literal_equals`). This covers the
body of `zero?`, `(= n 0)`. Two other operands compare inline when both are
fixnums and otherwise call `cljn_eq`, the complete structural equality.

INVARIANT: two tagged fixnums are equal exactly when their tagged words are
equal, and a Byte is never a fixnum (`BYTE_TAG` is even).
GC: operands stay rooted by `FnGen::operand` until the result is computed;
the inline paths do not allocate and `cljn_eq` does not allocate either.
Evaluation order is unchanged: the left operand is evaluated first.

## At a glance

- **Defines:** 1 fn, 2 method
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (1)
- **Depends on:** [constants.rs](clojure-codegen-src-constants_rs) (5), [ast.rs](clojure-analyzer-src-ast_rs) (3), [lib.rs](clojure-codegen-src-lib_rs) (3), [lib.rs](clojure-diagnostics-src-lib_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L28) | method | `crate::FnGen::gen_equality` | Lowers a binary `(= a b)` call. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L41) | method | `crate::FnGen::equal_to_fixnum_literal` | Compares `other` with the immediates equal to a fixnum literal. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L64) | fn | `literal_equals` | The immediates equal to `ast` when it is a fixnum literal. |

## Items

### `crate::FnGen::gen_equality`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 28–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L28-L36)

```rust
pub(crate) fn gen_equality(&mut self, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers a binary `(= a b)` call.

#### Errors

Propagates operand lowering failures.

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2969](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2969))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`fix_cmp2`](clojure-codegen-src-lib_rs), [`equal_to_fixnum_literal`](clojure-codegen-src-runtime_calls-equality_rs), [`literal_equals`](clojure-codegen-src-runtime_calls-equality_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `crate::FnGen::equal_to_fixnum_literal`

**method** · `pub(in ::runtime_calls::equality)` · in `impl crate::FnGen` · [lines 41–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L41-L60)

```rust
fn equal_to_fixnum_literal(
    &mut self,
    other: &Ast,
    equals: FixnumLiteralEquals,
) -> Result<CValue, Diagnostic>
```

Compares `other` with the immediates equal to a fixnum literal. The
literal itself has no effect, so evaluating only `other` keeps the
observable evaluation order.

**Used by** (1): `gen_equality` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L33))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`FALSEV`](clojure-codegen-src-constants_rs), [`FixnumLiteralEquals`](clojure-codegen-src-constants_rs), [`TRUEV`](clojure-codegen-src-constants_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`konst`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `literal_equals`

**fn** · `pub(in ::runtime_calls::equality)` · [lines 64–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L64-L69)

```rust
fn literal_equals(ast: &Ast) -> Option<FixnumLiteralEquals>
```

The immediates equal to `ast` when it is a fixnum literal.

**Used by** (1): `gen_equality` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L29))  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`FixnumLiteralEquals`](clojure-codegen-src-constants_rs), [`fixnum_literal_equals`](clojure-codegen-src-constants_rs)
