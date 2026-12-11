# `src/compiler/clojure-codegen/src/options.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [options.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs) · **Language:** Rust · **Lines:** 122 · **Functions:** 3 (2 documented)

## Overview

Backend option types: Cranelift optimization level, the optional
compiler-owned IR pipeline selection, and the not-yet-admitted IR
experiment bundle. `CodegenOptions` groups them into the single
configuration `crate::compile_object_with_options` accepts.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L10) | enum | `OptimizationLevel` | Cranelift optimization level for generated functions. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L20) | method | `OptimizationLevel::cranelift_value` | *undocumented* |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L32) | trait impl method | `OptimizationLevel::from_str` | *trait implementation; see the trait's documentation* |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L44) | enum | `IrOptimizationMode` | Optional compiler-owned IR pipeline selection. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L54) | trait impl method | `IrOptimizationMode::from_str` | *trait implementation; see the trait's documentation* |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L65) | enum | `IrExperiment` | Diagnostic optimization bundles that have not yet entered `safe`. |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L75) | trait impl method | `IrExperiment::from_str` | *trait implementation; see the trait's documentation* |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L86) | struct | `CodegenOptions` | Backend options independent of the C runtime compilation profile. |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L97) | method | `CodegenOptions::unoptimized` | Creates the conservative unoptimized configuration. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L106) | method | `CodegenOptions::optimized_for_speed` | Creates a configuration optimized for execution speed. |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L116) | trait impl method | `CodegenOptions::default` | *trait implementation; see the trait's documentation* |

## Items

### `OptimizationLevel`

**enum** · `pub` · [lines 10–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L10-L17)

```rust
pub enum OptimizationLevel
```

Cranelift optimization level for generated functions.

| Member | Description |
| --- | --- |
| `None` | Disable optimization passes beyond required legalization. |
| `Speed` | Optimize for execution speed. |
| `SpeedAndSize` | Balance execution speed and generated code size. |

### `OptimizationLevel::cranelift_value`

**method** · `pub(crate)` · in `impl OptimizationLevel` · [lines 20–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L20-L26)

```rust
pub(crate) fn cranelift_value(self) -> &'static str
```

*undocumented.*

### `OptimizationLevel::from_str`

**trait impl method** · `private` · in `impl FromStr for OptimizationLevel` · [lines 32–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L32-L39)

```rust
fn from_str(value: &str) -> Result<Self, Self::Err>
```

*trait implementation; see the trait's documentation.*

### `IrOptimizationMode`

**enum** · `pub` · [lines 44–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L44-L49)

```rust
pub enum IrOptimizationMode
```

Optional compiler-owned IR pipeline selection.

| Member | Description |
| --- | --- |
| `None` | Preserve the direct Analyzer AST to Cranelift lowering. |
| `Safe` | Run admitted IR passes and representation specializations before lowering. |

### `IrOptimizationMode::from_str`

**trait impl method** · `private` · in `impl FromStr for IrOptimizationMode` · [lines 54–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L54-L60)

```rust
fn from_str(value: &str) -> Result<Self, Self::Err>
```

*trait implementation; see the trait's documentation.*

### `IrExperiment`

**enum** · `pub` · [lines 65–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L65-L70)

```rust
pub enum IrExperiment
```

Diagnostic optimization bundles that have not yet entered `safe`.

| Member | Description |
| --- | --- |
| `None` | Use only the currently admitted `safe` passes. |
| `Adr15` | Evaluate ADR-0015 root, representation, and call-boundary specialization. |

### `IrExperiment::from_str`

**trait impl method** · `private` · in `impl FromStr for IrExperiment` · [lines 75–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L75-L81)

```rust
fn from_str(value: &str) -> Result<Self, Self::Err>
```

*trait implementation; see the trait's documentation.*

### `CodegenOptions`

**struct** · `pub` · [lines 86–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L86-L93)

```rust
pub struct CodegenOptions
```

Backend options independent of the C runtime compilation profile.

| Member | Description |
| --- | --- |
| `optimization_level` | Cranelift optimization level. |
| `ir_optimization` | Optional compiler-owned optimization IR mode. |
| `ir_experiment` | Candidate bundle isolated from the admitted `safe` profile. |

### `CodegenOptions::unoptimized`

**method** · `pub` · in `impl CodegenOptions` · [lines 97–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L97-L103)

```rust
pub const fn unoptimized() -> Self
```

Creates the conservative unoptimized configuration.

### `CodegenOptions::optimized_for_speed`

**method** · `pub` · in `impl CodegenOptions` · [lines 106–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L106-L112)

```rust
pub const fn optimized_for_speed() -> Self
```

Creates a configuration optimized for execution speed.

### `CodegenOptions::default`

**trait impl method** · `private` · in `impl Default for CodegenOptions` · [lines 116–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L116-L120)

```rust
fn default() -> Self
```

*trait implementation; see the trait's documentation.*
