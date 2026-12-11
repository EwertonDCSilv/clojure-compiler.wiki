# `src/compiler/clojure-analyzer/src/jvm_interop.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [jvm_interop.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs) · **Language:** Rust · **Lines:** 132 · **Functions:** 5 (5 documented)

## Overview

Generic JVM-bridge lowering of Java interop (ADR-0024 amendment, #459).

Under `build --jvm-interop` (`crate::AnalyzeOptions::jvm_interop`, #459),
an interop form that the ADR-0021 registry cannot lower becomes one call of
the `__cljn-jvm` primitive instead of E0140/E0141:

`(__cljn-jvm opcode subject [payload...])`

| Opcode | Form | Subject | Payload |
| --- | --- | --- | --- |
| 0 | `(Foo. a)` | class name | arguments |
| 1 | `(.m x a)` | receiver | method name, arguments |
| 2 | `(Foo/m a)` | class name | method name, arguments |
| 3 | `Foo/F` | class name | field name |
| 4 | `(instance? Foo x)` | class name | value |
| 5 | handle test | value | (none) |
| 6 | `catch Foo` | class name | value; false for non-handles |

Opcodes 5 and 6 never start the JVM. A registered instance member keeps its
native dispatcher for native receivers and calls the bridge for a Java
handle (see `guarded_call`).

## At a glance

- **Defines:** 1 enum, 5 fn
- **Used by:** [interop.rs](clojure-analyzer-src-interop_rs) (13), [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) (3), [type_names.rs](clojure-analyzer-src-type_names_rs) (2)
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (9), [lib.rs](clojure-syntax-src-lib_rs) (8), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-jvm_interop-mod_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L28) | enum | `JvmOp` | The bridge operation of one lowered interop form. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L47) | fn | `java_name` | The fully qualified Java name of `name` as written, after `:import` resolution produced `imported`: unqualified names are `java.lang` classes. |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L56) | fn | `string` | A string literal at `span`. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L61) | fn | `bridge_call` | `(clojure.core/__cljn-jvm op subject [payload...])` at `span`. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L72) | fn | `member_payload` | `[name args...]`: the payload of a call of member `name`. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L82) | fn | `guarded_call` | Calls the registered dispatcher `native` for a native receiver and the bridge for a Java handle, evaluating the receiver and arguments once: |

## Items

### `JvmOp`

**enum** · `pub(crate)` · [lines 28–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L28-L43)

```rust
pub(crate) enum JvmOp
```

The bridge operation of one lowered interop form.

**Used by** (10): `(top level)` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L25)), `dispatch` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L200)), `(top level)` in [interop.rs](clojure-analyzer-src-interop_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L19)), `lower_instance` in [interop.rs](clojure-analyzer-src-interop_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L162)), `lower_constructor` in [interop.rs](clojure-analyzer-src-interop_rs) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L227)), `lower_static` in [interop.rs](clojure-analyzer-src-interop_rs) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L257)), `analyze_static_field` in [interop.rs](clojure-analyzer-src-interop_rs) ([L339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L339)), `bridge_call` in [jvm_interop.rs](clojure-analyzer-src-jvm_interop_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L61)), `guarded_call` in [jvm_interop.rs](clojure-analyzer-src-jvm_interop_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L98)), `analyze_instance` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L336))  
**Exercised by tests** (1): `bridge_call_carries_opcode_subject_and_payload_vector` in [mod.rs](clojure-analyzer-tests-unit-jvm_interop-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L22))  

| Member | Description |
| --- | --- |
| `New` | Constructor call. |
| `Call` | Instance method call. |
| `Static` | Static method call. |
| `Field` | Static field read. |
| `InstanceP` | `instance?` of a Java class. |
| `HandleP` | Whether a value is a Java handle; native, never starts the JVM. |
| `HandleInstanceP` | `instance?` restricted to Java handles, for `catch`. |

### `java_name`

**fn** · `pub(crate)` · [lines 47–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L47-L53)

```rust
pub(crate) fn java_name(imported: &str) -> String
```

The fully qualified Java name of `name` as written, after `:import`
resolution produced `imported`: unqualified names are `java.lang` classes.

**Used by** (1): `java_class_name` in [interop.rs](clojure-analyzer-src-interop_rs) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L305))  
**Exercised by tests** (1): `java_name_defaults_unqualified_classes_to_java_lang` in [mod.rs](clojure-analyzer-tests-unit-jvm_interop-mod_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L12))  

### `string`

**fn** · `pub(crate)` · [lines 56–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L56-L58)

```rust
pub(crate) fn string(text: &str, span: Span) -> SForm
```

A string literal at `span`.

**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `bridge_call`

**fn** · `pub(crate)` · [lines 61–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L61-L69)

```rust
pub(crate) fn bridge_call(op: JvmOp, subject: SForm, payload: Vec<SForm>, span: Span) -> SForm
```

`(clojure.core/__cljn-jvm op subject [payload...])` at `span`.

**Used by** (7): `dispatch` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L199)), `lower_instance` in [interop.rs](clojure-analyzer-src-interop_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L161)), `lower_constructor` in [interop.rs](clojure-analyzer-src-interop_rs) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L226)), `lower_static` in [interop.rs](clojure-analyzer-src-interop_rs) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L257)), `analyze_static_field` in [interop.rs](clojure-analyzer-src-interop_rs) ([L339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L339)), `guarded_call` in [jvm_interop.rs](clojure-analyzer-src-jvm_interop_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L98)), `analyze_instance` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L335))  
**Calls** (6): [`JvmOp`](clojure-analyzer-src-jvm_interop_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `bridge_call_carries_opcode_subject_and_payload_vector` in [mod.rs](clojure-analyzer-tests-unit-jvm_interop-mod_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L21))  

### `member_payload`

**fn** · `pub(crate)` · [lines 72–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L72-L76)

```rust
pub(crate) fn member_payload(name: &str, args: &[SForm], span: Span) -> Vec<SForm>
```

`[name args...]`: the payload of a call of member `name`.

**Used by** (3): `lower_instance` in [interop.rs](clojure-analyzer-src-interop_rs) ([L160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L160)), `lower_static` in [interop.rs](clojure-analyzer-src-interop_rs) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L256)), `guarded_call` in [jvm_interop.rs](clojure-analyzer-src-jvm_interop_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L102))  
**Calls** (2): [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `guarded_call`

**fn** · `pub(crate)` · [lines 82–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L82-L127)

```rust
pub(crate) fn guarded_call(
    (method, native): (&str, SForm),
    target: &SForm,
    args: &[SForm],
    span: Span,
) -> SForm
```

Calls the registered dispatcher `native` for a native receiver and the
bridge for a Java handle, evaluating the receiver and arguments once:

`(let* [r target a0 arg0 ...] (if (handle? r) (bridge r m a0...) (native r a0...)))`

**Used by** (1): `lower_instance` in [interop.rs](clojure-analyzer-src-interop_rs) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L175))  
**Calls** (10): [`JvmOp`](clojure-analyzer-src-jvm_interop_rs), [`bridge_call`](clojure-analyzer-src-jvm_interop_rs), [`member_payload`](clojure-analyzer-src-jvm_interop_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `guarded_call_evaluates_receiver_and_arguments_once` in [mod.rs](clojure-analyzer-tests-unit-jvm_interop-mod_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L45))
