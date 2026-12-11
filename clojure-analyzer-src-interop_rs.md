# `src/compiler/clojure-analyzer/src/interop.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [interop.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs) · **Language:** Rust · **Lines:** 388 · **Functions:** 20 (20 documented)

## Overview

Java interop forms lowered through the host-class registry (ADR-0021, #323).

`resolve_call` tries this module only after primitives, locals and top-level
definitions, so a user function named `new` or `.` keeps its meaning. The
recognized operators are `(.method target args)`, `(. target method args)`,
`(. target (method args))`, `(.. target steps)`, `(Class. args)`,
`(new Class args)` and `(Class/member args)`. A registered member becomes a
call of its compiled-core function (see `host_classes::member_function`); an
unregistered class reports E0140 and an unregistered member E0141, in
Portuguese with the call's span. Operators that are not interop (a lowercase
qualifier such as an unknown namespace alias) are left to the caller's E0101.
`(.method ^Protocol target args)` naming a program protocol is a protocol
method call instead (see `crate::protocol_interop`, #393), and `(.field r)`
naming a program record field reads it (see `crate::record_fields`, #391).

## At a glance

- **Defines:** 1 enum, 16 fn, 4 method, 1 struct, 2 type
- **Used by:** [type_names.rs](clojure-analyzer-src-type_names_rs) (9), [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) (6), [analysis.rs](clojure-analyzer-src-analysis_rs) (5)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (24), [lib.rs](clojure-span-src-lib_rs) (20), [lib.rs](clojure-diagnostics-src-lib_rs) (16), [jvm_interop.rs](clojure-analyzer-src-jvm_interop_rs) (12), [host_classes.rs](clojure-analyzer-src-host_classes_rs) (9), [ast.rs](clojure-analyzer-src-ast_rs) (2), [protocol_interop.rs](clojure-analyzer-src-protocol_interop_rs) (1), [record_fields.rs](clojure-analyzer-src-record_fields_rs) (1), [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) (1), [type_names.rs](clojure-analyzer-src-type_names_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) (8), [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L23) | type | `ClassResolver` | Resolves a class name as written to its registered class: by fully qualified name, implicit `java.lang` short name, or the namespace's `:import`. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L27) | type | `JavaNamer` | Maps a class name as written to its fully qualified Java name, for the JVM bridge (#459). |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L31) | struct | `Resolvers` | Class resolution for interop lowering: the registry, and the Java namer when the build lowers unregistered interop through the JVM bridge. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L43) | enum | `Operator` | The interop shape of a call operator. |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L60) | fn | `looks_like_class` | Whether `name` looks like a Java class: its last dotted segment starts with an ASCII uppercase letter, unlike Clojure namespaces and aliases. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L66) | fn | `classify` | Classifies operator `ns/name` as an interop form, or `None`. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L83) | fn | `unsupported_class` | E0140: `class` is not in the registry. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L90) | fn | `unsupported_member` | E0141: `member` with `arity` arguments is not in the registry. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L100) | fn | `core_call` | `(clojure.core/<function> args...)` at `span`. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L109) | fn | `method_step` | The method name and arguments of a `.`/`..` step: `m` or `(m args)`. |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L121) | fn | `class_operand` | The class named by symbol form `form`, for `new`. |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L132) | fn | `static_target` | The class `target` names when it is a class-like symbol whose registered class has static `method` with `arity` arguments: `(. |
| [148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L148) | fn | `lower_instance` | Lowers `(.method target args)` given as `target` and `args`: a static call when `target` names a class with that static, else an instance call. |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L186) | fn | `lower_dot` | Lowers `(. |
| [196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L196) | fn | `lower_dot_dot` | Lowers `(.. |
| [209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L209) | fn | `quoted_class` | `(quote <name>)` at `span`: the class name symbol of a family constructor. |
| [217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L217) | fn | `lower_constructor` | Lowers a constructor call of `class` with `args`: to the class's own `__cljn-host-new-<Class>-<n>`, or for a constructor family to `__cljn-host-new-<family>-<n… |
| [247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L247) | fn | `lower_static` | Lowers a static call `class/member` with `args`. |
| [272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L272) | fn | `static_field_function` | The compiled-core function that returns static field `field` of `host`: `__cljn-host-<Class>-<field>`, called without arguments (#360). |
| [278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L278) | fn | `lower` | Rewrites the interop call `operator args` into a compiled-core call, resolving class names with `resolve`. |
| [304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L304) | method | `crate::analysis::Analyzer::java_class_name` | The fully qualified Java name of class `name` in the current namespace, for the JVM bridge (#459): `:import`ed, qualified or `java.lang`. |
| [310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L310) | method | `crate::analysis::Analyzer::host_class` | The registered class `name` denotes in the current namespace: by fully qualified name, implicit `java.lang` short name, or `:import` (#326). |
| [324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L324) | method | `crate::analysis::Analyzer::analyze_static_field` | Analyzes `class/field` in value position as a read of a registered static field (#360), or returns `None` when `class` is not a registered class with that fiel… |
| [358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L358) | method | `crate::analysis::Analyzer::analyze_interop` | Analyzes call `ns/name args` as an interop form, or returns `None` when the operator is not one. |

## Items

### `ClassResolver`

**type** · `pub(crate)` · [lines 23–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L23)

```rust
pub(crate) type ClassResolver<'r> = &'r dyn Fn(&str) -> Option<&'static HostClass>;
```

Resolves a class name as written to its registered class: by fully qualified
name, implicit `java.lang` short name, or the namespace's `:import`.

**Used by** (7): `(top level)` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/catch_clauses.rs#L24)), `catch_match` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/catch_clauses.rs#L162)), `catch_handler` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/catch_clauses.rs#L261)), `Resolvers` in [interop.rs](clojure-analyzer-src-interop_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L33)), `(top level)` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/type_names.rs#L20)), `class_value` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/type_names.rs#L235)), `instance_test` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/type_names.rs#L251))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `JavaNamer`

**type** · `pub(crate)` · [lines 27–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L27)

```rust
pub(crate) type JavaNamer<'r> = &'r dyn Fn(&str) -> String;
```

Maps a class name as written to its fully qualified Java name, for the JVM
bridge (#459).

**Used by** (5): `analyze_try` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L757](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L757)), `(top level)` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/catch_clauses.rs#L24)), `catch_handler` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/catch_clauses.rs#L262)), `Resolvers` in [interop.rs](clojure-analyzer-src-interop_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L35)), `analyze_interop` in [interop.rs](clojure-analyzer-src-interop_rs) ([L378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L378))  

### `Resolvers`

**struct** · `pub(crate)` · [lines 31–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L31-L36)

```rust
pub(crate) struct Resolvers<'r>
```

Class resolution for interop lowering: the registry, and the Java namer when
the build lowers unregistered interop through the JVM bridge.

**Used by** (8): `static_target` in [interop.rs](clojure-analyzer-src-interop_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L135)), `lower_instance` in [interop.rs](clojure-analyzer-src-interop_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L153)), `lower_dot` in [interop.rs](clojure-analyzer-src-interop_rs) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L186)), `lower_dot_dot` in [interop.rs](clojure-analyzer-src-interop_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L196)), `lower_constructor` in [interop.rs](clojure-analyzer-src-interop_rs) ([L221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L221)), `lower_static` in [interop.rs](clojure-analyzer-src-interop_rs) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L251)), `lower` in [interop.rs](clojure-analyzer-src-interop_rs) ([L282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L282)), `analyze_interop` in [interop.rs](clojure-analyzer-src-interop_rs) ([L376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L376))  
**Calls** (2): [`ClassResolver`](clojure-analyzer-src-interop_rs), [`JavaNamer`](clojure-analyzer-src-interop_rs)  
**Exercised by tests** (2): `lowered` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L18)), `bridge_lowers_unregistered_classes_and_guards_registered_members` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L211))  

