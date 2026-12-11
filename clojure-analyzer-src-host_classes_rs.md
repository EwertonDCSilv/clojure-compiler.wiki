# `src/compiler/clojure-analyzer/src/host_classes.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [host_classes.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs) · **Language:** Rust · **Lines:** 593 · **Functions:** 11 (11 documented)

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

## At a glance

- **Defines:** 27 const, 9 fn, 2 method, 1 struct
- **Used by:** [interop.rs](clojure-analyzer-src-interop_rs) (10), [java_io.rs](clojure-analyzer-src-host_classes-java_io_rs) (5), [java_nio.rs](clojure-analyzer-src-host_classes-java_nio_rs) (5), [java_util.rs](clojure-analyzer-src-host_classes-java_util_rs) (5), [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) (1), [record_fields.rs](clojure-analyzer-src-record_fields_rs) (1), [type_names.rs](clojure-analyzer-src-type_names_rs) (1)
- **Depends on:** [associative.rs](clojure-analyzer-src-destructure-associative_rs) (1), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (1), [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) (1), [lib.rs](clojure-diagnostics-src-lib_rs) (1), [lib.rs](clojure-span-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) (41), [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L14) | struct | `HostClass` | One supported host class. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L35) | method | `HostClass::short_name` | The class name without its package, e.g. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L41) | method | `HostClass::implicitly_imported` | Whether the short name resolves without `:import`, as for `java.lang` and Clojure's other default imports. |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L52) | const | `DEFAULT_IMPORTS` | Classes outside `java.lang` that every Clojure namespace imports by default (`clojure.lang.RT/DEFAULT_IMPORTS`). |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L56) | const | `STRING` | `java.lang.String`: UTF-16 indexed members over native strings (ADR-0021 §5). |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L94) | const | `STRING_BUILDER` | `java.lang.StringBuilder`: a mutable native buffer with UTF-16 lengths and the JVM capacity rule (ADR-0021, #324). |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L111) | fn | `throwable_class` | A class of the Throwable family (#325): constructors `()`, `(message)` or `(cause)`, and `(message cause)`; the members are inherited from `Throwable`. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L126) | const | `THROWABLE` | `java.lang.Throwable`, the root of the exception hierarchy over native host objects holding a message, a cause and, for `ExceptionInfo`, data (#325). |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L137) | const | `ARITHMETIC_EXCEPTION` | `java.lang.ArithmeticException`: only `()` and `(message)`, as on the JVM. |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L147) | const | `EXCEPTION_INFO` | `clojure.lang.ExceptionInfo`, the class of `ex-info`: `(message data)` and `(message data cause)`, and `getData`. |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L159) | const | `STACK_TRACE_ELEMENT` | `java.lang.StackTraceElement`: `(class method file line)` and its readers (#325); values are constructed by library code, never by native frames. |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L176) | const | `NUMBER_FORMAT_EXCEPTION` | `java.lang.NumberFormatException`, thrown by `Integer/parseInt` and `Long/parseLong` (#326): `()` and `(message)`, as on the JVM. |
| [185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L185) | fn | `static_class` | A class registered only for static members (#326). |
| [200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L200) | const | `INTEGER` | `java.lang.Integer`: decimal and radix parsing and the `byteValue` truncation of ring.util.codec (#452). |
| [212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L212) | const | `MAP_ENTRY` | `clojure.lang.MapEntry`: `(MapEntry. |
| [224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L224) | const | `ATOMIC_LONG` | `java.util.concurrent.atomic.AtomicLong`: a mutable native box with the single-threaded runtime's semantics (#326); needs `:import` or its full name. |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L245) | const | `OBJECT` | `java.lang.Object`: `getClass` on any receiver (#358), the class name that `class` returns. |
| [257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L257) | const | `CLASS` | `java.lang.Class` (#358): native class values are the fully qualified class name symbols that `class` and `type` return, so these members read the name. |
| [270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L270) | const | `REFLECT_METHOD` | `java.lang.reflect.Method` (#367): `getMethod` and `invoke` compile so that `io.pedestal.log/maybe-init-java-util-log` builds, but there is no native reflectio… |
| [282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L282) | const | `CLASS_LOADER` | `java.lang.ClassLoader` (#367): the thread's context class loader, which can load no class natively. |
| [294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L294) | const | `THREAD` | `java.lang.Thread` (#358): the single-threaded runtime's one thread, named `main`; its stack trace is empty, as native frames are not reported. |
| [311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L311) | const | `COMPILER` | `clojure.lang.Compiler`, for its `CHAR_MAP` field: the character → munged name text table of Clojure 1.12.5 that libraries invert to demangle class names (#360… |
| [323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L323) | const | `PERSISTENT_QUEUE` | `clojure.lang.PersistentQueue`, for its `EMPTY` field (#363): a FIFO queue that `conj`, `peek`, `pop` and the sequence functions accept. |
| [335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L335) | const | `VAR` | `clojure.lang.Var` (#366): the object `(var x)` interns for a top-level definition; `deref` reads its current value. |
| [347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L347) | const | `SLF4J_LOGGER` | `org.slf4j.Logger` (#367): the native slf4j provider's logger, which mirrors the pinned reference provider slf4j-simple 2.0.17 (see the compiled core). |
| [375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L375) | const | `SLF4J_MDC_ADAPTER` | `org.slf4j.spi.MDCAdapter` (#367): the no-op adapter of slf4j-simple. |
| [397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L397) | const | `WRITER` | `java.util.regex.Pattern` (ADR-0022 §6, #372): compiled regular expressions of the native engine; `compile` takes no flags. |
| [408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L408) | const | `PATTERN` | `java.util.regex.Pattern`: `compile`, `quote` and the `pattern` method. |
| [419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L419) | fn | `marker_class` | A class or interface with no members of its own, below `superclass`. |
| [434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L434) | const | `ASYNC_WRITE_PORT` | The `core.async` channel and port interfaces (ADR-0023, #369). |
| [436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L436) | const | `ASYNC_READ_PORT` | The read-port interface, between channels and `WritePort`. |
| [438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L438) | const | `ASYNC_CHANNEL` | The class of every core.async channel. |
| [442](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L442) | const | `REGISTRY` | Every registered class outside `java.io`, `java.nio` and the `java.util` codec classes; see `registry`. |
| [533](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L533) | fn | `registry` | Every registered class: `REGISTRY`, the `java.io` stream views (#413), the `java.nio` buffers, channels and charsets (#422, #452) and the `java.util` codec cla… |
| [543](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L543) | fn | `find_class` | The registered class named `name`, by fully qualified name or, for implicitly imported packages, by short name. |
| [551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L551) | fn | `has_instance_method` | Whether some registered class defines instance method `method` with `arity` arguments; dispatch among those classes happens at run time. |
| [557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L557) | fn | `inherits_from` | Whether registered class `class` is `ancestor` or inherits from it, both by fully qualified name. |
| [570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L570) | fn | `subclasses_of` | The fully qualified names of the registered classes that are `class` or inherit from it, in registry order: the classes a `catch` of `class` matches. |
| [579](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L579) | fn | `member_function` | The compiled-core function implementing a registered member: instance methods are `__cljn-host-<method>-<arity>`, shared by every class that defines them. |

## Items

### `HostClass`

**struct** · `pub(crate)` · [lines 14–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L14-L31)

```rust
pub(crate) struct HostClass
```

One supported host class.

**Used by** (44): `(top level)` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L33)), `STRING` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L56)), `STRING_BUILDER` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L94)), `throwable_class` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L111)), `THROWABLE` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L126)), `ARITHMETIC_EXCEPTION` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L137)), `EXCEPTION_INFO` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L147)), `STACK_TRACE_ELEMENT` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L159)), `NUMBER_FORMAT_EXCEPTION` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L176)), `static_class` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L185)), `INTEGER` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L200)), `MAP_ENTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L212)) and 32 more  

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

