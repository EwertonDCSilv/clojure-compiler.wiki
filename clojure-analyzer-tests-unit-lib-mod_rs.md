# `src/compiler/clojure-analyzer/tests/unit/lib/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/lib](clojure-analyzer-tests-unit-lib) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs) · **Language:** Rust · **Lines:** 264 · **Functions:** 3 (1 documented)

## Overview

Unit tests for lib.rs.

## At a glance

- **Defines:** 3 fn, 18 test
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (28), [lib.rs](clojure-span-src-lib_rs) (9), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (2), [lib.rs](clojure-reader-src-lib_rs) (2), [lib.rs](clojure-diagnostics-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L5) | fn | `prog` | *undocumented* |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L9) | fn | `err` | *undocumented* |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L15) | test | `satisfies_lowers_the_protocol_method_id_and_value` | *test; its name states the checked behavior* |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L29) | test | `satisfies_rejects_invalid_protocols_and_propagates_value_errors` | Query shape errors stay distinct from errors while analyzing the value. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L48) | test | `analyzes_fn_and_main` | *test; its name states the checked behavior* |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L55) | test | `closure_captures` | *test; its name states the checked behavior* |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L80) | test | `higher_order_call_value` | *test; its name states the checked behavior* |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L87) | test | `fn_as_value_is_fnref` | *test; its name states the checked behavior* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L98) | test | `macros_expand` | *test; its name states the checked behavior* |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L105) | test | `unresolved_is_error` | *test; its name states the checked behavior* |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L110) | test | `extend_protocol_distinguishes_literal_nil_from_a_record_named_nil` | *test; its name states the checked behavior* |
| [130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L130) | test | `extend_type_accepts_literal_nil_with_the_existing_dispatch_key` | *test; its name states the checked behavior* |
| [139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L139) | test | `extend_protocol_unknown_target_retains_the_source_diagnostic` | *test; its name states the checked behavior* |
| [152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L152) | test | `a_record_name_as_a_value_is_its_dispatch_key_unless_shadowed` | *test; its name states the checked behavior* |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L167) | test | `an_unknown_capitalized_name_is_still_unresolved` | *test; its name states the checked behavior* |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L173) | fn | `body_of` | Body of the single method of top-level function `name`. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L179) | test | `binary_max_and_min_calls_lower_to_primitives` | *test; its name states the checked behavior* |
| [192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L192) | test | `a_local_max_or_a_user_max_is_not_the_primitive` | *test; its name states the checked behavior* |
| [206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L206) | test | `comparison_calls_keep_the_primitive_and_reject_no_arguments` | Comparisons keep the inline primitive with two arguments and the arity diagnostic with none (#644); the one and three-or-more argument calls are covered by the… |
| [228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L228) | test | `http_server_open_accepts_an_optional_host` | `http-server-open` takes a port and an optional IPv4 host (#645). |
| [248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L248) | test | `process_stop_primitives_take_no_arguments` | *test; its name states the checked behavior* |

## Items

### `prog`

**fn** · `private` · [lines 5–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L5-L8)

```rust
fn prog(src: &str) -> Program
```

*undocumented.*

**Calls** (2): [`Program`](clojure-analyzer-src-ast_rs), [`read_all`](clojure-reader-src-lib_rs)  
**Exercised by tests** (14): `satisfies_lowers_the_protocol_method_id_and_value` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L16)), `analyzes_fn_and_main` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L49)), `closure_captures` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L57)), `higher_order_call_value` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L81)), `fn_as_value_is_fnref` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L88)), `macros_expand` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L99)), `extend_protocol_distinguishes_literal_nil_from_a_record_named_nil` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L111)), `extend_type_accepts_literal_nil_with_the_existing_dispatch_key` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L131)), `a_record_name_as_a_value_is_its_dispatch_key_unless_shadowed` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L153)), `binary_max_and_min_calls_lower_to_primitives` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L180)), `a_local_max_or_a_user_max_is_not_the_primitive` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L193)), `comparison_calls_keep_the_primitive_and_reject_no_arguments` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L214)) and 2 more  

### `err`

**fn** · `private` · [lines 9–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L9-L12)

```rust
fn err(src: &str) -> Diagnostics
```

*undocumented.*

**Calls** (2): [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`read_all`](clojure-reader-src-lib_rs)  

### `satisfies_lowers_the_protocol_method_id_and_value`

**test** · `private` · [lines 15–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L15-L25)

```rust
fn satisfies_lowers_the_protocol_method_id_and_value()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`QueryOp`](clojure-analyzer-src-ast_rs), [`prog`](clojure-analyzer-tests-unit-lib-mod_rs)  

### `satisfies_rejects_invalid_protocols_and_propagates_value_errors`

**test** · `private` · [lines 29–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L29-L45)

```rust
fn satisfies_rejects_invalid_protocols_and_propagates_value_errors()
```

Query shape errors stay distinct from errors while analyzing the value.

### `analyzes_fn_and_main`

**test** · `private` · [lines 48–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L48-L52)

```rust
fn analyzes_fn_and_main()
```

*test; its name states the checked behavior.*

**Calls** (2): [`prog`](clojure-analyzer-tests-unit-lib-mod_rs), [`len`](clojure-span-src-lib_rs)  

### `closure_captures`

**test** · `private` · [lines 55–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L55-L77)

```rust
fn closure_captures()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`prog`](clojure-analyzer-tests-unit-lib-mod_rs), [`len`](clojure-span-src-lib_rs)  

