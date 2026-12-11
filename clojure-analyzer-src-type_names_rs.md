# `src/compiler/clojure-analyzer/src/type_names.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [type_names.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs) · **Language:** Rust · **Lines:** 352 · **Functions:** 11 (11 documented)

## Overview

Native meaning of JVM type names in `extend-type` and `instance?` (#321).

Native values have no classes. A type name written in source maps onto what
the runtime can observe instead:

- [`dispatch_code`]: the fixnum dispatch key that `cljn_type_key` reports for
  a built-in type, used by `extend-type`/`extend-protocol` targets such as
  `String` or `clojure.lang.IPersistentMap`;
- [`record_name`]: a `defrecord` written by short, imported or fully
  qualified name, whose dispatch key is its keyword;
- [`instance_test`]: how `(instance? Class x)` tests `x` when `Class` is
  written literally, lowered by `Analyzer::analyze_instance`.

`java.lang` names resolve by short name, as on the JVM; `clojure.lang` names
need their full name or an `:import`, which the caller resolves first.

## At a glance

- **Defines:** 3 const, 1 enum, 8 fn, 3 method
- **Used by:** [top_level.rs](clojure-analyzer-src-top_level_rs) (3), [analysis.rs](clojure-analyzer-src-analysis_rs) (2), [interop.rs](clojure-analyzer-src-interop_rs) (1)
- **Depends on:** [interop.rs](clojure-analyzer-src-interop_rs) (8), [lib.rs](clojure-span-src-lib_rs) (8), [lib.rs](clojure-syntax-src-lib_rs) (8), [ast.rs](clojure-analyzer-src-ast_rs) (2), [jvm_interop.rs](clojure-analyzer-src-jvm_interop_rs) (2), [conditional.rs](clojure-analyzer-src-conditional_rs) (1), [host_classes.rs](clojure-analyzer-src-host_classes_rs) (1), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (1), [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) (1), [lib.rs](clojure-diagnostics-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) (10)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L28) | const | `NATIVE_PACKAGES` | Package prefixes whose classes have built-in native counterparts. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L41) | fn | `dispatch_code` | The dispatch key of built-in type `typename`, by short name or under `clojure.lang`/`java.lang`. |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L73) | const | `HOST_OBJECT_CLASSES` | Registered classes whose instances are always host objects of exactly that class (no registered subclass), so their class name symbol is a sound `extend-type`… |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L91) | fn | `host_object_key` | The dispatch key of host-object class `typename` (#366): its fully qualified name, which `cljn_type_key` returns for its instances. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L100) | fn | `record_name` | The record `typename` names, as written or by the last segment of a fully qualified class name (`io.pedestal.http.route.types.RoutingTable`). |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L107) | enum | `InstanceTest` | How `(instance? |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L119) | fn | `type_predicate` | The compiled-core predicate for the JVM type `full` (fully qualified, or a short `java.lang` name), when native values of that type have one. |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L156) | const | `HIERARCHY_CLASSES` | Class names of the JVM hierarchy that native values report through `type` (#417): the concrete map, set and vector classes, the `java.lang` value classes and e… |
| [222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L222) | fn | `qualified_class` | `full` qualified as a `java.lang` class when written by its short name. |
| [235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L235) | fn | `class_value` | The class name symbol that class name `name` (with `full` its `:import` resolution) evaluates to as a value (#358): the fully qualified name of a built-in `jav… |
| [247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L247) | fn | `instance_test` | The test for `(instance? |
| [263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L263) | fn | `test_form` | The form that applies `test` to the value form `x`. |
| [282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L282) | method | `crate::analysis::Analyzer::imported_name` | The class name `name` stands for in the current namespace through its `:import`, or `name` itself. |
| [292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L292) | method | `crate::analysis::Analyzer::analyze_class_value` | The value of unqualified symbol `name` when it names a class: its class name symbol (see `class_value`), or `None`. |
| [310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L310) | method | `crate::analysis::Analyzer::analyze_instance` | Lowers `(instance? |

## Items

### `NATIVE_PACKAGES`

**const** · `pub(in ::type_names)` · [lines 28–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L28)

```rust
const NATIVE_PACKAGES: [&str; 2]
```

Package prefixes whose classes have built-in native counterparts.

**Used by** (1): `dispatch_code` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L45))  

### `dispatch_code`

**fn** · `pub(crate)` · [lines 41–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L41-L68)

```rust
pub(crate) fn dispatch_code(typename: &str) -> Option<i64>
```

The dispatch key of built-in type `typename`, by short name or under
`clojure.lang`/`java.lang`.

ABI: the codes match `cljn_type_key` in `runtime/60_records_and_dispatch.c`.
`clojure.lang` interfaces and abstract classes map onto the one native type
that implements them: `IPersistentMap`/`APersistentMap` are every native map
but not records, which keep their own keyword key (#416), and
`IPersistentList`/`ISeq` share the key of lists and seqs. `java.util.Map`
shares the map key and `Object` has the default key 1020; the protocol
lookup (`cljn_lookup_protocol`) falls back from a record to the map key and
from any non-nil value to the `Object` key (#462).

**Used by** (1): `key_for` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L692](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L692))  
**Calls** (2): [`nil`](clojure-analyzer-src-conditional_rs), [`NATIVE_PACKAGES`](clojure-analyzer-src-type_names_rs)  
**Exercised by tests** (1): `dispatch_codes_accept_short_and_native_package_names` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L25))  

