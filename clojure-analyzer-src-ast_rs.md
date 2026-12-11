# `src/compiler/clojure-analyzer/src/ast.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [ast.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs) · **Language:** Rust · **Lines:** 781 · **Functions:** 9 (9 documented)

## Overview

Backend-oriented AST, primitive table, and closure-related structures
produced by `crate::analyze`. Contains no source spans; user-facing
diagnostics are emitted while `analysis` still owns the spanned forms.

## At a glance

- **Defines:** 11 enum, 1 fn, 8 method, 4 struct
- **Entry points** (public or exported): `FnMethod::nslots`, `BuilderOp::arity`, `PrintOp::arity`, `RegexOp::arity`, `HostObjectOp::arity`, `RefOp::arity`, `QueryOp::arity`, `StringOp::arity`
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (64), [analysis.rs](clojure-analyzer-src-analysis_rs) (34), [optimizations.rs](clojure-analyzer-src-optimizations_rs) (25), [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) (17), [prim_values.rs](clojure-analyzer-src-prim_values_rs) (15), [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) (14), [lib.rs](clojure-analyzer-src-lib_rs) (13), [primitives.rs](clojure-analyzer-src-primitives_rs) (13), [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) (11), [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) (11), [constants.rs](clojure-codegen-src-constants_rs) (9), [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) (9) and 19 more files
- **Depends on:** [comprehension.rs](clojure-analyzer-src-comprehension_rs) (2), [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) (54), [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) (36), [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) (28), [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) (16), [mod.rs](clojure-analyzer-tests-unit-quote-mod_rs) (5), [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) (4), [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) (3), [mod.rs](clojure-analyzer-tests-unit-protocol_interop-mod_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L11) | enum | `Ast` | Backend-oriented expression in the compilable subset. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L126) | enum | `Callee` | Statically resolved target of a direct call. |
| [145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L145) | enum | `Prim` | Built-in operation recognized by semantic analysis. |
| [468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L468) | fn | `dyn_var_id` | Maps built-in dynamic Vars to the C runtime's stable IDs. |
| [481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L481) | struct | `FnMethod` | One fixed or variadic arity of a function. |
| [494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L494) | struct | `MethodOptimization` | Proven method facts consumed only by optional native optimization. |
| [509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L509) | method | `FnMethod::nslots` | Returns the parameter slots occupied by this arity. |
| [516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L516) | struct | `Function` | Top-level code-generation unit. |
| [531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L531) | enum | `Dispatch` | Runtime dispatch strategy for a top-level symbol. |
| [542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L542) | struct | `Program` | Complete analyzer output consumed by native code generation. |
| [558](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L558) | enum | `StringOp` | Internal string operations behind the native `clojure.string` (issue #230). |
| [581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L581) | enum | `QueryOp` | Runtime type queries and the `gensym` counter (issue #290). |
| [611](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L611) | enum | `RefOp` | Operations on the runtime's mutable references (issue #280). |
| [628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L628) | enum | `BuilderOp` | Operations on native string builders, `java.lang.StringBuilder` (#324). |
| [645](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L645) | method | `BuilderOp::arity` | The fixed number of arguments the operation takes. |
| [659](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L659) | enum | `HostObjectOp` | Operations on instances of registered host classes without their own runtime type: the Throwable family and `java.lang.StackTraceElement` (#325). |
| [680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L680) | enum | `RegexOp` | The regular-expression engine of `runtime/99_regex_*.c` (ADR-0022, #371). |
| [701](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L701) | enum | `PrintOp` | The native printer's link to the compiled-core `print-method` (#391). |
| [714](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L714) | method | `PrintOp::arity` | The fixed number of arguments the operation takes. |
| [724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L724) | method | `RegexOp::arity` | The fixed number of arguments the operation takes. |
| [735](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L735) | method | `HostObjectOp::arity` | The fixed number of arguments the operation takes. |
| [746](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L746) | method | `RefOp::arity` | The fixed number of arguments the operation takes. |
| [757](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L757) | method | `QueryOp::arity` | The fixed number of arguments the operation takes. |
| [773](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L773) | method | `StringOp::arity` | The fixed number of arguments the operation takes. |

## Items

### `Ast`

**enum** · `pub` · [lines 11–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L11-L122)

```rust
pub enum Ast
```

Backend-oriented expression in the compilable subset.

Local and capture names have already been resolved to numeric slots. The AST
intentionally contains no source spans; all user-facing errors are emitted
while analysis still owns the spanned source forms.

**Used by** (152): `Frame` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L25)), `resolve_from` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L101)), `resolve` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L122)), `analyze_body` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L134)), `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L154)), `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L203)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L277)), `core_extremum_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L451)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L477)), `analyze_seq` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L542)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L554](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L554)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L595)) and 140 more  
**Calls** (1): [`Callee`](clojure-analyzer-src-ast_rs)  
**Exercised by tests** (54): `satisfies_lowers_the_protocol_method_id_and_value` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L17)), `closure_captures` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L61)), `higher_order_call_value` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L83)), `fn_as_value_is_fnref` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L90)), `macros_expand` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L101)), `extend_protocol_distinguishes_literal_nil_from_a_record_named_nil` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L120)), `extend_type_accepts_literal_nil_with_the_existing_dispatch_key` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L134)), `a_record_name_as_a_value_is_its_dispatch_key_unless_shadowed` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L158)), `body_of` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L173)), `binary_max_and_min_calls_lower_to_primitives` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L183)), `a_local_max_or_a_user_max_is_not_the_primitive` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L194)), `comparison_calls_keep_the_primitive_and_reject_no_arguments` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L215)) and 42 more  

| Member | Description |
| --- | --- |
| `Int` | Signed 64-bit integer literal. |
| `Float` | IEEE-754 double literal (boxed at runtime). |
| `Bool` | Boolean literal. |
| `Nil` | The `nil` literal. |
| `Str` | Owned UTF-8 string literal. |
| `Keyword` | Keyword encoded without the leading colon. |
| `Symbol` | Symbol encoded as its `ns/name` or `name` text (issue #214). |
| `VecLit` | Vector literal whose elements evaluate left to right. |
| `SetLit` | Set literal whose elements evaluate left to right. |
| `MapLit` | Map literal whose key/value pairs preserve source order. |
| `GlobalRef` | Read a top-level `def` global by its permanent-root index (ADR-0013). |
| `DefGlobal` | Initialize a top-level `def` global once, in source order (ADR-0013). |
| `Local` | Local slot in the current function or lambda frame. |
| `Capture` | Captured value read from `self->freev[index]`. |
| `FnRef` | Top-level function used as a value; lowering creates a zero-capture closure. |
| `MakeFn` | Closure construction with captures evaluated in the enclosing context. |
| `If` | Conditional expression: test, then branch, else branch. |
| `Do` | Ordered expression sequence whose last value is returned. |
| `Let` | Lexical bindings followed by their body. |
| `Loop` | Recur target with mutable iteration slots. |
| `Recur` | Tail transfer to the nearest loop or function method. |
| `Call` | Direct call to a primitive or known top-level function. |
| `CallValue` | Indirect invocation of a first-class callable value. |
| `Apply` | `(apply f a b ... |
| `MakeRecord` | Record construction from a type name and field expressions. |
| `RegisterMethod` | Runtime registration of a protocol or multimethod implementation. |
| `RegisterMulti` | Runtime registration of a multimethod dispatch function. |

### `Callee`

**enum** · `pub` · [lines 126–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L126-L137)

```rust
pub enum Callee
```

Statically resolved target of a direct call.

**Used by** (36): `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L163)), `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L212)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L287)), `core_extremum_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L463)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L493)), `analyze_try` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L774](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L774)), `Ast` in [ast.rs](clojure-analyzer-src-ast_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L79)), `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L61)), `s_derived` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L16)), `is_lin_call` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L27)), `linear_ok` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L59)), `rewrite_bang` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L238)) and 24 more  
**Calls** (1): [`Prim`](clojure-analyzer-src-ast_rs)  
**Exercised by tests** (30): `satisfies_lowers_the_protocol_method_id_and_value` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L22)), `binary_max_and_min_calls_lower_to_primitives` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L183)), `a_local_max_or_a_user_max_is_not_the_primitive` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L197)), `comparison_calls_keep_the_primitive_and_reject_no_arguments` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L215)), `http_server_open_accepts_an_optional_host` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L236)), `process_stop_primitives_take_no_arguments` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L256)), `a_protocol_hint_calls_the_protocol_method_not_a_same_named_defn` in [mod.rs](clojure-analyzer-tests-unit-protocol_interop-mod_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L68)), `a_class_hint_or_no_hint_keeps_the_host_registry_lowering` in [mod.rs](clojure-analyzer-tests-unit-protocol_interop-mod_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L80)), `collections_are_built_without_evaluating_their_elements` in [mod.rs](clojure-analyzer-tests-unit-quote-mod_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L23)), `(top level)` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L3)), `elides_only_the_rootless_function_that_cannot_leave_a_temporary_root` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L41)), `frame_entry_exit_and_direct_call_argv_are_inline` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L90)) and 18 more  

