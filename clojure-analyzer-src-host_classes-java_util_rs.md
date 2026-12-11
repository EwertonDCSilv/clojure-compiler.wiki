# `src/compiler/clojure-analyzer/src/host_classes/java_util.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src/host_classes](clojure-analyzer-src-host_classes) · **Source:** [java_util.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_util.rs) · **Language:** Rust · **Lines:** 49 · **Functions:** 1 (1 documented)

## Overview

`java.util` classes of ring.util.codec (#452, #453): the `Base64` basic
encoder and decoder and `StringTokenizer`.

`Base64/getEncoder` and `Base64/getDecoder` return `java.util.Base64$Encoder`
and `java.util.Base64$Decoder` host objects without slots; `.encode` and
`.decode` convert byte arrays with the basic alphabet and padding only (no
URL-safe or MIME variants). A `StringTokenizer` is a host object with slots
`[string delimiters position]` advanced by `.nextToken`. The compiled core
implements every member (`__cljn-host-*`).

## At a glance

- **Defines:** 1 fn, 1 static
- **Depends on:** [host_classes.rs](clojure-analyzer-src-host_classes_rs) (4)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-host_classes-java_util-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_util.rs#L14) | fn | `method_class` | A slotless host class with only the instance methods `methods`. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_util.rs#L27) | static | `CLASSES` | The `java.util` codec classes of the registry, roots before subclasses. |

## Items

### `method_class`

**fn** · `pub(in ::host_classes::java_util)` · [lines 14–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_util.rs#L14-L24)

```rust
const fn method_class(name: &'static str, methods: &'static [(&'static str, usize)]) -> HostClass
```

A slotless host class with only the instance methods `methods`.

**Used by** (1): `CLASSES` in [java_util.rs](clojure-analyzer-src-host_classes-java_util_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_util.rs#L29))  
**Calls** (1): [`HostClass`](clojure-analyzer-src-host_classes_rs)  
**Exercised by tests** (1): `base64_encoder_descriptor_matches_the_registered_slotless_view` in [mod.rs](clojure-analyzer-tests-unit-host_classes-java_util-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/host_classes/java_util/mod.rs#L8))  

### `CLASSES`

**static** · `pub(in ::host_classes)` · [lines 27–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/host_classes/java_util.rs#L27-L44)

```rust
pub(super) static CLASSES: [HostClass; 5]
```

The `java.util` codec classes of the registry, roots before subclasses.

**Calls** (4): [`HostClass`](clojure-analyzer-src-host_classes_rs), [`static_class`](clojure-analyzer-src-host_classes_rs), [`throwable_class`](clojure-analyzer-src-host_classes_rs), [`method_class`](clojure-analyzer-src-host_classes-java_util_rs)
