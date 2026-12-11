# `src/compiler/clojure-ir/src/print.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [print.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs) · **Language:** Rust · **Lines:** 174 · **Functions:** 8 (1 documented)

## Overview

Deterministic textual IR printer used by structural tests and diagnostics.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L9) | fn | `print_module` | Prints a module without pointer addresses or host-specific paths. |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L17) | fn | `print_function` | *undocumented* |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L66) | fn | `print_instruction` | *undocumented* |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L103) | fn | `print_terminator` | *undocumented* |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L133) | fn | `print_values` | *undocumented* |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L142) | fn | `representation_name` | *undocumented* |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L154) | fn | `unary_name` | *undocumented* |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L162) | fn | `binary_name` | *undocumented* |

## Items

### `print_module`

**fn** · `pub` · [lines 9–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L9-L15)

```rust
pub fn print_module(module: &Module) -> String
```

Prints a module without pointer addresses or host-specific paths.

### `print_function`

**fn** · `pub(in ::print)` · [lines 17–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L17-L64)

```rust
fn print_function(output: &mut String, function: &Function)
```

*undocumented.*

### `print_instruction`

**fn** · `pub(in ::print)` · [lines 66–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L66-L101)

```rust
fn print_instruction(output: &mut String, instruction: &InstructionKind)
```

*undocumented.*

### `print_terminator`

**fn** · `pub(in ::print)` · [lines 103–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L103-L131)

```rust
fn print_terminator(output: &mut String, terminator: &Terminator)
```

*undocumented.*

### `print_values`

**fn** · `pub(in ::print)` · [lines 133–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L133-L140)

```rust
fn print_values(output: &mut String, values: &[crate::ValueId])
```

*undocumented.*

### `representation_name`

**fn** · `pub(in ::print)` · [lines 142–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L142-L152)

```rust
fn representation_name(representation: Representation) -> &'static str
```

*undocumented.*

### `unary_name`

**fn** · `pub(in ::print)` · [lines 154–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L154-L160)

```rust
fn unary_name(operation: UnaryOp) -> &'static str
```

*undocumented.*

### `binary_name`

**fn** · `pub(in ::print)` · [lines 162–173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L162-L173)

```rust
fn binary_name(operation: BinaryOp) -> &'static str
```

*undocumented.*