| Member | Description |
| --- | --- |
| `Prim` | Built-in operation lowered through a known runtime or fast path. |
| `ProvenFixnumPrim` | Built-in operation whose operands are proven fixnums by optimization IR. |
| `Fn` | Top-level function symbol. |

### `Prim`

**enum** · `pub` · [lines 145–463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L145-L463)

```rust
pub enum Prim
```

Built-in operation recognized by semantic analysis.

Variants are an internal Rust/backend contract. `clojure-codegen` maps each
operation to inline lowering, a C ABI symbol, or a synthesized control-flow
sequence.

**Used by** (57): `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L163)), `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L212)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L287)), `core_extremum_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L463)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L483)), `analyze_try` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L774](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L774)), `Callee` in [ast.rs](clojure-analyzer-src-ast_rs) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L128)), `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L61)), `s_derived` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L16)), `linear_ok` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L59)), `rewrite_bang` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L238)), `transform_body` in [optimizations.rs](clojure-analyzer-src-optimizations_rs) ([L293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/optimizations.rs#L293)) and 45 more  
**Calls** (8): [`BuilderOp`](clojure-analyzer-src-ast_rs), [`HostObjectOp`](clojure-analyzer-src-ast_rs), [`PrintOp`](clojure-analyzer-src-ast_rs), [`QueryOp`](clojure-analyzer-src-ast_rs), [`RefOp`](clojure-analyzer-src-ast_rs), [`RegexOp`](clojure-analyzer-src-ast_rs), [`StringOp`](clojure-analyzer-src-ast_rs), [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (31): `satisfies_lowers_the_protocol_method_id_and_value` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L22)), `binary_max_and_min_calls_lower_to_primitives` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L183)), `comparison_calls_keep_the_primitive_and_reject_no_arguments` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L208)), `http_server_open_accepts_an_optional_host` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L236)), `process_stop_primitives_take_no_arguments` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L250)), `every_variadic_source_reads_as_one_fn_form` in [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L8)), `conj_outside_arity_two_rewrites_to_binary_calls` in [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L59)), `only_chained_comparisons_outside_arity_two_call_the_variadic_function` in [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/prim_values/mod.rs#L64)), `collections_are_built_without_evaluating_their_elements` in [mod.rs](clojure-analyzer-tests-unit-quote-mod_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L23)), `(top level)` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L3)), `elides_only_the_rootless_function_that_cannot_leave_a_temporary_root` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L41)), `type_test_tags_cover_exactly_the_inline_type_tests` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L48)) and 19 more  

| Member | Description |
| --- | --- |
| `Add` | Numeric addition. |
| `Sub` | Numeric subtraction. |
| `Mul` | Numeric multiplication. |
| `Quot` | Truncating integer quotient. |
| `Mod` | Euclidean integer remainder. |
| `Inc` | Increment an integer. |
| `Dec` | Decrement an integer. |
| `Eq` | Structural equality. |
| `Lt` | Numeric less-than comparison. |
| `Le` | Numeric less-than-or-equal comparison. |
| `Gt` | Numeric greater-than comparison. |
| `Ge` | Numeric greater-than-or-equal comparison. |
| `Max` | Binary `clojure.core/max` in call position (#471); other arities and value uses call the core function. |
| `Min` | Binary `clojure.core/min` in call position (#471). |
| `Not` | Clojure logical negation. |
| `NilP` | Test for `nil`. |
| `EmptyP` | Test whether a supported collection is empty. |
| `Cons` | Prepend an item to a sequence. |
| `First` | Return the first sequence item. |
| `Rest` | Return the sequence after its first item. |
| `Count` | Count a supported collection. |
| `List` | Construct a list. |
| `Str` | Concatenate printable values as a string. |
| `Println` | Print values followed by a newline. |
| `Print` | Print values without a newline. |
| `Pr` | Print values in read syntax without a newline. |
| `Prn` | Print values in read syntax followed by a newline. |
| `Newline` | Write a single newline to the current output writer. |
| `Get` | Perform associative lookup. |
| `Nth` | Perform indexed lookup. |
| `Assoc` | Associate one or more key/value pairs. |
| `Dissoc` | Remove an associative key. |
| `Contains` | Test for an associative key or set member. |
| `Keys` | Return map keys. |
| `Vals` | Return map values. |
| `Conj` | Add an item to a persistent collection. |
| `Vector` | Construct a vector. |
| `HashMap` | Construct a hash map. |
| `HashSet` | Construct a hash set. |
| `SortedMap` | Construct a sorted map. |
| `SortedSet` | Construct a sorted set. |
| `Compare` | Compare two supported values. |
| `Throw` | Throw a native exception value. |
| `Try` | Synthesized try/catch/finally operation. |
| `Transient` | Convert a persistent collection to a transient. |
| `PersistentBang` | Freeze a transient collection. |
| `ConjBang` | Add an item to a transient collection. |
| `AssocBang` | Associate a key/value pair in a transient collection. |
| `DissocBang` | Remove a key from a transient collection. |
| `Slurp` | Read a UTF-8 file as a string. |
| `Spit` | Write a string to a file. |
| `FileExists` | Test whether a filesystem path exists. |
| `Getenv` | Read a process environment variable. |
| `WithOutStr` | Synthesized output capture operation. |
| `VarGet` | Read a built-in dynamic Var. |
| `WithBinding` | Invoke a thunk with one built-in dynamic Var rebound. |
| `ReadLine` | Read one line from the current input stream. |
| `StringReader` | Create an in-memory string reader. |
| `StringWriter` | Create an in-memory string writer. |
| `WriterToString` | Return the accumulated text of a string writer. |
| `StreamClosed` | Return nil for a non-stream, else the stream's closed flag. |
| `StreamReaderP` | Predicate: value is a reader. |
| `StreamWriterP` | Predicate: value is a writer. |
| `CloseableP` | Predicate: value is a closeable file/string stream. |
| `ReadCharFrom` | Read one character from an explicit reader handle. |
| `ReadLineFrom` | Read one line from an explicit reader handle. |
| `UnreadCharTo` | Push one character back into an explicit reader handle. |
| `WriteTo` | Write a string to an explicit writer handle. |
| `FlushWriter` | Flush an explicit writer handle. |
| `CharOf` | Convert an integer to a character. |
| `IntOf` | Convert a character to its integer code point. |
| `CharP` | Test whether a value is a character. |
| `ReadChar` | Read one character from the current input stream. |
| `PathJoin` | Join two path components. |
| `FileName` | Return the final component of a path. |
| `Parent` | Return the parent of a path. |
| `Bytes` | Encode a string as bytes. |
| `BytesToString` | Decode bytes as a string. |
| `Bget` | Read one byte by index. |
| `Bset` | `__cljn-bset!`: store an octet at an index of a byte array in place (#452). |
| `BytesOfVec` | Builds an immutable byte array from a vector of 0..255 fixnums. |
| `BytesToVec` | Converts an immutable byte array to a vector of 0..255 fixnums. |
| `ValidUtf8` | Returns whether an immutable byte array holds well-formed UTF-8. |
| `ByteInputStream` | Byte input stream over an immutable byte array. |
| `ByteOutputStream` | Byte output stream accumulating bytes. |
| `ReadBytes` | Read up to n bytes from a byte-input stream. |
| `WriteBytes` | Write a byte array to a byte-output stream. |
| `OutputBytes` | Return the accumulated bytes of a byte-output stream. |
| `ReadBlock` | Read a block of items from a reader. |
| `ByteInputP` | Predicate: value is a byte-input stream. |
| `ByteOutputP` | Predicate: value is a byte-output stream. |
| `SeekFile` | Seek a file reader to an absolute offset. |
| `TruncateFile` | Truncate a file writer to a length. |
| `PositionFile` | Return the byte position of a file reader. |
| `FileReaderP` | Predicate: value is a file-backed reader. |
| `FileWriterP` | Predicate: value is a file-backed writer. |
| `CreateSymlink` | Create a symbolic link. |
| `ReadLink` | Read a symbolic link's target. |
| `NativeSymlinkP` | Predicate: path names a symbolic link. |
| `PathAbsolute` | Predicate: path string is absolute (leading '/'). |
| `PathNormalize` | Lexically normalize a path string. |
| `RealPath` | Resolve a path to its canonical form (realpath). |
| `ProcessCwd` | Process working directory as a string. |
| `ProcessEnvironment` | Snapshot of the process environment as a map. |
| `ProcessStopHandler` | Install the SIGINT/SIGTERM stop-request handler (#647). |
| `ProcessStopRequested` | Whether a stop signal or `http-server-stop` was received (#647). |
| `SlurpBytes` | Read a file as bytes. |
| `SpitBytes` | Write bytes to a file. |
| `ReadString` | Parse one string at native runtime. |
| `ReadFrom` | Read one form from a string reader, advancing its position. |
| `ReaderEof` | Predicate: a string reader has only whitespace left. |
| `WriterOpen` | Open a file-backed writer. |
| `ReaderOpen` | Open a file-backed reader. |
| `Close` | Close a closeable stream. |
| `Flush` | Flush the current output stream. |
| `Mkdir` | Create one directory. |
| `Mkdirs` | Create a directory hierarchy. |
| `ListDir` | List directory entries. |
| `DeleteFile` | Delete a file. |
| `Rename` | Rename a filesystem entry. |
| `DirectoryP` | Test whether a path names a directory. |
| `FileP` | Test whether a path names a regular file. |
| `FileSize` | File size in bytes. |
| `FileModified` | File last-modified time in seconds. |
| `Div` | Division (`/`): exact fixnum quotient when divisible, otherwise a double. |
| `FloatP` | Test whether a value is a boxed float. |
| `DoubleOf` | Coerce a number to a boxed double. |
| `UncheckedByte` | `unchecked-byte`: the immediate Byte of a number's low 8 bits (#461). |
| `StringP` | Test whether a value is a string. |
| `IntP` | Test whether a value is a fixnum integer. |
| `KeywordP` | Test whether a value is a keyword. |
| `SymbolP` | Test whether a value is a symbol. |
| `SeqP` | Test whether a value is a native seq (cons cell or empty list). |
| `StringOp` | Internal string operation of the native `clojure.string` (issue #230). |
| `Query` | Runtime type query or counter (issue #290). |
| `Ref` | Mutable reference operation behind atoms, volatiles and delays (#280). |
| `Builder` | Mutable string builder behind `java.lang.StringBuilder` (#324). |
| `HostObject` | Instances of registered host classes such as the Throwable family (#325). |
| `Regex` | Regular-expression engine entry points (ADR-0022, #371). |
| `PrintMethod` | User `print-method` support in the native printer (#391). |
| `Symbol` | `(symbol x)` or `(symbol ns name)`: build a symbol. |
| `Keyword` | `(keyword x)` or `(keyword ns name)`: build a keyword (issue #229). |
| `Name` | `(name x)`: the name string of a keyword, symbol or string. |
| `Namespace` | `(namespace x)`: the namespace string of a keyword or symbol, or nil. |
| `VectorP` | Test whether a value is a vector. |
| `MapP` | Test whether a value is a map. |
| `BytesP` | Test whether a value is a byte array. |
| `StrSplit` | Split a string on an ASCII separator char into a vector of strings. |
| `Jvm` | `__cljn-jvm`: one generic JVM-bridge operation (ADR-0024, #459): opcode fixnum, subject (class name string or receiver) and a payload vector. |
| `ParseHttpRequest` | Parse raw HTTP request bytes into a request map (ADR-0013 Gate 4). |
| `SerializeHttpResponse` | Serialize a response map into raw HTTP/1.1 response bytes (ADR-0013 Gate 4). |
| `HttpServerOpen` | Open a loopback HTTP server on a port (ADR-0013 Gate 4). |
| `HttpServerPort` | The bound port of an HTTP server handle. |
| `HttpServerAccept` | Block for and parse one request from an HTTP server handle. |
| `HttpServerRespond` | Serialize/write a response and close the current connection. |
| `HttpServerClose` | Close an HTTP server handle (idempotent). |
| `HttpServerStop` | Request a graceful stop of the HTTP service loop. |

### `dyn_var_id`

**fn** · `pub(crate)` · [lines 468–477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L468-L477)

```rust
pub(crate) fn dyn_var_id(name: &str) -> Option<i64>
```

Maps built-in dynamic Vars to the C runtime's stable IDs.

ABI: values must match `enum DynVarId` in `runtime/85_writers.c`.

**Used by** (3): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L209)), `analyze_binding` in [binding.rs](clojure-analyzer-src-binding_rs) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/binding.rs#L47)), `analyze_user_binding` in [binding.rs](clojure-analyzer-src-binding_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/binding.rs#L104))  

### `FnMethod`

**struct** · `pub` · [lines 481–490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L481-L490)

```rust
pub struct FnMethod
```

One fixed or variadic arity of a function.

**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`MethodOptimization`](clojure-analyzer-src-ast_rs)  

| Member | Description |
| --- | --- |
| `params` | Fixed parameter names in source order. |
| `rest` | Optional variadic rest parameter. |
| `body` | Analyzed method body. |
| `optimization` | Optimizer-only facts; the analyzer initializes this conservatively. |

### `MethodOptimization`

**struct** · `pub` · [lines 494–505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L494-L505)

```rust
pub struct MethodOptimization
```

Proven method facts consumed only by optional native optimization.

**Used by** (6): `analyze_methods` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L707](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L707)), `FnMethod` in [ast.rs](clojure-analyzer-src-ast_rs) ([L489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L489)), `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L61)), `(top level)` in [prim_values.rs](clojure-analyzer-src-prim_values_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/prim_values.rs#L14)), `prim_value_lambda` in [prim_values.rs](clojure-analyzer-src-prim_values_rs) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/prim_values.rs#L150)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L201))  

| Member | Description |
| --- | --- |
| `proven_fixnum_params` | Parameters proven fixnums at every non-escaping direct call site. |
| `proven_fixnum_return` | Whether every normal return from the method is a fixnum. |
| `specialized_fixnum_abi` | Whether the method may use the isolated raw-fixnum direct-call ABI. |

### `FnMethod::nslots`

**method** · `pub` · in `impl FnMethod` · [lines 509–511](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L509-L511)

```rust
pub fn nslots(&self) -> usize
```

Returns the parameter slots occupied by this arity.

**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `Function`

**struct** · `pub` · [lines 516–527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L516-L527)

```rust
pub struct Function
```

Top-level code-generation unit.

**Calls** (1): [`Dispatch`](clojure-analyzer-src-ast_rs)  

| Member | Description |
| --- | --- |
| `name` | Linkage symbol, including generated lambda names. |
| `methods` | One or more arities; at most one is variadic and it has greatest arity. |
| `local_count` | Maximum local slots over all arities, excluding the implicit `self`. |
| `is_lambda` | Whether the function reads captures through the implicit `self`. |
| `dispatch` | Dispatch strategy; dispatch stubs have no method bodies. |

### `Dispatch`

**enum** · `pub` · [lines 531–538](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L531-L538)

```rust
pub enum Dispatch
```

Runtime dispatch strategy for a top-level symbol.

**Used by** (14): `make_lambda` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L738](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L738)), `analyze_fn` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L851](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L851)), `Function` in [ast.rs](clojure-analyzer-src-ast_rs) ([L526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L526)), `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L61)), `(top level)` in [prim_values.rs](clojure-analyzer-src-prim_values_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/prim_values.rs#L14)), `prim_value_lambda` in [prim_values.rs](clojure-analyzer-src-prim_values_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/prim_values.rs#L154)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L181)), `(top level)` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter.rs#L36)), `(top level)` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L11)), `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L54)), `direct_method_signatures` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L170)), `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L39)) and 2 more  
**Exercised by tests** (12): `(top level)` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L3)), `rootless_function` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L30)), `identity_function` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L78)), `propagates_fixnum_facts_through_a_direct_function_call` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L124)), `does_not_specialize_parameters_of_an_escaped_function` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L172)), `joins_every_direct_call_before_specializing_a_parameter` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L212)), `adr15_reports_a_specialized_call_without_generic_argv_spills` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L154)), `adr15_compacts_fixnum_locals_but_keeps_an_escaped_generic_boundary` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L201)), `adr15_compiles_every_raw_fixnum_operation_and_loop_slot` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L278)), `adr18_d1_gc_sp_flushed_once_per_call_not_per_push` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L334)), `runtime_calls_for_unary_body` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L386)), `runtime_calls_for_call_with` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L477))  

