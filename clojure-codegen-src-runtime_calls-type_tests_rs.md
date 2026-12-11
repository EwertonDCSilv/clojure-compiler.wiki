# `src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src/runtime_calls](clojure-codegen-src-runtime_calls) · **Source:** [type_tests.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs) · **Language:** Rust · **Lines:** 99 · **Functions:** 4 (4 documented)

## Overview

Inline type tests (#484).

`__cljn-persistent-vector?`, `__cljn-host-object?` and `map?` lower to a check
of the operand's tag and object type byte instead of a runtime call, because
`reduce` dispatches on them on every call. A value has one of the tested
types when it is an aligned, non-null heap pointer whose header starts with
one of the type bytes of `type_test_tags`; every immediate answers `false`,
as `obj_type` returns 0 for it.

As a value the test yields `true` or `false`. As the test of an `if`,
`FnGen::type_test_condition` branches on the type byte directly, without
materializing the boolean.

ABI: the type byte at offset 0 of an object (`Obj.type`) and the tags match
runtime/00_types.c, and the pointer guard is the one of the inline `nth`.
GC: the test reads the header and does not allocate; the operand stays rooted
by `FnGen::operand` until the condition is computed.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L33) | method | `crate::FnGen::gen_type_test` | Lowers a call of the inline type-test primitive `prim` to `true` or `false` without a runtime call. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L48) | method | `crate::FnGen::type_test_condition` | The branch condition of an `if` whose `test` is an inline type test, or `None` for any other test, which the caller evaluates as a value. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L64) | method | `crate::FnGen::type_test_operand` | Evaluates `arg` and returns an `i8` that is nonzero when it is a heap object whose type byte is one of `tags`. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L90) | method | `crate::FnGen::type_byte_in` | Whether the loaded type byte `ty` equals one of `tags` (non-empty). |

## Items

### `crate::FnGen::gen_type_test`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 33–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L33-L40)

```rust
pub(crate) fn gen_type_test(&mut self, prim: Prim, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers a call of the inline type-test primitive `prim` to `true` or
`false` without a runtime call.

#### Errors

Propagates operand lowering failures.

### `crate::FnGen::type_test_condition`

**method** · `pub(crate)` · in `impl crate::FnGen` · [lines 48–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L48-L60)

```rust
pub(crate) fn type_test_condition(&mut self, test: &Ast) -> Result<Option<CValue>, Diagnostic>
```

The branch condition of an `if` whose `test` is an inline type test, or
`None` for any other test, which the caller evaluates as a value.

#### Errors

Propagates operand lowering failures.

### `crate::FnGen::type_test_operand`

**method** · `pub(in ::runtime_calls::type_tests)` · in `impl crate::FnGen` · [lines 64–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L64-L87)

```rust
fn type_test_operand(&mut self, arg: &Ast, tags: &[i64]) -> Result<CValue, Diagnostic>
```

Evaluates `arg` and returns an `i8` that is nonzero when it is a heap
object whose type byte is one of `tags`.

### `crate::FnGen::type_byte_in`

**method** · `pub(in ::runtime_calls::type_tests)` · in `impl crate::FnGen` · [lines 90–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L90-L97)

```rust
fn type_byte_in(&mut self, ty: CValue, tags: &[i64]) -> CValue
```

Whether the loaded type byte `ty` equals one of `tags` (non-empty).
