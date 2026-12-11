# `src/compiler/clojure-codegen/src/options.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [options.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs) · **Language:** Rust · **Lines:** 122 · **Functions:** 3 (2 documented)

## Overview

Backend option types: Cranelift optimization level, the optional
compiler-owned IR pipeline selection, and the not-yet-admitted IR
experiment bundle. `CodegenOptions` groups them into the single
configuration `crate::compile_object_with_options` accepts.

## At a glance

- **Defines:** 3 enum, 3 method, 1 struct, 4 trait impl method
- **Entry points** (public or exported): `CodegenOptions::unoptimized`, `CodegenOptions::optimized_for_speed`
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (10), [main.rs](clojure-native-cli-src-main_rs) (4)
- **Depends on:** [model.rs](clojure-ir-src-model_rs) (2)
- **Exercised by tests in:** [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) (20), [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) (2)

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

**Used by** (6): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L45)), `(top level)` in [options.rs](clojure-codegen-src-options_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L19)), `CodegenOptions` in [options.rs](clojure-codegen-src-options_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L88)), `unoptimized` in [options.rs](clojure-codegen-src-options_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L99)), `optimized_for_speed` in [options.rs](clojure-codegen-src-options_rs) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L108)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L235))  
**Exercised by tests** (3): `compiles_with_every_supported_optimization_level` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L102)), `parses_public_optimization_level_names` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L121)), `default_optimization_remains_unoptimized_until_the_speed_gate_passes` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L310))  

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

**Used by** (1): `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L171))  
**Calls** (1): [`none`](clojure-ir-src-model_rs)  

### `OptimizationLevel::from_str`

**trait impl method** · `private` · in `impl FromStr for OptimizationLevel` · [lines 32–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L32-L39)

```rust
fn from_str(value: &str) -> Result<Self, Self::Err>
```

*trait implementation; see the trait's documentation.*

**Calls** (1): [`none`](clojure-ir-src-model_rs)  

### `IrOptimizationMode`

**enum** · `pub` · [lines 44–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L44-L49)

```rust
pub enum IrOptimizationMode
```

Optional compiler-owned IR pipeline selection.

**Used by** (7): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L45)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L148)), `(top level)` in [options.rs](clojure-codegen-src-options_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L51)), `CodegenOptions` in [options.rs](clojure-codegen-src-options_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L90)), `unoptimized` in [options.rs](clojure-codegen-src-options_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L100)), `optimized_for_speed` in [options.rs](clojure-codegen-src-options_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L109)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L249))  
**Exercised by tests** (3): `adr15_reports_a_specialized_call_without_generic_argv_spills` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L167)), `adr15_compacts_fixnum_locals_but_keeps_an_escaped_generic_boundary` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L210)), `adr15_compiles_every_raw_fixnum_operation_and_loop_slot` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L291))  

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

**Used by** (7): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L45)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L147)), `(top level)` in [options.rs](clojure-codegen-src-options_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L72)), `CodegenOptions` in [options.rs](clojure-codegen-src-options_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L92)), `unoptimized` in [options.rs](clojure-codegen-src-options_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L101)), `optimized_for_speed` in [options.rs](clojure-codegen-src-options_rs) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L110)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L263))  
**Exercised by tests** (4): `parses_public_optimization_level_names` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L133)), `adr15_reports_a_specialized_call_without_generic_argv_spills` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L168)), `adr15_compacts_fixnum_locals_but_keeps_an_escaped_generic_boundary` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L219)), `adr15_compiles_every_raw_fixnum_operation_and_loop_slot` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L292))  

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

**Used by** (6): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L45)), `compile_object` in [lib.rs](clojure-codegen-src-lib_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L118)), `compile_object_with_options` in [lib.rs](clojure-codegen-src-lib_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L134)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L145)), `(top level)` in [options.rs](clojure-codegen-src-options_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L95)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L374))  
**Calls** (3): [`IrExperiment`](clojure-codegen-src-options_rs), [`IrOptimizationMode`](clojure-codegen-src-options_rs), [`OptimizationLevel`](clojure-codegen-src-options_rs)  
**Exercised by tests** (10): `(top level)` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L4)), `compile_stats` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L14)), `compiles_with_every_supported_optimization_level` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L108)), `adr15_reports_a_specialized_call_without_generic_argv_spills` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L166)), `adr15_compacts_fixnum_locals_but_keeps_an_escaped_generic_boundary` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L209)), `adr15_compiles_every_raw_fixnum_operation_and_loop_slot` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L290)), `default_optimization_remains_unoptimized_until_the_speed_gate_passes` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L307)), `adr18_d1_gc_sp_flushed_once_per_call_not_per_push` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L343)), `runtime_calls_for_unary_body` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L392)), `runtime_calls_for_call_with` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L504))  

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

**Used by** (1): `default` in [options.rs](clojure-codegen-src-options_rs) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L119))  
**Calls** (3): [`IrExperiment`](clojure-codegen-src-options_rs), [`IrOptimizationMode`](clojure-codegen-src-options_rs), [`OptimizationLevel`](clojure-codegen-src-options_rs)  
**Exercised by tests** (1): `default_optimization_remains_unoptimized_until_the_speed_gate_passes` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L307))  

### `CodegenOptions::optimized_for_speed`

**method** · `pub` · in `impl CodegenOptions` · [lines 106–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L106-L112)

```rust
pub const fn optimized_for_speed() -> Self
```

Creates a configuration optimized for execution speed.

**Calls** (3): [`IrExperiment`](clojure-codegen-src-options_rs), [`IrOptimizationMode`](clojure-codegen-src-options_rs), [`OptimizationLevel`](clojure-codegen-src-options_rs)  
**Exercised by tests** (1): `default_optimization_remains_unoptimized_until_the_speed_gate_passes` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L309))  

### `CodegenOptions::default`

**trait impl method** · `private` · in `impl Default for CodegenOptions` · [lines 116–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/options.rs#L116-L120)

```rust
fn default() -> Self
```

*trait implementation; see the trait's documentation.*

**Calls** (1): [`unoptimized`](clojure-codegen-src-options_rs)