### `HOST_OBJECT_CLASSES`

**const** · `pub(in ::type_names)` · [lines 73–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L73-L83)

```rust
const HOST_OBJECT_CLASSES: [&str; 9]
```

Registered classes whose instances are always host objects of exactly that
class (no registered subclass), so their class name symbol is a sound
`extend-type` dispatch key.

**Used by** (1): `host_object_key` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L92))  

### `host_object_key`

**fn** · `pub(crate)` · [lines 91–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L91-L96)

```rust
pub(crate) fn host_object_key(typename: &str) -> Option<&'static str>
```

The dispatch key of host-object class `typename` (#366): its fully qualified
name, which `cljn_type_key` returns for its instances. Written by full name
or by the short name, as `dispatch_code` accepts `clojure.lang` names.

ABI: `cljn_type_key` in `runtime/60_records_and_dispatch.c` returns the class
name symbol of a `T_HOST` object.

**Used by** (1): `key_for` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L695](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L695))  
**Calls** (1): [`HOST_OBJECT_CLASSES`](clojure-analyzer-src-type_names_rs)  
**Exercised by tests** (1): `host_object_keys_name_leaf_host_object_classes_only` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L211))  

### `record_name`

**fn** · `pub(crate)` · [lines 100–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L100-L103)

```rust
pub(crate) fn record_name<'r>(typename: &str, records: &'r HashSet<String>) -> Option<&'r str>
```

The record `typename` names, as written or by the last segment of a fully
qualified class name (`io.pedestal.http.route.types.RoutingTable`).

**Used by** (3): `key_for` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L689](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L689)), `instance_test` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L253)), `analyze_instance` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L322))  
**Calls** (1): [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `records_resolve_by_short_or_qualified_name` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L50))  

### `InstanceTest`

**enum** · `pub(crate)` · [lines 107–115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L107-L115)

```rust
pub(crate) enum InstanceTest
```

How `(instance? Class x)` tests `x` for a literal class.

**Used by** (2): `instance_test` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L252)), `test_form` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L263))  
**Exercised by tests** (2): `instance_tests_prefer_records_then_types_then_host_classes` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L64)), `test_forms_call_predicates_or_compare_types` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L107))  

| Member | Description |
| --- | --- |
| `Predicate` | Call the compiled-core predicate of this name on `x`. |
| `Record` | `x` is an instance of the record with this name. |
| `Classes` | `(type x)` is one of these fully qualified class names (a registered host class and its registered subclasses). |

### `type_predicate`

**fn** · `pub(in ::type_names)` · [lines 119–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L119-L145)

```rust
fn type_predicate(full: &str) -> Option<&'static str>
```

The compiled-core predicate for the JVM type `full` (fully qualified, or a
short `java.lang` name), when native values of that type have one.

**Used by** (2): `class_value` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L237)), `instance_test` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L256))  
**Exercised by tests** (1): `closeable_is_a_predicate_over_native_closeable_values` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L239))  

### `HIERARCHY_CLASSES`

**const** · `pub(in ::type_names)` · [lines 156–219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L156-L219)

```rust
const HIERARCHY_CLASSES: [&str; 62]
```

Class names of the JVM hierarchy that native values report through `type`
(#417): the concrete map, set and vector classes, the `java.lang` value classes
and every superclass and interface above them. Each is a class value, the
fully qualified name symbol, usable as a multimethod dispatch value or a
run-time `instance?` class.

ABI: the same names as the parent table `class_parents` in
`runtime/105_class_hierarchy.c` (which omits parentless classes), generated
from Clojure 1.12.5 on JDK 21.

**Used by** (2): `class_value` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L237)), `analyze_instance` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L330))  

### `qualified_class`

**fn** · `pub(in ::type_names)` · [lines 222–228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L222-L228)

```rust
fn qualified_class(full: &str) -> String
```

`full` qualified as a `java.lang` class when written by its short name.

**Used by** (2): `class_value` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L236)), `analyze_instance` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L329))  

### `class_value`

**fn** · `pub(crate)` · [lines 235–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L235-L241)

```rust
pub(crate) fn class_value(name: &str, full: &str, resolve: ClassResolver<'_>) -> Option<String>
```

