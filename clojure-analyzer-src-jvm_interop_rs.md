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

### `string`

**fn** · `pub(crate)` · [lines 56–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L56-L58)

```rust
pub(crate) fn string(text: &str, span: Span) -> SForm
```

A string literal at `span`.

### `bridge_call`

**fn** · `pub(crate)` · [lines 61–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L61-L69)

```rust
pub(crate) fn bridge_call(op: JvmOp, subject: SForm, payload: Vec<SForm>, span: Span) -> SForm
```

`(clojure.core/__cljn-jvm op subject [payload...])` at `span`.

### `member_payload`

**fn** · `pub(crate)` · [lines 72–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/jvm_interop.rs#L72-L76)

```rust
pub(crate) fn member_payload(name: &str, args: &[SForm], span: Span) -> Vec<SForm>
```

`[name args...]`: the payload of a call of member `name`.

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
