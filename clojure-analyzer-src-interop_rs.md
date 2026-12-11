# `src/compiler/clojure-analyzer/src/interop.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [interop.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs) · **Language:** Rust · **Lines:** 388 · **Functions:** 20 (20 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L23) | type | `ClassResolver` | Resolves a class name as written to its registered class: by fully qualified name, implicit `java.lang` short name, or the namespace's `:import`. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L27) | type | `JavaNamer` | Maps a class name as written to its fully qualified Java name, for the JVM bridge (#459). |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L31) | struct | `Resolvers` | Class resolution for interop lowering: the registry, and the Java namer when the build lowers unregistered interop through the JVM bridge. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L43) | enum | `Operator` | The interop shape of a call operator. |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L60) | fn | `looks_like_class` | Whether `name` looks like a Java class: its last dotted segment starts with an ASCII uppercase letter, unlike Clojure namespaces and aliases. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L66) | fn | `classify` | Classifies operator `ns/name` as an interop form, or `None`. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L83) | fn | `unsupported_class` | E0140: `class` is not in the registry. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L90) | fn | `unsupported_member` | E0141: `member` with `arity` arguments is not in the registry. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L100) | fn | `core_call` | `(clojure.core/<function> args...)` at `span`. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L109) | fn | `method_step` | The method name and arguments of a `.`/`..` step: `m` or `(m args)`. |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L121) | fn | `class_operand` | The class named by symbol form `form`, for `new`. |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L132) | fn | `static_target` | The class `target` names when it is a class-like symbol whose registered class has static `method` with `arity` arguments: `(. |
| [148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L148) | fn | `lower_instance` | Lowers `(.method target args)` given as `target` and `args`: a static call when `target` names a class with that static, else an instance call. |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L186) | fn | `lower_dot` | Lowers `(. |
| [196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L196) | fn | `lower_dot_dot` | Lowers `(.. |
| [209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L209) | fn | `quoted_class` | `(quote <name>)` at `span`: the class name symbol of a family constructor. |
| [217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L217) | fn | `lower_constructor` | Lowers a constructor call of `class` with `args`: to the class's own `__cljn-host-new-<Class>-<n>`, or for a constructor family to `__cljn-host-new-<family>-<n… |
| [247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L247) | fn | `lower_static` | Lowers a static call `class/member` with `args`. |
| [272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L272) | fn | `static_field_function` | The compiled-core function that returns static field `field` of `host`: `__cljn-host-<Class>-<field>`, called without arguments (#360). |
| [278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L278) | fn | `lower` | Rewrites the interop call `operator args` into a compiled-core call, resolving class names with `resolve`. |
| [304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L304) | method | `crate::analysis::Analyzer::java_class_name` | The fully qualified Java name of class `name` in the current namespace, for the JVM bridge (#459): `:import`ed, qualified or `java.lang`. |
| [310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L310) | method | `crate::analysis::Analyzer::host_class` | The registered class `name` denotes in the current namespace: by fully qualified name, implicit `java.lang` short name, or `:import` (#326). |
| [324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L324) | method | `crate::analysis::Analyzer::analyze_static_field` | Analyzes `class/field` in value position as a read of a registered static field (#360), or returns `None` when `class` is not a registered class with that fiel… |
| [358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L358) | method | `crate::analysis::Analyzer::analyze_interop` | Analyzes call `ns/name args` as an interop form, or returns `None` when the operator is not one. |

## Items

### `ClassResolver`

**type** · `pub(crate)` · [lines 23–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L23)

```rust
pub(crate) type ClassResolver<'r> = &'r dyn Fn(&str) -> Option<&'static HostClass>;
```

Resolves a class name as written to its registered class: by fully qualified
name, implicit `java.lang` short name, or the namespace's `:import`.

### `JavaNamer`

**type** · `pub(crate)` · [lines 27–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L27)

```rust
pub(crate) type JavaNamer<'r> = &'r dyn Fn(&str) -> String;
```

Maps a class name as written to its fully qualified Java name, for the JVM
bridge (#459).

### `Resolvers`

**struct** · `pub(crate)` · [lines 31–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L31-L36)

```rust
pub(crate) struct Resolvers<'r>
```

Class resolution for interop lowering: the registry, and the Java namer when
the build lowers unregistered interop through the JVM bridge.

| Member | Description |
| --- | --- |
| `host` | Registered classes (ADR-0021). |
| `java` | Present only under `build --jvm-interop` (see [`crate::jvm_interop`]). |

### `Operator`

**enum** · `pub(crate)` · [lines 43–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L43-L56)

```rust
pub(crate) enum Operator<'a>
```

The interop shape of a call operator.

| Member | Description |
| --- | --- |
| `Instance` | `(.method target args)`. |
| `Dot` | `(. |
| `DotDot` | `(.. |
| `Constructor` | `(Class. |
| `New` | `(new Class args)`. |
| `Static` | `(Class/member args)`. |

### `looks_like_class`

**fn** · `pub(crate)` · [lines 60–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L60-L63)

```rust
pub(crate) fn looks_like_class(name: &str) -> bool
```

Whether `name` looks like a Java class: its last dotted segment starts with an
ASCII uppercase letter, unlike Clojure namespaces and aliases.

### `classify`

**fn** · `pub(crate)` · [lines 66–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L66-L80)

```rust
pub(crate) fn classify<'a>(ns: Option<&'a str>, name: &'a str) -> Option<Operator<'a>>
```

Classifies operator `ns/name` as an interop form, or `None`.

### `unsupported_class`

**fn** · `pub(crate)` · [lines 83–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L83-L87)

```rust
pub(crate) fn unsupported_class(class: &str, span: Span) -> Diagnostic
```

E0140: `class` is not in the registry.

### `unsupported_member`

**fn** · `pub(in ::interop)` · [lines 90–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L90-L97)

```rust
fn unsupported_member(member: &str, arity: usize, span: Span) -> Diagnostic
```

E0141: `member` with `arity` arguments is not in the registry.

### `core_call`

**fn** · `pub(in ::interop)` · [lines 100–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L100-L106)

```rust
fn core_call(function: String, args: Vec<SForm>, span: Span) -> SForm
```

`(clojure.core/<function> args...)` at `span`.

### `method_step`

**fn** · `pub(in ::interop)` · [lines 109–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L109-L118)

```rust
fn method_step(step: &SForm) -> Option<(&str, &[SForm])>
```

The method name and arguments of a `.`/`..` step: `m` or `(m args)`.

### `class_operand`

**fn** · `pub(in ::interop)` · [lines 121–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L121-L126)

```rust
fn class_operand(form: Option<&SForm>) -> Option<&str>
```

The class named by symbol form `form`, for `new`.

### `static_target`

**fn** · `pub(in ::interop)` · [lines 132–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L132-L144)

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

### `lower_instance`

**fn** · `pub(in ::interop)` · [lines 148–183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L148-L183)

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

### `lower_dot`

**fn** · `pub(in ::interop)` · [lines 186–193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L186-L193)

```rust
fn lower_dot(args: &[SForm], span: Span, resolve: &Resolvers<'_>) -> Result<SForm, Diagnostic>
```

Lowers `(. target step...)`, where the method may be wrapped in a list.

### `lower_dot_dot`

**fn** · `pub(in ::interop)` · [lines 196–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L196-L206)

```rust
fn lower_dot_dot(args: &[SForm], span: Span, resolve: &Resolvers<'_>) -> Result<SForm, Diagnostic>
```

Lowers `(.. target step...)` as nested `.` calls, left to right.

### `quoted_class`

**fn** · `pub(in ::interop)` · [lines 209–212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L209-L212)

```rust
fn quoted_class(name: &str, span: Span) -> SForm
```

`(quote <name>)` at `span`: the class name symbol of a family constructor.

### `lower_constructor`

**fn** · `pub(in ::interop)` · [lines 217–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L217-L244)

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

### `lower_static`

**fn** · `pub(in ::interop)` · [lines 247–268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L247-L268)

```rust
fn lower_static(
    (class, member): (&str, &str),
    args: &[SForm],
    span: Span,
    resolve: &Resolvers<'_>,
) -> Result<SForm, Diagnostic>
```

Lowers a static call `class/member` with `args`.

### `static_field_function`

**fn** · `pub(crate)` · [lines 272–274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L272-L274)

```rust
pub(crate) fn static_field_function(host: &HostClass, field: &str) -> String
```

The compiled-core function that returns static field `field` of `host`:
`__cljn-host-<Class>-<field>`, called without arguments (#360).

### `lower`

**fn** · `pub(in ::interop)` · [lines 278–299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L278-L299)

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

### `crate::analysis::Analyzer::java_class_name`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 304–306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L304-L306)

```rust
pub(crate) fn java_class_name(&self, name: &str) -> String
```

The fully qualified Java name of class `name` in the current namespace,
for the JVM bridge (#459): `:import`ed, qualified or `java.lang`.

### `crate::analysis::Analyzer::host_class`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 310–315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L310-L315)

```rust
pub(crate) fn host_class(&self, name: &str) -> Option<&'static HostClass>
```

The registered class `name` denotes in the current namespace: by fully
qualified name, implicit `java.lang` short name, or `:import` (#326).

### `crate::analysis::Analyzer::analyze_static_field`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 324–347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L324-L347)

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

### `crate::analysis::Analyzer::analyze_interop`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 358–382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L358-L382)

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