The class name symbol that class name `name` (with `full` its `:import`
resolution) evaluates to as a value (#358): the fully qualified name of a
built-in `java.lang`/`clojure.lang` type, of a class in the hierarchy of
native values (#417) or of a registered host class, the value `class` returns
for its instances. `None` for other names.

**Used by** (1): `analyze_class_value` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L297))  
**Calls** (5): [`ClassResolver`](clojure-analyzer-src-interop_rs), [`HIERARCHY_CLASSES`](clojure-analyzer-src-type_names_rs), [`qualified_class`](clojure-analyzer-src-type_names_rs), [`type_predicate`](clojure-analyzer-src-type_names_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (2): `class_names_as_values_are_their_fully_qualified_symbols` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L150)), `hierarchy_classes_are_values_and_run_time_instance_tests` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L182))  

### `instance_test`

**fn** · `pub(crate)` · [lines 247–260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L247-L260)

```rust
pub(crate) fn instance_test(
    name: &str,
    full: &str,
    records: &HashSet<String>,
    resolve: ClassResolver<'_>,
) -> Option<InstanceTest>
```

The test for `(instance? name x)`, where `full` is `name` after `:import`
resolution: a record first, then a built-in type, then a registered host
class (by `resolve`, which applies the same imports). `None` for a class the
native subset does not know.

**Used by** (1): `analyze_instance` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L326))  
**Calls** (6): [`subclasses_of`](clojure-analyzer-src-host_classes_rs), [`ClassResolver`](clojure-analyzer-src-interop_rs), [`InstanceTest`](clojure-analyzer-src-type_names_rs), [`record_name`](clojure-analyzer-src-type_names_rs), [`type_predicate`](clojure-analyzer-src-type_names_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `instance_tests_prefer_records_then_types_then_host_classes` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L61))  

### `test_form`

**fn** · `pub(in ::type_names)` · [lines 263–277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L263-L277)

```rust
fn test_form(test: InstanceTest, x: &SForm, span: Span) -> SForm
```

The form that applies `test` to the value form `x`.

**Used by** (1): `analyze_instance` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L345))  
**Calls** (10): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`quote`](clojure-analyzer-src-regex_dialect-grammar_rs), [`InstanceTest`](clojure-analyzer-src-type_names_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `test_forms_call_predicates_or_compare_types` in [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/type_names/mod.rs#L105))  

### `crate::analysis::Analyzer::imported_name`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 282–288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L282-L288)

```rust
pub(crate) fn imported_name(&self, name: &str) -> String
```

The class name `name` stands for in the current namespace through its
`:import`, or `name` itself.

**Used by** (3): `java_class_name` in [interop.rs](clojure-analyzer-src-interop_rs) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L305)), `analyze_class_value` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L296)), `analyze_instance` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L321))  

### `crate::analysis::Analyzer::analyze_class_value`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 292–298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L292-L298)

```rust
pub(crate) fn analyze_class_value(&self, name: &str) -> Option<Ast>
```

The value of unqualified symbol `name` when it names a class: its class
name symbol (see `class_value`), or `None`.

**Used by** (1): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L239))  
**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`host_class`](clojure-analyzer-src-interop_rs), [`looks_like_class`](clojure-analyzer-src-interop_rs), [`class_value`](clojure-analyzer-src-type_names_rs), [`imported_name`](clojure-analyzer-src-type_names_rs), [`map`](clojure-span-src-lib_rs)  

### `crate::analysis::Analyzer::analyze_instance`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 310–346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L310-L346)

```rust
pub(crate) fn analyze_instance(
    &mut self,
    args: &[SForm],
    span: Span,
) -> Option<Result<Ast, Diagnostic>>
```

Lowers `(instance? Class x)` when `Class` is a literal class name: a
record, a built-in `java.lang`/`clojure.lang` type or a registered host
class. Returns `None` when `Class` is an expression, a local or another
class of the native value hierarchy (#417), which the compiled-core
`instance?` tests against `(type x)` at run time.

#### Errors

E0100 for a wrong argument count, E0140 for a class name the native subset
does not know, and analysis errors of `x`.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L363))  
**Calls** (19): [`Ast`](clojure-analyzer-src-ast_rs), [`host_class`](clojure-analyzer-src-interop_rs), [`java_class_name`](clojure-analyzer-src-interop_rs), [`looks_like_class`](clojure-analyzer-src-interop_rs), [`unsupported_class`](clojure-analyzer-src-interop_rs), [`JvmOp`](clojure-analyzer-src-jvm_interop_rs), [`bridge_call`](clojure-analyzer-src-jvm_interop_rs), [`HIERARCHY_CLASSES`](clojure-analyzer-src-type_names_rs), [`imported_name`](clojure-analyzer-src-type_names_rs), [`instance_test`](clojure-analyzer-src-type_names_rs), [`qualified_class`](clojure-analyzer-src-type_names_rs), [`record_name`](clojure-analyzer-src-type_names_rs), [`test_form`](clojure-analyzer-src-type_names_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
