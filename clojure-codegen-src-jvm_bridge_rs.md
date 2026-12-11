# `src/compiler/clojure-codegen/src/jvm_bridge.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [jvm_bridge.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/jvm_bridge.rs) · **Language:** Rust · **Lines:** 14 · **Functions:** 0 (0 documented)

## Overview

Sources of the generic JVM bridge (ADR-0024 amendment, #459).

`build --jvm-interop` appends `JVM_BRIDGE_C` to `crate::RUNTIME_C`,
preceded by a prelude with the compiled bytes of `JVM_BRIDGE_JAVA` and the
recorded classpath, and adds the JDK headers to the link. Other builds never
include either source. ABI: the fragment installs the `jvm_hooks` of
`runtime/00_types.c` and serves `cljn_jvm` opcodes 0–4 and 6.

## At a glance

- **Defines:** 2 const
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (2), [jvm_link.rs](clojure-native-cli-src-jvm_link_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/jvm_bridge.rs#L10) | const | `JVM_BRIDGE_C` | The C bridge fragment: `dlopen` of libjvm, conversions and exceptions. |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/jvm_bridge.rs#L13) | const | `JVM_BRIDGE_JAVA` | The Java source of `cljn.bridge.Invoke`, the JDK-only overload selector. |

## Items

### `JVM_BRIDGE_C`

**const** · `pub` · [lines 10–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/jvm_bridge.rs#L10)

```rust
pub const JVM_BRIDGE_C: &str
```

The C bridge fragment: `dlopen` of libjvm, conversions and exceptions.

**Used by** (2): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L69)), `runtime` in [jvm_link.rs](clojure-native-cli-src-jvm_link_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/jvm_link.rs#L81))  

### `JVM_BRIDGE_JAVA`

**const** · `pub` · [lines 13–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/jvm_bridge.rs#L13)

```rust
pub const JVM_BRIDGE_JAVA: &str
```

The Java source of `cljn.bridge.Invoke`, the JDK-only overload selector.

**Used by** (2): `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L69)), `compile_invoke` in [jvm_link.rs](clojure-native-cli-src-jvm_link_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/jvm_link.rs#L111))
