# `src/compiler/clojure-ir/src/print.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [print.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs) · **Language:** Rust · **Lines:** 182 · **Functions:** 8 (8 documented)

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
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L9) | fn | `print_module` | Prints a module without pointer addresses or host-specific paths. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L19) | fn | `print_function` | Writes `function`: one `bN(params)` header per block, then its instructions and terminator. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L69) | fn | `print_instruction` | Writes one instruction. |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L107) | fn | `print_terminator` | Writes one terminator. |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L138) | fn | `print_values` | Writes value ids as `vN`, separated by commas. |
| [148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L148) | fn | `representation_name` | Short name of a representation. |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L161) | fn | `unary_name` | Mnemonic of a unary operation; `.checked` marks overflow checks. |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L170) | fn | `binary_name` | Mnemonic of a binary operation; `.checked` marks overflow checks. |

## Items

### `print_module`

**fn** · `pub` · [lines 9–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L9-L15)

```rust
pub fn print_module(module: &Module) -> String
```

Prints a module without pointer addresses or host-specific paths.

**Calls** (2): [`Module`](clojure-ir-src-model_rs), [`print_function`](clojure-ir-src-print_rs)  
**Exercised by tests** (9): `valid_function_verifies_and_prints_deterministically` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L46)), `safe_pipeline_folds_constants_and_is_idempotent` in [ir_contract.rs](clojure-ir-tests-ir_contract_rs) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_contract.rs#L166)), `branch_simplification_folds_a_true_constant_condition_to_the_then_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L304)), `branch_simplification_folds_a_false_constant_condition_to_the_else_edge` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L317)), `printer_renders_every_instruction_kind_deterministically` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L831](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L831)), `printer_renders_a_throw_terminator` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L853](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L853)), `printer_renders_an_unreachable_terminator_by_default` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L863](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L863)), `printer_renders_block_parameters_and_a_branch_join` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L882](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L882)), `printer_concatenates_multiple_functions_in_module_order` in [ir_gaps.rs](clojure-ir-tests-ir_gaps_rs) ([L914](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/tests/ir_gaps.rs#L914))  

### `print_function`

**fn** · `pub(in ::print)` · [lines 19–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L19-L66)

```rust
fn print_function(output: &mut String, function: &Function)
```

Writes `function`: one `bN(params)` header per block, then its instructions
and terminator.

**Used by** (1): `print_module` in [print.rs](clojure-ir-src-print_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L12))  
**Calls** (5): [`bits`](clojure-ir-src-model_rs), [`is_pure`](clojure-ir-src-model_rs), [`print_instruction`](clojure-ir-src-print_rs), [`print_terminator`](clojure-ir-src-print_rs), [`representation_name`](clojure-ir-src-print_rs)  

### `print_instruction`

**fn** · `pub(in ::print)` · [lines 69–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L69-L104)

```rust
fn print_instruction(output: &mut String, instruction: &InstructionKind)
```

Writes one instruction.

**Used by** (1): `print_function` in [print.rs](clojure-ir-src-print_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L45))  
**Calls** (4): [`Constant`](clojure-ir-src-model_rs), [`InstructionKind`](clojure-ir-src-model_rs), [`binary_name`](clojure-ir-src-print_rs), [`unary_name`](clojure-ir-src-print_rs)  

### `print_terminator`

**fn** · `pub(in ::print)` · [lines 107–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L107-L135)

```rust
fn print_terminator(output: &mut String, terminator: &Terminator)
```

Writes one terminator.

**Used by** (1): `print_function` in [print.rs](clojure-ir-src-print_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L55))  
**Calls** (2): [`Terminator`](clojure-ir-src-model_rs), [`print_values`](clojure-ir-src-print_rs)  

### `print_values`

**fn** · `pub(in ::print)` · [lines 138–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L138-L145)

```rust
fn print_values(output: &mut String, values: &[crate::ValueId])
```

Writes value ids as `vN`, separated by commas.

**Used by** (1): `print_terminator` in [print.rs](clojure-ir-src-print_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L111))  
**Calls** (1): [`ValueId`](clojure-ir-src-model_rs)  

### `representation_name`

**fn** · `pub(in ::print)` · [lines 148–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L148-L158)

```rust
fn representation_name(representation: Representation) -> &'static str
```

Short name of a representation.

**Used by** (1): `print_function` in [print.rs](clojure-ir-src-print_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L31))  
**Calls** (1): [`Representation`](clojure-ir-src-model_rs)  

### `unary_name`

**fn** · `pub(in ::print)` · [lines 161–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L161-L167)

```rust
fn unary_name(operation: UnaryOp) -> &'static str
```

Mnemonic of a unary operation; `.checked` marks overflow checks.

**Used by** (1): `print_instruction` in [print.rs](clojure-ir-src-print_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L82))  
**Calls** (1): [`UnaryOp`](clojure-ir-src-model_rs)  

### `binary_name`

**fn** · `pub(in ::print)` · [lines 170–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L170-L181)

```rust
fn binary_name(operation: BinaryOp) -> &'static str
```

Mnemonic of a binary operation; `.checked` marks overflow checks.

**Used by** (1): `print_instruction` in [print.rs](clojure-ir-src-print_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/print.rs#L85))  
**Calls** (1): [`BinaryOp`](clojure-ir-src-model_rs)
