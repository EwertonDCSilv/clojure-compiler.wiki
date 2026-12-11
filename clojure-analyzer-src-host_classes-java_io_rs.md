# `src/compiler/clojure-analyzer/src/host_classes/java_io.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src/host_classes](clojure-analyzer-src-host_classes) · **Source:** [java_io.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs) · **Language:** Rust · **Lines:** 126 · **Functions:** 1 (1 documented)

## Overview

`java.io` stream views over the native `cljn.io` handles (ADR-0021 slice 6b,
#413).

The views add no stream implementation of their own: a `ByteArrayInputStream`
is a native byte input stream, a `ByteArrayOutputStream` a native byte output
stream, and `type` names those classes (`runtime/105_class_hierarchy.c`). A
`PushbackInputStream` is a host object over another input stream with its
pushed-back bytes. `InputStreamReader` decodes the remaining bytes as UTF-8
into a string reader, `PushbackReader` is the native reader itself and
`OutputStreamWriter` is the byte output stream itself, whose writes append
UTF-8.

The runtime is single-threaded (ADR-0023), so a pipe has no buffer limit
(#432): a `PipedOutputStream` is a native byte output stream, and a
`PipedInputStream` is a host object that reads, once `.connect`ed, the bytes
written to it. `type` of the output side names `ByteArrayOutputStream`.

A `java.io.File` (#431) is a host object over its normalized path; its
members read the native file system and `instance? java.io.Closeable` is a
predicate over every closeable native value (`clojure-analyzer/src/type_names.rs`). The compiled core implements every member (`__cljn-host-*`).

## At a glance

- **Defines:** 5 const, 1 fn, 1 static
- **Depends on:** [host_classes.rs](clojure-analyzer-src-host_classes_rs) (4)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-host_classes-java_io-mod_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L25) | fn | `stream_class` | A class whose only native constructors and members are the given ones. |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L44) | const | `FILE` | `java.io.File` over a native path string (#431): the members Ring uses, over the file-system primitives behind `cljn.io`, and the separator fields. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L67) | const | `INPUT_STREAM` | *undocumented* |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L68) | const | `OUTPUT_STREAM` | *undocumented* |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L69) | const | `READER` | *undocumented* |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L70) | const | `IO_EXCEPTION` | *undocumented* |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L73) | static | `CLASSES` | The `java.io` classes of the registry, roots before subclasses. |

## Items

### `stream_class`

**fn** · `pub(in ::host_classes::java_io)` · [lines 25–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L25-L40)

```rust
const fn stream_class(
    name: &'static str,
    constructors: &'static [usize],
    methods: &'static [(&'static str, usize)],
    superclass: Option<&'static str>,
) -> HostClass
```

A class whose only native constructors and members are the given ones.

**Used by** (1): `CLASSES` in [java_io.rs](clojure-analyzer-src-host_classes-java_io_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L74))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  
**Exercised by tests** (1): `pushback_stream_descriptor_matches_the_registered_native_view` in [mod.rs](clojure-analyzer-tests-unit-host_classes-java_io-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/host_classes/java_io/mod.rs#L8))  

### `FILE`

**const** · `pub(in ::host_classes::java_io)` · [lines 44–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L44-L65)

```rust
const FILE: HostClass
```

`java.io.File` over a native path string (#431): the members Ring uses,
over the file-system primitives behind `cljn.io`, and the separator fields.

**Used by** (1): `CLASSES` in [java_io.rs](clojure-analyzer-src-host_classes-java_io_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L107))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  

### `INPUT_STREAM`

**const** · `pub(in ::host_classes::java_io)` · [lines 67–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L67)

```rust
const INPUT_STREAM: &str
```

*undocumented.*

**Used by** (1): `CLASSES` in [java_io.rs](clojure-analyzer-src-host_classes-java_io_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L74))  
**Exercised by tests** (1): `pushback_stream_descriptor_matches_the_registered_native_view` in [mod.rs](clojure-analyzer-tests-unit-host_classes-java_io-mod_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/host_classes/java_io/mod.rs#L12))  

### `OUTPUT_STREAM`

**const** · `pub(in ::host_classes::java_io)` · [lines 68–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L68)

```rust
const OUTPUT_STREAM: &str
```

*undocumented.*

**Used by** (1): `CLASSES` in [java_io.rs](clojure-analyzer-src-host_classes-java_io_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L88))  

### `READER`

**const** · `pub(in ::host_classes::java_io)` · [lines 69–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L69)

```rust
const READER: &str
```

*undocumented.*

**Used by** (1): `CLASSES` in [java_io.rs](clojure-analyzer-src-host_classes-java_io_rs) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L108))  

### `IO_EXCEPTION`

**const** · `pub(in ::host_classes::java_io)` · [lines 70–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L70)

```rust
const IO_EXCEPTION: &str
```

*undocumented.*

**Used by** (1): `CLASSES` in [java_io.rs](clojure-analyzer-src-host_classes-java_io_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L117))  

### `CLASSES`

**static** · `pub(in ::host_classes)` · [lines 73–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_io.rs#L73-L121)

```rust
pub(super) static CLASSES: [HostClass; 15]
```

The `java.io` classes of the registry, roots before subclasses.

**Calls** (8): [`HostClass`](clojure-analyzer-src-host_classes_rs), [`throwable_class`](clojure-analyzer-src-host_classes_rs), [`FILE`](clojure-analyzer-src-host_classes-java_io_rs), [`INPUT_STREAM`](clojure-analyzer-src-host_classes-java_io_rs), [`IO_EXCEPTION`](clojure-analyzer-src-host_classes-java_io_rs), [`OUTPUT_STREAM`](clojure-analyzer-src-host_classes-java_io_rs), [`READER`](clojure-analyzer-src-host_classes-java_io_rs), [`stream_class`](clojure-analyzer-src-host_classes-java_io_rs)