| Member | Description |
| --- | --- |
| `host` | Registered classes (ADR-0021). |
| `java` | Present only under `build --jvm-interop` (see [`crate::jvm_interop`]). |

### `Operator`

**enum** · `pub(crate)` · [lines 43–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L43-L56)

```rust
pub(crate) enum Operator<'a>
```

The interop shape of a call operator.

**Used by** (3): `classify` in [interop.rs](clojure-analyzer-src-interop_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L66)), `lower` in [interop.rs](clojure-analyzer-src-interop_rs) ([L279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L279)), `analyze_interop` in [interop.rs](clojure-analyzer-src-interop_rs) ([L366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L366))  
**Exercised by tests** (1): `operators_are_classified_by_shape` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L31))  

| Member | Description |
| --- | --- |
| `Instance` | `(.method target args)`. |
| `Dot` | `(. |
| `DotDot` | `(.. |
| `Constructor` | `(Class. |
| `New` | `(new Class args)`. |
| `Static` | `(Class/member args)`. |

### `looks_like_class`

**fn** · `pub(crate)` · [lines 60–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L60-L63)

```rust
pub(crate) fn looks_like_class(name: &str) -> bool
```

Whether `name` looks like a Java class: its last dotted segment starts with an
ASCII uppercase letter, unlike Clojure namespaces and aliases.

**Used by** (5): `classify` in [interop.rs](clojure-analyzer-src-interop_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L68)), `static_target` in [interop.rs](clojure-analyzer-src-interop_rs) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L140)), `analyze_static_field` in [interop.rs](clojure-analyzer-src-interop_rs) ([L330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L330)), `analyze_class_value` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/type_names.rs#L293)), `analyze_instance` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/type_names.rs#L322))  

### `classify`

**fn** · `pub(crate)` · [lines 66–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L66-L80)

```rust
pub(crate) fn classify<'a>(ns: Option<&'a str>, name: &'a str) -> Option<Operator<'a>>
```

Classifies operator `ns/name` as an interop form, or `None`.

**Used by** (1): `analyze_interop` in [interop.rs](clojure-analyzer-src-interop_rs) ([L365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L365))  
**Calls** (3): [`Operator`](clojure-analyzer-src-interop_rs), [`looks_like_class`](clojure-analyzer-src-interop_rs), [`len`](clojure-span-src-lib_rs)  
**Exercised by tests** (3): `lowered` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L17)), `operators_are_classified_by_shape` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L30)), `bridge_lowers_unregistered_classes_and_guards_registered_members` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L224))  

### `unsupported_class`

**fn** · `pub(crate)` · [lines 83–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L83-L87)

```rust
pub(crate) fn unsupported_class(class: &str, span: Span) -> Diagnostic
```

E0140: `class` is not in the registry.

**Used by** (5): `catch_handler` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/catch_clauses.rs#L269)), `lower_constructor` in [interop.rs](clojure-analyzer-src-interop_rs) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L224)), `lower_static` in [interop.rs](clojure-analyzer-src-interop_rs) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L254)), `lower` in [interop.rs](clojure-analyzer-src-interop_rs) ([L294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L294)), `analyze_instance` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/type_names.rs#L343))  
**Calls** (5): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `unsupported_member`

**fn** · `pub(in ::interop)` · [lines 90–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L90-L97)

```rust
fn unsupported_member(member: &str, arity: usize, span: Span) -> Diagnostic
```

E0141: `member` with `arity` arguments is not in the registry.

**Used by** (6): `lower_instance` in [interop.rs](clojure-analyzer-src-interop_rs) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L169)), `lower_dot` in [interop.rs](clojure-analyzer-src-interop_rs) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L187)), `lower_dot_dot` in [interop.rs](clojure-analyzer-src-interop_rs) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L200)), `lower_constructor` in [interop.rs](clojure-analyzer-src-interop_rs) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L234)), `lower_static` in [interop.rs](clojure-analyzer-src-interop_rs) ([L260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L260)), `lower` in [interop.rs](clojure-analyzer-src-interop_rs) ([L287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L287))  
**Calls** (5): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `core_call`

**fn** · `pub(in ::interop)` · [lines 100–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L100-L106)

```rust
fn core_call(function: String, args: Vec<SForm>, span: Span) -> SForm
```

`(clojure.core/<function> args...)` at `span`.

**Used by** (4): `lower_instance` in [interop.rs](clojure-analyzer-src-interop_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L173)), `lower_constructor` in [interop.rs](clojure-analyzer-src-interop_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L238)), `lower_static` in [interop.rs](clojure-analyzer-src-interop_rs) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L267)), `analyze_static_field` in [interop.rs](clojure-analyzer-src-interop_rs) ([L345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L345))  
**Calls** (5): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `method_step`

**fn** · `pub(in ::interop)` · [lines 109–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L109-L118)

```rust
fn method_step(step: &SForm) -> Option<(&str, &[SForm])>
```

The method name and arguments of a `.`/`..` step: `m` or `(m args)`.

**Used by** (2): `lower_dot` in [interop.rs](clojure-analyzer-src-interop_rs) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L190)), `lower_dot_dot` in [interop.rs](clojure-analyzer-src-interop_rs) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L203))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `class_operand`

**fn** · `pub(in ::interop)` · [lines 121–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L121-L126)

```rust
fn class_operand(form: Option<&SForm>) -> Option<&str>
```

The class named by symbol form `form`, for `new`.

**Used by** (1): `lower` in [interop.rs](clojure-analyzer-src-interop_rs) ([L294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L294))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `static_target`

**fn** · `pub(in ::interop)` · [lines 132–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L132-L144)

```rust
fn static_target<'a>(
    target: &'a SForm,
    (method, arity): (&str, usize),
    resolve: &Resolvers<'_>,
) -> Option<&'a str>
```

The class `target` names when it is a class-like symbol whose registered
class has static `method` with `arity` arguments: `(. Thread currentThread)`
and `(.. Thread currentThread ...)` are static calls, as Clojure resolves a
class target before an instance call (#367).

**Used by** (1): `lower_instance` in [interop.rs](clojure-analyzer-src-interop_rs) ([L155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L155))  
**Calls** (6): [`Resolvers`](clojure-analyzer-src-interop_rs), [`looks_like_class`](clojure-analyzer-src-interop_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `lower_instance`

**fn** · `pub(in ::interop)` · [lines 148–183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L148-L183)

```rust
fn lower_instance(
    method: &str,
    target: &SForm,
    args: &[SForm],
    span: Span,
    resolve: &Resolvers<'_>,
) -> Result<SForm, Diagnostic>
```

Lowers `(.method target args)` given as `target` and `args`: a static call
when `target` names a class with that static, else an instance call.

**Used by** (3): `lower_dot` in [interop.rs](clojure-analyzer-src-interop_rs) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L192)), `lower_dot_dot` in [interop.rs](clojure-analyzer-src-interop_rs) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L204)), `lower` in [interop.rs](clojure-analyzer-src-interop_rs) ([L286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L286))  
**Calls** (15): [`has_instance_method`](clojure-analyzer-src-host_classes_rs), [`member_function`](clojure-analyzer-src-host_classes_rs), [`Resolvers`](clojure-analyzer-src-interop_rs), [`core_call`](clojure-analyzer-src-interop_rs), [`lower_static`](clojure-analyzer-src-interop_rs), [`static_target`](clojure-analyzer-src-interop_rs), [`unsupported_member`](clojure-analyzer-src-interop_rs), [`JvmOp`](clojure-analyzer-src-jvm_interop_rs), [`bridge_call`](clojure-analyzer-src-jvm_interop_rs), [`guarded_call`](clojure-analyzer-src-jvm_interop_rs), [`member_payload`](clojure-analyzer-src-jvm_interop_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `lower_dot`

**fn** · `pub(in ::interop)` · [lines 186–193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L186-L193)

```rust
fn lower_dot(args: &[SForm], span: Span, resolve: &Resolvers<'_>) -> Result<SForm, Diagnostic>
```

Lowers `(. target step...)`, where the method may be wrapped in a list.

**Used by** (1): `lower` in [interop.rs](clojure-analyzer-src-interop_rs) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L289))  
**Calls** (8): [`Resolvers`](clojure-analyzer-src-interop_rs), [`lower_instance`](clojure-analyzer-src-interop_rs), [`method_step`](clojure-analyzer-src-interop_rs), [`unsupported_member`](clojure-analyzer-src-interop_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `lower_dot_dot`

**fn** · `pub(in ::interop)` · [lines 196–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L196-L206)

```rust
fn lower_dot_dot(args: &[SForm], span: Span, resolve: &Resolvers<'_>) -> Result<SForm, Diagnostic>
```

Lowers `(.. target step...)` as nested `.` calls, left to right.

**Used by** (1): `lower` in [interop.rs](clojure-analyzer-src-interop_rs) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L290))  
**Calls** (8): [`Resolvers`](clojure-analyzer-src-interop_rs), [`lower_instance`](clojure-analyzer-src-interop_rs), [`method_step`](clojure-analyzer-src-interop_rs), [`unsupported_member`](clojure-analyzer-src-interop_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `quoted_class`

**fn** · `pub(in ::interop)` · [lines 209–212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L209-L212)

```rust
fn quoted_class(name: &str, span: Span) -> SForm
```

`(quote <name>)` at `span`: the class name symbol of a family constructor.

**Used by** (1): `lower_constructor` in [interop.rs](clojure-analyzer-src-interop_rs) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L241))  
**Calls** (7): [`quote`](clojure-analyzer-src-regex_dialect-grammar_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `lower_constructor`

**fn** · `pub(in ::interop)` · [lines 217–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L217-L244)

```rust
fn lower_constructor(
    class: &str,
    args: &[SForm],
    span: Span,
    resolve: &Resolvers<'_>,
) -> Result<SForm, Diagnostic>
```

Lowers a constructor call of `class` with `args`: to the class's own
`__cljn-host-new-<Class>-<n>`, or for a constructor family to
`__cljn-host-new-<family>-<n>` with the quoted class name first.

**Used by** (1): `lower` in [interop.rs](clojure-analyzer-src-interop_rs) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L291))  
**Calls** (12): [`short_name`](clojure-analyzer-src-host_classes_rs), [`Resolvers`](clojure-analyzer-src-interop_rs), [`core_call`](clojure-analyzer-src-interop_rs), [`quoted_class`](clojure-analyzer-src-interop_rs), [`unsupported_class`](clojure-analyzer-src-interop_rs), [`unsupported_member`](clojure-analyzer-src-interop_rs), [`JvmOp`](clojure-analyzer-src-jvm_interop_rs), [`bridge_call`](clojure-analyzer-src-jvm_interop_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `lower_static`

**fn** · `pub(in ::interop)` · [lines 247–268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L247-L268)

```rust
fn lower_static(
    (class, member): (&str, &str),
    args: &[SForm],
    span: Span,
    resolve: &Resolvers<'_>,
) -> Result<SForm, Diagnostic>
```

Lowers a static call `class/member` with `args`.

**Used by** (2): `lower_instance` in [interop.rs](clojure-analyzer-src-interop_rs) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L156)), `lower` in [interop.rs](clojure-analyzer-src-interop_rs) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L297))  
**Calls** (12): [`short_name`](clojure-analyzer-src-host_classes_rs), [`Resolvers`](clojure-analyzer-src-interop_rs), [`core_call`](clojure-analyzer-src-interop_rs), [`unsupported_class`](clojure-analyzer-src-interop_rs), [`unsupported_member`](clojure-analyzer-src-interop_rs), [`JvmOp`](clojure-analyzer-src-jvm_interop_rs), [`bridge_call`](clojure-analyzer-src-jvm_interop_rs), [`member_payload`](clojure-analyzer-src-jvm_interop_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `static_field_function`

**fn** · `pub(crate)` · [lines 272–274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L272-L274)

```rust
pub(crate) fn static_field_function(host: &HostClass, field: &str) -> String
```

The compiled-core function that returns static field `field` of `host`:
`__cljn-host-<Class>-<field>`, called without arguments (#360).

**Used by** (1): `analyze_static_field` in [interop.rs](clojure-analyzer-src-interop_rs) ([L345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L345))  
**Calls** (2): [`HostClass`](clojure-analyzer-src-host_classes_rs), [`short_name`](clojure-analyzer-src-host_classes_rs)  
**Exercised by tests** (1): `every_registered_member_has_a_compiled_core_function` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L59))  

### `lower`

**fn** · `pub(in ::interop)` · [lines 278–299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L278-L299)

```rust
fn lower(
    operator: Operator<'_>,
    args: &[SForm],
    span: Span,
    resolve: &Resolvers<'_>,
) -> Result<SForm, Diagnostic>
```

Rewrites the interop call `operator args` into a compiled-core call, resolving
class names with `resolve`.

**Used by** (1): `analyze_interop` in [interop.rs](clojure-analyzer-src-interop_rs) ([L380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L380))  
**Calls** (13): [`Operator`](clojure-analyzer-src-interop_rs), [`Resolvers`](clojure-analyzer-src-interop_rs), [`class_operand`](clojure-analyzer-src-interop_rs), [`lower_constructor`](clojure-analyzer-src-interop_rs), [`lower_dot`](clojure-analyzer-src-interop_rs), [`lower_dot_dot`](clojure-analyzer-src-interop_rs), [`lower_instance`](clojure-analyzer-src-interop_rs), [`lower_static`](clojure-analyzer-src-interop_rs), [`unsupported_class`](clojure-analyzer-src-interop_rs), [`unsupported_member`](clojure-analyzer-src-interop_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (2): `lowered` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L22)), `bridge_lowers_unregistered_classes_and_guards_registered_members` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L225))  

### `crate::analysis::Analyzer::java_class_name`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 304–306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L304-L306)

```rust
pub(crate) fn java_class_name(&self, name: &str) -> String
```

The fully qualified Java name of class `name` in the current namespace,
for the JVM bridge (#459): `:import`ed, qualified or `java.lang`.

**Used by** (4): `analyze_try` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L754)), `analyze_static_field` in [interop.rs](clojure-analyzer-src-interop_rs) ([L337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L337)), `analyze_interop` in [interop.rs](clojure-analyzer-src-interop_rs) ([L375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L375)), `analyze_instance` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/type_names.rs#L334))  
**Calls** (2): [`java_name`](clojure-analyzer-src-jvm_interop_rs), [`imported_name`](clojure-analyzer-src-type_names_rs)  

### `crate::analysis::Analyzer::host_class`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 310–315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L310-L315)

```rust
pub(crate) fn host_class(&self, name: &str) -> Option<&'static HostClass>
```

The registered class `name` denotes in the current namespace: by fully
qualified name, implicit `java.lang` short name, or `:import` (#326).

**Used by** (5): `analyze_try` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L761](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L761)), `analyze_static_field` in [interop.rs](clojure-analyzer-src-interop_rs) ([L333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L333)), `analyze_interop` in [interop.rs](clojure-analyzer-src-interop_rs) ([L374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L374)), `analyze_class_value` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/type_names.rs#L297)), `analyze_instance` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/type_names.rs#L326))  
**Calls** (2): [`HostClass`](clojure-analyzer-src-host_classes_rs), [`find_class`](clojure-analyzer-src-host_classes_rs)  

### `crate::analysis::Analyzer::analyze_static_field`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 324–347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L324-L347)

```rust
pub(crate) fn analyze_static_field(
    &mut self,
    class: &str,
    field: &str,
    span: Span,
) -> Option<Result<Ast, Diagnostic>>
```

Analyzes `class/field` in value position as a read of a registered static
field (#360), or returns `None` when `class` is not a registered class with
that field, leaving the caller's diagnostic.

#### Errors

Analysis errors of the lowered call.

**Used by** (1): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L230))  
**Calls** (10): [`Ast`](clojure-analyzer-src-ast_rs), [`core_call`](clojure-analyzer-src-interop_rs), [`host_class`](clojure-analyzer-src-interop_rs), [`java_class_name`](clojure-analyzer-src-interop_rs), [`looks_like_class`](clojure-analyzer-src-interop_rs), [`static_field_function`](clojure-analyzer-src-interop_rs), [`JvmOp`](clojure-analyzer-src-jvm_interop_rs), [`bridge_call`](clojure-analyzer-src-jvm_interop_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `crate::analysis::Analyzer::analyze_interop`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 358–382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L358-L382)

```rust
pub(crate) fn analyze_interop(
    &mut self,
    ns: Option<&str>,
    name: &str,
    args: &[SForm],
    span: Span,
) -> Option<Result<Ast, Diagnostic>>
```

Analyzes call `ns/name args` as an interop form, or returns `None` when
the operator is not one. `(.method ^Protocol target args)` is tried as a
protocol method call first (see `crate::protocol_interop`), then
`(.field r)` as a record field read (see `crate::record_fields`).

#### Errors

E0140 for an unregistered class, E0141 for an unregistered member or a
malformed `.`/`..` form, and errors of the lowered call's arguments.

**Used by** (1): `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L530))  
**Calls** (13): [`Ast`](clojure-analyzer-src-ast_rs), [`JavaNamer`](clojure-analyzer-src-interop_rs), [`Operator`](clojure-analyzer-src-interop_rs), [`Resolvers`](clojure-analyzer-src-interop_rs), [`classify`](clojure-analyzer-src-interop_rs), [`host_class`](clojure-analyzer-src-interop_rs), [`java_class_name`](clojure-analyzer-src-interop_rs), [`lower`](clojure-analyzer-src-interop_rs), [`analyze_protocol_interface_call`](clojure-analyzer-src-protocol_interop_rs), [`analyze_record_field_read`](clojure-analyzer-src-record_fields_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
