# `src/compiler/clojure-analyzer/src/host_classes.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [host_classes.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs) · **Language:** Rust · **Lines:** 590 · **Functions:** 11 (11 documented)

## Overview

The closed registry of basic JDK classes compiled natively (ADR-0021, #323).

Each entry lists a class by fully qualified name with the constructors, static
members and instance methods that native code provides, by name and argument
count (the receiver of an instance method is not counted). The registry is
data only: `interop` lowers a registered member to a call of the compiled-core
function named by `member_function`, which dispatches on the runtime type of
its receiver. Anything absent is rejected at build time (E0140/E0141). The
registry grows only through the delivery slices of epic #248; there is no
reflection and no class loading.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L14) | struct | `HostClass` | One supported host class. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L35) | method | `HostClass::short_name` | The class name without its package, e.g. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L41) | method | `HostClass::implicitly_imported` | Whether the short name resolves without `:import`, as for `java.lang` and Clojure's other default imports. |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L52) | const | `DEFAULT_IMPORTS` | Classes outside `java.lang` that every Clojure namespace imports by default (`clojure.lang.RT/DEFAULT_IMPORTS`). |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L56) | const | `STRING` | `java.lang.String`: UTF-16 indexed members over native strings (ADR-0021 §5). |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L94) | const | `STRING_BUILDER` | `java.lang.StringBuilder`: a mutable native buffer with UTF-16 lengths and the JVM capacity rule (ADR-0021, #324). |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L111) | fn | `throwable_class` | A class of the Throwable family (#325): constructors `()`, `(message)` or `(cause)`, and `(message cause)`; the members are inherited from `Throwable`. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L126) | const | `THROWABLE` | `java.lang.Throwable`, the root of the exception hierarchy over native host objects holding a message, a cause and, for `ExceptionInfo`, data (#325). |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L137) | const | `ARITHMETIC_EXCEPTION` | `java.lang.ArithmeticException`: only `()` and `(message)`, as on the JVM. |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L147) | const | `EXCEPTION_INFO` | `clojure.lang.ExceptionInfo`, the class of `ex-info`: `(message data)` and `(message data cause)`, and `getData`. |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L159) | const | `STACK_TRACE_ELEMENT` | `java.lang.StackTraceElement`: `(class method file line)` and its readers (#325); values are constructed by library code, never by native frames. |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L176) | const | `NUMBER_FORMAT_EXCEPTION` | `java.lang.NumberFormatException`, thrown by `Integer/parseInt` and `Long/parseLong` (#326): `()` and `(message)`, as on the JVM. |
| [185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L185) | fn | `static_class` | A class registered only for static members (#326). |
| [200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L200) | const | `INTEGER` | `java.lang.Integer`: decimal and radix parsing and the `byteValue` truncation of ring.util.codec (#452). |
| [212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L212) | const | `MAP_ENTRY` | `clojure.lang.MapEntry`: `(MapEntry. |
| [224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L224) | const | `ATOMIC_LONG` | `java.util.concurrent.atomic.AtomicLong`: a mutable native box with the single-threaded runtime's semantics (#326); needs `:import` or its full name. |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L245) | const | `OBJECT` | `java.lang.Object`: `getClass` on any receiver (#358), the class name that `class` returns. |
| [257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L257) | const | `CLASS` | `java.lang.Class` (#358): native class values are the fully qualified class name symbols that `class` and `type` return, so these members read the name. |
| [270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L270) | const | `REFLECT_METHOD` | `java.lang.reflect.Method` (#367): `getMethod` and `invoke` compile so that `io.pedestal.log/maybe-init-java-util-log` builds, but there is no native reflectio… |
| [282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L282) | const | `CLASS_LOADER` | `java.lang.ClassLoader` (#367): the thread's context class loader, which can load no class natively. |
| [294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L294) | const | `THREAD` | `java.lang.Thread` (#358): the single-threaded runtime's one thread, named `main`; its stack trace is empty, as native frames are not reported. |
| [311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L311) | const | `COMPILER` | `clojure.lang.Compiler`, for its `CHAR_MAP` field: the character → munged name text table of Clojure 1.12.5 that libraries invert to demangle class names (#360… |
| [323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L323) | const | `PERSISTENT_QUEUE` | `clojure.lang.PersistentQueue`, for its `EMPTY` field (#363): a FIFO queue that `conj`, `peek`, `pop` and the sequence functions accept. |
| [335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L335) | const | `VAR` | `clojure.lang.Var` (#366): the object `(var x)` interns for a top-level definition; `deref` reads its current value. |
| [347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L347) | const | `SLF4J_LOGGER` | `org.slf4j.Logger` (#367): the native slf4j provider's logger, which mirrors the pinned reference provider slf4j-simple 2.0.17 (see the compiled core). |
| [375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L375) | const | `SLF4J_MDC_ADAPTER` | `org.slf4j.spi.MDCAdapter` (#367): the no-op adapter of slf4j-simple. |
| [397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L397) | const | `WRITER` | `java.util.regex.Pattern` (ADR-0022 §6, #372): compiled regular expressions of the native engine; `compile` takes no flags. |
| [407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L407) | const | `PATTERN` | *undocumented* |
| [418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L418) | fn | `marker_class` | A class or interface with no members of its own, below `superclass`. |
| [433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L433) | const | `ASYNC_WRITE_PORT` | The `core.async` channel and port interfaces (ADR-0023, #369). |
| [434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L434) | const | `ASYNC_READ_PORT` | *undocumented* |
| [435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L435) | const | `ASYNC_CHANNEL` | *undocumented* |
| [439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L439) | const | `REGISTRY` | Every registered class outside `java.io`, `java.nio` and the `java.util` codec classes; see `registry`. |
| [530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L530) | fn | `registry` | Every registered class: `REGISTRY`, the `java.io` stream views (#413), the `java.nio` buffers, channels and charsets (#422, #452) and the `java.util` codec cla… |
| [540](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L540) | fn | `find_class` | The registered class named `name`, by fully qualified name or, for implicitly imported packages, by short name. |
| [548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L548) | fn | `has_instance_method` | Whether some registered class defines instance method `method` with `arity` arguments; dispatch among those classes happens at run time. |
| [554](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L554) | fn | `inherits_from` | Whether registered class `class` is `ancestor` or inherits from it, both by fully qualified name. |
| [567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L567) | fn | `subclasses_of` | The fully qualified names of the registered classes that are `class` or inherit from it, in registry order: the classes a `catch` of `class` matches. |
| [576](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L576) | fn | `member_function` | The compiled-core function implementing a registered member: instance methods are `__cljn-host-<method>-<arity>`, shared by every class that defines them. |

## Items

### `HostClass`

**struct** · `pub(crate)` · [lines 14–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L14-L31)

```rust
pub(crate) struct HostClass
```

One supported host class.

| Member | Description |
| --- | --- |
| `name` | Fully qualified class name, e.g. |
| `constructors` | Supported constructor argument counts. |
| `statics` | Supported static members as `(name, argument count)`. |
| `fields` | Supported static fields, read as `Class/FIELD` in value position (#360). |
| `methods` | Supported instance methods as `(name, argument count without the receiver)`. |
| `superclass` | The registered superclass by fully qualified name, or `None` for a root. |
| `constructor_family` | Constructor family shared by several classes: `Some(family)` lowers `(Class. |

### `HostClass::short_name`

**method** · `pub(crate)` · in `impl HostClass` · [lines 35–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L35-L37)

```rust
pub(crate) fn short_name(&self) -> &'static str
```

The class name without its package, e.g. `String`.

### `HostClass::implicitly_imported`

**method** · `pub(in ::host_classes)` · in `impl HostClass` · [lines 41–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L41-L47)

```rust
fn implicitly_imported(&self) -> bool
```

Whether the short name resolves without `:import`, as for `java.lang` and
Clojure's other default imports.

### `DEFAULT_IMPORTS`

**const** · `pub(in ::host_classes)` · [lines 52–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L52)

```rust
const DEFAULT_IMPORTS: &[&str]
```

Classes outside `java.lang` that every Clojure namespace imports by default
(`clojure.lang.RT/DEFAULT_IMPORTS`).

### `STRING`

**const** · `pub(in ::host_classes)` · [lines 56–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L56-L89)

```rust
const STRING: HostClass
```

`java.lang.String`: UTF-16 indexed members over native strings (ADR-0021 §5).
`(String. bytes)` and `(String. bytes charset)` decode UTF-8 (#452).

### `STRING_BUILDER`

**const** · `pub(in ::host_classes)` · [lines 94–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L94-L107)

```rust
const STRING_BUILDER: HostClass
```

`java.lang.StringBuilder`: a mutable native buffer with UTF-16 lengths and the
JVM capacity rule (ADR-0021, #324). `(StringBuilder. x)` takes a capacity or an
initial string.

### `throwable_class`

**fn** · `pub(in ::host_classes)` · [lines 111–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L111-L121)

```rust
const fn throwable_class(name: &'static str, superclass: &'static str) -> HostClass
```

A class of the Throwable family (#325): constructors `()`, `(message)` or
`(cause)`, and `(message cause)`; the members are inherited from `Throwable`.

### `THROWABLE`

**const** · `pub(in ::host_classes)` · [lines 126–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L126-L134)

```rust
const THROWABLE: HostClass
```

`java.lang.Throwable`, the root of the exception hierarchy over native host
objects holding a message, a cause and, for `ExceptionInfo`, data (#325).
`getStackTrace` is empty: native frames are not reported.

### `ARITHMETIC_EXCEPTION`

**const** · `pub(in ::host_classes)` · [lines 137–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L137-L143)

```rust
const ARITHMETIC_EXCEPTION: HostClass
```

`java.lang.ArithmeticException`: only `()` and `(message)`, as on the JVM.

### `EXCEPTION_INFO`

**const** · `pub(in ::host_classes)` · [lines 147–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L147-L155)

```rust
const EXCEPTION_INFO: HostClass
```

`clojure.lang.ExceptionInfo`, the class of `ex-info`: `(message data)` and
`(message data cause)`, and `getData`.

### `STACK_TRACE_ELEMENT`

**const** · `pub(in ::host_classes)` · [lines 159–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L159-L172)

```rust
const STACK_TRACE_ELEMENT: HostClass
```

`java.lang.StackTraceElement`: `(class method file line)` and its readers
(#325); values are constructed by library code, never by native frames.

### `NUMBER_FORMAT_EXCEPTION`

**const** · `pub(in ::host_classes)` · [lines 176–182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L176-L182)

```rust
const NUMBER_FORMAT_EXCEPTION: HostClass
```

`java.lang.NumberFormatException`, thrown by `Integer/parseInt` and
`Long/parseLong` (#326): `()` and `(message)`, as on the JVM.

### `static_class`

**fn** · `pub(in ::host_classes)` · [lines 185–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L185-L195)

```rust
const fn static_class(name: &'static str, statics: &'static [(&'static str, usize)]) -> HostClass
```

A class registered only for static members (#326).

### `INTEGER`

**const** · `pub(in ::host_classes)` · [lines 200–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L200-L208)

```rust
const INTEGER: HostClass
```

`java.lang.Integer`: decimal and radix parsing and the `byteValue`
truncation of ring.util.codec (#452). Integers are fixnums, so `byteValue`
applies to every native integer.

### `MAP_ENTRY`

**const** · `pub(in ::host_classes)` · [lines 212–220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L212-L220)

```rust
const MAP_ENTRY: HostClass
```

`clojure.lang.MapEntry`: `(MapEntry. k v)` is the native `[k v]` entry
vector (RUNTIME_SPEC), so `key` and `val` apply (#453).

### `ATOMIC_LONG`

**const** · `pub(in ::host_classes)` · [lines 224–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L224-L241)

```rust
const ATOMIC_LONG: HostClass
```

`java.util.concurrent.atomic.AtomicLong`: a mutable native box with the
single-threaded runtime's semantics (#326); needs `:import` or its full name.

### `OBJECT`

**const** · `pub(in ::host_classes)` · [lines 245–253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L245-L253)

```rust
const OBJECT: HostClass
```

`java.lang.Object`: `getClass` on any receiver (#358), the class name that
`class` returns.

### `CLASS`

**const** · `pub(in ::host_classes)` · [lines 257–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L257-L265)

```rust
const CLASS: HostClass
```

`java.lang.Class` (#358): native class values are the fully qualified class
name symbols that `class` and `type` return, so these members read the name.

### `REFLECT_METHOD`

**const** · `pub(in ::host_classes)` · [lines 270–278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L270-L278)

```rust
const REFLECT_METHOD: HostClass
```

`java.lang.reflect.Method` (#367): `getMethod` and `invoke` compile so that
`io.pedestal.log/maybe-init-java-util-log` builds, but there is no native
reflection: both throw `:unsupported-host-call`.

### `CLASS_LOADER`

**const** · `pub(in ::host_classes)` · [lines 282–290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L282-L290)

```rust
const CLASS_LOADER: HostClass
```

`java.lang.ClassLoader` (#367): the thread's context class loader, which can
load no class natively.

### `THREAD`

**const** · `pub(in ::host_classes)` · [lines 294–306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L294-L306)

```rust
const THREAD: HostClass
```

`java.lang.Thread` (#358): the single-threaded runtime's one thread, named
`main`; its stack trace is empty, as native frames are not reported.

### `COMPILER`

**const** · `pub(in ::host_classes)` · [lines 311–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L311-L319)

```rust
const COMPILER: HostClass
```

`clojure.lang.Compiler`, for its `CHAR_MAP` field: the character → munged
name text table of Clojure 1.12.5 that libraries invert to demangle class
names (#360).

### `PERSISTENT_QUEUE`

**const** · `pub(in ::host_classes)` · [lines 323–331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L323-L331)

```rust
const PERSISTENT_QUEUE: HostClass
```

`clojure.lang.PersistentQueue`, for its `EMPTY` field (#363): a FIFO queue
that `conj`, `peek`, `pop` and the sequence functions accept.

### `VAR`

**const** · `pub(in ::host_classes)` · [lines 335–343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L335-L343)

```rust
const VAR: HostClass
```

`clojure.lang.Var` (#366): the object `(var x)` interns for a top-level
definition; `deref` reads its current value.

### `SLF4J_LOGGER`

**const** · `pub(in ::host_classes)` · [lines 347–372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L347-L372)

```rust
const SLF4J_LOGGER: HostClass
```

`org.slf4j.Logger` (#367): the native slf4j provider's logger, which mirrors
the pinned reference provider slf4j-simple 2.0.17 (see the compiled core).

### `SLF4J_MDC_ADAPTER`

**const** · `pub(in ::host_classes)` · [lines 375–390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L375-L390)

```rust
const SLF4J_MDC_ADAPTER: HostClass
```

`org.slf4j.spi.MDCAdapter` (#367): the no-op adapter of slf4j-simple.

### `WRITER`

**const** · `pub(in ::host_classes)` · [lines 397–405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L397-L405)

```rust
const WRITER: HostClass
```

`java.util.regex.Pattern` (ADR-0022 §6, #372): compiled regular expressions
of the native engine; `compile` takes no flags.
`java.io.Writer` (#391): the native writers (`*out*`, `*err*`, string and
file writers) as received by `print-method`, with `.write`, `.flush` and
`.close` (#413).

### `PATTERN`

**const** · `pub(in ::host_classes)` · [lines 407–415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L407-L415)

```rust
const PATTERN: HostClass
```

*undocumented.*

### `marker_class`

**fn** · `pub(in ::host_classes)` · [lines 418–428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L418-L428)

```rust
const fn marker_class(name: &'static str, superclass: Option<&'static str>) -> HostClass
```

A class or interface with no members of its own, below `superclass`.

### `ASYNC_WRITE_PORT`

**const** · `pub(in ::host_classes)` · [lines 433–433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L433)

```rust
const ASYNC_WRITE_PORT: &str
```

The `core.async` channel and port interfaces (ADR-0023, #369). Channels are
the only instances, so the interfaces form one chain, channel → `ReadPort` →
`WritePort`, which makes `instance?` true for both, as on the JVM.

### `ASYNC_READ_PORT`

**const** · `pub(in ::host_classes)` · [lines 434–434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L434)

```rust
const ASYNC_READ_PORT: &str
```

*undocumented.*

### `ASYNC_CHANNEL`

**const** · `pub(in ::host_classes)` · [lines 435–435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L435)

```rust
const ASYNC_CHANNEL: &str
```

*undocumented.*

### `REGISTRY`

**const** · `pub(crate)` · [lines 439–525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L439-L525)

```rust
pub(crate) const REGISTRY: &[HostClass]
```

Every registered class outside `java.io`, `java.nio` and the `java.util`
codec classes; see `registry`.

### `registry`

**fn** · `pub(crate)` · [lines 530–536](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L530-L536)

```rust
pub(crate) fn registry() -> impl Iterator<Item = &'static HostClass>
```

Every registered class: `REGISTRY`, the `java.io` stream views (#413),
the `java.nio` buffers, channels and charsets (#422, #452) and the
`java.util` codec classes (#452, #453).

### `find_class`

**fn** · `pub(crate)` · [lines 540–544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L540-L544)

```rust
pub(crate) fn find_class(name: &str) -> Option<&'static HostClass>
```

The registered class named `name`, by fully qualified name or, for implicitly
imported packages, by short name.

### `has_instance_method`

**fn** · `pub(crate)` · [lines 548–550](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L548-L550)

```rust
pub(crate) fn has_instance_method(method: &str, arity: usize) -> bool
```

Whether some registered class defines instance method `method` with `arity`
arguments; dispatch among those classes happens at run time.

### `inherits_from`

**fn** · `pub(in ::host_classes)` · [lines 554–563](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L554-L563)

```rust
fn inherits_from(class: &HostClass, ancestor: &str) -> bool
```

Whether registered class `class` is `ancestor` or inherits from it, both by
fully qualified name.

### `subclasses_of`

**fn** · `pub(crate)` · [lines 567–572](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L567-L572)

```rust
pub(crate) fn subclasses_of(class: &HostClass) -> Vec<&'static str>
```

The fully qualified names of the registered classes that are `class` or
inherit from it, in registry order: the classes a `catch` of `class` matches.

### `member_function`

**fn** · `pub(crate)` · [lines 576–578](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes.rs#L576-L578)

```rust
pub(crate) fn member_function(method: &str, arity: usize) -> String
```

The compiled-core function implementing a registered member: instance methods
are `__cljn-host-<method>-<arity>`, shared by every class that defines them.
