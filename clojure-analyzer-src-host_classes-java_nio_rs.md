# `src/compiler/clojure-analyzer/src/host_classes/java_nio.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src/host_classes](clojure-analyzer-src-host_classes) · **Source:** [java_nio.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs) · **Language:** Rust · **Lines:** 81 · **Functions:** 0 (0 documented)

## Overview

`java.nio` byte buffers and stream channels over the native byte streams
(ADR-0021 slice 6c, #422).

A `ByteBuffer` is a `java.nio.HeapByteBuffer` host object with slots
`[bytes position limit]`; there are no direct buffers, byte orders or marks.
`Channels/newChannel` wraps a native byte output stream as a writable channel
or an input stream as a readable one, both host objects whose slot 0 is the
stream, and `Channels/newInputStream` returns that stream. The compiled core
implements every member (`__cljn-host-*`).

`Charset/forName` supports only UTF-8 (#452): it returns a `sun.nio.cs.UTF_8`
host object whose slot 0 is the canonical name, and any other name throws
`UnsupportedCharsetException`, where the JVM supports every installed charset.

## At a glance

- **Defines:** 4 const, 1 static
- **Depends on:** [host_classes.rs](clojure-analyzer-src-host_classes_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L18) | const | `BYTE_BUFFER` | `java.nio.ByteBuffer`, named by the classes below. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L20) | const | `WRITABLE_CHANNEL` | The writable byte-channel interface. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L22) | const | `READABLE_CHANNEL` | The readable byte-channel interface. |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L24) | const | `CHARSET` | `java.nio.charset.Charset`, named by the classes below. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L27) | static | `CLASSES` | The `java.nio` classes of the registry, roots before subclasses. |

## Items

### `BYTE_BUFFER`

**const** · `pub(in ::host_classes::java_nio)` · [lines 18–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L18)

```rust
const BYTE_BUFFER: &str
```

`java.nio.ByteBuffer`, named by the classes below.

**Used by** (1): `CLASSES` in [java_nio.rs](clojure-analyzer-src-host_classes-java_nio_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L29))  

### `WRITABLE_CHANNEL`

**const** · `pub(in ::host_classes::java_nio)` · [lines 20–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L20)

```rust
const WRITABLE_CHANNEL: &str
```

The writable byte-channel interface.

**Used by** (1): `CLASSES` in [java_nio.rs](clojure-analyzer-src-host_classes-java_nio_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L49))  

### `READABLE_CHANNEL`

**const** · `pub(in ::host_classes::java_nio)` · [lines 22–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L22)

```rust
const READABLE_CHANNEL: &str
```

The readable byte-channel interface.

**Used by** (1): `CLASSES` in [java_nio.rs](clojure-analyzer-src-host_classes-java_nio_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L58))  

### `CHARSET`

**const** · `pub(in ::host_classes::java_nio)` · [lines 24–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L24)

```rust
const CHARSET: &str
```

`java.nio.charset.Charset`, named by the classes below.

**Used by** (1): `CLASSES` in [java_nio.rs](clojure-analyzer-src-host_classes-java_nio_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L74))  

### `CLASSES`

**static** · `pub(in ::host_classes)` · [lines 27–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L27-L80)

```rust
pub(super) static CLASSES: [HostClass; 10]
```

The `java.nio` classes of the registry, roots before subclasses.

**Calls** (8): [`HostClass`](clojure-analyzer-src-host_classes_rs), [`marker_class`](clojure-analyzer-src-host_classes_rs), [`static_class`](clojure-analyzer-src-host_classes_rs), [`throwable_class`](clojure-analyzer-src-host_classes_rs), [`BYTE_BUFFER`](clojure-analyzer-src-host_classes-java_nio_rs), [`CHARSET`](clojure-analyzer-src-host_classes-java_nio_rs), [`READABLE_CHANNEL`](clojure-analyzer-src-host_classes-java_nio_rs), [`WRITABLE_CHANNEL`](clojure-analyzer-src-host_classes-java_nio_rs)
