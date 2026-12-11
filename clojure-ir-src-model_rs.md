# `src/compiler/clojure-ir/src/model.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [model.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs) · **Language:** Rust · **Lines:** 421 · **Functions:** 15 (15 documented)

## Overview

Core identifiers, effects, values, instructions, and CFG containers.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L8) | struct | `BlockId` | Stable function-local basic-block identifier. |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L12) | struct | `ValueId` | Stable function-local single-definition value identifier. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L16) | enum | `Representation` | Conservative runtime representation evidence attached to a value. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L35) | method | `Representation::is_heap_capable` | Returns whether the value may need a shadow-stack root at a safepoint. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L43) | method | `Representation::join` | Computes the conservative representation accepted by a CFG merge. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L58) | struct | `Effects` | Orthogonal instruction-effect flags. |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L75) | method | `Effects::none` | No observable effects. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L80) | method | `Effects::union` | Combines two effect sets. |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L85) | method | `Effects::is_pure` | Returns whether every flag is absent. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L90) | method | `Effects::may_safepoint` | Returns whether this instruction can trigger a GC safepoint. |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L95) | method | `Effects::bits` | Returns the stable raw flag bits for deterministic diagnostics. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L102) | enum | `Constant` | Literal value represented directly in optimization IR. |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L113) | method | `Constant::representation` | Returns the representation implied by this literal. |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L124) | enum | `UnaryOp` | Pure unary scalar operations accepted by the initial optimizer. |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L135) | enum | `BinaryOp` | Pure scalar binary operations accepted by the initial optimizer. |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L156) | enum | `GuardKind` | Runtime guard kinds whose slow path remains observable. |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L165) | enum | `InstructionKind` | Operation payload independent of result, representation, effects, and span. |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L211) | method | `InstructionKind::operands` | Visits every operand in deterministic source order. |
| [223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L223) | method | `InstructionKind::rewrite_operands` | Rewrites operands according to a canonical replacement map. |
| [254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L254) | struct | `Instruction` | One ordered instruction in a basic block. |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L269) | struct | `BlockParam` | Value accepted by a basic block from every predecessor. |
| [278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L278) | enum | `Terminator` | Explicit basic-block terminator. |
| [309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L309) | method | `Terminator::successors` | Returns successor blocks in deterministic edge order. |
| [322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L322) | method | `Terminator::operands` | Returns every value used by this terminator. |
| [342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L342) | method | `Terminator::rewrite_operands` | Rewrites every operand using canonical replacements. |
| [377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L377) | struct | `Block` | One basic block with no implicit fallthrough. |
| [390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L390) | struct | `Function` | One backend-neutral function CFG. |
| [405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L405) | method | `Function::block` | Returns a block by ID. |
| [410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L410) | method | `Function::block_mut` | Returns a mutable block by ID. |
| [417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L417) | struct | `Module` | Complete optimization module. |

## Items

### `BlockId`

**struct** · `pub` · [lines 8–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L8)

```rust
pub struct BlockId(pub u32);
```

Stable function-local basic-block identifier.

| Member | Description |
| --- | --- |
| `0` | — |

### `ValueId`

**struct** · `pub` · [lines 12–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L12)

```rust
pub struct ValueId(pub u32);
```

Stable function-local single-definition value identifier.

| Member | Description |
| --- | --- |
| `0` | — |

### `Representation`

**enum** · `pub` · [lines 16–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L16-L31)

```rust
pub enum Representation
```

Conservative runtime representation evidence attached to a value.

| Member | Description |
| --- | --- |
| `UnknownTagged` | A tagged value whose more precise representation is unknown. |
| `FixnumTagged` | A tagged fixnum. |
| `FixnumUnboxed` | An unboxed signed fixnum payload, legal only inside a function. |
| `BooleanImmediate` | One of the immediate tagged booleans. |
| `NilImmediate` | The immediate tagged `nil` value. |
| `HeapReference` | A managed heap reference. |
| `CallableTagged` | A tagged callable value. |

### `Representation::is_heap_capable`

**method** · `pub` · in `impl Representation` · [lines 35–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L35-L40)