| Member | Description |
| --- | --- |
| `None` | Ordinary function with directly compiled methods. |
| `Protocol` | Protocol dispatch via `lookup(method_id, type_key(arg0))`. |
| `Multi` | Multimethod dispatch via a registered dispatch function and `:default`. |

### `Program`

**struct** · `pub` · [lines 542–551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L542-L551)

```rust
pub struct Program
```

Complete analyzer output consumed by native code generation.

**Used by** (15): `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L62)), `analyze` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L24)), `analyze_with` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L42)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L55)), `(top level)` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter.rs#L21)), `optimize_program` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter.rs#L39)), `(top level)` in [escape.rs](clojure-codegen-src-ir_adapter-escape_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/escape.rs#L7)), `escaped_functions` in [escape.rs](clojure-codegen-src-ir_adapter-escape_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/escape.rs#L15)), `(top level)` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L11)), `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L40)), `direct_method_signatures` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L167)), `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L39)) and 3 more  
**Calls** (1): [`Ast`](clojure-analyzer-src-ast_rs)  
**Exercised by tests** (17): `prog` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L5)), `body_of` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L173)), `(top level)` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L3)), `compile_stats` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L7)), `marks_fixnum_operations_closed_over_a_loop_fixed_point` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L61)), `leaves_unknown_function_parameters_on_the_guarded_path` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L95)), `propagates_fixnum_facts_through_a_direct_function_call` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L113)), `does_not_specialize_parameters_of_an_escaped_function` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L161)), `joins_every_direct_call_before_specializing_a_parameter` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L201)), `compiles_minimal_program_to_nonempty_object` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L81)), `compiles_with_every_supported_optimization_level` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L94)), `adr15_reports_a_specialized_call_without_generic_argv_spills` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L140)) and 5 more  

| Member | Description |
| --- | --- |
| `functions` | Top-level definitions and generated lambda functions. |
| `main_body` | Initialization and top-level expressions, in source order. |
| `main_local_count` | Local slots required by the synthesized native entry point. |
| `global_count` | Number of top-level `def` globals; each owns a permanent GC root slot. |

### `StringOp`

**enum** · `pub` · [lines 558–577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L558-L577)

```rust
pub enum StringOp
```

Internal string operations behind the native `clojure.string` (issue #230).

Each is reachable only through its `__cljn-str-*` primitive name and maps to
one entry of `runtime/95_strings.c`.

**Used by** (12): `Prim` in [ast.rs](clojure-analyzer-src-ast_rs) ([L414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L414)), `(top level)` in [ast.rs](clojure-analyzer-src-ast_rs) ([L771](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L771)), `arity` in [ast.rs](clojure-analyzer-src-ast_rs) ([L775](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L775)), `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L62)), `prim_of` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L143)), `prim_value_arity` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L344)), `check_prim_arity` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L429)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L3098](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3098)), `(top level)` in [strings.rs](clojure-codegen-src-strings_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/strings.rs#L8)), `gen_string_prim` in [strings.rs](clojure-codegen-src-strings_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/strings.rs#L19)), `(top level)` in [value.rs](clojure-codegen-src-value_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L5)), `prim_imm_result` in [value.rs](clojure-codegen-src-value_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L123))  

| Member | Description |
| --- | --- |
| `IndexOf` | `__cljn-str-index-of`: byte offset of a substring from an index, or nil. |
| `StartsWith` | `__cljn-str-starts-with?`. |
| `EndsWith` | `__cljn-str-ends-with?`. |
| `Replace` | `__cljn-str-replace`: replace every occurrence of a string. |
| `Upper` | `__cljn-str-upper`: ASCII upper case. |
| `Lower` | `__cljn-str-lower`: ASCII lower case. |
| `Trim` | `__cljn-str-trim`: trim ASCII whitespace by side mode (1, 2 or 3). |
| `Sub` | `__cljn-str-sub`: substring between two byte offsets (issue #229). |
| `Capitalize` | `__cljn-str-capitalize`: ASCII capitalization (issue #229). |

### `QueryOp`

**enum** · `pub` · [lines 581–607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L581-L607)

```rust
pub enum QueryOp
```

Runtime type queries and the `gensym` counter (issue #290).

**Used by** (13): `Prim` in [ast.rs](clojure-analyzer-src-ast_rs) ([L416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L416)), `(top level)` in [ast.rs](clojure-analyzer-src-ast_rs) ([L755](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L755)), `arity` in [ast.rs](clojure-analyzer-src-ast_rs) ([L759](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L759)), `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L62)), `prim_of` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L153)), `(top level)` in [queries.rs](clojure-analyzer-src-queries_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/queries.rs#L11)), `analyze_satisfies` in [queries.rs](clojure-analyzer-src-queries_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/queries.rs#L46)), `(top level)` in [constants.rs](clojure-codegen-src-constants_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L5)), `type_test_tags` in [constants.rs](clojure-codegen-src-constants_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L32)), `(top level)` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L18)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L35)), `(top level)` in [value.rs](clojure-codegen-src-value_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L5)) and 1 more  
**Exercised by tests** (3): `satisfies_lowers_the_protocol_method_id_and_value` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L22)), `type_test_tags_cover_exactly_the_inline_type_tests` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L48)), `persistent_vector_test_is_inline` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L434))  

| Member | Description |
| --- | --- |
| `FnP` | `(fn? |
| `SortedP` | `(sorted? |
| `SetP` | `(set? |
| `Satisfies` | `(satisfies? |
| `GensymNext` | `__cljn-gensym-next`: the next number of the program-wide gensym counter. |
| `TypeKey` | `__cljn-type-key`: the runtime dispatch key of a value, the record name keyword for records and a fixnum for built-in types (issue #313). |
| `ClassCode` | `__cljn-class-code`: the type key, but with distinct codes for hash and sorted maps and sorted sets, so `type` can name their JVM classes (#417). |
| `ClassIsa` | `__cljn-class-isa?`: whether one class name symbol is another or one of its JVM superclasses or interfaces (#417). |
| `Identical` | `(identical? |
| `PersistentVectorP` | `__cljn-persistent-vector?`: whether a value is a persistent vector, not a transient one; `reduce` dispatches on it once per call (#484). |

### `RefOp`

**enum** · `pub` · [lines 611–620](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L611-L620)

```rust
pub enum RefOp
```

Operations on the runtime's mutable references (issue #280).

**Used by** (7): `Prim` in [ast.rs](clojure-analyzer-src-ast_rs) ([L418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L418)), `(top level)` in [ast.rs](clojure-analyzer-src-ast_rs) ([L744](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L744)), `arity` in [ast.rs](clojure-analyzer-src-ast_rs) ([L748](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L748)), `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L62)), `prim_of` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L162)), `(top level)` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L18)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L47))  
**Calls** (1): [`Kind`](clojure-analyzer-src-comprehension_rs)  

| Member | Description |
| --- | --- |
| `New` | `__cljn-ref-new`: a fresh reference of a kind holding a value. |
| `Get` | `__cljn-ref-get`: the held value. |
| `Put` | `__cljn-ref-put`: store a kind and a value. |
| `Kind` | `__cljn-ref-kind`: the kind, or -1 for a non-reference. |

### `BuilderOp`

**enum** · `pub` · [lines 628–641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L628-L641)

```rust
pub enum BuilderOp
```

Operations on native string builders, `java.lang.StringBuilder` (#324).

Each is reachable only through its `__cljn-sb-*` primitive name, called by the
compiled core's host-interop functions, and maps to one entry of
`runtime/97_string_builder.c`.

**Used by** (7): `Prim` in [ast.rs](clojure-analyzer-src-ast_rs) ([L420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L420)), `(top level)` in [ast.rs](clojure-analyzer-src-ast_rs) ([L643](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L643)), `arity` in [ast.rs](clojure-analyzer-src-ast_rs) ([L647](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L647)), `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L61)), `prim_of` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L167)), `(top level)` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L18)), `gen_builder_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L94))  

| Member | Description |
| --- | --- |
| `New` | `__cljn-sb-new`: an empty builder with a logical capacity (fixnum >= 0). |
| `Append` | `__cljn-sb-append`: append a string's text; returns the builder. |
| `ToString` | `__cljn-sb-to-string`: a fresh string with the current content. |
| `Length` | `__cljn-sb-length`: the content length in UTF-16 units. |
| `Capacity` | `__cljn-sb-capacity`: the JVM logical capacity. |
| `BuilderP` | `__cljn-sb?`: whether a value is a builder. |

### `BuilderOp::arity`

**method** · `pub` · in `impl BuilderOp` · [lines 645–650](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L645-L650)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.

**Calls** (1): [`BuilderOp`](clojure-analyzer-src-ast_rs)  

### `HostObjectOp`

**enum** · `pub` · [lines 659–673](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L659-L673)

```rust
pub enum HostObjectOp
```

Operations on instances of registered host classes without their own runtime
type: the Throwable family and `java.lang.StackTraceElement` (#325).

Each is reachable only through its `__cljn-host-object*` primitive name, called
by the compiled core, and maps to one entry of `runtime/98_host_objects.c`.

**Used by** (11): `Prim` in [ast.rs](clojure-analyzer-src-ast_rs) ([L422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L422)), `(top level)` in [ast.rs](clojure-analyzer-src-ast_rs) ([L733](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L733)), `arity` in [ast.rs](clojure-analyzer-src-ast_rs) ([L737](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L737)), `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L61)), `prim_of` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L174)), `(top level)` in [constants.rs](clojure-codegen-src-constants_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L5)), `type_test_tags` in [constants.rs](clojure-codegen-src-constants_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/constants.rs#L33)), `(top level)` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L18)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L44)), `(top level)` in [value.rs](clojure-codegen-src-value_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L5)), `prim_imm_result` in [value.rs](clojure-codegen-src-value_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/value.rs#L126))  
**Exercised by tests** (2): `type_test_tags_cover_exactly_the_inline_type_tests` in [mod.rs](clojure-codegen-tests-unit-constants-mod_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/constants/mod.rs#L48)), `host_object_test_is_inline` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L458))  

| Member | Description |
| --- | --- |
| `New` | `__cljn-host-object`: a new instance of a class symbol with a vector of at most four slot values. |
| `Class` | `__cljn-host-object-class`: the class symbol of an instance, or nil. |
| `IsHost` | `__cljn-host-object?`: whether a value is a host object; an inline type test that `reduce` runs on every call (#484). |
| `Slot` | `__cljn-host-object-slot`: one slot of an instance, by index. |
| `Set` | `__cljn-host-object-set!`: store a slot of a mutable instance such as an `AtomicLong` (#326); returns the stored value. |

### `RegexOp`

**enum** · `pub` · [lines 680–694](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L680-L694)

```rust
pub enum RegexOp
```

The regular-expression engine of `runtime/99_regex_*.c` (ADR-0022, #371).

Each is reachable only through its `__cljn-regex-*` primitive name, called by
the compiled core, which builds `java.util.regex.Pattern` values on top.

**Used by** (7): `Prim` in [ast.rs](clojure-analyzer-src-ast_rs) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L424)), `(top level)` in [ast.rs](clojure-analyzer-src-ast_rs) ([L722](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L722)), `arity` in [ast.rs](clojure-analyzer-src-ast_rs) ([L726](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L726)), `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L62)), `prim_of` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L179)), `(top level)` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L18)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L56))  

| Member | Description |
| --- | --- |
| `Compile` | `__cljn-regex-compile`: the program bytes of a pattern string, or the Portuguese error message string when it is invalid or outside the dialect. |
| `Find` | `__cljn-regex-find`: the leftmost-first match of a program in a string from a byte offset, as nil or `[start end group0 group1 ...]` (byte offsets). |
| `Matches` | `__cljn-regex-matches`: a match of the whole string, in the same shape. |
| `Slice` | `__cljn-regex-slice`: the substring between two byte cursors (#372). |
| `Next` | `__cljn-regex-next`: the byte cursor after the code point at a cursor, or nil at the end (#372). |

### `PrintOp`

**enum** · `pub` · [lines 701–710](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L701-L710)

```rust
pub enum PrintOp
```

The native printer's link to the compiled-core `print-method` (#391).

Each is reachable only through its `__cljn-print-*` primitive name, called by
the compiled core when it defines `print-method`.

**Used by** (7): `Prim` in [ast.rs](clojure-analyzer-src-ast_rs) ([L426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L426)), `(top level)` in [ast.rs](clojure-analyzer-src-ast_rs) ([L712](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L712)), `arity` in [ast.rs](clojure-analyzer-src-ast_rs) ([L716](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L716)), `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L62)), `prim_of` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L184)), `(top level)` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L18)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L61))  