### `higher_order_call_value`

**test** · `private` · [lines 80–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L80-L84)

```rust
fn higher_order_call_value()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`prog`](clojure-analyzer-tests-unit-lib-mod_rs)  

### `fn_as_value_is_fnref`

**test** · `private` · [lines 87–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L87-L95)

```rust
fn fn_as_value_is_fnref()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`prog`](clojure-analyzer-tests-unit-lib-mod_rs)  

### `macros_expand`

**test** · `private` · [lines 98–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L98-L102)

```rust
fn macros_expand()
```

*test; its name states the checked behavior.*

**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`prog`](clojure-analyzer-tests-unit-lib-mod_rs)  

### `unresolved_is_error`

**test** · `private` · [lines 105–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L105-L107)

```rust
fn unresolved_is_error()
```

*test; its name states the checked behavior.*

### `extend_protocol_distinguishes_literal_nil_from_a_record_named_nil`

**test** · `private` · [lines 110–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L110-L127)

```rust
fn extend_protocol_distinguishes_literal_nil_from_a_record_named_nil()
```

*test; its name states the checked behavior.*

**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`prog`](clojure-analyzer-tests-unit-lib-mod_rs), [`as_ref`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs)  

### `extend_type_accepts_literal_nil_with_the_existing_dispatch_key`

**test** · `private` · [lines 130–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L130-L136)

```rust
fn extend_type_accepts_literal_nil_with_the_existing_dispatch_key()
```

*test; its name states the checked behavior.*

**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`prog`](clojure-analyzer-tests-unit-lib-mod_rs), [`as_ref`](clojure-span-src-lib_rs)  

### `extend_protocol_unknown_target_retains_the_source_diagnostic`

**test** · `private` · [lines 139–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L139-L149)

```rust
fn extend_protocol_unknown_target_retains_the_source_diagnostic()
```

*test; its name states the checked behavior.*

**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `a_record_name_as_a_value_is_its_dispatch_key_unless_shadowed`

**test** · `private` · [lines 152–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L152-L164)

```rust
fn a_record_name_as_a_value_is_its_dispatch_key_unless_shadowed()
```

*test; its name states the checked behavior.*

**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`prog`](clojure-analyzer-tests-unit-lib-mod_rs), [`as_ref`](clojure-span-src-lib_rs)  

### `an_unknown_capitalized_name_is_still_unresolved`

**test** · `private` · [lines 167–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L167-L170)

```rust
fn an_unknown_capitalized_name_is_still_unresolved()
```

*test; its name states the checked behavior.*

### `body_of`

**fn** · `private` · [lines 173–176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L173-L176)

```rust
fn body_of<'p>(program: &'p Program, name: &str) -> &'p Ast
```

Body of the single method of top-level function `name`.

**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs)  
**Exercised by tests** (2): `binary_max_and_min_calls_lower_to_primitives` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L182)), `a_local_max_or_a_user_max_is_not_the_primitive` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L194))  

### `binary_max_and_min_calls_lower_to_primitives`

**test** · `private` · [lines 179–189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L179-L189)

```rust
fn binary_max_and_min_calls_lower_to_primitives()
```

*test; its name states the checked behavior.*

**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`body_of`](clojure-analyzer-tests-unit-lib-mod_rs), [`prog`](clojure-analyzer-tests-unit-lib-mod_rs), [`len`](clojure-span-src-lib_rs)  

### `a_local_max_or_a_user_max_is_not_the_primitive`

**test** · `private` · [lines 192–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L192-L199)

```rust
fn a_local_max_or_a_user_max_is_not_the_primitive()
```

*test; its name states the checked behavior.*

**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`body_of`](clojure-analyzer-tests-unit-lib-mod_rs), [`prog`](clojure-analyzer-tests-unit-lib-mod_rs)  

### `comparison_calls_keep_the_primitive_and_reject_no_arguments`

**test** · `private` · [lines 206–224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L206-L224)

```rust
fn comparison_calls_keep_the_primitive_and_reject_no_arguments()
```

Comparisons keep the inline primitive with two arguments and the arity
diagnostic with none (#644); the one and three-or-more argument calls are
covered by the `variadic-comparison-calls` conformance case, because they
need the compiled core.

**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`prog`](clojure-analyzer-tests-unit-lib-mod_rs)  

### `http_server_open_accepts_an_optional_host`

**test** · `private` · [lines 228–245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L228-L245)

```rust
fn http_server_open_accepts_an_optional_host()
```

`http-server-open` takes a port and an optional IPv4 host (#645).

**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`prog`](clojure-analyzer-tests-unit-lib-mod_rs), [`len`](clojure-span-src-lib_rs)  

### `process_stop_primitives_take_no_arguments`

**test** · `private` · [lines 248–264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L248-L264)

```rust
fn process_stop_primitives_take_no_arguments()
```

*test; its name states the checked behavior.*

**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`prog`](clojure-analyzer-tests-unit-lib-mod_rs)
