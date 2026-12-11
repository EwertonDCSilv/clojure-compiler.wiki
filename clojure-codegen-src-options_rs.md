# `src/compiler/clojure-codegen/src/options.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [options.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs) · **Language:** Rust · **Lines:** 123 · **Functions:** 3 (3 documented)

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
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L10) | enum | `OptimizationLevel` | Cranelift optimization level for generated functions. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L21) | method | `OptimizationLevel::cranelift_value` | Value of Cranelift's `opt_level` setting for this level. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L33) | trait impl method | `OptimizationLevel::from_str` | *trait implementation; see the trait's documentation* |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L45) | enum | `IrOptimizationMode` | Optional compiler-owned IR pipeline selection. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L55) | trait impl method | `IrOptimizationMode::from_str` | *trait implementation; see the trait's documentation* |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L66) | enum | `IrExperiment` | Diagnostic optimization bundles that have not yet entered `safe`. |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L76) | trait impl method | `IrExperiment::from_str` | *trait implementation; see the trait's documentation* |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L87) | struct | `CodegenOptions` | Backend options independent of the C runtime compilation profile. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L98) | method | `CodegenOptions::unoptimized` | Creates the conservative unoptimized configuration. |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L107) | method | `CodegenOptions::optimized_for_speed` | Creates a configuration optimized for execution speed. |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L117) | trait impl method | `CodegenOptions::default` | *trait implementation; see the trait's documentation* |

## Items

### `OptimizationLevel`

**enum** · `pub` · [lines 10–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L10-L17)

```rust
pub enum OptimizationLevel
```

Cranelift optimization level for generated functions.

**Used by** (6): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L70)), `(top level)` in [options.rs](clojure-codegen-src-options_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L19)), `CodegenOptions` in [options.rs](clojure-codegen-src-options_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L89)), `unoptimized` in [options.rs](clojure-codegen-src-options_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L100)), `optimized_for_speed` in [options.rs](clojure-codegen-src-options_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L109)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L245))  
**Exercised by tests** (3): `compiles_with_every_supported_optimization_level` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L102)), `parses_public_optimization_level_names` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L121)), `default_optimization_remains_unoptimized_until_the_speed_gate_passes` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L310))  

| Member | Description |
| --- | --- |
| `None` | Disable optimization passes beyond required legalization. |
| `Speed` | Optimize for execution speed. |
| `SpeedAndSize` | Balance execution speed and generated code size. |

### `OptimizationLevel::cranelift_value`

**method** · `pub(crate)` · in `impl OptimizationLevel` · [lines 21–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L21-L27)

```rust
pub(crate) fn cranelift_value(self) -> &'static str
```

Value of Cranelift's `opt_level` setting for this level.