```rust
pub fn is_heap_capable(self) -> bool
```

Returns whether the value may need a shadow-stack root at a safepoint.

### `Representation::join`

**method** · `pub` · in `impl Representation` · [lines 43–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L43-L53)

```rust
pub fn join(self, other: Self) -> Self
```

Computes the conservative representation accepted by a CFG merge.

### `Effects`

**struct** · `pub` · [lines 58–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L58)

```rust
pub struct Effects(u8);
```

Orthogonal instruction-effect flags.

| Member | Description |
| --- | --- |
| `0` | — |

### `Effects::none`

**method** · `pub` · in `impl Effects` · [lines 75–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L75-L77)

```rust
pub const fn none() -> Self
```

No observable effects.

### `Effects::union`

**method** · `pub` · in `impl Effects` · [lines 80–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L80-L82)

```rust
pub const fn union(self, other: Self) -> Self
```

Combines two effect sets.

### `Effects::is_pure`

**method** · `pub` · in `impl Effects` · [lines 85–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L85-L87)

```rust
pub const fn is_pure(self) -> bool
```

Returns whether every flag is absent.

### `Effects::may_safepoint`

**method** · `pub` · in `impl Effects` · [lines 90–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L90-L92)

```rust
pub const fn may_safepoint(self) -> bool
```

Returns whether this instruction can trigger a GC safepoint.

### `Effects::bits`

**method** · `pub` · in `impl Effects` · [lines 95–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L95-L97)

```rust
pub const fn bits(self) -> u8
```

Returns the stable raw flag bits for deterministic diagnostics.

### `Constant`

**enum** · `pub` · [lines 102–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L102-L109)

```rust
pub enum Constant
```

Literal value represented directly in optimization IR.

| Member | Description |
| --- | --- |
| `Fixnum` | Signed untagged fixnum payload. |
| `Boolean` | Boolean immediate. |
| `Nil` | Nil immediate. |

### `Constant::representation`

**method** · `pub` · in `impl Constant` · [lines 113–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L113-L119)

```rust
pub fn representation(&self) -> Representation
```

Returns the representation implied by this literal.

### `UnaryOp`

**enum** · `pub` · [lines 124–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L124-L131)

```rust
pub enum UnaryOp
```

Pure unary scalar operations accepted by the initial optimizer.

| Member | Description |
| --- | --- |
| `Inc` | Checked fixnum increment. |
| `Dec` | Checked fixnum decrement. |
| `Not` | Clojure truthiness negation. |

### `BinaryOp`

**enum** · `pub` · [lines 135–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L135-L152)

```rust
pub enum BinaryOp
```

Pure scalar binary operations accepted by the initial optimizer.

| Member | Description |
| --- | --- |
| `Add` | Checked fixnum addition. |
| `Sub` | Checked fixnum subtraction. |
| `Mul` | Checked fixnum multiplication. |
| `Equal` | Structural equality for immediate constants. |
| `LessThan` | Signed fixnum comparison. |
| `LessThanOrEqual` | Signed fixnum comparison. |
| `GreaterThan` | Signed fixnum comparison. |
| `GreaterThanOrEqual` | Signed fixnum comparison. |

### `GuardKind`

**enum** · `pub` · [lines 156–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L156-L161)

```rust
pub enum GuardKind
```

Runtime guard kinds whose slow path remains observable.

| Member | Description |
| --- | --- |
| `IsFixnum` | Require a tagged fixnum. |
| `IsCallable` | Require a callable tagged value. |

### `InstructionKind`

**enum** · `pub` · [lines 165–207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L165-L207)

```rust
pub enum InstructionKind
```

Operation payload independent of result, representation, effects, and span.

| Member | Description |
| --- | --- |
| `Constant` | Produce a literal. |
| `Copy` | Copy a value. |
| `Unary` | Apply a unary scalar operation. |
| `Binary` | Apply a binary scalar operation. |
| `Guard` | Check a runtime representation before a preserved slow path. |
| `RuntimeCall` | Call a runtime ABI symbol with explicitly declared effects. |
| `RootStore` | Store a heap-capable live value in an assigned root slot. |

