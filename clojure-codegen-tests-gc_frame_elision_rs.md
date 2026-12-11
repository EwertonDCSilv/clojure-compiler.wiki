# `src/compiler/clojure-codegen/tests/gc_frame_elision.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests](clojure-codegen-tests) · **Source:** [gc_frame_elision.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs) · **Language:** Rust · **Lines:** 104 · **Functions:** 3 (1 documented)

## Overview

Structural contracts for generated shadow-stack frame elision.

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

### `rootless_function`

**fn** · `private` · [lines 19–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L19-L32)

```rust
fn rootless_function(name: &str, body: Ast) -> Function
```

*undocumented.*

### `elides_only_the_rootless_function_that_cannot_leave_a_temporary_root`

**test** · `private` · [lines 35–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L35-L63)

```rust
fn elides_only_the_rootless_function_that_cannot_leave_a_temporary_root()
```

*test; its name states the checked behavior.*

### `identity_function`

**fn** · `private` · [lines 67–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L67-L80)

```rust
fn identity_function(name: &str) -> Function
```

One-parameter function `name` returning its argument, so its parameter is a
fixed root and it enters a shadow-stack frame.

### `frame_entry_exit_and_direct_call_argv_are_inline`

**test** · `private` · [lines 83–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L83-L104)

```rust
fn frame_entry_exit_and_direct_call_argv_are_inline()
```

*test; its name states the checked behavior.*
