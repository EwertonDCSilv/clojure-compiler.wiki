# `src/compiler/clojure-ir/src/builder.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [builder.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs) · **Language:** Rust · **Lines:** 138 · **Functions:** 10 (8 documented)

## Overview

Deterministic construction helpers for valid-by-construction identifiers.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L11) | struct | `FunctionBuilder` | Incremental builder for one function CFG. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L23) | method | `FunctionBuilder::new` | Creates a function with an empty entry block ending in `unreachable`. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L42) | method | `FunctionBuilder::entry` | Returns the entry block. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L47) | method | `FunctionBuilder::create_block` | Allocates a new block with the requested parameter representations. |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L70) | method | `FunctionBuilder::switch_to_block` | Selects the block that receives subsequent instructions. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L79) | method | `FunctionBuilder::append` | Appends a value-producing instruction. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L98) | method | `FunctionBuilder::append_effect` | Appends a result-less effectful instruction. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L109) | method | `FunctionBuilder::terminate` | Replaces the current block terminator. |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L114) | method | `FunctionBuilder::finish` | Completes construction. |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L124) | method | `FunctionBuilder::allocate_value` | *undocumented* |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L131) | method | `FunctionBuilder::current_block_mut` | *undocumented* |

## Items

### `FunctionBuilder`

**struct** · `pub` · [lines 11–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L11-L19)

```rust
pub struct FunctionBuilder
```

Incremental builder for one function CFG.

| Member | Description |
| --- | --- |
| `name` | — |
| `entry` | — |
| `blocks` | — |
| `current` | — |
| `next_block` | — |
| `next_value` | — |
| `representations` | — |

### `FunctionBuilder::new`

**method** · `pub` · in `impl FunctionBuilder` · [lines 23–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L23-L39)

```rust
pub fn new(name: impl Into<String>) -> Self
```

Creates a function with an empty entry block ending in `unreachable`.

### `FunctionBuilder::entry`

**method** · `pub` · in `impl FunctionBuilder` · [lines 42–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L42-L44)

```rust
pub fn entry(&self) -> BlockId
```

Returns the entry block.

### `FunctionBuilder::create_block`

**method** · `pub` · in `impl FunctionBuilder` · [lines 47–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L47-L67)

```rust
pub fn create_block(&mut self, parameters: &[Representation]) -> BlockId
```

Allocates a new block with the requested parameter representations.

### `FunctionBuilder::switch_to_block`

**method** · `pub` · in `impl FunctionBuilder` · [lines 70–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L70-L76)

```rust
pub fn switch_to_block(&mut self, block: BlockId)
```

Selects the block that receives subsequent instructions.

### `FunctionBuilder::append`

**method** · `pub` · in `impl FunctionBuilder` · [lines 79–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L79-L95)

```rust
pub fn append(
    &mut self,
    kind: InstructionKind,
    representation: Representation,
    effects: Effects,
    span: Option<Span>,
) -> ValueId
```

Appends a value-producing instruction.

### `FunctionBuilder::append_effect`

**method** · `pub` · in `impl FunctionBuilder` · [lines 98–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L98-L106)

```rust
pub fn append_effect(&mut self, kind: InstructionKind, effects: Effects, span: Option<Span>)
```

Appends a result-less effectful instruction.

### `FunctionBuilder::terminate`

**method** · `pub` · in `impl FunctionBuilder` · [lines 109–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L109-L111)

```rust
pub fn terminate(&mut self, terminator: Terminator)
```

Replaces the current block terminator.

### `FunctionBuilder::finish`

**method** · `pub` · in `impl FunctionBuilder` · [lines 114–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L114-L122)

```rust
pub fn finish(self) -> Function
```

Completes construction.

### `FunctionBuilder::allocate_value`

**method** · `pub(in ::builder)` · in `impl FunctionBuilder` · [lines 124–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L124-L129)

```rust
fn allocate_value(&mut self, representation: Representation) -> ValueId
```

*undocumented.*

### `FunctionBuilder::current_block_mut`

**method** · `pub(in ::builder)` · in `impl FunctionBuilder` · [lines 131–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/builder.rs#L131-L136)

```rust
fn current_block_mut(&mut self) -> &mut Block
```

*undocumented.*