**Used by** (1): `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L199))  
**Calls** (1): [`none`](clojure-ir-src-model_rs)  

### `OptimizationLevel::from_str`

**trait impl method** · `private` · in `impl FromStr for OptimizationLevel` · [lines 33–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L33-L40)

```rust
fn from_str(value: &str) -> Result<Self, Self::Err>
```

*trait implementation; see the trait's documentation.*

**Calls** (1): [`none`](clojure-ir-src-model_rs)  

### `IrOptimizationMode`

**enum** · `pub` · [lines 45–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L45-L50)

```rust
pub enum IrOptimizationMode
```

Optional compiler-owned IR pipeline selection.

**Used by** (7): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L70)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L176)), `(top level)` in [options.rs](clojure-codegen-src-options_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L52)), `CodegenOptions` in [options.rs](clojure-codegen-src-options_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L91)), `unoptimized` in [options.rs](clojure-codegen-src-options_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L101)), `optimized_for_speed` in [options.rs](clojure-codegen-src-options_rs) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L110)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L259))  
**Exercised by tests** (3): `adr15_reports_a_specialized_call_without_generic_argv_spills` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L167)), `adr15_compacts_fixnum_locals_but_keeps_an_escaped_generic_boundary` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L210)), `adr15_compiles_every_raw_fixnum_operation_and_loop_slot` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L291))  

| Member | Description |
| --- | --- |
| `None` | Preserve the direct Analyzer AST to Cranelift lowering. |
| `Safe` | Run admitted IR passes and representation specializations before lowering. |

### `IrOptimizationMode::from_str`

**trait impl method** · `private` · in `impl FromStr for IrOptimizationMode` · [lines 55–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L55-L61)

```rust
fn from_str(value: &str) -> Result<Self, Self::Err>
```

*trait implementation; see the trait's documentation.*

### `IrExperiment`

**enum** · `pub` · [lines 66–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L66-L71)

```rust
pub enum IrExperiment
```

Diagnostic optimization bundles that have not yet entered `safe`.

**Used by** (7): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L70)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L175)), `(top level)` in [options.rs](clojure-codegen-src-options_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L73)), `CodegenOptions` in [options.rs](clojure-codegen-src-options_rs) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L93)), `unoptimized` in [options.rs](clojure-codegen-src-options_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L102)), `optimized_for_speed` in [options.rs](clojure-codegen-src-options_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L111)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L273))  
**Exercised by tests** (4): `parses_public_optimization_level_names` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L133)), `adr15_reports_a_specialized_call_without_generic_argv_spills` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L168)), `adr15_compacts_fixnum_locals_but_keeps_an_escaped_generic_boundary` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L219)), `adr15_compiles_every_raw_fixnum_operation_and_loop_slot` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L292))  

| Member | Description |
| --- | --- |
| `None` | Use only the currently admitted `safe` passes. |
| `Adr15` | Evaluate ADR-0015 root, representation, and call-boundary specialization. |

### `IrExperiment::from_str`

**trait impl method** · `private` · in `impl FromStr for IrExperiment` · [lines 76–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L76-L82)

```rust
fn from_str(value: &str) -> Result<Self, Self::Err>
```

*trait implementation; see the trait's documentation.*

### `CodegenOptions`

**struct** · `pub` · [lines 87–94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L87-L94)

```rust
pub struct CodegenOptions
```

Backend options independent of the C runtime compilation profile.

**Used by** (6): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L70)), `compile_object` in [lib.rs](clojure-codegen-src-lib_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L146)), `compile_object_with_options` in [lib.rs](clojure-codegen-src-lib_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L162)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L173)), `(top level)` in [options.rs](clojure-codegen-src-options_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L96)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L384))  
**Calls** (3): [`IrExperiment`](clojure-codegen-src-options_rs), [`IrOptimizationMode`](clojure-codegen-src-options_rs), [`OptimizationLevel`](clojure-codegen-src-options_rs)  
**Exercised by tests** (10): `(top level)` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L4)), `compile_stats` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L14)), `compiles_with_every_supported_optimization_level` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L108)), `adr15_reports_a_specialized_call_without_generic_argv_spills` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L166)), `adr15_compacts_fixnum_locals_but_keeps_an_escaped_generic_boundary` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L209)), `adr15_compiles_every_raw_fixnum_operation_and_loop_slot` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L290)), `default_optimization_remains_unoptimized_until_the_speed_gate_passes` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L307)), `adr18_d1_gc_sp_flushed_once_per_call_not_per_push` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L343)), `runtime_calls_for_unary_body` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L392)), `runtime_calls_for_call_with` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L504))  

| Member | Description |
| --- | --- |
| `optimization_level` | Cranelift optimization level. |
| `ir_optimization` | Optional compiler-owned optimization IR mode. |
| `ir_experiment` | Candidate bundle isolated from the admitted `safe` profile. |

### `CodegenOptions::unoptimized`

**method** · `pub` · in `impl CodegenOptions` · [lines 98–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L98-L104)

```rust
pub const fn unoptimized() -> Self
```

Creates the conservative unoptimized configuration.

**Used by** (1): `default` in [options.rs](clojure-codegen-src-options_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L120))  
**Calls** (3): [`IrExperiment`](clojure-codegen-src-options_rs), [`IrOptimizationMode`](clojure-codegen-src-options_rs), [`OptimizationLevel`](clojure-codegen-src-options_rs)  
**Exercised by tests** (1): `default_optimization_remains_unoptimized_until_the_speed_gate_passes` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L307))  

### `CodegenOptions::optimized_for_speed`

**method** · `pub` · in `impl CodegenOptions` · [lines 107–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L107-L113)

```rust
pub const fn optimized_for_speed() -> Self
```

Creates a configuration optimized for execution speed.

**Calls** (3): [`IrExperiment`](clojure-codegen-src-options_rs), [`IrOptimizationMode`](clojure-codegen-src-options_rs), [`OptimizationLevel`](clojure-codegen-src-options_rs)  
**Exercised by tests** (1): `default_optimization_remains_unoptimized_until_the_speed_gate_passes` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L309))  

### `CodegenOptions::default`

**trait impl method** · `private` · in `impl Default for CodegenOptions` · [lines 117–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/options.rs#L117-L121)

```rust
fn default() -> Self
```

*trait implementation; see the trait's documentation.*

**Calls** (1): [`unoptimized`](clojure-codegen-src-options_rs)
