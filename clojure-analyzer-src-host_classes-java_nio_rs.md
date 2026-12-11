# `src/compiler/clojure-analyzer/src/host_classes/java_nio.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src/host_classes](clojure-analyzer-src-host_classes) · **Source:** [java_nio.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs) · **Language:** Rust · **Lines:** 77 · **Functions:** 0 (0 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L17) | const | `BYTE_BUFFER` | *undocumented* |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L18) | const | `WRITABLE_CHANNEL` | *undocumented* |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L19) | const | `READABLE_CHANNEL` | *undocumented* |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L20) | const | `CHARSET` | *undocumented* |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L23) | static | `CLASSES` | The `java.nio` classes of the registry, roots before subclasses. |

## Items

### `BYTE_BUFFER`

**const** · `pub(in ::host_classes::java_nio)` · [lines 17–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L17)

```rust
const BYTE_BUFFER: &str
```

*undocumented.*

### `WRITABLE_CHANNEL`

**const** · `pub(in ::host_classes::java_nio)` · [lines 18–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L18)

```rust
const WRITABLE_CHANNEL: &str
```

*undocumented.*

### `READABLE_CHANNEL`

**const** · `pub(in ::host_classes::java_nio)` · [lines 19–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L19)

```rust
const READABLE_CHANNEL: &str
```

*undocumented.*

### `CHARSET`

**const** · `pub(in ::host_classes::java_nio)` · [lines 20–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L20)

```rust
const CHARSET: &str
```

*undocumented.*

### `CLASSES`

**static** · `pub(in ::host_classes)` · [lines 23–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_nio.rs#L23-L76)

```rust
pub(super) static CLASSES: [HostClass; 10]
```

The `java.nio` classes of the registry, roots before subclasses.