| Member | Description |
| --- | --- |
| `SetHook` | `__cljn-print-hook!`: installs the one-argument function that the printer calls for each record and host object, whose string result replaces the native form; returns nil. |
| `Native` | `__cljn-print-native`: writes the native form of a value to a writer, without the hook for that value itself (its elements still use it); returns nil. |

### `PrintOp::arity`

**method** · `pub` · in `impl PrintOp` · [lines 714–719](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L714-L719)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.

**Calls** (1): [`PrintOp`](clojure-analyzer-src-ast_rs)  

### `RegexOp::arity`

**method** · `pub` · in `impl RegexOp` · [lines 724–730](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L724-L730)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.

**Calls** (1): [`RegexOp`](clojure-analyzer-src-ast_rs)  

### `HostObjectOp::arity`

**method** · `pub` · in `impl HostObjectOp` · [lines 735–741](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L735-L741)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.

**Calls** (1): [`HostObjectOp`](clojure-analyzer-src-ast_rs)  

### `RefOp::arity`

**method** · `pub` · in `impl RefOp` · [lines 746–752](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L746-L752)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.

**Calls** (2): [`RefOp`](clojure-analyzer-src-ast_rs), [`Kind`](clojure-analyzer-src-comprehension_rs)  

### `QueryOp::arity`

**method** · `pub` · in `impl QueryOp` · [lines 757–768](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L757-L768)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.

**Calls** (1): [`QueryOp`](clojure-analyzer-src-ast_rs)  

### `StringOp::arity`

**method** · `pub` · in `impl StringOp` · [lines 773–779](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L773-L779)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.

**Calls** (1): [`StringOp`](clojure-analyzer-src-ast_rs)