**method** · `pub(crate)` · in `impl HostClass` · [lines 35–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L35-L37)

```rust
pub(crate) fn short_name(&self) -> &'static str
```

The class name without its package, e.g. `String`.

**Used by** (4): `find_class` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L545)), `lower_constructor` in [interop.rs](clojure-analyzer-src-interop_rs) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L237)), `lower_static` in [interop.rs](clojure-analyzer-src-interop_rs) ([L266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L266)), `static_field_function` in [interop.rs](clojure-analyzer-src-interop_rs) ([L273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L273))  
**Exercised by tests** (2): `string_resolves_by_short_and_qualified_name_only` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L15)), `every_registered_member_has_a_compiled_core_function` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L52))  

### `HostClass::implicitly_imported`

**method** · `pub(in ::host_classes)` · in `impl HostClass` · [lines 41–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L41-L47)

```rust
fn implicitly_imported(&self) -> bool
```

Whether the short name resolves without `:import`, as for `java.lang` and
Clojure's other default imports.

**Used by** (1): `find_class` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L545))  
**Calls** (1): [`DEFAULT_IMPORTS`](clojure-analyzer-src-host_classes_rs)  

### `DEFAULT_IMPORTS`

**const** · `pub(in ::host_classes)` · [lines 52–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L52)