### `InstructionKind::operands`

**method** · `pub` · in `impl InstructionKind` · [lines 211–220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L211-L220)

```rust
pub fn operands(&self) -> Vec<ValueId>
```

Visits every operand in deterministic source order.

### `InstructionKind::rewrite_operands`

**method** · `pub` · in `impl InstructionKind` · [lines 223–249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L223-L249)

```rust
pub fn rewrite_operands(&mut self, replacements: &BTreeMap<ValueId, ValueId>)
```

Rewrites operands according to a canonical replacement map.

### `Instruction`

**struct** · `pub` · [lines 254–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L254-L265)

```rust
pub struct Instruction
```

One ordered instruction in a basic block.

| Member | Description |
| --- | --- |
| `result` | Optional produced SSA value. |
| `kind` | Operation payload. |
| `representation` | Result representation, or `None` for result-less operations. |
| `effects` | Explicit orthogonal effects. |
| `span` | Source span when failure or result is source-observable. |

### `BlockParam`

**struct** · `pub` · [lines 269–274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L269-L274)

```rust
pub struct BlockParam
```

Value accepted by a basic block from every predecessor.

| Member | Description |
| --- | --- |
| `value` | SSA value defined at block entry. |
| `representation` | Required merged representation. |

### `Terminator`

**enum** · `pub` · [lines 278–305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L278-L305)

```rust
pub enum Terminator
```

Explicit basic-block terminator.

| Member | Description |
| --- | --- |
| `Branch` | Transfer to one successor with block arguments. |
| `CondBranch` | Conditional transfer with explicit arguments on both edges. |
| `Return` | Return a tagged ABI value. |
| `Throw` | Throw a tagged value through the native exception mechanism. |
| `Unreachable` | Mark a path that cannot continue. |

### `Terminator::successors`

**method** · `pub` · in `impl Terminator` · [lines 309–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L309-L319)

```rust
pub fn successors(&self) -> Vec<BlockId>
```

Returns successor blocks in deterministic edge order.

### `Terminator::operands`

**method** · `pub` · in `impl Terminator` · [lines 322–339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L322-L339)

```rust
pub fn operands(&self) -> Vec<ValueId>
```

Returns every value used by this terminator.

### `Terminator::rewrite_operands`

**method** · `pub` · in `impl Terminator` · [lines 342–372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L342-L372)

```rust
pub fn rewrite_operands(&mut self, replacements: &BTreeMap<ValueId, ValueId>)
```

Rewrites every operand using canonical replacements.

### `Block`

**struct** · `pub` · [lines 377–386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L377-L386)

```rust
pub struct Block
```

One basic block with no implicit fallthrough.

| Member | Description |
| --- | --- |
| `id` | Stable block identifier. |
| `parameters` | Values defined at block entry. |
| `instructions` | Ordered operations. |
| `terminator` | Required explicit terminator. |

### `Function`

**struct** · `pub` · [lines 390–401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L390-L401)

```rust
pub struct Function
```

One backend-neutral function CFG.

| Member | Description |
| --- | --- |
| `name` | Stable linkage/debug name. |
| `entry` | Function entry block. |
| `blocks` | Blocks in deterministic creation order. |
| `representations` | Representation of every defined value. |
| `root_slots` | Fixed root slot assigned to heap-capable values live across safepoints. |

### `Function::block`

**method** · `pub` · in `impl Function` · [lines 405–407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L405-L407)

```rust
pub fn block(&self, id: BlockId) -> Option<&Block>
```

Returns a block by ID.

### `Function::block_mut`

**method** · `pub` · in `impl Function` · [lines 410–412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L410-L412)

```rust
pub fn block_mut(&mut self, id: BlockId) -> Option<&mut Block>
```

Returns a mutable block by ID.

### `Module`

**struct** · `pub` · [lines 417–420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/model.rs#L417-L420)

```rust
pub struct Module
```

Complete optimization module.

| Member | Description |
| --- | --- |
| `functions` | Functions in deterministic analyzer order. |
