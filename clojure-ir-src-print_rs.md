# `src/compiler/clojure-ir/src/print.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [print.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs) · **Language:** Rust · **Lines:** 174 · **Functions:** 8 (1 documented)

## Overview

Deterministic textual IR printer used by structural tests and diagnostics.

## At a glance

- **Defines:** 8 fn
- **Entry points** (public or exported): `print_module`
- **Depends on:** [model.rs](clojure-ir-src-model_rs) (10)
- **Exercised by tests in:** [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) (7), [ir_contract.rs](clojure-ir-tests-ir_contract_rs) (2)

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

**Calls** (2): [`Module`](clojure-ir-src-model_rs), [`print_function`](clojure-ir-src-print_rs)  
**Exercised by tests** (9): `valid_function_verifies_and_prints_deterministically` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L46)), `safe_pipeline_folds_constants_and_is_idempotent` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_contract.rs#L166)), `branch_simplification_folds_a_true_constant_condition_to_the_then_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L304)), `branch_simplification_folds_a_false_constant_condition_to_the_else_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L317)), `printer_renders_every_instruction_kind_deterministically` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L831](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L831)), `printer_renders_a_throw_terminator` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L853](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L853)), `printer_renders_an_unreachable_terminator_by_default` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L863](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L863)), `printer_renders_block_parameters_and_a_branch_join` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L882](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L882)), `printer_concatenates_multiple_functions_in_module_order` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L914](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/tests/ir_gaps.rs#L914))  

### `print_function`

**fn** · `pub(in ::print)` · [lines 17–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L17-L64)

```rust
fn print_function(output: &mut String, function: &Function)
```

*undocumented.*

**Used by** (1): `print_module` in [print.rs](clojure-ir-src-print_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L12))  
**Calls** (5): [`bits`](clojure-ir-src-model_rs), [`is_pure`](clojure-ir-src-model_rs), [`print_instruction`](clojure-ir-src-print_rs), [`print_terminator`](clojure-ir-src-print_rs), [`representation_name`](clojure-ir-src-print_rs)  

### `print_instruction`

**fn** · `pub(in ::print)` · [lines 66–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L66-L101)

```rust
fn print_instruction(output: &mut String, instruction: &InstructionKind)
```

*undocumented.*

**Used by** (1): `print_function` in [print.rs](clojure-ir-src-print_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L43))  
**Calls** (4): [`Constant`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`binary_name`](clojure-ir-src-print_rs), [`unary_name`](clojure-ir-src-print_rs)  

### `print_terminator`

**fn** · `pub(in ::print)` · [lines 103–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L103-L131)

```rust
fn print_terminator(output: &mut String, terminator: &Terminator)
```

*undocumented.*

**Used by** (1): `print_function` in [print.rs](clojure-ir-src-print_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L53))  
**Calls** (2): [`Terminator`](clojure-ir-src-model_rs), [`print_values`](clojure-ir-src-print_rs)  

### `print_values`

**fn** · `pub(in ::print)` · [lines 133–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L133-L140)

```rust
fn print_values(output: &mut String, values: &[crate::ValueId])
```

*undocumented.*

**Used by** (1): `print_terminator` in [print.rs](clojure-ir-src-print_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L107))  
**Calls** (1): [`ValueId`](clojure-ir-src-model_rs)  

### `representation_name`

**fn** · `pub(in ::print)` · [lines 142–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L142-L152)

```rust
fn representation_name(representation: Representation) -> &'static str
```

*undocumented.*

**Used by** (1): `print_function` in [print.rs](clojure-ir-src-print_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L29))  
**Calls** (1): [`Representation`](clojure-ir-src-model_rs)  

### `unary_name`

**fn** · `pub(in ::print)` · [lines 154–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L154-L160)

```rust
fn unary_name(operation: UnaryOp) -> &'static str
```

*undocumented.*

**Used by** (1): `print_instruction` in [print.rs](clojure-ir-src-print_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L79))  
**Calls** (1): [`UnaryOp`](clojure-ir-src-model_rs)  

### `binary_name`

**fn** · `pub(in ::print)` · [lines 162–173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L162-L173)

```rust
fn binary_name(operation: BinaryOp) -> &'static str
```

*undocumented.*

**Used by** (1): `print_instruction` in [print.rs](clojure-ir-src-print_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/print.rs#L82))  
**Calls** (1): [`BinaryOp`](clojure-ir-src-model_rs)