```rust
const DEFAULT_IMPORTS: &[&str]
```

Classes outside `java.lang` that every Clojure namespace imports by default
(`clojure.lang.RT/DEFAULT_IMPORTS`).

**Used by** (1): `implicitly_imported` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L42))  

### `STRING`

**const** · `pub(in ::host_classes)` · [lines 56–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L56-L89)

```rust
const STRING: HostClass
```

`java.lang.String`: UTF-16 indexed members over native strings (ADR-0021 §5).
`(String. bytes)` and `(String. bytes charset)` decode UTF-8 (#452).

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L443))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `STRING_BUILDER`

**const** · `pub(in ::host_classes)` · [lines 94–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L94-L107)

```rust
const STRING_BUILDER: HostClass
```

`java.lang.StringBuilder`: a mutable native buffer with UTF-16 lengths and the
JVM capacity rule (ADR-0021, #324). `(StringBuilder. x)` takes a capacity or an
initial string.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L444))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `throwable_class`

**fn** · `pub(in ::host_classes)` · [lines 111–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L111-L121)

```rust
const fn throwable_class(name: &'static str, superclass: &'static str) -> HostClass
```

A class of the Throwable family (#325): constructors `()`, `(message)` or
`(cause)`, and `(message cause)`; the members are inherited from `Throwable`.

**Used by** (4): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L446)), `CLASSES` in [java_io.rs](clojure-analyzer-src-host_classes-java_io_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L121)), `CLASSES` in [java_nio.rs](clojure-analyzer-src-host_classes-java_nio_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L76)), `CLASSES` in [java_util.rs](clojure-analyzer-src-host_classes-java_util_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_util.rs#L40))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `THROWABLE`

**const** · `pub(in ::host_classes)` · [lines 126–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L126-L134)

```rust
const THROWABLE: HostClass
```

`java.lang.Throwable`, the root of the exception hierarchy over native host
objects holding a message, a cause and, for `ExceptionInfo`, data (#325).
`getStackTrace` is empty: native frames are not reported.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L445))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `ARITHMETIC_EXCEPTION`

**const** · `pub(in ::host_classes)` · [lines 137–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L137-L143)

```rust
const ARITHMETIC_EXCEPTION: HostClass
```

`java.lang.ArithmeticException`: only `()` and `(message)`, as on the JVM.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L466))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `EXCEPTION_INFO`

**const** · `pub(in ::host_classes)` · [lines 147–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L147-L155)

