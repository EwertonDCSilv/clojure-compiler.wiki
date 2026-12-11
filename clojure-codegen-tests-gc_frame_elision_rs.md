# `src/compiler/clojure-codegen/tests/gc_frame_elision.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests](clojure-codegen-tests) · **Source:** [gc_frame_elision.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs) · **Language:** Rust · **Lines:** 104 · **Functions:** 3 (1 documented)

## Overview

Structural contracts for generated shadow-stack frame elision.

## At a glance

- **Defines:** 3 fn, 2 test
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (11), [lib.rs](clojure-codegen-src-lib_rs) (1), [options.rs](clojure-codegen-src-options_rs) (1), [stats.rs](clojure-codegen-src-stats_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L6) | fn | `compile_stats` | *undocumented* |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L19) | fn | `rootless_function` | *undocumented* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L35) | test | `elides_only_the_rootless_function_that_cannot_leave_a_temporary_root` | *test; its name states the checked behavior* |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L67) | fn | `identity_function` | One-parameter function `name` returning its argument, so its parameter is a fixed root and it enters a shadow-stack frame. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L83) | test | `frame_entry_exit_and_direct_call_argv_are_inline` | *test; its name states the checked behavior* |

## Items

### `compile_stats`

**fn** · `private` · [lines 6–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L6-L17)

```rust
fn compile_stats(functions: Vec<Function>) -> OptimizationStats
```

*undocumented.*

**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs), [`compile_object_with_options_and_stats`](clojure-codegen-src-lib_rs), [`CodegenOptions`](clojure-codegen-src-options_rs), [`OptimizationStats`](clojure-codegen-src-stats_rs)  
**Exercised by tests** (2): `elides_only_the_rootless_function_that_cannot_leave_a_temporary_root` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L36)), `frame_entry_exit_and_direct_call_argv_are_inline` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L84))  

### `rootless_function`

**fn** · `private` · [lines 19–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L19-L32)

```rust
fn rootless_function(name: &str, body: Ast) -> Function
```

*undocumented.*

**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`Dispatch`](clojure-analyzer-src-ast_rs)  
**Exercised by tests** (2): `elides_only_the_rootless_function_that_cannot_leave_a_temporary_root` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L37)), `frame_entry_exit_and_direct_call_argv_are_inline` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L87))  

### `elides_only_the_rootless_function_that_cannot_leave_a_temporary_root`

**test** · `private` · [lines 35–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L35-L63)

```rust
fn elides_only_the_rootless_function_that_cannot_leave_a_temporary_root()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`compile_stats`](clojure-codegen-tests-gc_frame_elision_rs), [`rootless_function`](clojure-codegen-tests-gc_frame_elision_rs)  

### `identity_function`

**fn** · `private` · [lines 67–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L67-L80)

```rust
fn identity_function(name: &str) -> Function
```

One-parameter function `name` returning its argument, so its parameter is a
fixed root and it enters a shadow-stack frame.

**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`Dispatch`](clojure-analyzer-src-ast_rs)  
**Exercised by tests** (1): `frame_entry_exit_and_direct_call_argv_are_inline` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L86))  

### `frame_entry_exit_and_direct_call_argv_are_inline`

**test** · `private` · [lines 83–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L83-L104)

```rust
fn frame_entry_exit_and_direct_call_argv_are_inline()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`compile_stats`](clojure-codegen-tests-gc_frame_elision_rs), [`identity_function`](clojure-codegen-tests-gc_frame_elision_rs), [`rootless_function`](clojure-codegen-tests-gc_frame_elision_rs)