```rust
const EXCEPTION_INFO: HostClass
```

`clojure.lang.ExceptionInfo`, the class of `ex-info`: `(message data)` and
`(message data cause)`, and `getData`.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L467))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `STACK_TRACE_ELEMENT`

**const** · `pub(in ::host_classes)` · [lines 159–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L159-L172)

```rust
const STACK_TRACE_ELEMENT: HostClass
```

`java.lang.StackTraceElement`: `(class method file line)` and its readers
(#325); values are constructed by library code, never by native frames.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L468))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `NUMBER_FORMAT_EXCEPTION`

**const** · `pub(in ::host_classes)` · [lines 176–182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L176-L182)

```rust
const NUMBER_FORMAT_EXCEPTION: HostClass
```

`java.lang.NumberFormatException`, thrown by `Integer/parseInt` and
`Long/parseLong` (#326): `()` and `(message)`, as on the JVM.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L469](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L469))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `static_class`

**fn** · `pub(in ::host_classes)` · [lines 185–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L185-L195)

```rust
const fn static_class(name: &'static str, statics: &'static [(&'static str, usize)]) -> HostClass
```

A class registered only for static members (#326).

**Used by** (3): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L509)), `CLASSES` in [java_nio.rs](clojure-analyzer-src-host_classes-java_nio_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L44)), `CLASSES` in [java_util.rs](clojure-analyzer-src-host_classes-java_util_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_util.rs#L28))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `INTEGER`

**const** · `pub(in ::host_classes)` · [lines 200–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L200-L208)

```rust
const INTEGER: HostClass
```

`java.lang.Integer`: decimal and radix parsing and the `byteValue`
truncation of ring.util.codec (#452). Integers are fixnums, so `byteValue`
applies to every native integer.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L512))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `MAP_ENTRY`

**const** · `pub(in ::host_classes)` · [lines 212–220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L212-L220)

```rust
const MAP_ENTRY: HostClass
```

`clojure.lang.MapEntry`: `(MapEntry. k v)` is the native `[k v]` entry
vector (RUNTIME_SPEC), so `key` and `val` apply (#453).

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L491))  
**Calls** (2): [`MapEntry`](clojure-analyzer-src-destructure-associative_rs), [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `ATOMIC_LONG`

**const** · `pub(in ::host_classes)` · [lines 224–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L224-L241)

```rust
const ATOMIC_LONG: HostClass
```

`java.util.concurrent.atomic.AtomicLong`: a mutable native box with the
single-threaded runtime's semantics (#326); needs `:import` or its full name.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L483))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `OBJECT`

**const** · `pub(in ::host_classes)` · [lines 245–253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L245-L253)

```rust
const OBJECT: HostClass
```

`java.lang.Object`: `getClass` on any receiver (#358), the class name that
`class` returns.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L484](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L484))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `CLASS`

**const** · `pub(in ::host_classes)` · [lines 257–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L257-L265)

```rust
const CLASS: HostClass
```

`java.lang.Class` (#358): native class values are the fully qualified class
name symbols that `class` and `type` return, so these members read the name.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L485))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `REFLECT_METHOD`

**const** · `pub(in ::host_classes)` · [lines 270–278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L270-L278)

```rust
const REFLECT_METHOD: HostClass
```

`java.lang.reflect.Method` (#367): `getMethod` and `invoke` compile so that
`io.pedestal.log/maybe-init-java-util-log` builds, but there is no native
reflection: both throw `:unsupported-host-call`.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L488))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `CLASS_LOADER`

**const** · `pub(in ::host_classes)` · [lines 282–290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L282-L290)

```rust
const CLASS_LOADER: HostClass
```

`java.lang.ClassLoader` (#367): the thread's context class loader, which can
load no class natively.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L487))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `THREAD`

**const** · `pub(in ::host_classes)` · [lines 294–306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L294-L306)

```rust
const THREAD: HostClass
```

`java.lang.Thread` (#358): the single-threaded runtime's one thread, named
`main`; its stack trace is empty, as native frames are not reported.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L486](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L486))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `COMPILER`

**const** · `pub(in ::host_classes)` · [lines 311–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L311-L319)

```rust
const COMPILER: HostClass
```

`clojure.lang.Compiler`, for its `CHAR_MAP` field: the character → munged
name text table of Clojure 1.12.5 that libraries invert to demangle class
names (#360).

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L489))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `PERSISTENT_QUEUE`

**const** · `pub(in ::host_classes)` · [lines 323–331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L323-L331)

```rust
const PERSISTENT_QUEUE: HostClass
```

`clojure.lang.PersistentQueue`, for its `EMPTY` field (#363): a FIFO queue
that `conj`, `peek`, `pop` and the sequence functions accept.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L490))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `VAR`

**const** · `pub(in ::host_classes)` · [lines 335–343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L335-L343)

```rust
const VAR: HostClass
```

`clojure.lang.Var` (#366): the object `(var x)` interns for a top-level
definition; `deref` reads its current value.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L492))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `SLF4J_LOGGER`

**const** · `pub(in ::host_classes)` · [lines 347–372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L347-L372)

```rust
const SLF4J_LOGGER: HostClass
```

`org.slf4j.Logger` (#367): the native slf4j provider's logger, which mirrors
the pinned reference provider slf4j-simple 2.0.17 (see the compiled core).

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L493))  
**Calls** (2): [`HostClass`](clojure-analyzer-src-host_classes_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `SLF4J_MDC_ADAPTER`

**const** · `pub(in ::host_classes)` · [lines 375–390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L375-L390)

```rust
const SLF4J_MDC_ADAPTER: HostClass
```

`org.slf4j.spi.MDCAdapter` (#367): the no-op adapter of slf4j-simple.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L494))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `WRITER`

**const** · `pub(in ::host_classes)` · [lines 397–405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L397-L405)

```rust
const WRITER: HostClass
```

`java.util.regex.Pattern` (ADR-0022 §6, #372): compiled regular expressions
of the native engine; `compile` takes no flags.
`java.io.Writer` (#391): the native writers (`*out*`, `*err*`, string and
file writers) as received by `print-method`, with `.write`, `.flush` and
`.close` (#413).

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L497))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `PATTERN`

**const** · `pub(in ::host_classes)` · [lines 408–416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L408-L416)

```rust
const PATTERN: HostClass
```

`java.util.regex.Pattern`: `compile`, `quote` and the `pattern` method.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L501))  
**Calls** (2): [`HostClass`](clojure-analyzer-src-host_classes_rs), [`quote`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `marker_class`

**fn** · `pub(in ::host_classes)` · [lines 419–429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L419-L429)

```rust
const fn marker_class(name: &'static str, superclass: Option<&'static str>) -> HostClass
```

A class or interface with no members of its own, below `superclass`.

**Used by** (2): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L500](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L500)), `CLASSES` in [java_nio.rs](clojure-analyzer-src-host_classes-java_nio_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L43))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `ASYNC_WRITE_PORT`

**const** · `pub(in ::host_classes)` · [lines 434–434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L434)

```rust
const ASYNC_WRITE_PORT: &str
```

The `core.async` channel and port interfaces (ADR-0023, #369). Channels are
the only instances, so the interfaces form one chain, channel → `ReadPort` →
`WritePort`, which makes `instance?` true for both, as on the JVM.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L506))  

### `ASYNC_READ_PORT`

**const** · `pub(in ::host_classes)` · [lines 436–436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L436)

```rust
const ASYNC_READ_PORT: &str
```

The read-port interface, between channels and `WritePort`.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L507))  

### `ASYNC_CHANNEL`

**const** · `pub(in ::host_classes)` · [lines 438–438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L438)

```rust
const ASYNC_CHANNEL: &str
```

The class of every core.async channel.

**Used by** (1): `REGISTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L508](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L508))  

### `REGISTRY`

**const** · `pub(crate)` · [lines 442–528](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L442-L528)

```rust
pub(crate) const REGISTRY: &[HostClass]
```

Every registered class outside `java.io`, `java.nio` and the `java.util`
codec classes; see `registry`.

**Used by** (1): `registry` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L534](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L534))  
**Calls** (29): [`ARITHMETIC_EXCEPTION`](clojure-analyzer-src-host_classes_rs), [`ASYNC_CHANNEL`](clojure-analyzer-src-host_classes_rs), [`ASYNC_READ_PORT`](clojure-analyzer-src-host_classes_rs), [`ASYNC_WRITE_PORT`](clojure-analyzer-src-host_classes_rs), [`ATOMIC_LONG`](clojure-analyzer-src-host_classes_rs), [`CLASS`](clojure-analyzer-src-host_classes_rs), [`CLASS_LOADER`](clojure-analyzer-src-host_classes_rs), [`COMPILER`](clojure-analyzer-src-host_classes_rs), [`EXCEPTION_INFO`](clojure-analyzer-src-host_classes_rs), [`HostClass`](clojure-analyzer-src-host_classes_rs), [`INTEGER`](clojure-analyzer-src-host_classes_rs), [`MAP_ENTRY`](clojure-analyzer-src-host_classes_rs), [`NUMBER_FORMAT_EXCEPTION`](clojure-analyzer-src-host_classes_rs), [`OBJECT`](clojure-analyzer-src-host_classes_rs), [`PATTERN`](clojure-analyzer-src-host_classes_rs), [`PERSISTENT_QUEUE`](clojure-analyzer-src-host_classes_rs), [`REFLECT_METHOD`](clojure-analyzer-src-host_classes_rs), [`SLF4J_LOGGER`](clojure-analyzer-src-host_classes_rs), [`SLF4J_MDC_ADAPTER`](clojure-analyzer-src-host_classes_rs), [`STACK_TRACE_ELEMENT`](clojure-analyzer-src-host_classes_rs) and 9 more  

### `registry`

**fn** · `pub(crate)` · [lines 533–539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L533-L539)

```rust
pub(crate) fn registry() -> impl Iterator<Item = &'static HostClass>
```

Every registered class: `REGISTRY`, the `java.io` stream views (#413),
the `java.nio` buffers, channels and charsets (#422, #452) and the
`java.util` codec classes (#452, #453).

**Used by** (3): `find_class` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L544)), `has_instance_method` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L552)), `subclasses_of` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L571))  
**Calls** (2): [`HostClass`](clojure-analyzer-src-host_classes_rs), [`REGISTRY`](clojure-analyzer-src-host_classes_rs)  
**Exercised by tests** (1): `every_registered_member_has_a_compiled_core_function` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L44))  

### `find_class`

**fn** · `pub(crate)` · [lines 543–547](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L543-L547)

```rust
pub(crate) fn find_class(name: &str) -> Option<&'static HostClass>
```

The registered class named `name`, by fully qualified name or, for implicitly
imported packages, by short name.

**Used by** (1): `host_class` in [interop.rs](clojure-analyzer-src-interop_rs) ([L311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L311))  
**Calls** (4): [`HostClass`](clojure-analyzer-src-host_classes_rs), [`implicitly_imported`](clojure-analyzer-src-host_classes_rs), [`registry`](clojure-analyzer-src-host_classes_rs), [`short_name`](clojure-analyzer-src-host_classes_rs)  
**Exercised by tests** (20): `imported_class_names_resolve_through_the_resolver` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L194)), `string_resolves_by_short_and_qualified_name_only` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L11)), `string_builder_is_registered_with_both_constructors` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L24)), `throwable_hierarchy_resolves_short_names_in_java_lang_only` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L85)), `subclasses_follow_the_registered_superclass_chain` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L97)), `throwable_constructors_share_a_family_and_members_are_inherited` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L125)), `every_throwable_class_is_known_to_the_compiled_core` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L145)), `class_object_and_thread_members_are_registered` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L154)), `compiler_is_a_default_import_with_its_char_map_field` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L167)), `persistent_queue_needs_import_and_has_its_empty_field` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L182)), `slf4j_classes_need_import_and_cover_the_pedestal_log_members` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L193)), `pattern_registers_the_adr_0022_members_and_its_exception` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L212)) and 8 more  

### `has_instance_method`

**fn** · `pub(crate)` · [lines 551–553](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L551-L553)

```rust
pub(crate) fn has_instance_method(method: &str, arity: usize) -> bool
```

Whether some registered class defines instance method `method` with `arity`
arguments; dispatch among those classes happens at run time.

**Used by** (2): `lower_instance` in [interop.rs](clojure-analyzer-src-interop_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L158)), `reads_record_field` in [record_fields.rs](clojure-analyzer-src-record_fields_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/record_fields.rs#L27))  
**Calls** (1): [`registry`](clojure-analyzer-src-host_classes_rs)  
**Exercised by tests** (13): `instance_methods_are_matched_by_name_and_arity` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L32)), `throwable_constructors_share_a_family_and_members_are_inherited` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L132)), `class_object_and_thread_members_are_registered` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L157)), `compiler_is_a_default_import_with_its_char_map_field` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L175)), `slf4j_classes_need_import_and_cover_the_pedestal_log_members` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L203)), `writer_registers_write_flush_close_and_needs_an_import` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L232)), `java_io_views_extend_their_stream_roots` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L254)), `java_nio_buffers_and_channels_are_registered` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L273)), `ring_string_members_and_long_value_of_are_registered` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L278)), `piped_streams_get_bytes_and_execution_exception_are_registered` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L292)), `java_io_file_has_the_ring_members_and_separator_fields` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L320)), `ring_codec_byte_and_charset_members_are_registered` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L328)) and 1 more  

### `inherits_from`

**fn** · `pub(in ::host_classes)` · [lines 557–566](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L557-L566)

```rust
fn inherits_from(class: &HostClass, ancestor: &str) -> bool
```

Whether registered class `class` is `ancestor` or inherits from it, both by
fully qualified name.

**Used by** (1): `subclasses_of` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L572](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L572))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `subclasses_of`

**fn** · `pub(crate)` · [lines 570–575](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L570-L575)

```rust
pub(crate) fn subclasses_of(class: &HostClass) -> Vec<&'static str>
```

The fully qualified names of the registered classes that are `class` or
inherit from it, in registry order: the classes a `catch` of `class` matches.

**Used by** (2): `catch_match` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/catch_clauses.rs#L174)), `instance_test` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/type_names.rs#L259))  
**Calls** (5): [`HostClass`](clojure-analyzer-src-host_classes_rs), [`inherits_from`](clojure-analyzer-src-host_classes_rs), [`registry`](clojure-analyzer-src-host_classes_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (4): `subclasses_follow_the_registered_superclass_chain` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L97)), `every_throwable_class_is_known_to_the_compiled_core` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L146)), `java_io_views_extend_their_stream_roots` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L240)), `java_nio_buffers_and_channels_are_registered` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L262))  

### `member_function`

**fn** · `pub(crate)` · [lines 579–581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L579-L581)

```rust
pub(crate) fn member_function(method: &str, arity: usize) -> String
```

The compiled-core function implementing a registered member: instance methods
are `__cljn-host-<method>-<arity>`, shared by every class that defines them.

**Used by** (1): `lower_instance` in [interop.rs](clojure-analyzer-src-interop_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L173))  
**Exercised by tests** (2): `instance_methods_are_matched_by_name_and_arity` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L39)), `every_registered_member_has_a_compiled_core_function` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L46))
